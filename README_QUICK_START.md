# Quick Start: Понимание Workflow за 5 минут

## 🎯 Что у вас есть

1. **Registration Service** - выдает токены для Consul агентов
2. **Vault** - хранит токены (unverified → verified)
3. **Consul** - service discovery + KV хранилище правил
4. **BEFW Agent** - читает правила из Consul и настраивает firewall
5. **Bulkhead-Admin** - REST API для управления

---

## 🔄 Как это работает (простыми словами)

### 1️⃣ Ansible деплоит ноду

```
Ansible
  ├─> Registration Service: "Дай токен для ноды X"
  │   └─> Vault: сохраняет токен в unverified/X
  │   └─> Возвращает токен в Ansible
  │
  ├─> Создает /etc/consul.d/consul.hcl с токеном
  │   └─> systemctl start consul
  │
  └─> Создает /etc/befw.conf
      └─> systemctl start befw-firewalld
```

### 2️⃣ Consul Agent регистрируется

```
Consul Agent (на ноде)
  └─> Подключается к Consul Server с токеном
      └─> Регистрирует себя в Consul Catalog
          └─> Теперь нода видна в /v1/catalog/node/X
```

### 3️⃣ Background Verifier проверяет

```
Registration Service (каждые 15 секунд)
  ├─> Смотрит список нод в Vault: unverified/
  ├─> Для каждой проверяет: есть ли в Consul Catalog?
  └─> Если есть:
      ├─> Читает из Vault: unverified/X
      ├─> Записывает в Vault: verified/X
      └─> Удаляет Vault: unverified/X
```

### 4️⃣ BEFW Agent работает

```
BEFW Agent (каждые N секунд)
  ├─> Consul Agent: "Какие сервисы с тегом befw?"
  ├─> Consul Agent: "Какие правила в KV для этих сервисов?"
  └─> Применяет правила к iptables/nftables
```

### 5️⃣ Bulkhead-Admin управляет

```
Администратор
  └─> POST /api/register-service
      ├─> Читает токен из Vault: verified/X
      ├─> Регистрирует сервис на Consul Agent (напрямую)
      └─> Создает правила в Consul KV
```

---

## 🐛 Почему агент не регистрируется?

### Проверьте по порядку:

```bash
# 1. Registration Service работает?
curl http://registration-service/register?nodename=test
# Должен вернуть UUID токен

# 2. Токен в Vault?
vault kv get secret/unverified/your_node_name
# Должен показать ip, token, timestamp

# 3. Consul Agent запущен?
systemctl status consul
consul members
# Ваша нода должна быть в списке

# 4. Нода в Consul Catalog?
curl http://consul-server:8500/v1/catalog/node/your_node_name | jq
# Должен вернуть информацию о ноде

# 5. Токен переместился в verified?
vault kv get secret/verified/your_node_name
# Должен показать те же данные

# 6. BEFW работает?
systemctl status befw-firewalld
journalctl -u befw-firewalld -f
# Ищите "Refresh done"

# 7. Есть сервисы с тегом befw?
curl http://localhost:8500/v1/agent/services | jq '.[] | select(.Tags[]? == "befw")'
# Должен показать хотя бы один сервис

# 8. Есть правила в KV?
curl "http://localhost:8500/v1/kv/befw/\$service\$/?keys" | jq
# Должен показать список ключей
```

---

## 📝 Как зарегистрировать сервис и дать доступ?

### Вариант 1: Через Bulkhead-Admin (рекомендуется)

```bash
# 1. Зарегистрировать сервис на ноде
curl -X POST http://bulkhead-admin:8091/api/register-service \
  -H 'Content-Type: application/json' \
  -d '{
    "nodename": "web_server_01_prod",
    "servicename": "nginx",
    "port": 80,
    "protocol": "tcp"
  }'

# 2. Дать доступ по IP (вручную через Consul KV)
curl -X PUT http://consul:8500/v1/kv/befw/\$service\$/dc1/web_server_01_prod/nginx_tcp_80/10.0.1.0/24 \
  -d "-1"
```

### Вариант 2: Duplex доступ по меткам (автоматически для всех нод)

