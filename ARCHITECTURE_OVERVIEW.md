# Архитектурный обзор системы

## 🏗️ Общая архитектура

```
┌─────────────────────────────────────────────────────────────────┐
│                      УПРАВЛЕНИЕ (Control Plane)                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │
│  │ Registration │  │    Vault     │  │   Consul Server      │ │
│  │   Service    │  │              │  │   (Service Discovery │ │
│  │   (Токены)   │  │  (Хранилище  │  │    + KV Store)       │ │
│  │              │  │   секретов)  │  │                      │ │
│  └──────────────┘  └──────────────┘  └──────────────────────┘ │
│         │                 │                      │              │
│         └─────────────────┴──────────────────────┘              │
│                           │                                     │
└───────────────────────────┼─────────────────────────────────────┘
                            │
           ┌────────────────┴────────────────┐
           │                                 │
           ▼                                 ▼
┌─────────────────────────┐      ┌─────────────────────────┐
│  Bulkhead-Admin (API)   │      │   Ansible Automation    │
│  - Register Services    │      │   - Deploy Agents       │
│  - Manage Access        │      │   - Request Tokens      │
└─────────────────────────┘      └─────────────────────────┘
           │                                 │
           └─────────────┬───────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────────┐
│                      DATA PLANE (Узлы)                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  Node 1                                                │    │
│  │  ┌────────────┐    ┌───────────┐    ┌─────────────┐  │    │
│  │  │   Consul   │───>│   BEFW    │───>│  Firewall   │  │    │
│  │  │   Agent    │    │   Agent   │    │ iptables/nft│  │    │
│  │  └────────────┘    └───────────┘    └─────────────┘  │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                 │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  Node 2                                                │    │
│  │  ┌────────────┐    ┌───────────┐    ┌─────────────┐  │    │
│  │  │   Consul   │───>│   BEFW    │───>│  Firewall   │  │    │
│  │  │   Agent    │    │   Agent   │    │ iptables/nft│  │    │
│  │  └────────────┘    └───────────┘    └─────────────┘  │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📦 Компоненты системы

### 1. Registration Service

**Язык**: Go  
**Порт**: 80  
**Репозиторий**: `registration/`

**Назначение**: Выдача ACL токенов для новых Consul агентов

**Функции**:
- **Регистрация** (`GET /register?nodename=X`):
  - Генерирует UUID токен
  - Сохраняет в Vault: `unverified/<nodename>`
  - Возвращает токен в plain text

- **Верификация** (background процесс):
  - Каждые 15 секунд проверяет `unverified/` ноды
  - Проверяет наличие ноды в Consul Catalog
  - Переносит токен из `unverified/` в `verified/`

**Конфигурация** (через env или flags):
```yaml
vault_address: http://127.0.0.1:8200
vault_token: root
vault_engine: secret
consul_url: http://localhost:8500/v1/catalog/node/
verify_interval_seconds: 15
listen: ":80"
```

**Зависимости**:
- Vault (KV v2) - для хранения токенов
- Consul Server - для проверки регистрации нод

**Проблемы**:
- ❌ Нода зависла в `unverified/` → Consul Agent не подключился к кластеру
- ❌ 500 ошибка → Vault недоступен

---

### 2. Vault

**Версия**: KV v2 engine  
**Порт**: 8200  
**Engine**: `secret/` (по умолчанию)

**Назначение**: Хранилище ACL токенов для Consul агентов

**Структура данных**:
```
secret/
├── unverified/
│   ├── node_01  → {ip, token, timestamp}
│   ├── node_02  → {ip, token, timestamp}
│   └── ...
└── verified/
    ├── node_03  → {ip, token, timestamp}
    ├── node_04  → {ip, token, timestamp}
    └── ...
```

**Пример данных**:
```json
{
  "ip": "10.0.1.100",
  "token": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "timestamp": 1698765432
}
```

**Клиенты**:
- Registration Service (read/write)
- Bulkhead-Admin (read verified/)

**Политика доступа**:
```hcl
# Для Registration Service
path "secret/data/unverified/*" { capabilities = ["create", "read", "update", "delete"] }
path "secret/data/verified/*"   { capabilities = ["create", "read", "update", "delete"] }
path "secret/metadata/*"         { capabilities = ["list", "read", "delete"] }

