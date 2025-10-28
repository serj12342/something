# Анализ Workflow регистрации агентов и работы системы

## 🏗️ Архитектура системы

Ваша система состоит из нескольких ключевых компонентов:

1. **Registration Service** - сервис регистрации агентов
2. **Consul** - service discovery и KV-хранилище
3. **Vault** - хранилище секретов (токенов агентов)
4. **BEFW Agent** - firewall агент на каждом узле
5. **Consul Agent** - consul агент на каждом узле
6. **Bulkhead-Admin** - административный API для управления

---

## 🔄 Полный Workflow регистрации агента

### Шаг 1: Деплой через Ansible

#### 1.1. Установка Consul Agent
**Файл**: `infrasec/roles/consul_agent/tasks/tasks_4_config.yml`

```yaml
# Получает FQDN и создает nodename (заменяя . на _)
consul_agent_nodename: "{{ consul_agent_fqdn | regex_replace('\\.', '_') }}"

# Если включены ACL и указан registrar URL:
- Делает запрос к Registration Service:
  GET {{ consul_agent_registrar_base_url }}/register?nodename={{ consul_agent_nodename }}
  
- Получает токен (plain text)
- Сохраняет токен в переменную: consul_agent_token
```

**Что происходит**:
- Ansible определяет FQDN хоста (например: `security-fw-node-03.el.wb.ru`)
- Преобразует его в nodename: `security_fw_node_03_el_wb_ru`
- Если `consul_agent_acl_enabled=true` и `consul_agent_registrar_base_url` установлен:
  - Делает HTTP GET запрос к Registration Service
  - Получает уникальный токен для агента

#### 1.2. Установка BEFW Agent
**Файл**: `infrasec/roles/befw_agent/templates/befw.conf.j2`

```ini
address=127.0.0.1:8500
dc={{ befw_agent_datacenter }}
nodename={{ ansible_hostname | regex_replace('\.', '_') }}
services={{ befw_agent_services_dir }}
ipsets={{ befw_agent_ipsets_dir }}
rules={{ befw_agent_rules_path }}
firewall={{ befw_agent_firewall }}
```

**Что происходит**:
- BEFW настраивается на работу с локальным Consul Agent
- Устанавливается имя ноды (соответствует Consul nodename)
- Указываются пути к конфигурационным файлам

---

### Шаг 2: Registration Service - Создание токена

**Файл**: `registration/register.go`

```
┌─────────────────────────────────────────────────────────────┐
│  HTTP GET /register?nodename=security_fw_node_03_el_wb_ru   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
            ┌────────────────────────────────┐
            │  1. Генерирует UUID токен      │
            │  2. Извлекает IP из RemoteAddr │
            │  3. Создает NodeInfo:          │
            │     - IP: <remote_ip>          │
            │     - NodeName: <nodename>     │
            │     - Token: <uuid>            │
            │     - Timestamp: <unix_time>   │
            └────────────────────────────────┘
                              │
                              ▼
            ┌────────────────────────────────┐
            │  Сохраняет в Vault KV v2:      │
            │  Path: unverified/<nodename>   │
            │  Data: {ip, token, timestamp}  │
            └────────────────────────────────┘
                              │
                              ▼
            ┌────────────────────────────────┐
            │  Возвращает токен (plain text) │
            └────────────────────────────────┘
```

**Код**:
```go
// registration/register.go:183-223
func (a *App) registerHandler(w http.ResponseWriter, r *http.Request) {
    nodename := r.URL.Query().Get("nodename")
    ip := strings.Split(r.RemoteAddr, ":")[0]
    
    token := uuid.NewString()
    
    node := NodeInfo{
        IP:        ip,
        NodeName:  nodename,
        Token:     token,
        Timestamp: time.Now().Unix(),
    }
    
    // Сохраняет в Vault: <engine>/unverified/<nodename>
    err := a.saveToVault(node)
    
    // Возвращает токен
    fmt.Fprint(w, token)
}
```

---

### Шаг 3: Registration Service - Верификация (Background)

**Файл**: `registration/verify.go`

