# PD Stepper V1.1 — Dosing System Firmware

ESP32-прошивка для перистальтичного дозатора рідини з TMC2209, OLED-дисплеєм та веб-інтерфейсом.

---

## Апаратна частина

### Підключення J5 (OLED + AS5600)

| J5 Pin | Сигнал | ESP32 |
|--------|--------|-------|
| 1 | GND | GND |
| 2 | 3V3 | 3.3V |
| 3 | SCL | IO20 |
| 4 | SDA | IO21 |

### Піни ESP32

| Пін | Функція |
|-----|---------|
| IO3 | NTC термістор |
| IO4 | STEP |
| IO5 | DIR |
| IO6 | TMC_EN |
| IO7 | MS1 |
| IO8 | MS2 |
| IO9 | SPREAD |
| IO11 | DIAG (StallGuard) |
| IO13 | LED1 (синій, помпа) |
| IO14 | PDN_UART (TMC2209 half-duplex) |
| IO15 | LED2 (червоний, fault) |
| IO16 | VBUS sense |
| IO20 | SCL |
| IO21 | SDA |
| IO26 | CFG3 (USB PD) |
| IO33 | BUT1 |
| IO34 | BUT2 |
| IO38 | BUT3 |
| IO47 | CFG1 (USB PD) |
| IO48 | CFG2 (USB PD) |

### I2C шина (400 kHz)

| Адреса | Пристрій |
|--------|----------|
| 0x36 | AS5600 магнітний енкодер |
| 0x3C | SSD1306 OLED 128×64 |

---

## Залежності (Library Manager)

- **Adafruit SSD1306** by Adafruit
- **Adafruit GFX Library** by Adafruit
- **Adafruit BusIO** by Adafruit
- **TMCStepper** by teemuatlut
- **ArduinoJson** by Benoit Blanchon
- Wire *(вбудована)*
- Preferences *(вбудована)*
- WebServer *(вбудована)*

---

## Налаштування перед прошивкою

Відкрийте файл `pd stepper driver` та змініть:

```cpp
const char* WIFI_SSID     = "YOUR_WIFI_SSID";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
const long  UTC_OFFSET    = 7200;   // UTC+2 (Київ)
```

---

## Параметри за замовчуванням

| Параметр | Значення |
|----------|---------|
| мл/оберт | 1.0 |
| RMS струм | 400 mA |
| Затримка кроку | 800 µs |
| Мікрокроки | 1/8 |
| USB PD напруга | 12V |
| Режим TMC | StealthChop |

Параметри зберігаються у NVS (Preferences) та переживають перезавантаження.

---

## Екрани OLED

Перемикання кнопками BUT1 (→) та BUT2 (←).

| № | Назва | Вміст |
|---|-------|-------|
| 0 | **ГОЛОВНИЙ** | Час, статус помпи, прогрес дози, темп, VBUS |
| 1 | **ДОЗА** | Прогрес %, мл залишилось, час виконання |
| 2 | **СЕНСОРИ** | Температура, VBUS, PG, кут Hall |
| 3 | **TMC2209** | Струм, StallGuard, мікрокроки, PD напруга |
| 4 | **HALL** | Циферблат AS5600, кут °, кількість обертів |
| 5 | **СТАТИСТИКА** | Всього мл, кількість доз, uptime |
| 6 | **FAULT** | Причина несправності (авто) |

---

## Кнопки

| Кнопка | Коротко | Довго |
|--------|---------|-------|
| BUT1 | Наступний екран | Запуск дози 2 мл |
| BUT2 | Попередній екран / скинути fault | Стоп помпи |
| BUT3 | Змінити яскравість OLED | Скинути лічильник Hall |

---

## Веб-інтерфейс

Після підключення до WiFi — відкрийте IP-адресу у браузері (показується на OLED при старті).

### Браузерна панель (зворотна сумісність)

| URL | Метод | Дія |
|-----|-------|-----|
| `/` | GET | HTML панель керування |
| `/api` | GET | Legacy JSON статус |
| `/dose` | POST | Запуск дози (`ml=2.0`, form-data) |
| `/stop` | POST | Зупинка помпи |
| `/reset` | POST | Скидання fault |
| `/screen` | GET | Переключення екрану (`n=0..6`) |

### REST API v2 (Flutter-додаток `dosing_pump_app`)

| URL | Метод | Тіло | Дія |
|-----|-------|------|-----|
| `/api/status` | GET | — | JSON статус для додатку |
| `/api/dose/start` | POST | `{"volume_ml":2.0}` | Запуск дози |
| `/api/dose/stop` | POST | — | Зупинка помпи / калібрування |
| `/api/calibrate/start` | POST | — | Запуск режиму калібрування |
| `/api/calibrate/set` | POST | `{"actual_ml":5.2}` | Фіксація калібрування |
| `/api/schedules` | GET | — | Список розкладів |
| `/api/schedules` | POST | schedule JSON | Додати розклад |
| `/api/schedules/{id}` | PUT | partial JSON | Оновити розклад |
| `/api/schedules/{id}` | DELETE | — | Видалити розклад |
| `/api/schedules/{id}/toggle` | POST | `{"enabled":true}` | Увімкнути/вимкнути |
| `/api/device/info` | GET | — | Версія прошивки, RSSI, IP |
| `/api/device/reset_liquid` | POST | — | Скинути лічильник рідини |

### Приклад `/api/status`

```json
{
  "state": "idle",
  "liquid_level": 87.3,
  "dispensed_today_ml": 5.40,
  "dispensed_total_ml": 12.40,
  "doses_today": 3,
  "next_dose_time": "18:00",
  "firmware": "1.2.0",
  "rssi": -62
}
```

---

## Захист

| Умова | Поріг | Дія |
|-------|-------|-----|
| Перегрів | > 45 °C | Зупинка помпи, fault, LED2 |
| Низька напруга | < 4.0 V | Зупинка помпи, fault, LED2 |

Для скидання fault — BUT2 (коротко) або кнопка «скинути» у веб-інтерфейсі.

---

## USB PD напруги

| Індекс | Напруга |
|--------|---------|
| 0 | 5V |
| 1 | 9V |
| 2 | 12V *(за замовчуванням)* |
| 3 | 15V |
| 4 | 20V |

---

## Калібрування насоса

1. Відкрийте `/api` або екран **TMC2209** та зчитайте `hall_deg`
2. Запустіть тестову дозу відомого об'єму
3. Скоригуйте `cfg.mlPerRev` (мл на оберт) відповідно до виміряного об'єму
4. Після зміни конфігурація автоматично збережеться в NVS

---

## Архітектура

```
loop()
 ├─ pumpTick()        — крокові імпульси (micros(), non-blocking)
 ├─ server.handleClient()
 ├─ updateClock()     — кожну секунду
 ├─ readSensors()     — кожні 2 сек (NTC, VBUS, AS5600, TMC SG)
 ├─ drawOLED()        — 5/15/10 fps (норма/помпа/fault)
 ├─ readBtn() × 3
 └─ NTP sync          — кожні 6 годин
```
