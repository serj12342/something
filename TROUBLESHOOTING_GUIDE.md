# Практическое руководство по диагностике и отладке

## 🔍 Пошаговая проверка регистрации агента

### Шаг 1: Проверка Registration Service

```bash
# Проверка доступности сервиса
curl -v http://<registration-service-host>/register?nodename=test_node_01

# Ожидаемый результат:
# HTTP/1.1 200 OK
# Content-Type: text/plain
# 
# f47ac10b-58cc-4372-a567-0e02b2c3d479

# Если ошибка 400 - проверьте параметр nodename
# Если ошибка 500 - проверьте логи и доступность Vault
```

**Проверка логов Registration Service**:
```bash
# Если запущен как systemd service
journalctl -u registration -f --since "5 minutes ago"

# Если запущен в Docker
docker logs -f registration

# Ищите строки:
# INFO register request nodename=... ip=...
# INFO vault write success nodename=...
```

**Проверка Vault**:
```bash
# Установите переменные окружения
export VAULT_ADDR=http://127.0.0.1:8200
export VAULT_TOKEN=root  # или ваш токен

# Проверьте, записан ли токен в unverified
vault kv list secret/unverified

# Прочитайте конкретный токен
vault kv get secret/unverified/test_node_01

# Ожидаемый вывод:
# ====== Data ======
# Key          Value
# ---          -----
# ip           10.0.1.100
# timestamp    1698765432
# token        f47ac10b-58cc-4372-a567-0e02b2c3d479
```

---

### Шаг 2: Проверка Consul Agent

```bash
# Проверка статуса сервиса
systemctl status consul

# Если не запущен:
systemctl start consul
systemctl enable consul

# Проверка подключения к кластеру
consul members

# Ожидаемый вывод:
# Node                     Address          Status  Type    Build   Protocol  DC
# consul-server-01         10.0.1.10:8301   alive   server  1.16.0  2         dc1
# security_fw_node_03...   10.0.1.100:8301  alive   client  1.16.0  2         dc1
```

**Проверка конфигурации**:
```bash
# Прочитайте конфигурационный файл
cat /etc/consul.d/consul.hcl

# Проверьте ключевые параметры:
# - node_name (должно совпадать с nodename из Registration)
# - datacenter
# - retry_join (должны быть адреса Consul серверов)
# - acl.tokens.agent (должен быть токен из Registration)

# Проверка токена в конфигурации
grep "agent.*=" /etc/consul.d/consul.hcl
```

**Проверка логов**:
```bash
# Свежие логи
journalctl -u consul -f --since "5 minutes ago"

# Ищите строки:
# [INFO]  agent: Synced node info
# [INFO]  agent: (LAN) joined: number_of_nodes=X
# [ERROR] agent: failed to sync remote state - если проблемы с ACL токеном
```

**Проверка в Consul Catalog**:
```bash
# Через curl (локально)
curl http://localhost:8500/v1/catalog/node/security_fw_node_03_el_wb_ru | jq

# Через curl (на Consul сервере)
curl http://consul-server:8500/v1/catalog/node/security_fw_node_03_el_wb_ru | jq

# Через consul CLI
consul catalog nodes -detailed | grep security_fw_node_03

# Ожидаемый результат (нода должна существовать):
# {
#   "Node": {
#     "ID": "...",
#     "Node": "security_fw_node_03_el_wb_ru",
#     "Address": "10.0.1.100",
#     "Datacenter": "dc1",
#     ...
#   }
# }
```

---

### Шаг 3: Проверка Verifier (перенос токена в verified)

```bash
# Проверка логов Registration Service
journalctl -u registration -f | grep verify

# Ожидаемые строки каждые 15 секунд:
# INFO verifying nodes count=5
# INFO checking node node=security_fw_node_03_el_wb_ru
# INFO promoted to verified node=security_fw_node_03_el_wb_ru
```

**Проверка токена в Vault**:
```bash
# Проверьте, что токен переместился из unverified в verified
vault kv list secret/unverified
# Вашей ноды НЕ должно быть в списке

vault kv list secret/verified
# Ваша нода ДОЛЖНА быть в списке

vault kv get secret/verified/security_fw_node_03_el_wb_ru
# Должны видеть те же данные (ip, token, timestamp)
```

