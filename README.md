# Darumen — Mobile & Full-Stack Developer

Разрабатываю нативные Android-приложения, AI-инструменты и веб-продукты в рамках **DM Labs**. Прохожу весь цикл сам — от идеи и UI до архитектуры, нативного слоя, локального тестирования и релиза.

Фокус на скорости работы, минималистичном интерфейсе без визуального шума и понятной архитектуре, которую реально поддерживать.

---

## Активные проекты

### LocalForge (`v0.1.1-beta`)
Локальный запуск и работа с LLM-моделями (GGUF) прямо на Android-устройстве без облака (`arm64-v8a`).
- **Функционал:** CPU-инференс через `llama.cpp` по JNI, безопасный стриминг токенов с буферизацией UTF-8 (`jbyteArray` + `StreamingUtf8Decoder` с фиксом утечек локальных ссылок), живой бейдж скорости (`tok/s` и число токенов), очистка недокачанных `.part` файлов в один тап, загрузка моделей через WorkManager и импорт `.gguf` с валидацией заголовков, контроль нагрева (`ThermalGuard`), встроенное превью HTML/веб-вывода (`WebView`) и подписанная release-сборка с R8.
- **Стек:** Kotlin, Jetpack Compose, C++, JNI, `llama.cpp`, Room, WorkManager, DataStore, R8.
- **Релиз:** `LocalForge-v0.1.1-beta-arm64.apk` · [Репозиторий](https://github.com/chiperdm/localforge)

### Sair
Голосовой ввод и AI-обработка речи поверх любых приложений на Android.
- **Функционал:** плавающая системная капсула (`Overlay` + `AccessibilityService`), диктовка через Groq Whisper + LLM-постобработка (очистка речи, перевод на английский, генерация промптов), встроенный AI-чат и история диктовок.
- **Стек:** Kotlin, Jetpack Compose, Groq API, Android Accessibility & Audio APIs.

### PULSE
Социальная платформа (Web + Android) с упором на чистый UX и масштабируемость.
- **Функционал:** local-first разработка на SQLite + SSE, модерация, rate-limiting, загрузка медиа с проверкой magic bytes, CSP и E2E-тесты; параллельная подготовка миграции на Supabase.
- **Стек:** Next.js, TypeScript, Tailwind CSS, Jetpack Compose, SQLite, Supabase.

### DM Labs
Независимая студия разработки мобильных приложений и AI-инструментов.
- **Сайт:** [dmlabs.pages.dev](https://dmlabs.pages.dev)

---

## Ранее / на паузе (U-ORG)

| Проект | Описание | Стек | Ссылки |
| :--- | :--- | :--- | :--- |
| **U-Chat** | Собственный кроссплатформенный мессенджер с обменом сообщениями в реальном времени и своей дизайн-системой | Flutter, Dart, Supabase, PostgreSQL | [Telegram](https://t.me/uchatmsg) · [Сайт](https://uchatmsg.pages.dev) |
| **Umi** | Нативный Android-ассистент для системного управления устройством, голосовых команд и макросов | Kotlin, Android, AccessibilityService, Room | — |

---

## Стек

| Направление | Технологии |
| :--- | :--- |
| **Языки** | Kotlin, C++, TypeScript, JavaScript, Dart |
| **Mobile & Native** | Android (Jetpack Compose, JNI, `AccessibilityService`, Room, WorkManager, DataStore), Flutter (BLoC / Cubit) |
| **AI & On-Device** | `llama.cpp` (GGUF, `arm64-v8a`), Groq API (Whisper, LLM) |
| **Web** | Next.js, React, Tailwind CSS |
| **Backend & Data** | Node.js, Supabase, PostgreSQL, SQLite, REST API, WebSockets, SSE |
| **Инструменты** | Git, R8 / ProGuard, Android Studio, Linux, Windows, Figma |

---

## Подход к разработке

`Идея → быстрый прототип → локальные тесты и E2E → полировка UI → релиз`

- Сначала рабочий продукт на локальных данных, потом продакшн — не раздуваю инфраструктуру раньше времени.
- Делаю интерфейсы сдержанными и аккуратными — без перегруза и лишних эффектов.
- Держу код модульным, чтобы проекты можно было спокойно развивать без переписывания с нуля.

---

## Контакты

- **Telegram:** [@darumenchik](https://t.me/darumenchik)
- **Telegram-канал:** [@darumen_lab](https://t.me/darumen_lab)
- **Email:** [darumen@proton.me](mailto:darumen@proton.me)
- **DM Labs:** [dmlabs.pages.dev](https://dmlabs.pages.dev)