```
┌──────────────────────────────────────────────────────────┐
│  Background Verifier (каждые 15 секунд)                  │
└──────────────────────────────────────────────────────────┘
                        │
                        ▼
    ┌───────────────────────────────────────────┐
    │  Список всех ключей в Vault:              │
    │  <engine>/metadata/unverified/            │
    └───────────────────────────────────────────┘
                        │
                        ▼
    ┌───────────────────────────────────────────┐
    │  Для каждой непроверенной ноды:           │
    │  1. Проверяет наличие в Consul Catalog:   │
    │     GET /v1/catalog/node/<nodename>       │
    │                                            │
    │  2. Если нода найдена в Consul:           │
    │     - Читает из unverified/<nodename>     │
    │     - Записывает в verified/<nodename>    │
    │     - Удаляет unverified/<nodename>       │
    └───────────────────────────────────────────┘
```

**Код**:
```go
// registration/verify.go:40-69
func (a *App) verifyOnce(ctx context.Context) {
    nodes, _ := a.listUnverifiedSecrets(ctx)
    
    for _, node := range nodes {
        // Проверяет наличие в Consul
        exists, _ := a.nodeExistsInConsul(ctx, node)
        if !exists {
            continue
        }
        
        // Переносит из unverified в verified
        a.transferSecret(ctx, node)
    }
}
```

**Важно**: Нода появляется в Consul Catalog только после того, как Consul Agent успешно подключится к кластеру!

---

### Шаг 4: Consul Agent запускается

**Файл**: `infrasec/roles/consul_agent/templates/consul.hcl.j2`

```hcl
node_name = "{{ consul_agent_nodename }}"
datacenter = "{{ consul_agent_datacenter }}"
bind_addr = "{{ consul_agent_bind_ip }}"
retry_join = {{ consul_agent_retry_join | to_json }}

acl {
  enabled = true
  tokens {
    agent = "{{ consul_agent_token }}"  # <-- Токен из Registration Service
  }
}
```

**Что происходит**:
1. Consul Agent запускается с полученным токеном
2. Подключается к Consul серверам (retry_join)
3. Регистрирует себя в Consul Catalog
4. После успешной регистрации нода появляется в `/v1/catalog/node/<nodename>`

---

### Шаг 5: BEFW Agent запускается

**Файл**: `befw/cmd/befw-firewalld/befw-firewalld.go`

```go
func main() {
    config := flag.String("config", "/etc/befw.conf", "Config file")
    befw.StartService(*config)
}
```

**Файл**: `befw/befw/run.go`

```go
func StartService(configFile string) {
    go startAPIServer()        // Unix socket API
    go nidsChecker()           // NIDS проверка
    
    for {
        startService(configFile) // Главный цикл
    }
}

func startService(configFile string) {
    startChecker()  // Проверка консистентности firewall
    
    for {
        s, e := refresh(configFile)  // Обновление состояния
        if e != nil {
            // Retry с экспоненциальной задержкой
        }
        sleepIfNoChanges(s)
    }
}
```

---

### Шаг 6: BEFW Agent - Цикл обновления состояния

**Файл**: `befw/befw/state.go`

```
┌────────────────────────────────────────────────────────┐
│  refresh() - вызывается циклически                     │
└────────────────────────────────────────────────────────┘
                        │
                        ▼
    ┌───────────────────────────────────────────────┐
    │  1. Создает Consul клиент                     │
    │     - Address: 127.0.0.1:8500                 │
    │     - Token: из befw.conf (если есть)         │
    └───────────────────────────────────────────────┘
                        │
                        ▼
    ┌───────────────────────────────────────────────┐
    │  2. Получает информацию о себе:               │
    │     consulClient.Agent().Self()               │
    │     - NodeName                                │
    │     - Datacenter                              │
    └───────────────────────────────────────────────┘
                        │
                        ▼
    ┌───────────────────────────────────────────────┐
    │  3. modifyLocalState()                        │
    │     - Читает локальные сервисы из             │
    │       /etc/befw.service.d/*.json              │
    │     - Регистрирует их в Consul Agent          │
    │       с тегами: ["local", "befw", ...]        │
    └───────────────────────────────────────────────┘
                        │
                        ▼
    ┌───────────────────────────────────────────────┐
    │  4. generateState()                           │
    │     - Получает все сервисы с тегом "befw"    │
    │     - Для каждого сервиса строит KV пути     │
    │     - Читает правила из Consul KV            │
    └───────────────────────────────────────────────┘
                        │
                        ▼
    ┌───────────────────────────────────────────────┐
    │  5. fw.Apply(state)                           │
    │     - Применяет правила к firewall            │
    │       (iptables/nftables)                     │
    └───────────────────────────────────────────────┘
```