**Если нода зависла в unverified**:
```bash
# 1. Проверьте, что нода в Consul Catalog
curl http://consul-server:8500/v1/catalog/node/security_fw_node_03_el_wb_ru

# 2. Если ноды нет - проблема в Consul Agent
# - Проверьте логи consul
# - Проверьте токен
# - Проверьте сетевую доступность до Consul серверов

# 3. Если нода есть, но не переносится в verified:
# - Проверьте логи Registration Service
# - Проверьте доступность Vault из Registration Service
# - Проверьте права токена Registration Service в Vault
```

---

### Шаг 4: Проверка BEFW Agent

```bash
# Проверка статуса
systemctl status befw-firewalld

# Если не запущен:
systemctl start befw-firewalld
systemctl enable befw-firewalld

# Проверка логов
journalctl -u befw-firewalld -f --since "5 minutes ago"

# Ожидаемые строки:
# [INFO] Start BEFW Service
# [INFO] Refresh done
```

**Проверка конфигурации**:
```bash
cat /etc/befw.conf

# Ключевые параметры:
# address=127.0.0.1:8500  - должен указывать на локальный Consul Agent
# dc=<datacenter>          - должно совпадать с Consul
# nodename=<nodename>      - должно совпадать с Consul
# token=<token>            - опционально, если Consul с ACL

# Если token пустой, но Consul с ACL:
# BEFW использует токен из переменной CONSUL_HTTP_TOKEN или default agent token
```

**Проверка состояния BEFW**:
```bash
# CLI команда (если есть befw-cli)
befw-cli state

# Через Unix socket напрямую
echo "helo" | nc -U /var/run/befw/befw.sock

# Проверка файлов состояния
ls -la /var/run/befw/
cat /var/run/befw/<service_name>

# Пример вывода:
# Service: web-service
# Ports: 8080/tcp
# Total missing: 3
#
#  * 10.0.1.50 - 15 packets
#  * 10.0.2.30 - 8 packets
#  * 10.0.3.10 - 2 packets
```

**Проверка сервисов на Consul Agent**:
```bash
# Получить все сервисы
curl http://localhost:8500/v1/agent/services | jq

# Фильтр только befw сервисов
curl http://localhost:8500/v1/agent/services | jq '.[] | select(.Tags[]? == "befw")'

# Проверка конкретного сервиса
curl http://localhost:8500/v1/agent/services | jq '.["web-service"]'

# Ожидаемый формат:
# {
#   "ID": "web-service",
#   "Service": "web-service",
#   "Tags": [
#     "befw",
#     "8080/tcp"
#   ],
#   "Port": 8080,
#   ...
# }
```

**Если сервис есть, но BEFW не применяет правила**:
```bash
# 1. Проверьте тег "befw" - он ОБЯЗАТЕЛЕН
curl http://localhost:8500/v1/agent/services | jq '.["web-service"].Tags'
# Должен содержать "befw"

# 2. Проверьте наличие правил в Consul KV
# Получите nodename и datacenter из befw.conf
NODENAME=$(grep "^nodename=" /etc/befw.conf | cut -d'=' -f2)
DC=$(grep "^dc=" /etc/befw.conf | cut -d'=' -f2)

# Проверьте все возможные пути для сервиса
SERVICE="web_tcp_8080"  # формат: <name>_<proto>_<port>

curl "http://localhost:8500/v1/kv/befw/\$service\$/${DC}/${NODENAME}/${SERVICE}/?keys" | jq
curl "http://localhost:8500/v1/kv/befw/\$service\$/${DC}/${SERVICE}/?keys" | jq
curl "http://localhost:8500/v1/kv/befw/\$service\$/${SERVICE}/?keys" | jq

# Если ключей нет - правила не созданы!
```

**Проверка применения firewall правил**:
```bash
# Для iptables
iptables -L -n -v | grep befw
iptables -t filter -L BEFW-CHAIN -n -v

# Для nftables
nft list ruleset | grep befw

# Проверка ipset (для iptables)
ipset list | grep befw
ipset list befw-web_tcp_8080
```

---

### Шаг 5: Проверка Bulkhead-Admin