# Для Bulkhead-Admin
path "secret/data/verified/*"   { capabilities = ["read"] }
```

---

### 3. Consul Server

**Версия**: 1.16+ (с ACL поддержкой)  
**Порт**: 8500  

**Назначение**: Service Discovery + KV Store для правил firewall

**Основные функции**:

#### 3.1. Service Catalog
```
/v1/catalog/nodes           - список всех нод
/v1/catalog/node/<name>     - информация о конкретной ноде
/v1/catalog/services        - список сервисов
```

Используется:
- Registration Verifier - проверка наличия ноды
- Bulkhead-Admin - проверка активности ноды

#### 3.2. KV Store
```
befw/
├── $service$/
│   ├── dc1/
│   │   ├── node_01/
│   │   │   ├── nginx_tcp_80/
│   │   │   │   ├── 10.0.1.0/24         → "-1"
│   │   │   │   ├── $developers$        → "-1"
│   │   │   │   └── $env_prd$/...       → "-1"
│   └── ...
└── $alias$/
    ├── $developers$/
    │   ├── 10.0.10.0/24    → "-1"
    │   ├── 10.0.11.0/24    → "-1"
    └── ...
```

**Формат ключей**:
- Прямой CIDR: `befw/$service$/dc/node/service_proto_port/IP/MASK`
- Alias: `befw/$service$/dc/node/service_proto_port/$alias_name$`
- По меткам: `befw/$service$/dc/node/service_proto_port/$env_X$/$team_Y$/...`

**Значения**:
- `-1` - бессрочное правило
- `1234567890` - Unix timestamp, после которого правило истекает

**Клиенты**:
- BEFW Agent (read KV)
- Bulkhead-Admin (write KV)
- Consul Agent (proxy для BEFW)

---

### 4. Consul Agent

**Порт**: 8500 (на каждой ноде)  
**Конфигурация**: `/etc/consul.d/consul.hcl`

**Назначение**: 
1. Подключение к Consul кластеру
2. Регистрация сервисов на локальной ноде
3. Проксирование запросов к Consul Server

**Конфигурация**:
```hcl
node_name = "security_fw_node_03_el_wb_ru"
datacenter = "dc1"
bind_addr = "10.0.1.100"
retry_join = ["consul-server-01:8301", "consul-server-02:8301"]