#### 4.1. Чтение сервисов из Consul Agent

**Код**:
```go
// befw/befw/state.go:173-231
func (state *state) generateState() error {
    // Получает ВСЕ сервисы, зарегистрированные на локальном агенте
    registeredServices, _ := state.consulClient.Agent().Services()
    
    for serviceName, serviceData := range registeredServices {
        // Фильтрует только сервисы с тегом "befw"
        if !isBefw(serviceData.Tags) {
            continue
        }
        
        // Создает структуру сервиса
        newService := bService{
            Name:    serviceName,
            Port:    serviceData.Port,
            Protocol: fromTags(serviceData.Tags),
            Clients: []bClient{},
        }
        
        // Генерирует пути для поиска правил в KV
        paths := state.generateKVPaths(newServiceName)
        
        // Читает правила из Consul KV
        for _, path := range paths {
            kvs, _ := state.consulKVList(path)
            // Обрабатывает каждый KV ключ...
        }
    }
}
```

#### 4.2. Генерация KV путей

**Код**:
```go
// befw/befw/state.go:332-341
func (state *state) generateKVPaths(serviceName string) []string {
    // Пример для ноды: security_fw_node_03_el_wb_ru
    // Datacenter: dc1
    // Service: web_tcp_8080
    
    return []string{
        // Наиболее специфичный (приоритет)
        "befw/$service$/dc1/security_fw_node_03_el_wb_ru/web_tcp_8080/",
        
        // По datacenter и сервису
        "befw/$service$/dc1/web_tcp_8080/",
        
        // Глобальный для сервиса
        "befw/$service$/web_tcp_8080/",
        
        // По localDC (первая часть до -)
        "befw/$service$/security/security_fw_node_03_el_wb_ru/web_tcp_8080/",
        "befw/$service$/security/web_tcp_8080/",
    }
}
```

**Важно**: BEFW проверяет пути в указанном порядке и объединяет все найденные правила!

#### 4.3. Формат ключей в Consul KV

**Примеры ключей**:

1. **Прямой CIDR**:
   ```
   befw/$service$/dc1/node_name/service_tcp_8080/10.0.1.0/24
   Value: -1 (или timestamp для expiry)
   ```

2. **Alias** (ссылка на группу CIDR):
   ```
   befw/$service$/dc1/node_name/service_tcp_8080/$developers$
   Value: -1
   
   # Определение alias:
   befw/$alias$/$developers$/10.0.2.0/24
   befw/$alias$/$developers$/10.0.3.0/24
   ```

3. **По меткам** (через Bulkhead-Admin):
   ```
   befw/$service$/dc1/node_name/service_tcp_8080/$env_prd$/$team_infra$/$product_firewall$/
   ```

---

## 🔧 Bulkhead-Admin - Управление доступом

### Регистрация сервиса через API

**Эндпоинт**: `POST /api/register-service`

```
┌───────────────────────────────────────────────┐
│  Request:                                     │
│  {                                            │
│    "nodename": "security_fw_node_03_el_wb_ru",│
│    "servicename": "web",                      │
│    "port": 8080,                              │
│    "protocol": "tcp"                          │
│  }                                            │
└───────────────────────────────────────────────┘
                    │
                    ▼
    ┌────────────────────────────────────────┐
    │  1. Читает токен из Vault:             │
    │     verified/<nodename>                │
    └────────────────────────────────────────┘
                    │
                    ▼
    ┌────────────────────────────────────────┐
    │  2. Проверяет активность ноды:         │
    │     Consul: /v1/catalog/node/<name>    │
    └────────────────────────────────────────┘
                    │
                    ▼
    ┌────────────────────────────────────────┐
    │  3. Регистрирует сервис на агенте:     │
    │     PUT http://<nodename>:8500/        │
    │         v1/agent/service/register      │
    │     Headers:                           │
    │       X-Consul-Token: <agent_token>    │
    │     Body:                              │
    │       {                                │
    │         "Name": "web",                 │
    │         "Port": 8080,                  │
    │         "Tags": ["befw", "8080/tcp"]   │
    │       }                                │
    └────────────────────────────────────────┘
```