```bash
# Проверка статуса
systemctl status bulkhead-admin

# Проверка логов
journalctl -u bulkhead-admin -f --since "5 minutes ago"

# Тестовый запрос
curl http://localhost:8091/healthz

# Ожидаемый результат: HTTP 200 OK
```

**Регистрация сервиса вручную**:
```bash
curl -X POST http://localhost:8091/api/register-service \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <token>' \
  -d '{
    "nodename": "security_fw_node_03_el_wb_ru",
    "servicename": "test-service",
    "port": 9999,
    "protocol": "tcp"
  }' | jq

# Ожидаемый результат:
# {
#   "status": "ok",
#   "data": {
#     "nodename": "security_fw_node_03_el_wb_ru",
#     "dnsName": "security-fw-node-03.el.wb.ru",
#     "service": "test-service",
#     "port": 9999,
#     "protocol": "tcp"
#   }
# }
```

**Если ошибка при регистрации**:
```bash
# Ошибка: "vault read failed"
# Решение: проверьте наличие токена в Vault verified/
vault kv get secret/verified/security_fw_node_03_el_wb_ru

# Ошибка: "node not found in consul"
# Решение: проверьте Consul Catalog
curl http://consul-server:8500/v1/catalog/node/security_fw_node_03_el_wb_ru

# Ошибка: "node is not active"
# Решение: проверьте, что Consul Agent жив
consul members | grep security_fw_node_03

# Ошибка: "agent registration failed"
# Решение: проверьте доступность агента по DNS имени
ping security-fw-node-03.el.wb.ru
curl http://security-fw-node-03.el.wb.ru:8500/v1/agent/services

# Проверьте токен агента
vault kv get secret/verified/security_fw_node_03_el_wb_ru | grep token
```

---

## 🧪 Сквозной тест регистрации

### Полный сценарий: от деплоя до работающего firewall

```bash
#!/bin/bash
set -e

NODENAME="test_node_$(date +%s)"
REGISTRATION_URL="http://registration-service"
VAULT_ADDR="http://vault:8200"
VAULT_TOKEN="root"
CONSUL_SERVER="http://consul-server:8500"

echo "=== 1. Регистрация ноды ==="
TOKEN=$(curl -s "${REGISTRATION_URL}/register?nodename=${NODENAME}")
echo "Получен токен: ${TOKEN}"

echo ""
echo "=== 2. Проверка токена в Vault (unverified) ==="
export VAULT_ADDR VAULT_TOKEN
vault kv get secret/unverified/${NODENAME}

echo ""
echo "=== 3. Симуляция появления ноды в Consul ==="
echo "Ждем, пока Consul Agent зарегистрирует ноду..."
echo "(В реальности: systemctl start consul)"

echo ""
echo "=== 4. Ожидание верификации (до 30 сек) ==="
for i in {1..30}; do
    if vault kv get secret/verified/${NODENAME} 2>/dev/null; then
        echo "Нода верифицирована!"
        break
    fi
    echo "Попытка $i/30..."
    sleep 1
done

echo ""
echo "=== 5. Регистрация тестового сервиса ==="
curl -X POST http://bulkhead-admin:8091/api/register-service \
  -H 'Content-Type: application/json' \
  -d "{
    \"nodename\": \"${NODENAME}\",
    \"servicename\": \"test-service\",
    \"port\": 9999,
    \"protocol\": \"tcp\"
  }" | jq

echo ""
echo "=== 6. Добавление правила доступа ==="
curl -X PUT "${CONSUL_SERVER}/v1/kv/befw/\$service\$/dc1/${NODENAME}/test-service_tcp_9999/10.0.0.0/8" \
  -d "-1"

echo ""
echo "=== 7. Проверка правила в KV ==="
curl "${CONSUL_SERVER}/v1/kv/befw/\$service\$/dc1/${NODENAME}/test-service_tcp_9999/?keys" | jq

echo ""
echo "=== 8. Перезагрузка BEFW (в реальности) ==="
echo "На ноде выполните: systemctl restart befw-firewalld"
echo "Или дождитесь следующего автоматического refresh"

echo ""
echo "=== ТЕСТ ЗАВЕРШЕН ==="
```

---

## 🔧 Частые проблемы и решения

