# 📚 Документация системы регистрации агентов и BEFW

## 🎯 Обзор системы

Ваша система состоит из следующих компонентов:
- **Registration Service** - выдача ACL токенов для Consul агентов
- **Vault** - хранилище секретов (токенов)
- **Consul** - service discovery + KV store для правил firewall
- **BEFW Agent** - автоматическая настройка firewall на основе данных из Consul
- **Bulkhead-Admin** - REST API для управления сервисами и доступом

---

## 📖 Документы

### 1. [README_QUICK_START.md](README_QUICK_START.md) ⚡
**Для кого**: Начинающие, быстрый старт  
**Время чтения**: 5 минут

**Содержание**:
- ✅ Краткое описание компонентов
- ✅ Схема работы в двух словах
- ✅ Быстрая диагностика "почему не работает?"
- ✅ Примеры основных команд

**Начните с этого документа!** Он даст базовое понимание за 5 минут.

---

### 2. [WORKFLOW_ANALYSIS.md](WORKFLOW_ANALYSIS.md) 📋
**Для кого**: Инженеры, администраторы  
**Время чтения**: 30-40 минут

**Содержание**:
- ✅ Полное описание workflow от деплоя до работающего firewall
- ✅ Пошаговая регистрация агента (6 шагов)
- ✅ Код с комментариями из каждого компонента
- ✅ Формат ключей в Consul KV
- ✅ Частые проблемы и их решение
- ✅ Полезные команды для диагностики
- ✅ Чек-лист успешной регистрации

**Читайте для глубокого понимания всех процессов.**

---

### 3. [WORKFLOW_DIAGRAM.md](WORKFLOW_DIAGRAM.md) 🗺️
**Для кого**: Визуалы, архитекторы  
**Время чтения**: 15-20 минут

**Содержание**:
- ✅ Mermaid диаграммы процессов
- ✅ Sequence diagram полного workflow
- ✅ Карта компонентов системы
- ✅ Поток токенов и доступов
- ✅ Иерархия путей в Consul KV
- ✅ Цикл работы BEFW Agent
- ✅ Состояния ноды в процессе регистрации
- ✅ Отладочная диаграмма "куда смотреть"
- ✅ Матрица ответственности компонентов

**Читайте для визуального понимания архитектуры.**

---

### 4. [TROUBLESHOOTING_GUIDE.md](TROUBLESHOOTING_GUIDE.md) 🔧
**Для кого**: DevOps, SRE, отладка проблем  
**Время чтения**: 20-30 минут (справочник)

**Содержание**:
- ✅ Пошаговая проверка регистрации (8 шагов)
- ✅ Проверка каждого компонента отдельно
- ✅ Сквозной тест регистрации (bash скрипт)
- ✅ Частые проблемы и их решение
- ✅ Скрипты для диагностики
- ✅ Практические примеры регистрации сервисов
- ✅ Security checklist

**Используйте как справочник при возникновении проблем.**

---

### 5. [ARCHITECTURE_OVERVIEW.md](ARCHITECTURE_OVERVIEW.md) 🏗️
**Для кого**: Архитекторы, разработчики  
**Время чтения**: 25-30 минут

**Содержание**:
- ✅ Детальное описание каждого компонента
- ✅ Порты, конфигурации, зависимости
- ✅ Потоки данных между компонентами
- ✅ ACL политики для Vault и Consul
- ✅ Design decisions (почему сделано так)
- ✅ Масштабирование и производительность
- ✅ Метрики и мониторинг

**Читайте для понимания архитектурных решений.**

---

## 🗂️ Структура документации по темам

### 🚀 Быстрый старт
1. [README_QUICK_START.md](README_QUICK_START.md) - начните здесь!

### 📚 Обучение
1. [README_QUICK_START.md](README_QUICK_START.md) - базовое понимание (5 мин)
2. [WORKFLOW_DIAGRAM.md](WORKFLOW_DIAGRAM.md) - визуализация (15 мин)
3. [WORKFLOW_ANALYSIS.md](WORKFLOW_ANALYSIS.md) - глубокое погружение (30 мин)
4. [ARCHITECTURE_OVERVIEW.md](ARCHITECTURE_OVERVIEW.md) - архитектурные детали (25 мин)

### 🔧 Решение проблем
1. [TROUBLESHOOTING_GUIDE.md](TROUBLESHOOTING_GUIDE.md) - справочник по отладке

### 🏗️ Архитектура
1. [ARCHITECTURE_OVERVIEW.md](ARCHITECTURE_OVERVIEW.md) - обзор компонентов
2. [WORKFLOW_DIAGRAM.md](WORKFLOW_DIAGRAM.md) - диаграммы

---

## 🎓 Рекомендуемый порядок чтения

### Для новичков:
1. **README_QUICK_START.md** (5 мин) - базовое понимание
2. **WORKFLOW_DIAGRAM.md** (15 мин) - визуализация процессов
3. **WORKFLOW_ANALYSIS.md** (30 мин) - детальное изучение
4. **TROUBLESHOOTING_GUIDE.md** - по мере необходимости

