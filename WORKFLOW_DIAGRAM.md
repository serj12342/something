# Визуальная диаграмма Workflow регистрации агентов

## 🔄 Полная последовательность регистрации

```mermaid
sequenceDiagram
    participant Ansible
    participant RegService as Registration Service
    participant Vault
    participant ConsulServer as Consul Server
    participant ConsulAgent as Consul Agent (Node)
    participant BEFW as BEFW Agent
    participant Admin as Bulkhead-Admin

    Note over Ansible: Запуск Ansible Playbook
    
    %% Установка Consul Agent
    Ansible->>Ansible: Определяет FQDN и nodename
    Ansible->>RegService: GET /register?nodename=node_name
    RegService->>RegService: Генерирует UUID токен
    RegService->>Vault: Записывает в unverified/node_name
    Vault-->>RegService: OK
    RegService-->>Ansible: Возвращает токен (plain text)
    
    Ansible->>ConsulAgent: Создает consul.hcl с токеном
    Ansible->>ConsulAgent: systemctl start consul
    
    %% Consul Agent подключается
    ConsulAgent->>ConsulServer: Подключение с токеном
    ConsulServer->>ConsulServer: Регистрирует ноду в Catalog
    ConsulServer-->>ConsulAgent: OK, подключен
    
    %% Background Verifier
    Note over RegService,Vault: Background процесс (каждые 15 сек)
    RegService->>Vault: Список unverified/
    Vault-->>RegService: [node_name, ...]
    RegService->>ConsulServer: GET /v1/catalog/node/node_name
    ConsulServer-->>RegService: Node exists ✓
    RegService->>Vault: Читает unverified/node_name
    Vault-->>RegService: {token, ip, timestamp}
    RegService->>Vault: Записывает в verified/node_name
    RegService->>Vault: Удаляет unverified/node_name
    
    %% Установка BEFW
    Ansible->>BEFW: Создает befw.conf
    Ansible->>BEFW: systemctl start befw-firewalld
    
    %% BEFW работает
    loop Каждые N секунд
        BEFW->>ConsulAgent: GET /v1/agent/self
        ConsulAgent-->>BEFW: {nodename, datacenter}
        
        BEFW->>ConsulAgent: GET /v1/agent/services
        ConsulAgent-->>BEFW: [{service, port, tags}, ...]
        
        BEFW->>ConsulAgent: GET /v1/kv/befw/$service$/...?recurse
        ConsulAgent->>ConsulServer: Проксирует запрос
        ConsulServer-->>ConsulAgent: KV данные
        ConsulAgent-->>BEFW: [{key, value}, ...]
        
        BEFW->>BEFW: Применяет правила к firewall
    end
    
    %% Использование Bulkhead-Admin
    Note over Admin: Администратор регистрирует сервис
    Admin->>Vault: Читает verified/node_name
    Vault-->>Admin: {token, ip, timestamp}
    
    Admin->>ConsulServer: GET /v1/catalog/node/node_name
    ConsulServer-->>Admin: Node active ✓
    
    Admin->>ConsulAgent: PUT http://node:8500/v1/agent/service/register<br/>X-Consul-Token: token<br/>{Name, Port, Tags:["befw"]}
    ConsulAgent-->>Admin: OK, сервис зарегистрирован
    
    Admin->>ConsulServer: PUT /v1/kv/befw/$service$/dc/node/service_tcp_8080/10.0.1.0/24
    ConsulServer-->>Admin: OK, правило создано
    
    Note over BEFW: При следующем refresh BEFW увидит новый сервис<br/>и применит правила firewall
```

---

## 🗺️ Карта компонентов системы

