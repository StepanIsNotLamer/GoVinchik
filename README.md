
# 💘 GoVinchik — Дейтинг Telegram Бот

**GoVinchik** — это высокопроизводительный дейтинг-бот для Telegram, разработанный на языке Go. Проект построен по микросервисной архитектуре, что обеспечивает лёгкую масштабируемость, надежность и независимость компонентов.

## 🚀 Основные возможности
- **Анкеты пользователей**: Создание, редактирование и просмотр анкет (фото, описание, интересы).
- **Геолокация**: Поиск людей рядом (на основе геоданных).
- **Лента рекомендаций**: Алгоритмическая выдача анкет (свайпы влево/вправо).
- **Матчинг**: Взаимные симпатии и открытие чата.
- **Администрирование**: Модерация контента и управление пользователями через админ-панель.

## 🏗 Архитектура микросервисов

Проект разделен на доменные зоны. Каждый сервис имеет свою зону ответственности, базу данных (где это необходимо) и общается с другими сервисами через брокер сообщений (Kafka/Redis) и REST/gRPC.

### Схема взаимодействия

```mermaid
graph TD
    User(Пользователь Telegram) <--> Bot[Telegram Bot API]
    
    subgraph Gateway Layer
        Bot --> API_GW[API Gateway / Bot Handler]
        API_GW --> Redis_Cache[(Redis: Кеш сессий)]
    end

    subgraph Core Services
        API_GW --> Profile_Svc[Сервис Анкет<br/>Profile Service]
        API_GW --> Matching_Svc[Сервис Матчинга<br/>Matching Service]
        API_GW --> Geo_Svc[Гео-сервис<br/>Geo Service]
        API_GW --> Chat_Svc[Сервис Чатов<br/>Chat Service]
    end

    subgraph Data & Sync
        Profile_Svc --> PG_Profile[(PostgreSQL<br/>Users, Profiles)]
        Geo_Svc --> PG_Geo[(PostgreSQL + PostGIS<br/>Location)]
        Matching_Svc --> Redis_Match[(Redis<br/>Queue Recommendations)]
        Chat_Svc --> PG_Chat[(PostgreSQL<br/>Messages)]
        
        Profile_Svc <--> Kafka[Kafka / RabbitMQ]
        Matching_Svc <--> Kafka
        Geo_Svc <--> Kafka
    end

    subgraph Support
        API_GW --> S3[(S3 / MinIO<br/>Photos)]
        API_GW --> Notification[Notifier<br/>Уведомления]
    end
```

### Описание микросервисов

| Сервис | Протокол | Язык | Описание |
| :--- | :--- | :--- | :--- |
| **API Gateway** | gRPC / HTTP | Go | Единая точка входа. Обрабатывает вебхуки Telegram, валидирует токены, маршрутизирует запросы. |
| **Profile Service** | gRPC | Go | Управляет CRUD операциями анкет. Хранит основную информацию о пользователе (возраст, имя, описание, интересы). |
| **Matching Service** | gRPC | Go | Сердце дейтинг-алгоритма. Вычисляет взаимные симпатии, генерирует ленту рекомендаций (использует Redis для очередей). |
| **Geo Service** | gRPC | Go | Отвечает за поиск “рядом”. Использует PostGIS для пространственных запросов. |
| **Chat Service** | WebSocket / gRPC | Go | Обрабатывает доставку сообщений после успешного матча. |
| **Notifier** | Kafka Consumer | Go | Отправляет push-уведомления пользователям в Telegram о новых лайках или сообщениях. |

## 🗄 Связи и Базы Данных

В архитектуре используется **Database per Service** подход. Это позволяет независимо масштабировать сервисы и выбирать оптимальный тип СУБД под каждую задачу.

### 1. PostgreSQL (Основное хранилище)
Используется для данных, где важна консистентность (ACID).

*   **Profile Service DB**:
    *   Таблица `profiles`: `id`, `telegram_id`, `first_name`, `age`, `bio`, `interests` (array/text), `photo_ids` (jsonb), `is_active`.
    *   Таблица `preferences`: `profile_id`, `age_from`, `age_to`, `sex_preference`, `distance_max`.
*   **Chat Service DB**:
    *   Таблица `chats`: `id`, `profile_1_id`, `profile_2_id`, `match_id`, `created_at`.
    *   Таблица `messages`: `id`, `chat_id`, `sender_id`, `text`, `created_at`.

### 2. PostgreSQL + PostGIS (Гео-сервис)
Отдельная база данных для хранения геопозиций.
*   Таблица `locations`:
    *   `profile_id` (PK),
    *   `last_activity` (timestamp),
    *   `coordinates` (geography(Point, 4326)) — **Индекс GIST** для быстрого поиска ближайших.

### 3. Redis (Кеш и очереди)
Используется для высоконагруженных операций, где скорость критична.
*   **Session Storage**: Хранение состояния диалога с ботом (FSM) для API Gateway.
*   **Recommendation Queue**: В Matching Service хранит `sorted sets` для каждого пользователя. Это позволяет получать следующую анкету за O(log N) без тяжелых JOIN-запросов в основном SQL.
*   **Rate Limiting**: Хранение счетчиков лимитов запросов.

### 4. S3 / MinIO (Объектное хранилище)
Все медиафайлы (фотографии пользователей) хранятся здесь. В базах данных (PostgreSQL) хранятся только `object_id` или URL.

## 🛠 Технологический стек

*   **Язык**: Go 1.21+
*   **Фреймворки**: `go-telegram-bot-api` / `telebot`, `gorilla/mux` или `gin` для HTTP, `grpc-go`.
*   **Базы данных**:
    *   PostgreSQL (драйвер `pgx`)
    *   Redis (клиент `go-redis`)
    *   MinIO (клиент `minio-go`)
*   **Брокер сообщений**: Apache Kafka (библиотека `segmentio/kafka-go`) или RabbitMQ.
*   **Инфраструктура**: Docker, Docker Compose (для локальной разработки), Kubernetes (для продакшена).

## 📁 Структура репозитория (монорепозиторий)

```text
GoVinchik/
├── api/                    # Protobuf схемы (.proto) для gRPC
├── services/
│   ├── gateway/            # API Gateway + Обработчик вебхуков
│   ├── profile/            # Сервис анкет
│   │   ├── internal/
│   │   │   ├── handler/    # gRPC/HTTP хендлеры
│   │   │   ├── service/    # Бизнес-логика
│   │   │   └── repository/ # Слой работы с БД
│   │   └── cmd/            # Точка входа (main.go)
│   ├── matching/           # Сервис матчинга
│   ├── geo/                # Геосервис
│   ├── chat/               # Сервис чатов
│   └── notifier/           # Сервис уведомлений
├── pkg/                    # Общие утилиты (логгер, конфиги, клиенты Kafka/Redis)
├── migrations/             # Скрипты миграций для всех БД
├── deployments/            # Dockerfile, docker-compose.yml, helm charts
└── README.md
```

# Запуск проекта (локально)

Будет на втором этапе проекта, когда я реализую код

