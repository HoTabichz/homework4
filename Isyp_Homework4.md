# Домашнє завдання №4


##  Завдання 1. Менеджери пакетів

### Оновлення списку пакетів

```bash
sudo apt update
```

### Встановлення tree

```bash
sudo apt install tree -y
```

### Перевірка встановлення та версії

```bash
tree --version
```

### Видалення пакета

```bash
sudo apt remove tree -y
```

---

## Завдання 2. Керування сервісами через systemctl

### Перевірка статусу сервісу

```bash
systemctl status ssh
```

### Зупинка сервісу

```bash
sudo systemctl stop ssh
```

### Перевірка що сервіс не активний

```bash
systemctl status ssh
```

### Запуск сервісу

```bash
sudo systemctl start ssh
```

### Додавання в автозавантаження

```bash
sudo systemctl enable ssh
```

---

## Завдання 3. Робота з логами

### Перехід у директорію логів

```bash
cd /var/log
```

### Останні 10 рядків syslog

```bash
tail -n 10 syslog
```

(або)

```bash
tail -n 10 messages
```

### Перегляд помилок через journalctl

```bash
journalctl -p err
```

### Логи сервісу ssh

```bash
journalctl -u ssh
```

### Пошук подій запуску/зупинки

```bash
journalctl | grep -i ssh
```

---

## Завдання 4. Створення власного сервісу

### Створення скрипта

```bash
nano ~/myscript.sh
```

```bash
#!/bin/bash

while true
do
  date >> /home/$USER/date.log
  sleep 1
done
```

### Надання прав

```bash
chmod +x ~/myscript.sh
```

---

### Створення systemd сервісу

```bash
sudo nano /etc/systemd/system/myscript.service
```

```ini
[Unit]
Description=My custom date logging script
After=network.target

[Service]
ExecStart=/home/student/myscript.sh
Restart=always
User=student

[Install]
WantedBy=multi-user.target
```

---

### Запуск сервісу

```bash
sudo systemctl daemon-reload
sudo systemctl start myscript.service
```

### Перевірка статусу

```bash
systemctl status myscript.service
```

### Автозапуск

```bash
sudo systemctl enable myscript.service
```

---

### Перевірка лог-файлу

```bash
tail -f ~/date.log
```

