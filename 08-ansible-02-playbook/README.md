# Домашнее задание №2 — Работа с Playbook

**Репозиторий:** [ansible-homeworks](https://github.com/elikk-cpu/ansible-homeworks)

## 1. Описание проекта

В рамках домашнего задания разработан Ansible Playbook для автоматической установки и настройки ClickHouse и Vector.

Playbook состоит из двух последовательных plays:

1. Установка ClickHouse и создание базы данных `logs`.
2. Установка и настройка Vector, развёртывание конфигурации и настройка systemd-сервиса.

Оба сервиса устанавливаются на одном управляемом хосте CentOS Stream 9 в Docker-контейнере.

## 2. Окружение

Используемое программное обеспечение:

- Ubuntu 24.04.5 LTS — управляющий узел.
- Ansible Core 2.16.3.
- Ansible Lint 6.17.2.
- Docker — запуск управляемого контейнера.
- CentOS Stream 9 — управляемый хост.
- Python 3 — интерпретатор на управляемом хосте.

Подключение к контейнеру выполняется через `community.docker.docker`.

## 3. Структура проекта

```text
08-ansible-02-playbook/
├── README.md
├── screenshots/
│   ├── 05-ansible-lint.png
│   ├── 06-check-mode.png
│   └── 08-idempotent-diff.png
└── playbook/
    ├── .gitignore
    ├── site.yml
    ├── inventory/
    │   └── prod.yml
    ├── group_vars/
    │   ├── clickhouse/
    │   │   └── vars.yml
    │   └── vector/
    │       └── vars.yml
    └── templates/
        ├── vector.toml.j2
        └── vector.service.j2
```

## 4. Inventory

Файл: `playbook/inventory/prod.yml`

Определена группа `clickhouse` и группа `vector`.

Обе группы содержат один хост `clickhouse-02`.

Для подключения используется:

- `ansible_connection: community.docker.docker`
- `ansible_python_interpreter: /usr/bin/python3`

## 5. Установка ClickHouse

Версия ClickHouse: `22.3.3.44`.

Playbook выполняет следующие действия:

1. Скачивает RPM-пакеты ClickHouse с официального репозитория.
2. При недоступности пакета `clickhouse-common-static` в формате noarch использует резервную загрузку x86_64.
3. Устанавливает пакеты через модуль `ansible.builtin.yum`.
4. Перезапускает службу ClickHouse через handler.
5. Создаёт базу данных `logs`.

Для текущей учебной среды при установке RPM используется `disable_gpg_check: true`.

### Переменные ClickHouse

Файл: `playbook/group_vars/clickhouse/vars.yml`

| Переменная | Значение |
|---|---|
| clickhouse_version | 22.3.3.44 |
| clickhouse_packages | clickhouse-client, clickhouse-server, clickhouse-common-static |

### Handler ClickHouse

`Start clickhouse service` перезапускает службу `clickhouse-server` после изменения пакетов.

## 6. Установка и настройка Vector

Версия Vector: `0.63.0`.

Для установки используются следующие действия:

1. Создание системной группы `vector`.
2. Создание системного пользователя `vector`.
3. Создание необходимых каталогов.
4. Скачивание архива Vector с GitHub.
5. Распаковка архива в `/opt/vector`.
6. Настройка прав доступа к бинарному файлу.
7. Создание символической ссылки `/usr/local/bin/vector`.
8. Развёртывание конфигурации через Jinja2.
9. Создание systemd unit-файла.
10. Включение автозапуска и запуск службы Vector.

### Конфигурация Vector

Файл: `playbook/templates/vector.toml.j2`

Используется источник `demo_logs`, который генерирует демонстрационные Apache-логи с интервалом 10 секунд.

Полученные события передаются в консоль через sink типа `console` в формате JSON.

### Systemd

Файл: `playbook/templates/vector.service.j2`

Создаётся служба `vector.service` со следующими параметрами:

- Пользователь: `vector`.
- Группа: `vector`.
- Автоматический перезапуск при ошибке.
- Рабочий каталог: `/var/lib/vector`.
- Конфигурация: `/etc/vector/vector.toml`.

### Переменные Vector

Файл: `playbook/group_vars/vector/vars.yml`

| Переменная | Значение |
|---|---|
| vector_version | 0.63.0 |
| vector_arch | x86_64-unknown-linux-gnu |
| vector_install_dir | /opt/vector |
| vector_config_dir | /etc/vector |
| vector_data_dir | /var/lib/vector |
| vector_log_interval | 10.0 |

Дополнительно используются переменные `vector_archive`, `vector_download_url` и `vector_binary_path`, значения которых формируются на основе основных параметров.

### Handler Vector

`Restart Vector` перезапускает службу Vector и выполняет обновление конфигурации systemd после изменения конфигурационных файлов.

## 7. Запуск Playbook

Перейти в каталог:

```bash
cd ~/netology/ansible-homeworks/08-ansible-02-playbook/playbook
```

Проверка синтаксиса:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml --syntax-check
```

Проверка Ansible Lint:

```bash
ansible-lint site.yml
```

Проверка без внесения изменений:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml --check --diff
```

Запуск с отображением изменений:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml --diff
```

Повторный запуск для проверки идемпотентности:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml --diff
```

## 8. Проверка Ansible Lint

Выполнена команда:

```bash
ansible-lint site.yml
```

Результат:

```text
Passed: 0 failure(s), 0 warning(s)
Last profile that met the validation criteria was 'production'.
```

Ошибки и предупреждения Ansible Lint исправлены.

Скриншот: `screenshots/05-ansible-lint.png`

## 9. Проверка режима Check

Выполнен запуск:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml --check --diff
```

Playbook успешно прошёл проверку.

Результат:

```text
clickhouse-02 : ok=13 changed=0 unreachable=0 failed=0
```

Скриншот: `screenshots/06-check-mode.png`

## 10. Проверка установки и идемпотентности

Первый запуск Playbook с параметром `--diff` завершился успешно.

В результате были установлены ClickHouse и Vector, создана база данных `logs`, настроен и запущен сервис Vector.

После установки проверено:

- Служба ClickHouse находится в состоянии active.
- База данных `logs` существует.
- Vector установлен версии 0.63.0.
- Служба Vector запущена и включена в автозапуск.
- Vector генерирует демонстрационные события и выводит их в консоль.

Повторный запуск Playbook:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml --diff
```

Результат:

```text
PLAY RECAP
clickhouse-02 : ok=14 changed=0 unreachable=0 failed=0 skipped=1 rescued=1
```

`changed=0` подтверждает идемпотентность Playbook: повторный запуск не приводит к дополнительным изменениям системы.

Скриншот: `screenshots/08-idempotent-diff.png`

## 11. Теги Ansible

В текущей версии Playbook пользовательские теги не определены.

Для запуска используется весь Playbook целиком.

## 12. Итог

В ходе выполнения домашнего задания:

- Подготовлен inventory для управляемого хоста.
- Разработан Play для установки ClickHouse.
- Реализована установка Vector.
- Созданы шаблоны конфигурации Jinja2.
- Настроены handlers для перезапуска служб.
- Исправлены ошибки Ansible Lint.
- Выполнена проверка синтаксиса.
- Выполнен запуск в режиме `--check`.
- Проверена работа ClickHouse и Vector.
- Подтверждена идемпотентность повторного запуска Playbook.

Домашнее задание выполнено. Скриншот первого запуска с `--diff` будет добавлен дополнительно.
