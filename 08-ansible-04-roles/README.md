# Ansible Roles

Домашнее задание Netology: работа с Ansible Roles.

## Описание проекта

Проект автоматизирует установку и настройку трёх компонентов:

-   **ClickHouse** --- аналитическая база данных.
-   **Vector** --- сбор и обработка логов.
-   **LightHouse** --- веб-интерфейс для ClickHouse.

## Используемые роли

### ClickHouse

-   Репозиторий: https://github.com/AlexeySetevoi/ansible-clickhouse
-   Версия роли: `1.13`
-   Версия ClickHouse: `22.3.3.44`
-   Создаётся база данных `logs`.

### Vector

-   Репозиторий: https://github.com/elikk-cpu/vector-role
-   Версия: `v1.0.0`
-   Vector получает демонстрационные Apache-логи и выводит их в JSON.

### LightHouse

-   Репозиторий: https://github.com/elikk-cpu/lighthouse-role
-   Версия: `v1.0.0`
-   LightHouse устанавливается и обслуживается через Nginx.

## Структура проекта

``` text
08-ansible-04-roles/
├── docker/
│   └── Dockerfile
├── playbook/
│   ├── group_vars/
│   ├── inventory/
│   ├── requirements.yml
│   ├── site.yml
│   └── templates/
└── README.md
```

Роли устанавливаются из `requirements.yml` и не хранятся в основном
Git-репозитории.

## Запуск проекта

Перейти в каталог Playbook:

``` bash
cd playbook
```

Установить коллекцию `community.docker`:

``` bash
ansible-galaxy collection install community.docker
```

Установить роли:

``` bash
ansible-galaxy role install -r requirements.yml -p roles
```

Проверить синтаксис:

``` bash
ansible-playbook -i inventory/prod.yml site.yml --syntax-check
```

Проверить Ansible Lint:

``` bash
ansible-lint site.yml
```

Запустить Playbook:

``` bash
ansible-playbook -i inventory/prod.yml site.yml
```

## Проверка работы

Проверена идемпотентность Playbook. Результат повторного запуска:

-   `changed=0`
-   `failed=0`
-   `unreachable=0`

Состояние сервисов после запуска:

-   ClickHouse (`clickhouse-server`) --- `active`.
-   Vector --- `active`.
-   Nginx --- `active`.

LightHouse доступен по адресу:

http://localhost:8080/
