# Домашнее задание №3 — Использование Ansible

## 1. Описание проекта

В рамках домашнего задания разработан Ansible Playbook для автоматической установки и настройки ClickHouse, Vector и LightHouse.

Playbook состоит из трёх последовательных plays:

1. **ClickHouse** — установка ClickHouse и создание базы данных `logs`.
2. **Vector** — установка Vector, создание конфигурации и настройка systemd-сервиса.
3. **LightHouse** — установка Nginx, загрузка статических файлов LightHouse и настройка веб-сервера.

## 2. Окружение

- ОС: CentOS Stream 9.
- Ansible Core: 2.16.3.
- Ansible connection: `community.docker.docker`.
- ClickHouse: 22.3.3.44.
- Vector: 0.63.0.
- LightHouse: VKCOM/lighthouse.
- Web-сервер: Nginx.

Для тестирования используются Docker-контейнеры:

- `clickhouse-02` — ClickHouse и Vector.
- `lighthouse-01` — LightHouse и Nginx.

## 3. Структура проекта

```text
08-ansible-03-yandex/
├── README.md
├── docker/
│   └── Dockerfile
├── playbook/
│   ├── group_vars/
│   │   ├── clickhouse/
│   │   │   └── vars.yml
│   │   ├── vector/
│   │   │   └── vars.yml
│   │   └── lighthouse/
│   │       └── vars.yml
│   ├── inventory/
│   │   └── prod.yml
│   ├── templates/
│   │   ├── vector.service.j2
│   │   ├── vector.toml.j2
│   │   └── lighthouse.conf.j2
│   ├── site.yml
│   └── .gitignore
└── screenshots/
```

## 4. Inventory

Для управления хостами используется `playbook/inventory/prod.yml`.

В inventory определены три группы:

- `clickhouse`
- `vector`
- `lighthouse`

Для управления Docker-контейнерами используется подключение `community.docker.docker`.

## 5. Установка ClickHouse

Первый play выполняет следующие действия:

1. Загружает RPM-пакеты ClickHouse.
2. При необходимости использует резервную загрузку пакета `clickhouse-common-static` для архитектуры x86_64.
3. Устанавливает ClickHouse.
4. Перезапускает сервис через handler.
5. Создаёт базу данных `logs`.

### Переменные ClickHouse

Файл: `group_vars/clickhouse/vars.yml`.

| Переменная | Значение |
|---|---|
| clickhouse_version | 22.3.3.44 |
| clickhouse_packages | clickhouse-client, clickhouse-server, clickhouse-common-static |

## 6. Установка и настройка Vector

Второй play устанавливает Vector и настраивает его для генерации демонстрационных Apache-логов.

Выполняемые действия:

1. Создание системной группы и пользователя vector.
2. Создание необходимых директорий.
3. Загрузка архива Vector.
4. Распаковка бинарного файла.
5. Настройка прав доступа и символической ссылки.
6. Развёртывание конфигурации `vector.toml`.
7. Создание systemd-сервиса.
8. Включение и запуск Vector.

### Переменные Vector

Файл: `group_vars/vector/vars.yml`.

| Переменная | Значение |
|---|---|
| vector_version | 0.63.0 |
| vector_arch | x86_64-unknown-linux-gnu |
| vector_install_dir | /opt/vector |
| vector_config_dir | /etc/vector |
| vector_data_dir | /var/lib/vector |
| vector_log_interval | 10.0 |

## 7. Установка и настройка LightHouse

Третий play выполняет установку и настройку LightHouse.

Выполняемые действия:

1. Установка Nginx через yum.
2. Создание директории для статических файлов.
3. Загрузка архива LightHouse из GitHub.
4. Распаковка статических файлов.
5. Настройка Nginx с помощью Jinja2-шаблона.
6. Проверка конфигурации командой `nginx -t`.
7. Включение и запуск Nginx.

### Переменные LightHouse

Файл: `group_vars/lighthouse/vars.yml`.

| Переменная | Значение |
|---|---|
| lighthouse_archive_url | https://github.com/VKCOM/lighthouse/archive/refs/heads/master.tar.gz |
| lighthouse_archive_path | /tmp/lighthouse-master.tar.gz |
| lighthouse_install_dir | /usr/share/nginx/html/lighthouse |
| lighthouse_nginx_port | 80 |

Конфигурация Nginx находится в `templates/lighthouse.conf.j2`.

LightHouse доступен по адресу:

`http://<IP-адрес-Docker-хоста>:8080/`

В тестовом окружении порт 8080 хоста перенаправлен на порт 80 контейнера.

## 8. Запуск Playbook

Перейти в директорию playbook:

```bash
cd playbook
```

Проверка inventory:

```bash
ansible-inventory -i inventory/prod.yml --graph
```

Проверка синтаксиса:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml --syntax-check
```

Проверка Ansible Lint:

```bash
ansible-lint site.yml
```

Запуск в режиме проверки:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml --check --diff
```

Применение конфигурации:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml --diff
```

Повторный запуск для проверки идемпотентности:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml --diff
```

## 9. Теги Ansible

Для третьего play определён тег `lighthouse`.

Запуск только установки LightHouse:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml --tags lighthouse
```

Запуск с ограничением по группе хостов:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml --limit lighthouse
```

Остальные plays отдельных тегов не имеют.

## 10. Проверка идемпотентности

После первого успешного запуска Playbook был запущен повторно.

Результат повторного запуска:

- `changed=0`
- `failed=0`
- `unreachable=0`

Это подтверждает идемпотентность настройки LightHouse.

Также проверена доступность Nginx:

```bash
sudo docker exec lighthouse-01 systemctl is-active nginx
```

Проверка HTTP:

```bash
curl -I http://127.0.0.1:8080/
```

Ожидаемый HTTP-ответ: `200 OK`.

## 11. Итог

В результате выполнения домашнего задания разработан Ansible Playbook для установки и настройки ClickHouse, Vector и LightHouse.

Проверены синтаксис Playbook, соответствие требованиям Ansible Lint, выполнение в режиме `--check` и идемпотентность повторного запуска.

LightHouse успешно развёрнут и доступен через Nginx.

Все файлы проекта подготовлены для публикации в Git-репозитории.