**Код**:
```go
// bulkhead-admin/internal/adapters/consul_agent/consul_agent_adapter.go:81-104
func (a ConsulAgentAdapter) RegisterService(ctx context.Context, 
    dnsName, agentToken, name string, port int, proto string) error {
    
    reg := map[string]interface{}{
        "Name": name,
        "Port": port,
        "Tags": []string{"befw", fmt.Sprintf("%d/%s", port, proto)},
    }
    
    // Делает PUT запрос напрямую к агенту
    url := fmt.Sprintf("http://%s:8500/v1/agent/service/register", dnsName)
    req.Header.Set("X-Consul-Token", agentToken)
    
    resp, _ := a.HTTPClient.Do(req)
}
```

### Предоставление доступа через метки (Duplex Access)

**Эндпоинт**: `POST /api/force-duplex-access`

```json
{
  "src": {
    "env": "prd",
    "team": "backend"
  },
  "dest": {
    "env": "prd",
    "team": "database"
  },
  "service": "postgres",
  "port": 5432,
  "protocol": "tcp"
}
```

**Что происходит**:
1. Находит все ноды с метками `src` (например, `env=prd, team=backend`)
2. Находит все ноды с метками `dest` (например, `env=prd, team=database`)
3. Для каждой ноды `src`:
   - Регистрирует сервис `postgres:5432/tcp` (если не существует)
   - Создает KV ключ с метками `dest`:
     ```
     befw/$service$/dc1/backend-node-01/postgres_tcp_5432/$env_prd$/$team_database$/
     ```
4. Для каждой ноды `dest`:
   - Регистрирует сервис `postgres:5432/tcp`
   - Создает KV ключ с метками `src`:
     ```
     befw/$service$/dc1/db-node-01/postgres_tcp_5432/$env_prd$/$team_backend$/
     ```

**Код**:
```go
// bulkhead-admin/internal/core/service_registry.go:497-611
func (s ServiceRegistry) DuplexAccessForce(ctx context.Context, 
    in DuplexForceInput) (src []DuplexForceResult, dest []DuplexForceResult, error) {
    
    // Получает список всех нод с их метаданными
    items, _ := s.ConsulControl.ListNodesWithMeta(ctx)
    
    // Фильтрует ноды по меткам src и dest
    srcNodes := filter(items, in.Src)
    destNodes := filter(items, in.Dest)
    
    // Для каждой src ноды:
    for _, srcNode := range srcNodes {
        token, _ := s.Vault.ReadNodeSecret(ctx, srcNode)
        
        // Регистрирует сервис на агенте
        s.ConsulAgent.EnsureService(ctx, srcNode, token, 
            in.Service, in.Port, in.Protocol)
        
        // Создает KV ключ с метками DEST
        key := buildServiceKey(dc, srcNode, in.Service, 
            in.Port, in.Protocol, in.Dest)
        s.ConsulControl.PutKV(ctx, key, "-1")
    }
    
    // То же самое для dest нод с метками SRC
}
```

---

## 📊 Диаграмма полного workflow