```mermaid
graph TB
    subgraph "Ansible Control Node"
        Ansible[Ansible Playbook]
    end
    
    subgraph "Центральные сервисы"
        RegService[Registration Service<br/>:80]
        Vault[Vault<br/>:8200<br/>KV v2: secret/]
        ConsulServer[Consul Server<br/>:8500]
        Admin[Bulkhead-Admin<br/>:8091]
    end
    
    subgraph "Node 1"
        CA1[Consul Agent<br/>:8500]
        BEFW1[BEFW Agent]
        FW1[Firewall<br/>iptables/nftables]
    end
    
    subgraph "Node 2"
        CA2[Consul Agent<br/>:8500]
        BEFW2[BEFW Agent]
        FW2[Firewall<br/>iptables/nftables]
    end
    
    %% Ansible connections
    Ansible -->|1. GET /register| RegService
    Ansible -->|2. Deploy consul.hcl| CA1
    Ansible -->|2. Deploy consul.hcl| CA2
    Ansible -->|3. Deploy befw.conf| BEFW1
    Ansible -->|3. Deploy befw.conf| BEFW2
    
    %% Registration flow
    RegService -->|Write unverified/| Vault
    RegService -->|Check Catalog| ConsulServer
    RegService -->|Write verified/| Vault
    
    %% Consul Agents
    CA1 -->|Join cluster| ConsulServer
    CA2 -->|Join cluster| ConsulServer
    
    %% BEFW flow
    BEFW1 -->|Read services/KV| CA1
    BEFW1 -->|Apply rules| FW1
    BEFW2 -->|Read services/KV| CA2
    BEFW2 -->|Apply rules| FW2
    
    %% Bulkhead-Admin flow
    Admin -->|Read tokens| Vault
    Admin -->|Register service| CA1
    Admin -->|Register service| CA2
    Admin -->|Write KV rules| ConsulServer
    
    style RegService fill:#f9f,stroke:#333,stroke-width:2px
    style Vault fill:#ff9,stroke:#333,stroke-width:2px
    style ConsulServer fill:#9f9,stroke:#333,stroke-width:2px
    style Admin fill:#9ff,stroke:#333,stroke-width:2px
```

---

## 🔐 Поток токенов и доступов

```mermaid
graph LR
    subgraph "1. Генерация токена"
        A1[Ansible запрашивает] --> R1[Registration Service]
        R1 --> V1[Vault: unverified/node]
        R1 --> A2[Возвращает токен]
    end
    
    subgraph "2. Верификация"
        V1 --> Verifier[Background Verifier]
        Verifier --> C1{Нода в Consul?}
        C1 -->|Да| V2[Vault: verified/node]
        C1 -->|Нет| Wait[Ожидание]
        Wait --> Verifier
    end
    
    subgraph "3. Использование токена"
        V2 --> Admin[Bulkhead-Admin]
        Admin --> CA[Consul Agent:<br/>Register Service]
        CA --> Tag[Service с тегом befw]
    end
    
    subgraph "4. Применение правил"
        Tag --> BEFW[BEFW Agent читает]
        Admin --> KV[Consul KV:<br/>befw/$service$/...]
        KV --> BEFW
        BEFW --> FW[Firewall Rules Applied]
    end
    
    style V1 fill:#ffcccc
    style V2 fill:#ccffcc
    style FW fill:#ccccff,stroke:#333,stroke-width:4px
```

---

## 📊 Иерархия путей в Consul KV

```mermaid
graph TD
    Root[befw/]
    
    Root --> Service[$service$/]
    Root --> Alias[$alias$/]
    Root --> IPSet[$ipset$/]
    
    Service --> DC[dc1/]
    DC --> Node[node_name/]
    Node --> Svc[service_tcp_8080/]
    
    Svc --> Direct[Прямые CIDR]
    Svc --> AliasRef[$alias_name$]
    Svc --> Labels[По меткам]
    
    Direct --> CIDR1[10.0.1.0/24]
    Direct --> CIDR2[10.0.2.0/24]
    
    AliasRef --> AliasLink[Ссылка на befw/$alias$/]
    
    Labels --> Env[$env_prd$/]
    Env --> Team[$team_backend$/]
    Team --> Product[$product_api$/]
    
    Alias --> AliasName[$developers$/]
    AliasName --> ACidr1[10.0.10.0/24]
    AliasName --> ACidr2[10.0.11.0/24]
    
    style Service fill:#e1f5ff
    style Alias fill:#fff4e1
    style IPSet fill:#f0ffe1
    style Svc fill:#ffe1f5,stroke:#333,stroke-width:2px
```