### Проблема: "Failed to obtain Consul KV data"

**Симптомы**:
```
[WARNING] Failed to obtain Consul KV alias data [befw/$service$/...]: ...
```

**Причины**:
1. Неправильный путь в KV
2. Проблемы с ACL токеном
3. Недоступен Consul Server

**Решение**:
```bash
# 1. Проверьте формат пути (должен быть с $service$)
curl "http://localhost:8500/v1/kv/befw/?keys" | jq

# 2. Если пусто - создайте тестовый ключ
curl -X PUT "http://localhost:8500/v1/kv/befw/\$service\$/test/10.0.0.0/8" -d "-1"

# 3. Проверьте ACL токен BEFW
# В befw.conf должен быть token= или переменная CONSUL_HTTP_TOKEN

# 4. Проверьте доступность Consul из BEFW
# На ноде BEFW:
curl http://127.0.0.1:8500/v1/status/leader
```

---

### Проблема: Сервис зарегистрирован, но BEFW его не видит

**Симптомы**:
- `curl http://localhost:8500/v1/agent/services` показывает сервис
- BEFW не создает firewall правила

**Причина**: Отсутствует тег "befw"

**Решение**:
```bash
# 1. Проверьте теги сервиса
curl http://localhost:8500/v1/agent/services | jq '.["my-service"].Tags'

# Должно быть:
# ["befw", "8080/tcp", ...]

# 2. Если тега нет - перерегистрируйте сервис с правильными тегами
curl -X PUT http://localhost:8500/v1/agent/service/register \
  -d '{
    "Name": "my-service",
    "Port": 8080,
    "Tags": ["befw", "8080/tcp"]
  }'

# 3. Дождитесь следующего refresh BEFW или перезапустите
systemctl restart befw-firewalld
```

---

### Проблема: "agent registration failed" в Bulkhead-Admin

**Симптомы**:
```json
{
  "status": "error",
  "message": "agent registration failed: failed to reach agent"
}
```

**Причины**:
1. DNS имя не резолвится
2. Firewall блокирует порт 8500
3. Consul Agent не запущен

**Решение**:
```bash
# 1. Проверьте DNS резолвинг
NODENAME="security_fw_node_03_el_wb_ru"
DNSNAME=$(echo $NODENAME | tr '_' '.')
nslookup $DNSNAME
ping -c 1 $DNSNAME

# 2. Проверьте доступность порта 8500
nc -zv $DNSNAME 8500
curl http://${DNSNAME}:8500/v1/agent/services

# 3. Проверьте Consul Agent на целевой ноде
ssh $DNSNAME "systemctl status consul"
ssh $DNSNAME "curl http://localhost:8500/v1/agent/services"

# 4. Проверьте токен агента
vault kv get secret/verified/$NODENAME

# 5. Попробуйте зарегистрировать сервис напрямую через curl
TOKEN=$(vault kv get -field=token secret/verified/$NODENAME)
curl -X PUT http://${DNSNAME}:8500/v1/agent/service/register \
  -H "X-Consul-Token: ${TOKEN}" \
  -d '{
    "Name": "test",
    "Port": 9999,
    "Tags": ["befw", "9999/tcp"]
  }'
```

---

### Проблема: BEFW не применяет новые правила

**Симптомы**:
- Правила добавлены в Consul KV
- BEFW работает, но правила не применяются

**Причина**: BEFW еще не обновил состояние

**Решение**:
```bash
# 1. Проверьте, когда был последний refresh
journalctl -u befw-firewalld | grep "Refresh done" | tail -5

# 2. Принудительная перезагрузка BEFW
systemctl restart befw-firewalld

# 3. Или через API (если доступен)
echo "reload" | nc -U /var/run/befw/befw.sock

# 4. Проверьте логи на ошибки
journalctl -u befw-firewalld -n 100 --no-pager | grep -i error

# 5. Проверьте, что правило действительно в KV
NODENAME=$(grep "^nodename=" /etc/befw.conf | cut -d'=' -f2)
DC=$(grep "^dc=" /etc/befw.conf | cut -d'=' -f2)
SERVICE="web_tcp_8080"
curl "http://localhost:8500/v1/kv/befw/\$service\$/${DC}/${NODENAME}/${SERVICE}/?recurse" | jq
```

