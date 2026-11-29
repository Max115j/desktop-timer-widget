# desktop-timer-widget
Ultra-lightweight Windows desktop timer widget (HTA) with built-in settings and a tic-tac-toe mini-game.

![Preview](image.png?v=2)

# Desktop Timer Widget (HTA)

Lightweight standalone Windows desktop timer widget built on native HTML Application (`mshta.exe`). Requires no external runtimes, libraries, or installation.

* **Files:** `timer_en.hta` (English UI), `timer_ru.hta` (Russian UI)
* **Footprint:** ~5 KB file size, ~6–9 MB RAM usage, ~0% idle CPU load
* **Dependencies:** None (uses built-in Windows `mshta.exe`, VML for vector graphics, `userData` persistence, and WScript COM objects for startup shortcut management)

## Features
* **Calendar-accurate Elapsed Time:** Computes years, months, days, hours, minutes, and seconds from a target timestamp, accounting for leap years and variable month lengths.
* **Inline Configuration (`⚙`):** Edit widget label, start date (`DD.MM.YYYY`), and start time (`HH:MM:SS`) directly in the UI without modifying source code.
* **Window Management:**
  * Drag-and-drop positioning anywhere on the screen.
  * Persistent screen coordinates (`Position` / `Позиция` button).
  * Automatic desktop restoration after `Win + D` (Minimize All).
* **Startup Integration:** One-click creation/removal of a `.lnk` shortcut in the Windows `Startup` folder (`Auto: ON/OFF`).
* **Built-in Tic-Tac-Toe Mini-Game (VML Vector Graphics):**
  * `Off` (`Выкл`) — hides the board and shrinks window width to compact timer-only mode.
  * `Classic` (`Обычн`) — standard X/O board against a rule-based AI.
  * `Murder` (`Мёрд`) — themed mode (knives vs. police badges) with dynamic window color themes and a jail-bar board transformation on police victory (double-click the timer text to reset theme).

## Usage
1. Download `timer_en.hta` or `timer_ru.hta` to a permanent directory (e.g., `C:\Timer\`).
2. Double-click the `.hta` file to launch.
3. Click `⚙` in the top-right corner to configure the date, label, position, game mode, and Windows startup state.

---

# Десктопный виджет-таймер (HTA)

Лёгкий автономный виджет-таймер для рабочего стола Windows на базе нативной технологии HTML Application (`mshta.exe`). Не требует установки, сторонних библиотек или фоновых служб.

* **Файлы:** `timer_ru.hta` (русский интерфейс), `timer_en.hta` (английский интерфейс)
* **Ресурсы:** ~5 КБ размер файла, ~6–9 МБ ОЗУ, ~0% нагрузки на ЦП в простое
* **Зависимости:** Отсутствуют (использует встроенный в Windows `mshta.exe`, VML для векторной графики, хранилище `userData` и COM-объекты WScript для управления ярлыком автозагрузки)

## Функционал
* **Точный календарный расчёт:** вычисляет прошедшие годы, месяцы, дни, часы, минуты и секунды от заданной даты с учётом високосных лет и разной длины месяцев.
* **Встроенные настройки (`⚙`):** изменение заголовка, даты (`ДД.ММ.ГГГГ`) и времени (`ЧЧ:ММ:СС`) прямо в окне без правки исходного кода.
* **Управление окном:**
  * Перетаскивание мышью за любую область виджета.
  * Сохранение координат на экране (кнопка `Позиция`).
  * Автоматический возврат на рабочий стол после нажатия `Win + D`.
* **Автозагрузка:** создание или удаление ярлыка `.lnk` в системной папке `Startup` в один клик (`Авто: ВКЛ/ВЫКЛ`).
* **Встроенная мини-игра «Крестики-нолики» (векторная графика VML):**
  * `Выкл` — скрывает игровое поле и сжимает окно до компактного таймера.
  * `Обычн` — классическое поле 3×3 против бота.
  * `Мёрд` — тематический режим (ножики против полицейских значков) со сменой цветовой схемы окна и превращением сетки в тюремную решётку при победе полиции (сброс темы — двойной клик по тексту таймера).

## Запуск и настройка
1. Скачайте `timer_ru.hta` или `timer_en.hta` в постоянную папку (например, `C:\Timer\`).
2. Запустите файл двойным кликом.
3. Нажмите `⚙` в правом верхнем углу для настройки даты, надписи, позиции, режима игры и автозапуска.
