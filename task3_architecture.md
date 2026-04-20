# Задание 3: Архитектура системы PUSH-уведомлений

**Проект**: «Петрушка Зеленая»

## 🏗️ Компонентная схема (верхний уровень)

```mermaid
graph TD
    %% ==================== ИСТОЧНИКИ СОБЫТИЙ ====================
    subgraph Sources [📤 Источники событий]
        Order[Order Service<br/>Заказы]
        Cart[Cart Service<br/>Корзина]
        Delivery[Delivery Service<br/>Доставка]
        Marketing[Marketing Service<br/>Акции]
    end

    %% ==================== БРОКЕР ====================
    subgraph Broker [📨 Брокер сообщений]
        MQ[(Apache Kafka /<br/>RabbitMQ)]
        style MQ fill:#ffe0b2,stroke:#e65100,stroke-width:3px
    end

    %% ==================== ЯДРО СИСТЕМЫ ====================
    subgraph Core [🎯 Notification Service]
        Notif[Notification Service<br/>• Шаблонизация<br/>• Дедупликация<br/>• Rate Limiting<br/>• Quiet Hours]
        style Notif fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
        
        Template[Template Service<br/>Шаблоны уведомлений]
        style Template fill:#fff9c4,stroke:#f9a825
        
        UserPref[User Preferences<br/>Настройки пользователя]
        style UserPref fill:#fff9c4,stroke:#f9a825
    end

    %% ==================== PUSH ГЕЙТВЕЙ ====================
    subgraph PushGateway [🚀 Push Gateway]
        Gateway[Push Gateway<br/>Маршрутизация + Retry]
        style Gateway fill:#bbdefb,stroke:#1565c0,stroke-width:2px
        
        FCM[FCM<br/>Android]
        style FCM fill:#e1f5fe,stroke:#0277bd
        APNs[APNs<br/>iOS]
        style APNs fill:#e1f5fe,stroke:#0277bd
    end

    %% ==================== КЛИЕНТ ====================
    subgraph Client [📱 Клиент]
        App[Mobile App<br/>Петрушка Зеленая]
        style App fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
        
        DeviceToken[Device Token Service<br/>Регистрация токенов]
        style DeviceToken fill:#fce4ec,stroke:#c2185b
    end

    %% ==================== АДМИНКА ====================
    subgraph Admin [⚙️ Администрирование]
        AdminPanel[Admin Panel<br/>Ручные рассылки]
        style AdminPanel fill:#ffebee,stroke:#c62828
        
        Analytics[Analytics Service<br/>Метрики доставки]
        style Analytics fill:#e8f5e9,stroke:#2e7d32
    end

    %% ==================== БАЗА ДАННЫХ ====================
    subgraph Storage [💾 Хранилища]
        DB[(PostgreSQL<br/>Логи и статусы)]
        style DB fill:#efebe9,stroke:#5d4037,stroke-width:2px
        
        Redis[(Redis<br/>Кеш и дедупликация)]
        style Redis fill:#efebe9,stroke:#5d4037
    end

    %% ==================== ПОТОКИ ДАННЫХ ====================
    %% От источников к брокеру
    Order -->|order.created<br/>order.cancelled| MQ
    Cart -->|cart.abandoned<br/>cart.updated| MQ
    Delivery -->|delivery.started<br/>delivery.completed| MQ
    Marketing -->|promo.ready<br/>sale.started| MQ

    %% От брокера к Notification Service
    MQ -->|Потребление событий| Notif

    %% Внутренние вызовы Notification Service
    Notif -->|Загрузка шаблона| Template
    Notif -->|Проверка настроек| UserPref
    Notif -->|Дедупликация| Redis
    Notif -->|Логирование| DB

    %% Регистрация устройств
    App -->|POST /devices/register| DeviceToken
    DeviceToken -->|Сохранение токена| DB

    %% Отправка PUSH
    Notif -->|Подготовленный payload| Gateway
    Gateway -->|Android notification| FCM
    Gateway -->|iOS notification| APNs
    FCM -->|Push delivered| App
    APNs -->|Push delivered| App

    %% Ручные рассылки из админки
    AdminPanel -->|Создание кампании| Notif
    Notif -->|Сегментация аудитории| UserPref

    %% Аналитика
    App -->|push_opened<br/>push_dismissed| Analytics
    Gateway -->|delivery_status| Analytics
    Analytics -->|Сохранение метрик| DB

    %% Обратная связь
    DB -.->|История отправок| AdminPanel
    Redis -.->|Rate limit check| Notif
    
```