---

## 📚 Полезные скрипты

### Скрипт: Полная диагностика ноды

```bash
#!/bin/bash
# diagnostic.sh - Полная диагностика регистрации ноды

NODENAME="${1:-$(hostname | tr '.' '_')}"
VAULT_ADDR="${VAULT_ADDR:-http://127.0.0.1:8200}"
CONSUL_ADDR="${CONSUL_ADDR:-http://127.0.0.1:8500}"

echo "================================"
echo "Диагностика ноды: $NODENAME"
echo "================================"
echo ""

# 1. Vault - unverified
echo "=== 1. Vault: unverified ==="
vault kv get secret/unverified/$NODENAME 2>/dev/null && echo "✓ Найден в unverified" || echo "✗ Не найден в unverified"
echo ""

# 2. Vault - verified
echo "=== 2. Vault: verified ==="
if vault kv get secret/verified/$NODENAME 2>/dev/null; then
    echo "✓ Найден в verified"
    TOKEN=$(vault kv get -field=token secret/verified/$NODENAME)
    echo "Token: ${TOKEN:0:20}..."
else
    echo "✗ Не найден в verified"
fi
echo ""

# 3. Consul Catalog
echo "=== 3. Consul Catalog ==="
if curl -s "${CONSUL_ADDR}/v1/catalog/node/${NODENAME}" | jq -e '.Node' >/dev/null 2>&1; then
    echo "✓ Нода зарегистрирована в Consul"
    curl -s "${CONSUL_ADDR}/v1/catalog/node/${NODENAME}" | jq '.Node.Node, .Node.Address, .Node.Datacenter'
else
    echo "✗ Нода НЕ зарегистрирована в Consul"
fi
echo ""

# 4. Consul Agent
echo "=== 4. Consul Agent (локально) ==="
if systemctl is-active --quiet consul; then
    echo "✓ Consul Agent запущен"
else
    echo "✗ Consul Agent НЕ запущен"
fi

if consul members 2>/dev/null | grep -q "$NODENAME"; then
    echo "✓ Нода в списке Consul members"
else
    echo "✗ Нода НЕ в списке Consul members"
fi
echo ""

# 5. BEFW Agent
echo "=== 5. BEFW Agent ==="
if systemctl is-active --quiet befw-firewalld; then
    echo "✓ BEFW Agent запущен"
else
    echo "✗ BEFW Agent НЕ запущен"
fi

BEFW_SERVICES=$(curl -s http://localhost:8500/v1/agent/services | jq '[.[] | select(.Tags[]? == "befw")] | length')
echo "Сервисов с тегом befw: $BEFW_SERVICES"
echo ""

# 6. KV правила
echo "=== 6. Consul KV правила ==="
KV_KEYS=$(curl -s "${CONSUL_ADDR}/v1/kv/befw/\$service\$/?keys" | jq 'length')
echo "Всего ключей в befw/\$service\$/: $KV_KEYS"
echo ""

# 7. Firewall
echo "=== 7. Firewall ==="
if command -v iptables >/dev/null 2>&1; then
    IPTABLES_RULES=$(iptables -L -n | grep -c befw || echo "0")
    echo "Правил iptables с 'befw': $IPTABLES_RULES"
fi

if command -v nft >/dev/null 2>&1; then
    NFT_RULES=$(nft list ruleset 2>/dev/null | grep -c befw || echo "0")
    echo "Правил nftables с 'befw': $NFT_RULES"
fi
echo ""

echo "================================"
echo "Диагностика завершена"
echo "================================"
```

**Использование**:
```bash
chmod +x diagnostic.sh

# Для локальной ноды
./diagnostic.sh

# Для конкретной ноды
./diagnostic.sh security_fw_node_03_el_wb_ru
```

---

### Скрипт: Массовая проверка нод

