# Домашнее задание №1 — Введение в Ansible

**Репозиторий:** [ansible-homeworks](https://github.com/elikk-cpu/ansible-homeworks)

## 1. Подготовка к выполнению

- Ubuntu 24.04.5 LTS.
- Ansible Core 2.16.3.
- Git 2.43.0.
- Docker 29.1.3.
- Docker Compose 2.40.3.
- Настроено SSH-подключение к GitHub.
- Создан публичный репозиторий `ansible-homeworks`.
- Исходный Playbook получен из репозитория [netology-code/mnt-homeworks](https://github.com/netology-code/mnt-homeworks), каталог `08-ansible-01-base`.

## 2. Основная часть

### Задание 1. Первый запуск Playbook

Команда:

```bash
ansible-playbook -i inventory/test.yml site.yml
```

Результат:
- Операционная система: Ubuntu.
- Первоначальное значение `some_fact`: `12`.
- Ошибок выполнения нет.

### Задание 2. Изменение общей переменной

Изменён файл `group_vars/all/examp.yml`:

```yaml
---
some_fact: all default fact
```

Повторный запуск подтвердил применение нового значения `all default fact`.

### Задание 3. Подготовка Docker

Созданы два контейнера:

| Контейнер | Образ | ОС |
|---|---|---|
| ubuntu | pycontribs/ubuntu:latest | Ubuntu 18.04.4 LTS |
| centos7 | pycontribs/centos:7 | CentOS 7 |

Установлены:
- Коллекция `community.docker` версии 3.7.0.
- Python Docker SDK версии 5.0.3.

Для доступа Ansible к Docker daemon команды запускались через `sudo`, так как у пользователя `ubuntu` не было прямого доступа к Docker socket.

### Задание 4. Первый запуск prod.yml

Команда:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml
```

Полученные значения:

| Хост | ОС | some_fact |
|---|---|---|
| centos7 | CentOS | `el` |
| ubuntu | Ubuntu | `deb` |

Оба хоста успешно обработаны.

### Задание 5. Изменение групповых переменных

Файл `group_vars/deb/examp.yml`:

```yaml
---
some_fact: deb default fact
```

Файл `group_vars/el/examp.yml`:

```yaml
---
some_fact: el default fact
```

### Задание 6. Повторный запуск prod.yml

После изменения групповых переменных выполнен повторный запуск:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml
```

Получены ожидаемые значения:

| Хост | some_fact |
|---|---|
| centos7 | `el default fact` |
| ubuntu | `deb default fact` |

Ошибок выполнения нет.

### Задание 7. Шифрование Ansible Vault

Зашифрованы файлы:

```bash
ansible-vault encrypt group_vars/deb/examp.yml
ansible-vault encrypt group_vars/el/examp.yml
```

Использован пароль, указанный в условии задания.

Проверка подтвердила наличие заголовка:

```text
$ANSIBLE_VAULT;1.1;AES256
```

Файл `group_vars/all/examp.yml` оставлен незашифрованным.

### Задание 8. Запуск с Ansible Vault

Команда:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml --ask-vault-pass
```

Ansible запросил пароль Vault и успешно выполнил Playbook.

Результат:

| Хост | some_fact |
|---|---|
| centos7 | `el default fact` |
| ubuntu | `deb default fact` |

### Задание 9. Выбор connection plugin

Изучен список плагинов:

```bash
ansible-doc -t connection -l
```

Выбран плагин:

```text
ansible.builtin.local
```

Документация изучена командой:

```bash
ansible-doc -t connection ansible.builtin.local
```

Плагин позволяет выполнять задачи непосредственно на управляющей машине без SSH-подключения.

### Задание 10. Добавление группы local

В `inventory/prod.yml` добавлена группа:

```yaml
local:
  hosts:
    localhost:
      ansible_connection: local
```

Теперь inventory содержит три группы: `el`, `deb`, `local`.

### Задание 11. Финальный запуск на трёх хостах

Команда:

```bash
sudo ansible-playbook -i inventory/prod.yml site.yml --ask-vault-pass
```

Итоговые значения:

| Хост | Группа | ОС | some_fact |
|---|---|---|---|
| centos7 | el | CentOS | `el default fact` |
| ubuntu | deb | Ubuntu | `deb default fact` |
| localhost | local | Ubuntu | `all default fact` |

Результат выполнения:

```text
PLAY RECAP

centos7   : ok=3 changed=0 unreachable=0 failed=0
localhost : ok=3 changed=0 unreachable=0 failed=0
ubuntu    : ok=3 changed=0 unreachable=0 failed=0
```

Все три хоста успешно обработаны.

## 3. Структура проекта

```text
08-ansible-01-base/
├── README.md
├── TASK.md
├── screenshots/
└── playbook/
    ├── site.yml
    ├── inventory/
    │   ├── test.yml
    │   └── prod.yml
    └── group_vars/
        ├── all/
        │   └── examp.yml
        ├── deb/
        │   └── examp.yml
        └── el/
            └── examp.yml
```

## 4. Используемые технологии

- Ubuntu 24.04.5 LTS
- Ansible Core 2.16.3
- Git 2.43.0
- Docker 29.1.3
- Docker Compose 2.40.3
- Python 3.12.3
- `community.docker` 3.7.0
- Ansible Vault

## 5. Скриншоты

В каталоге `screenshots/` размещаются подтверждения выполнения основных этапов:

1. Запуск `test.yml`.
2. Изменение общей переменной.
3. Первый запуск `prod.yml`.
4. Изменение групповых переменных.
5. Повторный запуск `prod.yml`.
6. Шифрование Ansible Vault.
7. Запуск с запросом пароля.
8. Финальный запуск на трёх хостах.

## 6. Вывод

В ходе выполнения домашнего задания изучены:
- основы работы с Ansible Playbook;
- настройка inventory;
- использование групповых переменных;
- управление Docker-контейнерами;
- шифрование переменных с помощью Ansible Vault;
- connection plugins;
- выполнение задач на управляющей машине.

Основная часть домашнего задания выполнена. Результаты проверены запуском Playbook на трёх хостах.