acl {
  enabled = true
  tokens {
    agent = "f47ac10b-58cc-4372-a567-0e02b2c3d479"  # из Registration Service
  }
}
```

**Локальные сервисы**:
```json
{
  "ID": "nginx",
  "Service": "nginx",
  "Port": 80,
  "Tags": ["befw", "80/tcp"]
}
```

**API эндпоинты** (локальные):
- `/v1/agent/self` - информация об агенте (nodename, datacenter)
- `/v1/agent/services` - список локальных сервисов
- `/v1/agent/service/register` - регистрация сервиса
- `/v1/kv/*` - проксирует к Consul Server

**Клиенты**:
- BEFW Agent (read services, read KV)
- Bulkhead-Admin (register services)

---

### 5. BEFW Agent

**Язык**: Go  
**Бинарник**: `befw-firewalld`  
**Конфигурация**: `/etc/befw.conf`

**Назначение**: Автоматическая настройка firewall на основе данных из Consul

**Архитектура**:
```
┌─────────────────────────────────────────────────────────┐
│                   BEFW Agent                            │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌────────────┐   ┌──────────────┐   ┌──────────────┐ │
│  │  Refresh   │──>│  Generate    │──>│  Apply FW    │ │
│  │  Loop      │   │  State       │   │              │ │
│  └────────────┘   └──────────────┘   └──────────────┘ │
│       │                   │                    │       │
│       │ Consul Agent      │ Parse KV           │ iptables│
│       │ Services          │ Rules              │ nftables│
│       │                   │                    │       │
└───────┼───────────────────┼────────────────────┼───────┘
        │                   │                    │
        ▼                   ▼                    ▼
   ┌─────────┐         ┌──────────┐        ┌─────────┐
   │ Consul  │         │ Consul   │        │Firewall │
   │ Agent   │         │ KV Store │        │ Rules   │
   └─────────┘         └──────────┘        └─────────┘
```

**Цикл работы**:

1. **Refresh** (каждые N секунд):
   - Подключается к локальному Consul Agent
   - Получает nodename и datacenter
   
2. **modifyLocalState**:
   - Читает локальные сервисы из `/etc/befw.service.d/*.json`
   - Регистрирует их в Consul Agent с тегом "befw"
   
3. **generateState**:
   - Читает все сервисы с Consul Agent (`/v1/agent/services`)
   - Фильтрует только с тегом "befw"
   - Для каждого сервиса:
     - Строит иерархию KV путей
     - Читает правила из Consul KV
     - Парсит CIDR, Alias, метки
   
4. **Apply Firewall**:
   - Генерирует правила iptables/nftables
   - Применяет их к системе
   - Сохраняет состояние в `/var/run/befw/`

**Конфигурация** (`/etc/befw.conf`):
```ini
address=127.0.0.1:8500
dc=dc1
nodename=security_fw_node_03_el_wb_ru
services=/etc/befw.service.d
ipsets=/etc/befw.ipset.d
rules=/etc/befw.rules.json
firewall=iptables  # или nft/nftc7
```

**Локальные сервисы** (`/etc/befw.service.d/nginx.json`):
```json
{
  "name": "nginx",
  "ports": ["80/tcp", "443/tcp"]
}
```

**Поддерживаемые firewall**:
- `iptables` - классический iptables + ipset
- `nft` - nftables (современный)
- `nftc7` - nftables для CentOS 7

**Проблемы**:
- ❌ Сервис не виден → Отсутствует тег "befw"
- ❌ Правила не применяются → Нет данных в Consul KV
- ❌ Ошибка подключения → Consul Agent недоступен

---

### 6. Bulkhead-Admin

**Язык**: Go  
**Порт**: 8091  
**Репозиторий**: `bulkhead-admin/`

**Назначение**: REST API для управления сервисами и доступом

**Архитектура**:
```
┌─────────────────────────────────────────────────────────┐
│                   Bulkhead-Admin                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌────────────┐   ┌──────────────┐   ┌──────────────┐ │
│  │   HTTP     │──>│     Core     │──>│   Adapters   │ │
│  │   Router   │   │   Business   │   │              │ │
│  │  (Chi)     │   │    Logic     │   │  Vault       │ │
│  └────────────┘   └──────────────┘   │  Consul Ctrl │ │
│                                       │  Consul Agent│ │
│                                       └──────────────┘ │
└─────────────────────────────────────────────────────────┘
```

**API Эндпоинты**:

#### Регистрация сервиса
```
POST /api/register-service
{
  "nodename": "web_server_01",
  "servicename": "nginx",
  "port": 80,
  "protocol": "tcp"
}
```

**Workflow**:
1. Читает токен из Vault `verified/<nodename>`
2. Проверяет ноду в Consul Catalog
3. Регистрирует сервис напрямую на Consul Agent:
   ```
   PUT http://<nodename>:8500/v1/agent/service/register
   X-Consul-Token: <agent_token>
   {
     "Name": "nginx",
     "Port": 80,
     "Tags": ["befw", "80/tcp"]
   }
   ```

#### Регистрация с метками
```
POST /api/register-service-meta
{
  "node_name": "web_server_01",
  "servicename": "nginx",
  "port": 80,
  "protocol": "tcp",
  "env": "prd",
  "team": "frontend",
  "product": "web",
  "project": "main"
}
```

**Workflow**:
1. Регистрирует сервис (как выше)
2. Создает KV ключ с метками:
   ```
   befw/$service$/dc1/web_server_01/nginx_tcp_80/$env_prd$/$team_frontend$/$product_web$/$project_main$/
   Value: "-1"
   ```

#### Duplex Access (двусторонний доступ)
```
POST /api/force-duplex-access
{
  "src": {"env": "prd", "team": "backend"},
  "dest": {"env": "prd", "team": "database"},
  "service": "postgres",
  "port": 5432,
  "protocol": "tcp"
}
```

**Workflow**:
1. Находит все ноды с метками `src` и `dest` в Consul
2. Для каждой `src` ноды:
   - Регистрирует сервис `postgres:5432`
   - Создает KV с метками `dest`:
     ```
     befw/$service$/dc1/backend-node-01/postgres_tcp_5432/$env_prd$/$team_database$/
     ```
3. Для каждой `dest` ноды:
   - Регистрирует сервис `postgres:5432`
   - Создает KV с метками `src`:
     ```
     befw/$service$/dc1/db-node-01/postgres_tcp_5432/$env_prd$/$team_backend$/
     ```

**Результат**: Bidirectional доступ между всеми backend и database нодами

#### Управление Alias
```
POST /api/update-alias
{
  "alias": "developers",
  "cidrs": ["10.0.10.0/24", "10.0.11.0/24"]
}
```

**Workflow**:
1. Для каждого CIDR создает KV:
   ```
   befw/$alias$/$developers$/10.0.10.0/24  → "-1"
   befw/$alias$/$developers$/10.0.11.0/24  → "-1"
   ```

**Конфигурация** (через env):
```
HTTP_ADDR=:8091
CONSUL_ADDR=http://127.0.0.1:8500
CONSUL_TOKEN=<master_token>
VAULT_ADDR=http://127.0.0.1:8200
VAULT_TOKEN=<root_token>
AUTH_TOKENS=token1,token2  # для API аутентификации
```

---

## 🔄 Поток данных

### 1. Регистрация ноды (Bootstrap)

```
┌─────────┐       ┌────────────┐       ┌─────────┐       ┌────────────┐
│ Ansible │──1──> │Registration│──2──> │  Vault  │       │   Consul   │
│         │       │  Service   │       │         │       │   Server   │
└─────────┘       └────────────┘       └─────────┘       └────────────┘
     │                  │                    │                   │
     │ GET /register    │                    │                   │
     ├─────────────────>│                    │                   │
     │                  │ Write unverified/  │                   │
     │                  ├───────────────────>│                   │
     │<─────────────────┤ Return token       │                   │
     │   token          │                    │                   │
     │                  │                    │                   │
     │ Deploy consul.hcl│                    │                   │
     │ + Start Agent    │                    │                   │
     │                  │                    │                   │
     │                  │                    │    Join cluster   │
     │                  │                    │<──────────────────│
     │                  │                    │    Register node  │
     │                  │                    │                   │
     │                  │ Check Catalog      │                   │
     │                  ├────────────────────┼──────────────────>│
     │                  │<───────────────────┼───────────────────│
     │                  │ Node exists        │                   │
     │                  │                    │                   │
     │                  │ Move to verified/  │                   │
     │                  ├───────────────────>│                   │
     │                  │                    │                   │
```

### 2. Регистрация сервиса

```
┌───────────────┐       ┌─────────┐       ┌────────────┐       ┌────────────┐
│   Bulkhead    │       │  Vault  │       │   Consul   │       │   Consul   │
│    Admin      │       │         │       │   Agent    │       │   Server   │
└───────────────┘       └─────────┘       └────────────┘       └────────────┘
        │                    │                   │                    │
        │ Read verified/node │                   │                    │
        ├───────────────────>│                   │                    │
        │<───────────────────┤                   │                    │
        │ {token, ...}       │                   │                    │
        │                    │                   │                    │
        │ Register service   │                   │                    │
        │ X-Consul-Token     │                   │                    │
        ├────────────────────┼──────────────────>│                    │
        │                    │                   │ Service registered │
        │                    │                   │                    │
        │ Write KV rule      │                   │                    │
        ├────────────────────┼───────────────────┼───────────────────>│
        │                    │                   │                    │
```

### 3. Применение правил BEFW

```
┌─────────┐       ┌────────────┐       ┌────────────┐       ┌──────────┐
│  BEFW   │       │   Consul   │       │   Consul   │       │ Firewall │
│  Agent  │       │   Agent    │       │   Server   │       │          │
└─────────┘       └────────────┘       └────────────┘       └──────────┘
     │                  │                    │                    │
     │ GET /v1/agent/   │                    │                    │
     │     services     │                    │                    │
     ├─────────────────>│                    │                    │
     │<─────────────────┤                    │                    │
     │ [{befw services}]│                    │                    │
     │                  │                    │                    │
     │ GET /v1/kv/befw/ │                    │                    │
     ├─────────────────>│                    │                    │
     │                  │ Proxy to server    │                    │
     │                  ├───────────────────>│                    │
     │                  │<───────────────────┤                    │
     │<─────────────────┤ KV data            │                    │
     │                  │                    │                    │
     │ Apply rules      │                    │                    │
     ├────────────────────────────────────────────────────────────>│
     │                  │                    │                    │
```

---

## 🔐 ACL и Безопасность

### Vault Policies

**Registration Service**:
```hcl
path "secret/data/unverified/*" {
  capabilities = ["create", "read", "update", "delete"]
}
path "secret/data/verified/*" {
  capabilities = ["create", "read", "update", "delete"]
}
path "secret/metadata/*" {
  capabilities = ["list", "read", "delete"]
}
```

**Bulkhead-Admin**:
```hcl
path "secret/data/verified/*" {
  capabilities = ["read"]
}
```

### Consul ACL Policies

**Agent Token** (для каждой ноды):
```hcl
node "<nodename>" {
  policy = "write"
}

service_prefix "" {
  policy = "write"
}

# Для BEFW (чтение KV)
key_prefix "befw/" {
  policy = "read"
}
```

**Master Token** (для Bulkhead-Admin):
```hcl
node_prefix "" {
  policy = "read"
}

service_prefix "" {
  policy = "write"
}

key_prefix "befw/" {
  policy = "write"
}
```

---

## 📊 Метрики и мониторинг

### Registration Service
- Счетчик регистраций: `/register` requests
- Скорость верификации: nodes moved to verified per interval
- Ошибки: Vault write failures, Consul check failures

### BEFW Agent
- Частота refresh циклов
- Количество активных сервисов
- Количество применяемых правил
- Ошибки применения firewall

### Consul
- Количество зарегистрированных нод
- Количество сервисов с тегом "befw"
- Размер KV хранилища `befw/`

---

## 🎯 Design Decisions

### Почему двухэтапная регистрация (unverified → verified)?

**Проблема**: Нельзя сразу доверять запросу на регистрацию, так как:
- IP может быть подделан
- Нода может не подключиться к Consul
- Токен может быть утерян или украден

**Решение**: 
1. Выдаем токен любому (записываем в `unverified/`)
2. Verifier проверяет наличие ноды в Consul Catalog
3. Только после проверки переносим в `verified/`

**Результат**: Bulkhead-Admin использует только `verified/` токены

### Почему BEFW читает через локальный Consul Agent?

**Альтернатива**: Напрямую к Consul Server

**Причины использования Agent**:
- Снижение нагрузки на Consul Server
- Локальное кеширование данных
- Автоматическая балансировка запросов
- Изоляция от проблем сети до Consul Server

### Почему Bulkhead-Admin регистрирует сервисы напрямую на агентах?

**Альтернатива**: Через Consul Server API

**Причины**:
- Consul Agent API позволяет регистрацию сервисов
- Требуется токен конкретной ноды (из Vault)
- Безопаснее: токен валиден только для этой ноды

---

## 🚀 Масштабирование

### Горизонтальное масштабирование

**Registration Service**: 
- Stateless сервис
- Можно запустить несколько инстансов за Load Balancer
- Verifier безопасен для параллельного запуска (идемпотентен)

**BEFW Agent**:
- Работает на каждой ноде независимо
- Нет межнодовой коммуникации

**Consul**:
- Стандартная репликация Consul Server
- Consul Agent на каждой ноде

### Производительность

**BEFW refresh interval**: 
- По умолчанию: 30-60 секунд
- Можно уменьшить для быстрой реакции
- Можно увеличить для снижения нагрузки

**Registration Verifier**: 
- По умолчанию: 15 секунд
- Можно настроить через `--verify-interval-seconds`

---

## 📚 Дополнительная документация

| Файл | Описание |
|------|----------|
| `WORKFLOW_ANALYSIS.md` | Полное описание workflow |
| `WORKFLOW_DIAGRAM.md` | Визуальные диаграммы |
| `TROUBLESHOOTING_GUIDE.md` | Руководство по отладке |
| `README_QUICK_START.md` | Быстрый старт |
| `ARCHITECTURE_OVERVIEW.md` | Этот документ |

---

**Версия**: 1.0  
**Дата**: 2025-10-28