```bash
#!/bin/bash
# check-all-nodes.sh - Проверка всех нод в Consul

CONSUL_ADDR="${CONSUL_ADDR:-http://127.0.0.1:8500}"
VAULT_ADDR="${VAULT_ADDR:-http://127.0.0.1:8200}"

echo "Nodename,In_Consul,In_Vault,Has_Token,BEFW_Services"
echo "========================================================"

# Получить список всех нод из Consul
NODES=$(curl -s "${CONSUL_ADDR}/v1/catalog/nodes" | jq -r '.[].Node')

for NODE in $NODES; do
    # Consul
    IN_CONSUL="✓"
    
    # Vault
    if vault kv get secret/verified/$NODE >/dev/null 2>&1; then
        IN_VAULT="✓"
        HAS_TOKEN="✓"
    else
        IN_VAULT="✗"
        HAS_TOKEN="✗"
    fi
    
    # BEFW services count
    # Нужно запросить агента напрямую - только если нода локальная
    BEFW_COUNT="-"
    
    echo "$NODE,$IN_CONSUL,$IN_VAULT,$HAS_TOKEN,$BEFW_COUNT"
done
```

---

## 🎓 Практические примеры

### Пример 1: Регистрация веб-сервиса с доступом по IP

```bash
# 1. Регистрация сервиса
curl -X POST http://bulkhead-admin:8091/api/register-service \
  -H 'Content-Type: application/json' \
  -d '{
    "nodename": "web_server_01_prod_dc1",
    "servicename": "nginx",
    "port": 80,
    "protocol": "tcp"
  }'

# 2. Предоставление доступа с конкретного IP
curl -X PUT http://consul-server:8500/v1/kv/befw/\$service\$/dc1/web_server_01_prod_dc1/nginx_tcp_80/203.0.113.0/24 \
  -d "-1"

# 3. Проверка через BEFW
ssh web-server-01.prod.dc1 "journalctl -u befw-firewalld -f"

# 4. Проверка firewall правил
ssh web-server-01.prod.dc1 "iptables -L -n | grep nginx"
```

---

### Пример 2: Двусторонний доступ между командами (duplex)

```bash
# Backend сервисы должны иметь доступ к Database сервисам на порту 5432

curl -X POST http://bulkhead-admin:8091/api/force-duplex-access \
  -H 'Content-Type: application/json' \
  -d '{
    "src": {
      "env": "prd",
      "team": "backend",
      "product": "api"
    },
    "dest": {
      "env": "prd",
      "team": "database",
      "product": "postgres"
    },
    "service": "postgres",
    "port": 5432,
    "protocol": "tcp"
  }'

# Результат:
# - На всех backend нодах: зарегистрирован postgres:5432, добавлен KV ключ с метками database
# - На всех database нодах: зарегистрирован postgres:5432, добавлен KV ключ с метками backend
```

---

### Пример 3: Использование alias для группы IP

```bash
# 1. Создать alias "developers"
curl -X PUT http://consul-server:8500/v1/kv/befw/\$alias\$/\$developers\$/10.0.10.0/24 -d "-1"
curl -X PUT http://consul-server:8500/v1/kv/befw/\$alias\$/\$developers\$/10.0.11.0/24 -d "-1"

# 2. Использовать alias в правиле сервиса
curl -X PUT http://consul-server:8500/v1/kv/befw/\$service\$/dc1/web_server_01/nginx_tcp_80/\$developers\$ -d "-1"

# Результат: BEFW разрешит доступ с обеих подсетей (10.0.10.0/24 и 10.0.11.0/24)

# 3. Обновление alias через API
curl -X POST http://bulkhead-admin:8091/api/update-alias \
  -H 'Content-Type: application/json' \
  -d '{
    "alias": "developers",
    "cidrs": ["10.0.10.0/24", "10.0.11.0/24", "10.0.12.0/24"]
  }'
```

---

## 🔐 Security Checklist

- [ ] Registration Service доступен только из доверенной сети
- [ ] Vault токены хранятся только в Vault (не в логах, не в конфигах)
- [ ] Consul ACL включены на всех агентах
- [ ] BEFW токены имеют минимальные привилегии (только agent operations)
- [ ] Bulkhead-Admin защищен аутентификацией (токены в AUTH_TOKENS)
- [ ] Логи не содержат токенов и секретов
- [ ] Firewall правила проверяются периодически (audit)
- [ ] Неиспользуемые ноды удаляются из Vault и Consul

---

**Создано**: 2025-10-28
**Версия**: 1.0