```
┌─────────────────────────────────────────────────────────────────────┐
│                         ANSIBLE PLAYBOOK                            │
└─────────────────────────────────────────────────────────────────────┘
                                │
                ┌───────────────┴───────────────┐
                ▼                               ▼
    ┌───────────────────────┐      ┌───────────────────────┐
    │  Install Consul Agent │      │  Install BEFW Agent   │
    │  + Request Token      │      │  + Configure          │
    └───────────────────────┘      └───────────────────────┘
                │                               │
                ▼                               │
    ┌────────────────────────┐                 │
    │  Registration Service  │                 │
    │  /register?nodename=X  │                 │
    └────────────────────────┘                 │
                │                               │
                ▼                               │
    ┌────────────────────────┐                 │
    │  Vault:                │                 │
    │  unverified/X          │                 │
    │  {token, ip, ts}       │                 │
    └────────────────────────┘                 │
                │                               │
                ▼                               │
    ┌────────────────────────┐                 │
    │  consul.hcl            │                 │
    │  acl.tokens.agent = T  │                 │
    └────────────────────────┘                 │
                │                               │
                ▼                               │
    ┌────────────────────────┐                 │
    │  Consul Agent          │                 │
    │  Starts & Joins        │                 │
    └────────────────────────┘                 │
                │                               │
                ▼                               │
    ┌────────────────────────┐                 │
    │  Consul Catalog        │                 │
    │  node: X registered    │                 │
    └────────────────────────┘                 │
                │                               │
                ▼                               │
    ┌────────────────────────┐                 │
    │  Registration Verifier │                 │
    │  Checks Consul Catalog │                 │
    └────────────────────────┘                 │
                │                               │
                ▼                               │
    ┌────────────────────────┐                 │
    │  Vault:                │                 │
    │  verified/X            │◄────────────────┘
    │  {token, ip, ts}       │
    └────────────────────────┘
                │
                │
    ┌───────────┴────────────────────────┐
    │                                    │
    ▼                                    ▼
┌────────────────────┐      ┌────────────────────────┐
│  BEFW Agent        │      │  Bulkhead-Admin        │
│  - Reads Services  │      │  - Registers Services  │
│  - Reads KV Rules  │      │  - Writes KV Rules     │
│  - Applies FW      │      │  - Uses verified/X     │
└────────────────────┘      └────────────────────────┘
         │                               │
         └───────────────┬───────────────┘
                         ▼
              ┌─────────────────────┐
              │   Consul KV Store   │
              │   befw/$service$/   │
              │   befw/$alias$/     │
              └─────────────────────┘
```

---

## 🐛 Возможные проблемы и их решение

### Проблема 1: Агент не регистрируется

**Симптомы**: Токен не получен, нода не появляется в Consul

**Проверки**:
```bash
# 1. Проверьте, доступен ли Registration Service
curl http://<registration-service>/register?nodename=test_node

# 2. Проверьте переменные Ansible
ansible-inventory --host <hostname> | grep consul_agent_registrar_base_url

# 3. Проверьте логи Registration Service
journalctl -u registration -f

# 4. Проверьте Vault
export VAULT_ADDR=http://127.0.0.1:8200
export VAULT_TOKEN=root
vault kv list secret/unverified
vault kv get secret/unverified/<nodename>
```

### Проблема 2: Нода в unverified, не переходит в verified

**Причина**: Нода не появилась в Consul Catalog

**Проверки**:
```bash
# 1. Проверьте, зарегистрирована ли нода в Consul
curl http://localhost:8500/v1/catalog/node/<nodename>

# 2. Проверьте статус Consul Agent
systemctl status consul
journalctl -u consul -f

# 3. Проверьте токен в конфигурации
grep "agent.*=" /etc/consul.d/consul.hcl

# 4. Проверьте логи Registration Verifier
# (ищите сообщения "node not found in consul")
```

### Проблема 3: BEFW не применяет правила

**Причины**:
- Сервис не зарегистрирован с тегом "befw"
- Нет правил в Consul KV
- Token не указан в befw.conf

**Проверки**:
```bash
# 1. Проверьте сервисы на агенте
curl http://localhost:8500/v1/agent/services | jq

# 2. Проверьте теги сервиса (должен быть "befw")
curl http://localhost:8500/v1/agent/services | jq '.[] | select(.Service=="<service_name>") | .Tags'

# 3. Проверьте KV ключи
curl http://localhost:8500/v1/kv/befw/\$service\$/\$\{dc\}/\${node}/\${service}?keys

# 4. Проверьте состояние BEFW
befw-cli state

# 5. Проверьте логи BEFW
journalctl -u befw-firewalld -f
```

### Проблема 4: Bulkhead-Admin не может зарегистрировать сервис

**Причины**:
- Токен не в Vault verified/
- Нода неактивна в Consul
- Неправильный nodename

**Проверки**:
```bash
# 1. Проверьте токен в Vault
vault kv get secret/verified/<nodename>

# 2. Проверьте ноду в Consul
curl http://localhost:8500/v1/catalog/node/<nodename>

# 3. Проверьте доступность агента
curl http://<nodename>:8500/v1/agent/services

# 4. Проверьте логи Bulkhead-Admin
journalctl -u bulkhead-admin -f
```