```bash
curl -X POST http://bulkhead-admin:8091/api/force-duplex-access \
  -H 'Content-Type: application/json' \
  -d '{
    "src": {"env": "prd", "team": "backend"},
    "dest": {"env": "prd", "team": "database"},
    "service": "postgres",
    "port": 5432,
    "protocol": "tcp"
  }'

# Это автоматически:
# - Найдет все ноды с метками src
# - Найдет все ноды с метками dest
# - Зарегистрирует сервис postgres:5432 на всех
# - Создаст KV правила для двустороннего доступа
```

---

## 🗂️ Структура ключей в Consul KV

### Прямой CIDR (конкретный IP)
```
befw/$service$/dc1/node_name/nginx_tcp_80/10.0.1.0/24
└─ Value: -1 (бессрочно) или timestamp
```

### Alias (группа IP)
```
# Определение alias
befw/$alias$/$developers$/10.0.10.0/24
befw/$alias$/$developers$/10.0.11.0/24

# Использование
befw/$service$/dc1/node_name/nginx_tcp_80/$developers$
```

### По меткам (env, team, product, project)
```
befw/$service$/dc1/node_name/nginx_tcp_80/$env_prd$/$team_frontend$/
```

---

## 🎓 Ключевые концепции

### Теги сервисов
```json
{
  "Name": "nginx",
  "Port": 80,
  "Tags": [
    "befw",      // <-- ОБЯЗАТЕЛЬНО! Без этого BEFW не увидит сервис
    "80/tcp"     // <-- Формат: <port>/<protocol>
  ]
}
```

### Иерархия путей KV (порядок важен!)

BEFW ищет правила в следующих путях (от специфичного к общему):

1. `befw/$service$/dc1/node_name/nginx_tcp_80/` ← Только для этой ноды
2. `befw/$service$/dc1/nginx_tcp_80/` ← Для всего DC
3. `befw/$service$/nginx_tcp_80/` ← Глобально

**Важно**: Правила из всех путей **объединяются**, а не перезаписываются!

### Токены агентов

- **unverified/** - токены, которые еще не проверены (нода может не существовать)
- **verified/** - токены для нод, которые есть в Consul Catalog (можно использовать)

---

## 🔐 Безопасность

1. **Токен агента** нужен для:
   - Регистрации сервисов на удаленном агенте
   - Чтения информации об агенте
   
2. **Без токена**:
   - Bulkhead-Admin не может зарегистрировать сервис
   - Но BEFW может читать сервисы (они уже на локальном агенте)

3. **ACL в Consul** должны разрешать:
   - agent:write (для регистрации сервисов)
   - kv:read (для BEFW)
   - kv:write (для Bulkhead-Admin)

---

## 📚 Документация

| Файл | Описание |
|------|----------|
| `WORKFLOW_ANALYSIS.md` | Полное описание workflow (30+ страниц) |
| `WORKFLOW_DIAGRAM.md` | Визуальные диаграммы Mermaid |
| `TROUBLESHOOTING_GUIDE.md` | Практическое руководство по отладке |
| `README_QUICK_START.md` | Этот файл (краткая справка) |

---

## ⚡ Быстрые команды

```bash
# Проверить статус всех компонентов
systemctl status consul befw-firewalld

# Проверить токен в Vault
vault kv get secret/verified/$(hostname | tr '.' '_')

# Проверить сервисы с тегом befw
curl http://localhost:8500/v1/agent/services | jq '.[] | select(.Tags[]? == "befw")'

# Проверить правила в KV
curl "http://localhost:8500/v1/kv/befw/\$service\$/?keys" | jq

# Перезагрузить BEFW (применить новые правила)
systemctl restart befw-firewalld

# Проверить firewall правила
iptables -L -n | grep befw
# или
nft list ruleset | grep befw
```

---

## 🎯 Типичный сценарий

```mermaid
graph LR
    A[Ansible Deploy] --> B[Consul Agent Start]
    B --> C[Registration Verify]
    C --> D[Token in Vault verified/]
    D --> E[Admin Register Service]
    E --> F[BEFW Apply Rules]
    F --> G[Firewall Active]
    
    style A fill:#e1f5ff
    style D fill:#ccffcc
    style G fill:#ccccff,stroke:#333,stroke-width:4px
```

---

**Создано**: 2025-10-28
**Версия**: 1.0

**Следующие шаги**:
1. Читайте `WORKFLOW_ANALYSIS.md` для глубокого понимания
2. Используйте `TROUBLESHOOTING_GUIDE.md` при проблемах
3. Смотрите `WORKFLOW_DIAGRAM.md` для визуализации

