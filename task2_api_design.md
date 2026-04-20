# Задание 2: Проектирование REST API (Экран партнёрских магазинов)

**Проект**: «Петрушка Зеленая»

---

## 1. Спецификация HTTP-запроса

```http
GET /api/v1/external-retailers HTTP/1.1
Host: gateway.petrushka-green.ru
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Accept: application/json; charset=utf-8
Accept-Language: ru-RU
X-Client-Platform: ios
X-App-Build: 2401
X-User-Timezone: Europe/Moscow

Query Parameters:
  - radius_km: 25 (радиус поиска) [опционально, default: 50]
  - limit: 20 (лимит выдачи) [default: 20, max: 100]
  - offset: 0 (смещение для пагинации)
  - sort_by: proximity (сортировка: proximity | rating | delivery_speed)
```

## 2. Пример JSON-ответа

```json
{
  "meta": {
    "request_id": "req_8a7f3c2e9d1b",
    "generated_at": "2026-04-17T14:30:00+03:00",
    "cache_ttl_seconds": 300,
    "total_items": 4,
    "api_version": "v1"
  },
  "payload": {
    "screen_title": "Выберите магазин",
    "retailers": [
      {
        "retailer_id": "ret_metro_cc_01",
        "display_name": "METRO",
        "brand_assets": {
          "logo_uri": "https://static.petrushka-green.ru/partners/metro/logo_square.webp",
          "logo_alt": "Логотип METRO Cash & Carry"
        },
        "delivery_window": {
          "mode": "scheduled_slots",
          "human_readable": "Ближайшая доставка сегодня 21:00-23:00",
          "slot_start": "21:00",
          "slot_end": "23:00",
          "cutoff_time": "20:30"
        },
        "navigation": {
          "target_type": "external_web",
          "deep_link_uri": "https://online.metro-cc.ru/?utm_source=petrushka_app&utm_medium=partner_screen&utm_campaign=retail_integration",
          "fallback_uri": "https://www.metro.ru"
        },
        "metadata": {
          "is_available": true,
          "priority_rank": 1,
          "min_order_amount_rub": 3000
        }
      },
      {
        "retailer_id": "ret_auchan_ru_02",
        "display_name": "Ашан",
        "brand_assets": {
          "logo_uri": "https://static.petrushka-green.ru/partners/auchan/logo_square.webp",
          "logo_alt": "Логотип Ашан"
        },
        "delivery_window": {
          "mode": "scheduled_slots",
          "human_readable": "Ближайшая доставка сегодня 18:00-20:00",
          "slot_start": "18:00",
          "slot_end": "20:00",
          "cutoff_time": "17:30"
        },
        "navigation": {
          "target_type": "external_web",
          "deep_link_uri": "https://www.auchan.ru/delivery?utm_source=petrushka_app&utm_medium=partner_screen",
          "fallback_uri": "https://www.auchan.ru"
        },
        "metadata": {
          "is_available": true,
          "priority_rank": 2,
          "min_order_amount_rub": 1500
        }
      },
      {
        "retailer_id": "ret_vkusvill_03",
        "display_name": "ВкусВилл",
        "brand_assets": {
          "logo_uri": "https://static.petrushka-green.ru/partners/vkusvill/logo_square.webp",
          "logo_alt": "Логотип ВкусВилл"
        },
        "delivery_window": {
          "mode": "express_delivery",
          "human_readable": "Быстрая доставка от 20 до 60 минут",
          "eta_min_minutes": 20,
          "eta_max_minutes": 60,
          "is_dynamic": true
        },
        "navigation": {
          "target_type": "external_web",
          "deep_link_uri": "https://vkusvill.ru/delivery?utm_source=petrushka_app&utm_medium=partner_screen&utm_content=express",
          "fallback_uri": "https://vkusvill.ru"
        },
        "metadata": {
          "is_available": true,
          "priority_rank": 3,
          "min_order_amount_rub": 2000
        }
      },
      {
        "retailer_id": "ret_victoria_grp_04",
        "display_name": "ВИКТОРИЯ",
        "brand_assets": {
          "logo_uri": "https://static.petrushka-green.ru/partners/victoria/logo_square.webp",
          "logo_alt": "Логотип ВИКТОРИЯ"
        },
        "delivery_window": {
          "mode": "scheduled_slots",
          "human_readable": "Ближайшая доставка сегодня 17:00-19:00",
          "slot_start": "17:00",
          "slot_end": "19:00",
          "cutoff_time": "16:30"
        },
        "navigation": {
          "target_type": "external_web",
          "deep_link_uri": "https://victoria-group.ru/online?utm_source=petrushka_app&utm_medium=partner_screen",
          "fallback_uri": "https://victoria-group.ru"
        },
        "metadata": {
          "is_available": true,
          "priority_rank": 4,
          "min_order_amount_rub": 2500
        }
      }
    ]
  }
}

```