---

## 📝 Полезные команды

### Регистрация токена вручную
```bash
# Если автоматическая регистрация не работает, можно создать токен вручную:

# 1. Создайте токен в Vault
vault kv put secret/verified/<nodename> \
  ip=10.0.1.100 \
  token=00000000-0000-0000-0000-000000000000 \
  timestamp=$(date +%s)

# 2. Укажите токен в consul.hcl
echo 'acl { enabled = true; tokens { agent = "00000000-0000-0000-0000-000000000000" } }' \
  >> /etc/consul.d/consul.hcl

# 3. Перезапустите Consul
systemctl restart consul
```

### Регистрация сервиса вручную
```bash
# Через Consul API
curl -X PUT http://localhost:8500/v1/agent/service/register \
  -d '{
    "Name": "my-service",
    "Port": 8080,
    "Tags": ["befw", "8080/tcp"]
  }'

# Через Bulkhead-Admin API
curl -X POST http://bulkhead-admin:8091/api/register-service \
  -H 'Content-Type: application/json' \
  -d '{
    "nodename": "security_fw_node_03_el_wb_ru",
    "servicename": "my-service",
    "port": 8080,
    "protocol": "tcp"
  }'
```

### Добавление правила доступа вручную
```bash
# Прямой CIDR
consul kv put "befw/\$service\$/dc1/<node>/<service>_tcp_8080/10.0.1.0/24" "-1"

# Через alias
consul kv put "befw/\$alias\$/\$developers\$/10.0.2.0/24" "-1"
consul kv put "befw/\$service\$/dc1/<node>/<service>_tcp_8080/\$developers\$" "-1"

# Через метки (Bulkhead-Admin API)
curl -X POST http://bulkhead-admin:8091/api/force-duplex-access \
  -H 'Content-Type: application/json' \
  -d '{
    "src": {"env": "prd", "team": "backend"},
    "dest": {"env": "prd", "team": "database"},
    "service": "postgres",
    "port": 5432,
    "protocol": "tcp"
  }'
```

---

## 🔍 Отладка

### Включение debug логов

**Registration Service**:
```bash
# Через переменные окружения
export REG_LOG_LEVEL=debug
./register

# Через флаг
./register --log-level debug
```

**BEFW Agent**:
```bash
# Через флаг
befw-firewalld --debug --config /etc/befw.conf
```

**Consul Agent**:
```bash
# В consul.hcl
log_level = "DEBUG"

# Перезапуск
systemctl restart consul
```

---

## 📚 Ключевые файлы конфигурации

| Файл | Описание |
|------|----------|
| `/etc/consul.d/consul.hcl` | Конфигурация Consul Agent (nodename, datacenter, token) |
| `/etc/befw.conf` | Конфигурация BEFW (address, dc, nodename, token) |
| `/etc/befw.service.d/*.json` | Локальные сервисы BEFW |
| `/etc/befw.rules.json` | Статические правила firewall |

---

## 🎯 Выводы

1. **Registration Service** - центральный компонент для выдачи токенов агентам
2. **Vault** хранит токены в двух папках: `unverified/` и `verified/`
3. **Verifier** автоматически проверяет ноды через Consul Catalog
4. **BEFW Agent** читает правила из Consul KV по иерархии путей
5. **Bulkhead-Admin** упрощает управление через REST API
6. **Токен агента** нужен для регистрации сервисов на удаленном агенте

---

## ✅ Чек-лист успешной регистрации

- [ ] Registration Service доступен и работает
- [ ] Vault настроен и доступен
- [ ] Consul кластер работает
- [ ] Ansible переменные `consul_agent_registrar_base_url` и `consul_agent_acl_enabled` установлены
- [ ] Ansible успешно получил токен от Registration Service
- [ ] Consul Agent запустился и подключился к кластеру
- [ ] Нода появилась в Consul Catalog (`/v1/catalog/node/<nodename>`)
- [ ] Verifier перенес токен из `unverified/` в `verified/`
- [ ] BEFW Agent запущен и читает данные из Consul
- [ ] Сервисы зарегистрированы с тегом "befw"
- [ ] Правила доступа записаны в Consul KV

---

**Создано**: $(date)
**Версия**: 1.0

