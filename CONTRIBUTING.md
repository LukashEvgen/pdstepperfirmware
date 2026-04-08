# Contributing to PD Stepper Firmware

Дякуємо за інтерес до проекту! Ми вітаємо контрибуції від спільноти.

## Як допомогти

### Звіти про баги

Якщо ви знайшли баг:

1. Перевірте, чи не створена вже подібна issue
2. Створіть нову issue з детальним описом:
   - Версія firmware
   - Використовувана плата ESP32
   - Версія TMC2209
   - Кроки для відтворення
   - Serial Monitor output
   - Фото підключення (якщо hardware issue)

### Пропозиції нових фіч

1. Відкрийте issue з описом фічі
2. Поясніть use case
3. Дочекайтесь обговорення перед початком розробки

### Pull Requests

1. **Fork** репозиторій
2. Створіть **feature branch** (`git checkout -b feature/improved-stepper-control`)
3. Внесіть зміни
4. **Тестування**: перевірте на реальному hardware
5. **Commit**: `git commit -m 'Improve TMC2209 initialization'`
6. **Push**: `git push origin feature/improved-stepper-control`
7. Відкрийте **Pull Request**

## Стандарти коду

### Arduino/C++

- Дотримуйтесь [Arduino Style Guide](https://www.arduino.cc/en/Reference/StyleGuide)
- Використовуйте `camelCase` для змінних
- Використовуйте `UPPER_CASE` для констант
- Коментуйте нетривіальні частини
- Уникайте `delay()` — використовуйте `millis()`

### Структура

```cpp
// Константи
const int PIN_STEP = 4;

// Глобальні змінні
int currentPosition = 0;

// Функції
void setupStepper() {
  // Ініціалізація
}

void loop() {
  // Основний цикл (non-blocking)
}
```

### Commits

Формат: `[type]: description`
- `feat:` нова фіча
- `fix:` виправлення бага
- `hw:` зміни hardware
- `api:` зміни API
- `docs:` документація

Приклад: `fix: correct StallGuard threshold calculation`

## Тестування

### Hardware

- Тестуйте на реальній платі ESP32
- Перевіряйте всі екрани OLED
- Тестуйте всі кнопки
- Перевіряйте веб-інтерфейс
- Тестуйте з мобільним додатком

### Safety

Перед merge перевірте:
- ✅ Захист від перегріву працює
- ✅ Захист від низької напруги працює
- ✅ Emergency stop працює
- ✅ Немає можливості перевищити безпечний струм

## API Changes

При зміні REST API:

1. Оновіть документацію у README
2. Підтримуйте зворотну сумісність (якщо можливо)
3. Інформуйте у PR про breaking changes
4. Координуйтесь з розробниками [Flutter додатку](https://github.com/LukashEvgen/dosing_pump_app)

## Залежності

При додаванні нових бібліотек:

1. Використовуйте офіційні бібліотеки з Library Manager
2. Вказуйте версію у README
3. Перевіряйте ліцензію (має бути сумісна з MIT)

## Електричні схеми

Якщо змінюєте pinout:

1. Оновіть таблицю підключень у README
2. Додайте схему (Fritzing/KiCad)
3. Поясніть причину змін

## Review Process

1. Automatic check: код компілюється
2. Manual review: перевіряємо логіку
3. Hardware test: тестуємо на залізі
4. Documentation check: README актуальний
5. Merge після схвалення

## Версіонування

Використовуємо Semantic Versioning:
- `1.0.0` → `1.0.1` (bugfix)
- `1.0.0` → `1.1.0` (new feature, backward compatible)
- `1.0.0` → `2.0.0` (breaking changes)

## Безпека

⚠️ **ВАЖЛИВО**: Цей firmware керує електромеханічними компонентами

- Завжди додавайте safety checks
- Не видаляйте існуючі safety features
- Документуйте небезпечні операції
- Тестуйте emergency stop

## Питання?

- Створіть issue з міткою `question`
- Опишіть ваш hardware setup
- Додайте фото підключення (якщо релевантно)

## Code of Conduct

- Будьте ввічливими та конструктивними
- Поважайте думки інших
- Фокусуйтесь на проблемі, а не на особистостях
- Безпека — на першому місці

## Ліцензія

Внесенням коду ви погоджуєтесь з [MIT License](LICENSE).

---

Дякуємо за ваш внесок! 🔧
