# Лабораторная работа № 4. Деплой веб-сервера с помощью Ansible

**Дисциплина:** Методы и инструменты DevOps  
**Выполнил:** Семешко А.А., 3 курс, ИКНТ-ПМИ-ИТ-5-6-2024

## Цель

Настроить две виртуальные машины Ubuntu 24.04 в общей сети, организовать доступ по SSH и автоматизировать установку Nginx и копирование главной страницы с помощью Ansible. Проверить идемпотентность.

## Инфраструктура

| Роль | Имя в VirtualBox / hostname | IP | Пользователь |
|---|---|---|---|
| Controller | ubuntu / ubuntu | 10.0.2.15 | student |
| Target | clon_ubuntu / ubuntu-target | 10.0.2.4 | runner |

Общая сеть NAT Network: `DevOpsNet`, `10.0.2.0/24`, DHCP включён. IP-адреса получены динамически; при их изменении скорректируйте inventory. Проброс портов для обмена между VM не требуется.

## 0. Отключение задания Cron

На первой VM от имени `student`:

```bash
crontab -e
```

Закомментируйте строку запуска `weather.sh` из ЛР2 символом `#`, сохранив остальные задания. Проверьте `crontab -l`. После клонирования убедитесь, что задача отключена и на второй VM (от имени `student`).

## 1. Создание второй VM

Выключите исходную Ubuntu (`sudo poweroff`). В VirtualBox выполните полное клонирование, выбрав генерацию новых MAC-адресов всех адаптеров. В менеджере сетей создайте `DevOpsNet` с префиксом `10.0.2.0/24` и DHCP. В обеих VM выберите тип подключения **Сеть NAT**, а не обычный NAT, и имя `DevOpsNet`.

Запустите обе VM. На каждой проверьте `ip -4 addr show`. На целевой VM задайте имя:

```bash
sudo hostnamectl set-hostname ubuntu-target
hostname
```

С первой VM: `ping -c 4 10.0.2.4`. Со второй: `ping -c 4 10.0.2.15`. В работе получено 4 ответа из 4 в обоих направлениях, потери 0%.

## 2. Пользователь runner на целевой VM

```bash
sudo adduser runner
sudo usermod -aG sudo runner
sudo visudo -f /etc/sudoers.d/runner
```

В редакторе добавьте:

```text
runner ALL=(ALL:ALL) NOPASSWD: ALL
```

Это неограниченное право sudo предусмотрено учебным заданием, не является рекомендуемой настройкой для производственной среды.

В `/etc/ssh/sshd_config` на второй VM добавьте `runner` в существующую директиву `AllowUsers` (в работе: `AllowUsers vboxuser student runner`). Для копирования ключа убедитесь, что эффективная конфигурация разрешает `PubkeyAuthentication yes` и временно `PasswordAuthentication yes`.

```bash
sudo sshd -t
sudo systemctl restart ssh
```

У клона могут совпадать ключи SSH-сервера. Только на целевой VM, из её локального терминала, обновите их:

```bash
sudo rm -f /etc/ssh/ssh_host_*_key /etc/ssh/ssh_host_*_key.pub
sudo ssh-keygen -A
sudo systemctl restart ssh
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Дополнительно при клонировании следует проверить, что личные закрытые ключи (например, ключ GitHub) не остаются на целевой VM без необходимости; такие ключи не включайте в репозиторий. При совпадении DHCP-идентификаторов потребуется отдельная настройка идентичности клона; в данной работе адреса различались.

## 3. SSH-доступ с управляющей VM

На первой VM под `student` (при необходимости `sudo -iu student`):

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ansible -C "ansible"
ssh-copy-id -i ~/.ssh/id_ansible.pub runner@10.0.2.4
ssh -i ~/.ssh/id_ansible -o PreferredAuthentications=publickey runner@10.0.2.4
```

При первом подключении сверьте отпечаток целевой VM. Не перезаписывайте уже существующий закрытый ключ. Для автоматизации используйте ssh-agent при наличии парольной фразы. На целевой VM в SSH-сеансе:

```bash
whoami
hostname
pwd
sudo -n whoami
exit
```

В работе получено `runner`, `ubuntu-target`, `/home/runner`, `root`. После проверки можно ограничить вход по паролю, если предусмотрен доступ по ключу для необходимых пользователей.

## 4. Установка Ansible и подготовка проекта

На первой VM:

```bash
sudo apt update
sudo apt install ansible -y
ansible --version
```

Клон наследует Nginx из ЛР2. Для демонстрации установки пакет удалялся на целевой машине (только в учебной среде):

```bash
ssh -i ~/.ssh/id_ansible runner@10.0.2.4
sudo apt remove nginx -y
exit
```

Создайте `~/devops-lab04` и разместите в нём три файла из этого репозитория:

- [`inventory.ini`](inventory.ini) — параметры подключения;
- [`playbook.yml`](playbook.yml) — установка Nginx, копирование `index.html`, запуск и автозагрузка;
- [`index.html`](index.html) — статическая главная страница.

Закрытый SSH-ключ остаётся в `/home/student/.ssh/id_ansible`, в репозиторий не добавляется. При другом пути или IP исправьте `inventory.ini`.

```bash
cd ~/devops-lab04
ansible -i inventory.ini webservers -m ping
ansible-playbook -i inventory.ini playbook.yml --syntax-check
ansible-playbook -i inventory.ini playbook.yml
```

## 5. Проверка сайта и идемпотентности

```bash
curl -I http://10.0.2.4
ansible-playbook -i inventory.ini playbook.yml
```

Откройте `http://10.0.2.4` в браузере первой VM. На странице должны быть заголовок лабораторной и сообщение об успешном развёртывании.

Фактические результаты от 09.12.2026:

| Запуск | ok | changed | unreachable | failed | skipped |
|---|---:|---:|---:|---:|---:|
| Первый | 4 | 2 | 0 | 0 | 0 |
| Повторный | 4 | 0 | 0 | 0 | 0 |

В первом запуске установка Nginx и копирование файла изменили систему. При повторном запуске все задачи завершились без изменений, что подтверждает идемпотентность в данной конфигурации. Сайт открывался на `10.0.2.4`.

## Отчёт

[DevOps_LR4_Semeshko.docx](DevOps_LR4_Semeshko.docx) — отчёт со скриншотами. Отдельных снимков отключения Cron, установки Ansible и содержимого исходных файлов нет; команды приведены для воспроизведения по ходу работы.