### Для DevOps/SRE:
1. **README_QUICK_START.md** (5 мин) - быстрый обзор
2. **TROUBLESHOOTING_GUIDE.md** (20 мин) - инструменты отладки
3. **WORKFLOW_ANALYSIS.md** (30 мин) - полное понимание
4. **ARCHITECTURE_OVERVIEW.md** - для глубокого понимания

### Для архитекторов:
1. **ARCHITECTURE_OVERVIEW.md** (25 мин) - детали компонентов
2. **WORKFLOW_DIAGRAM.md** (15 мин) - визуализация
3. **WORKFLOW_ANALYSIS.md** (30 мин) - workflow детально
4. **README_QUICK_START.md** (5 мин) - краткая справка

---

## 🔍 Быстрый поиск по темам

### Registration Service
- Описание: [ARCHITECTURE_OVERVIEW.md#1-registration-service](ARCHITECTURE_OVERVIEW.md)
- Workflow: [WORKFLOW_ANALYSIS.md#шаг-2-registration-service](WORKFLOW_ANALYSIS.md)
- Отладка: [TROUBLESHOOTING_GUIDE.md#шаг-1](TROUBLESHOOTING_GUIDE.md)

### Vault
- Описание: [ARCHITECTURE_OVERVIEW.md#2-vault](ARCHITECTURE_OVERVIEW.md)
- Структура: [WORKFLOW_ANALYSIS.md#шаг-2](WORKFLOW_ANALYSIS.md)
- Проверка: [TROUBLESHOOTING_GUIDE.md#проверка-vault](TROUBLESHOOTING_GUIDE.md)

### Consul
- Описание: [ARCHITECTURE_OVERVIEW.md#3-consul-server](ARCHITECTURE_OVERVIEW.md)
- KV формат: [WORKFLOW_ANALYSIS.md#формат-ключей](WORKFLOW_ANALYSIS.md)
- Отладка: [TROUBLESHOOTING_GUIDE.md#шаг-2](TROUBLESHOOTING_GUIDE.md)

### BEFW Agent
- Описание: [ARCHITECTURE_OVERVIEW.md#5-befw-agent](ARCHITECTURE_OVERVIEW.md)
- Цикл работы: [WORKFLOW_DIAGRAM.md#цикл-работы-befw-agent](WORKFLOW_DIAGRAM.md)
- Отладка: [TROUBLESHOOTING_GUIDE.md#шаг-4](TROUBLESHOOTING_GUIDE.md)

### Bulkhead-Admin
- Описание: [ARCHITECTURE_OVERVIEW.md#6-bulkhead-admin](ARCHITECTURE_OVERVIEW.md)
- API примеры: [TROUBLESHOOTING_GUIDE.md#пример-1](TROUBLESHOOTING_GUIDE.md)
- Отладка: [TROUBLESHOOTING_GUIDE.md#шаг-5](TROUBLESHOOTING_GUIDE.md)

---

## 📊 Диаграммы и визуализация

### Основные диаграммы:
1. **Sequence Diagram** - [WORKFLOW_DIAGRAM.md](WORKFLOW_DIAGRAM.md)
2. **Component Map** - [WORKFLOW_DIAGRAM.md](WORKFLOW_DIAGRAM.md)
3. **Token Flow** - [WORKFLOW_DIAGRAM.md](WORKFLOW_DIAGRAM.md)
4. **KV Hierarchy** - [WORKFLOW_DIAGRAM.md](WORKFLOW_DIAGRAM.md)
5. **BEFW State Machine** - [WORKFLOW_DIAGRAM.md](WORKFLOW_DIAGRAM.md)

### Архитектурные диаграммы:
1. **Overall Architecture** - [ARCHITECTURE_OVERVIEW.md](ARCHITECTURE_OVERVIEW.md)
2. **Data Flow** - [ARCHITECTURE_OVERVIEW.md](ARCHITECTURE_OVERVIEW.md)

---

## 🛠️ Практические руководства

### Регистрация нового агента:
- Ansible workflow: [WORKFLOW_ANALYSIS.md#шаг-1](WORKFLOW_ANALYSIS.md)
- Проверка регистрации: [TROUBLESHOOTING_GUIDE.md#шаг-1-7](TROUBLESHOOTING_GUIDE.md)

### Регистрация сервиса:
- Через API: [TROUBLESHOOTING_GUIDE.md#пример-1](TROUBLESHOOTING_GUIDE.md)
- Вручную: [WORKFLOW_ANALYSIS.md#регистрация-сервиса-вручную](WORKFLOW_ANALYSIS.md)

### Предоставление доступа:
- По IP: [TROUBLESHOOTING_GUIDE.md#пример-1](TROUBLESHOOTING_GUIDE.md)
- Duplex по меткам: [TROUBLESHOOTING_GUIDE.md#пример-2](TROUBLESHOOTING_GUIDE.md)
- Через Alias: [TROUBLESHOOTING_GUIDE.md#пример-3](TROUBLESHOOTING_GUIDE.md)

### Отладка:
- Пошаговая проверка: [TROUBLESHOOTING_GUIDE.md#пошаговая-проверка](TROUBLESHOOTING_GUIDE.md)
- Скрипты диагностики: [TROUBLESHOOTING_GUIDE.md#скрипты](TROUBLESHOOTING_GUIDE.md)
- Частые проблемы: [TROUBLESHOOTING_GUIDE.md#частые-проблемы](TROUBLESHOOTING_GUIDE.md)

---

## 🔑 Ключевые концепции

### Токены агентов
- **unverified/** - токены, которые еще не проверены
- **verified/** - токены для нод, зарегистрированных в Consul

Подробнее: [ARCHITECTURE_OVERVIEW.md#2-vault](ARCHITECTURE_OVERVIEW.md)

### Теги сервисов
Сервис **ОБЯЗАТЕЛЬНО** должен иметь тег `"befw"`, иначе BEFW его не увидит.

Подробнее: [README_QUICK_START.md#теги-сервисов](README_QUICK_START.md)

### Формат ключей KV
- Прямой CIDR: `befw/$service$/dc/node/service_tcp_port/IP/MASK`
- Alias: `befw/$service$/dc/node/service_tcp_port/$alias$`
- По меткам: `befw/$service$/dc/node/service_tcp_port/$env_X$/...`

Подробнее: [WORKFLOW_ANALYSIS.md#43-формат-ключей](WORKFLOW_ANALYSIS.md)

### Иерархия путей
BEFW проверяет пути от специфичного к общему и **объединяет** все правила.

Подробнее: [README_QUICK_START.md#иерархия-путей](README_QUICK_START.md)

---

## ❓ FAQ (Часто задаваемые вопросы)

### Q: Почему агент не регистрируется?
**A**: Следуйте пошаговой проверке в [TROUBLESHOOTING_GUIDE.md#шаг-1-7](TROUBLESHOOTING_GUIDE.md)

### Q: Как зарегистрировать сервис?
**A**: Используйте Bulkhead-Admin API: [TROUBLESHOOTING_GUIDE.md#регистрация-сервиса-вручную](TROUBLESHOOTING_GUIDE.md)

### Q: Почему BEFW не применяет правила?
**A**: Проверьте:
1. Есть ли тег "befw" у сервиса
2. Есть ли правила в Consul KV
3. Логи BEFW на ошибки

Подробнее: [TROUBLESHOOTING_GUIDE.md#проблема-befw-не-применяет-новые-правила](TROUBLESHOOTING_GUIDE.md)

### Q: Как дать доступ группе серверов?
**A**: Используйте `force-duplex-access` с метками: [TROUBLESHOOTING_GUIDE.md#пример-2](TROUBLESHOOTING_GUIDE.md)

### Q: Что такое Alias и как его использовать?
**A**: Alias - это группа CIDR, которую можно переиспользовать: [TROUBLESHOOTING_GUIDE.md#пример-3](TROUBLESHOOTING_GUIDE.md)

---

## 📞 Полезные команды

### Быстрая диагностика
```bash
# Статус всех сервисов
systemctl status consul befw-firewalld

# Проверка токена
vault kv get secret/verified/$(hostname | tr '.' '_')

# Проверка сервисов BEFW
curl http://localhost:8500/v1/agent/services | jq '.[] | select(.Tags[]? == "befw")'

# Проверка KV правил
curl "http://localhost:8500/v1/kv/befw/\$service\$/?keys" | jq

# Логи компонентов
journalctl -u registration -f
journalctl -u consul -f
journalctl -u befw-firewalld -f
```

Подробнее: [README_QUICK_START.md#быстрые-команды](README_QUICK_START.md)

---

## 🔐 Безопасность

### Чек-лист:
- [ ] Registration Service доступен только из доверенной сети
- [ ] Vault токены не в логах
- [ ] Consul ACL включены
- [ ] Bulkhead-Admin с аутентификацией
- [ ] Firewall правила проверяются периодически

Подробнее: [TROUBLESHOOTING_GUIDE.md#security-checklist](TROUBLESHOOTING_GUIDE.md)

---

## 📈 Мониторинг и метрики

Рекомендуемые метрики для каждого компонента:
- Registration Service: регистрации/верификации, ошибки
- BEFW Agent: refresh циклы, количество правил
- Consul: количество нод, сервисов, размер KV

Подробнее: [ARCHITECTURE_OVERVIEW.md#метрики-и-мониторинг](ARCHITECTURE_OVERVIEW.md)

---

## 🤝 Вклад в документацию

Если вы нашли ошибку или хотите улучшить документацию:
1. Создайте issue с описанием проблемы
2. Предложите изменения через pull request
3. Добавьте примеры из практики

---

## 📅 Версии документации

| Версия | Дата | Изменения |
|--------|------|-----------|
| 1.0 | 2025-10-28 | Первая версия полной документации |

---

## 📧 Контакты

Если у вас остались вопросы после прочтения документации, обращайтесь:
- **Email**: your-team@example.com
- **Slack**: #infrastructure
- **Wiki**: https://wiki.example.com/befw

---

**Создано**: 2025-10-28  
**Последнее обновление**: 2025-10-28  
**Версия**: 1.0