---

## 🔄 Цикл работы BEFW Agent

```mermaid
stateDiagram-v2
    [*] --> Init: Start
    Init --> ConnectConsul: Создать клиент
    ConnectConsul --> GetSelfInfo: Agent().Self()
    GetSelfInfo --> RegisterLocal: modifyLocalState()
    
    state RegisterLocal {
        [*] --> ReadLocalServices: Читает /etc/befw.service.d/*.json
        ReadLocalServices --> RegisterConsul: Agent().ServiceRegister()
        RegisterConsul --> DeregisterOld: Удаляет старые сервисы
        DeregisterOld --> [*]
    }
    
    RegisterLocal --> GenerateState: generateState()
    
    state GenerateState {
        [*] --> GetServices: Agent().Services()
        GetServices --> FilterBefw: Фильтр тега "befw"
        FilterBefw --> BuildPaths: generateKVPaths()
        BuildPaths --> ReadKV: KV().List(path)
        ReadKV --> ParseRules: Парсинг CIDR/Alias
        ParseRules --> [*]
    }
    
    GenerateState --> ApplyFirewall: fw.Apply(state)
    
    state ApplyFirewall {
        [*] --> CreateChains: Создать цепочки
        CreateChains --> AddRules: Добавить правила
        AddRules --> CommitChanges: Применить изменения
        CommitChanges --> [*]
    }
    
    ApplyFirewall --> SaveState: saveLastState()
    SaveState --> Sleep: sleep (если нет изменений)
    Sleep --> GetSelfInfo: Следующий цикл
    
    ApplyFirewall --> Error: Ошибка
    Error --> Retry: Экспоненциальная задержка
    Retry --> GetSelfInfo
```

---

## 🎯 Матрица ответственности компонентов

| Компонент | Ответственность | Взаимодействие |
|-----------|----------------|----------------|
| **Registration Service** | Выдача токенов<br/>Верификация нод | → Vault (write)<br/>← Consul (read catalog) |
| **Vault** | Хранение токенов<br/>unverified/ → verified/ | ← Registration Service<br/>← Bulkhead-Admin |
| **Consul Server** | Service Discovery<br/>KV Store<br/>Catalog | ← Consul Agents<br/>← Bulkhead-Admin |
| **Consul Agent** | Локальные сервисы<br/>Проксирование запросов | → Consul Server<br/>← BEFW Agent<br/>← Bulkhead-Admin |
| **BEFW Agent** | Чтение правил<br/>Применение firewall | → Consul Agent (services/KV)<br/>→ iptables/nftables |
| **Bulkhead-Admin** | REST API<br/>Регистрация сервисов<br/>Управление доступом | → Vault (read tokens)<br/>→ Consul Server (KV write)<br/>→ Consul Agents (service register) |

---

## 🚦 Состояния ноды в процессе регистрации

```mermaid
stateDiagram-v2
    [*] --> NotRegistered: Нода не существует
    
    NotRegistered --> TokenRequested: Ansible: GET /register
    TokenRequested --> Unverified: Vault: unverified/node
    
    state Unverified {
        [*] --> WaitingConsul: Ожидание появления в Consul
        WaitingConsul --> CheckingCatalog: Verifier проверяет каждые 15 сек
    }
    
    Unverified --> Verified: Consul Catalog: node exists
    
    state Verified {
        [*] --> TokenAvailable: Vault: verified/node
        TokenAvailable --> CanRegisterServices: Bulkhead-Admin может использовать
    }
    
    Verified --> Active: BEFW Agent читает и применяет правила
    
    state Active {
        [*] --> ServicesRegistered: Сервисы с тегом "befw"
        ServicesRegistered --> RulesApplied: Правила в Consul KV
        RulesApplied --> FirewallActive: Firewall настроен
    }
    
    Active --> [*]: Полностью работает
    
    style Unverified fill:#ffcccc
    style Verified fill:#ffffcc
    style Active fill:#ccffcc
```

---

