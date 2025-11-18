# Ansible Role: nginx_deploy

## Задание

Разработать Ansible роль, в которой реализованы:

1. Template конфига Nginx с директивой proxy_pass на localhost:3000.
2. Handler с обязательной проверкой конфига (nginx -t).
3. Механизм backup предыдущей версии конфига.
4. Полная Idempotency (повторные запуски безопасны и не вносят лишних изменений).

## Структура проекта

```
nginx-role-deployment/
├── README.md
├── inventory.ini
├── playbook.yml
└── roles/
    └── nginx_deploy/
        ├── defaults/
        │   └── main.yml
        ├── handlers/
        │   └── main.yml
        ├── tasks/
        │   └── main.yml
        └── templates/
            └── nginx-site.conf.j2
```

## Требования

- Ubuntu 20.04/22.04
- Python 3
- Ansible 2.9+
- SSH доступ к целевым серверам

## Переменные роли

Файл `roles/nginx_deploy/defaults/main.yml`:

```yaml
nginx_config_path: /etc/nginx/sites-available/default # Путь к основному конфигу

nginx_backup_dir: /etc/nginx/backup # Путь к бэкапам

nginx_backup_max_age_days: 7 # Максимальный возраст бэкапов (в днях)
```

## Быстрый старт

### 1. Клонирование репозитория

```bash
git clone <repository-url>
cd nginx-role-deployment
```

### 2. Настройка inventory

Отредактируйте `inventory.ini` (замените IP сервера, имя пользователя, путь к ключу на ваши):

```ini
[webservers]
web1 ansible_host=YOUR_SERVER_IP ansible_user=username ansible_ssh_private_key_file=~/.ssh/your_key

[webservers:vars]
ansible_python_interpreter=/usr/bin/python3
```

### 3. Запуск развертывания

```bash
ansible-playbook -i inventory.ini playbook.yml
```

***
<details>
<summary>Тестирование на соответствие условиям задачи</summary>

### Тест 1: проверка конфигурации Nginx

```bash
# Проверяем синтаксис конфига
ansible -i inventory.ini webservers -a "nginx -t" -b

# Проверяем содержимое конфига
ansible -i inventory.ini webservers -a "cat /etc/nginx/sites-available/default" -b
```

### Тест 2: Проверка backup механизма

```bash
# Проверяем создание бэкапов
ansible -i inventory.ini webservers -a "ls -la /etc/nginx/backup/" -b
```

### Тест 3: Тест идемпотентности

```bash
# Запускаем несколько раз подряд
ansible-playbook -i inventory.ini playbook.yml
ansible-playbook -i inventory.ini playbook.yml
# Количество "changed" должно стремиться к 0 (на практике до начала периода очистки бэкапов будет changed=1, skipped=1)
```

### Тест 4: Проверка обработчиков

```bash
# Вносим изменение в template
echo "# Test change" >> roles/nginx_deploy/templates/nginx-site.conf.j2

# Запускаем и наблюдаем handlers
ansible-playbook -i inventory.ini playbook.yml
```

### Тест 5: Проверка обработки ошибок

```bash
# Создаем невалидный template
echo "invalid { config" > roles/nginx_deploy/templates/nginx-site.conf.j2

# Запускаем - должна быть ошибка в handlers
ansible-playbook -i inventory.ini playbook.yml

# Восстанавливаем валидный template
git checkout HEAD -- roles/nginx_deploy/templates/nginx-site.conf.j2
```
</details>

***
<details>
<summary>Реализованные функции</summary>

### Template конфига Nginx
- Конфиг генерируется из Jinja2 template.
- Настроен `proxy_pass` на `localhost:3000`.
- Добавлены необходимые `proxy_set_header` директивы.

### Handler с проверкой конфига
- Выполняется `nginx -t` перед применением изменений.
- При ошибках выполнение останавливается.
- Перезагрузка nginx только после успешной проверки.

### Механизм backup
- Автоматическое создание бэкапов перед изменениями.
- Ротация старых бэкапов (по умолчанию старше 7 дней).
- Timestamp в именах backup файлов.

### Idempotency
- Все основные задачи идемпотентны.
- Повторные запуски не вносят лишних изменений.
- Пропуск задач, если изменения не требуются.

## Безопасность

- Проверка прав доступа к файлам конфигурации.
- Обработка ошибок конфигурации.
- Предотвращение применения битых конфигов.
</details>

***

## Устранение неисправностей

### Проверка подключения
```bash
ansible -i inventory.ini webservers -m ping
```

### Подробный вывод
```bash
ansible-playbook -i inventory.ini playbook.yml -vvv
```

### Проверка состояния nginx
```bash
ansible -i inventory.ini webservers -a "systemctl status nginx" -b
```

### Логи

- Логи nginx: `/var/log/nginx/`
- Бэкапы конфигов: `/etc/nginx/backup/`