## 🔍 Отладка: Куда смотреть при проблемах

```mermaid
graph TD
    Problem{Проблема?}
    
    Problem -->|Токен не получен| Reg[Registration Service]
    Reg --> RegLogs[Логи: journalctl -u registration]
    Reg --> RegVault[Проверка Vault: vault kv list secret/unverified]
    
    Problem -->|Нода не в verified| Ver[Verifier]
    Ver --> VerConsul[Consul Catalog: curl /v1/catalog/node/name]
    Ver --> VerLogs[Логи Registration: node not found]
    Ver --> VerAgent[Consul Agent: systemctl status consul]
    
    Problem -->|BEFW не применяет| BEFW[BEFW Agent]
    BEFW --> BEFWServices[Сервисы: curl /v1/agent/services]
    BEFW --> BEFWTags[Теги: должен быть befw]
    BEFW --> BEFWKV[KV: curl /v1/kv/befw/$service$/?keys]
    BEFW --> BEFWLogs[Логи: journalctl -u befw-firewalld]
    
    Problem -->|Admin не регистрирует| Admin[Bulkhead-Admin]
    Admin --> AdminVault[Vault: verified/node есть?]
    Admin --> AdminConsul[Consul: нода активна?]
    Admin --> AdminAgent[Agent: доступен на :8500?]
    Admin --> AdminLogs[Логи: journalctl -u bulkhead-admin]
    
    style Problem fill:#ff6666
    style Reg fill:#ffcc99
    style Ver fill:#ffff99
    style BEFW fill:#99ccff
    style Admin fill:#cc99ff
```

---

## 📋 Быстрая справка: порты и эндпоинты

| Сервис | Порт | Эндпоинты |
|--------|------|-----------|
| **Registration Service** | 80 | `GET /register?nodename=X` |
| **Vault** | 8200 | `secret/unverified/<node>`<br/>`secret/verified/<node>` |
| **Consul Server** | 8500 | `/v1/catalog/node/<node>`<br/>`/v1/kv/befw/...`<br/>`/v1/agent/services` |
| **Consul Agent** | 8500 | `/v1/agent/self`<br/>`/v1/agent/services`<br/>`/v1/agent/service/register` |
| **Bulkhead-Admin** | 8091 | `POST /api/register-service`<br/>`POST /api/force-duplex-access`<br/>`POST /api/update-alias` |
| **BEFW** | - | Unix socket: `/var/run/befw/befw.sock` |

---

## 🎓 Ключевые концепции

### Теги сервисов в Consul
```json
{
  "Name": "web-service",
  "Port": 8080,
  "Tags": [
    "befw",           // ОБЯЗАТЕЛЬНЫЙ - BEFW обрабатывает только такие сервисы
    "8080/tcp",       // Формат: <port>/<protocol>
    "local"           // Опционально: локальный сервис из /etc/befw.service.d/
  ]
}
```

### Формат ключей в Consul KV

**Прямой CIDR**:
```
befw/$service$/dc1/node_name/service_tcp_8080/10.0.1.0/24
Value: -1 (бессрочно) или unix_timestamp (с истечением)
```

**Alias**:
```
# Определение alias
befw/$alias$/$developers$/10.0.2.0/24
befw/$alias$/$developers$/10.0.3.0/24

# Использование alias
befw/$service$/dc1/node_name/service_tcp_8080/$developers$
```

**По меткам**:
```
befw/$service$/dc1/node_name/service_tcp_8080/$env_prd$/$team_backend$/
```

### Иерархия путей BEFW

BEFW проверяет пути в следующем порядке (от специфичного к общему):

1. `befw/$service$/<dc>/<node>/<service>/` - для конкретной ноды
2. `befw/$service$/<dc>/<service>/` - для всего DC
3. `befw/$service$/<service>/` - глобально
4. `befw/$service$/<localDC>/<node>/<service>/` - по localDC + нода
5. `befw/$service$/<localDC>/<service>/` - по localDC

**Все правила объединяются!** Не перезаписываются.

---

**Создано**: 2025-10-28
**Версия**: 1.0

