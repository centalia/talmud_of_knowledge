---
tags:
  - project
  - python
  - qt
  - radio
  - portfolio
status: idea
created: 2026-11-23
completed:
---

# Radio Record — Python + Qt

> [!abstract] Статус: В планах
> CLI-ядро на Python, потом GUI на PySide6 в стиле iTunes. Цель — портфолио и практика Python/Qt.

## 💡 Суть

Приложение для прослушивания станций «Радио Рекорд». Сначала — CLI: список станций, выбор, воспроизведение через `mpv`. Потом — GUI на PySide6/QtWidgets с сайдбаром, списком станций и блоком «сейчас играет».

Стек: Python 3, `mpv`, `pytest`, потом PySide6.

## 🎯 Зачем

- Портфолио: реальная задача, видимый результат, GUI.
- Практика Python: `argparse`, `subprocess`, `pathlib`, `dataclasses`, `pytest`, структура пакета.
- Практика Qt: сигналы/слоты, виджеты, QSS, потоки — база для будущих KDE-плагинов (QML/C++ — потом).

## 🧱 Архитектура

**Сначала бэкенд, потом интерфейс.** Бэкенд не печатает и не знает про `argparse`. CLI и GUI — тонкие слои поверх.

- `stations.py` — модель `Station` (`@dataclass`), список станций, `get_all()`.
- `player.py` — обёртка над `mpv`: проверка наличия, `play(url)`, `stop()`, `is_playing()`. Без `print`.
- `cli.py` — `argparse`, команды `list`, `play`, `stop`. Только парсинг и вывод.
- `ui/` — позже: PySide6, `QMainWindow`, `QListWidget`, кнопки, QSS.
- `tests/` — `pytest` на `stations` и `player` (с моком `subprocess`).
- `pyproject.toml` — метаданные, entry point, зависимости.

## 📜 Этапы

### Этап 1 — Бэкенд

- [x] Создать пакет `radio_record/`
- [ ] `stations.py`: 5 станций хардкодом, `get_all`
- [x] Тесты на `stations`: найденная станция
- [ ] `player.py`: проверка `mpv`, `play`, `stop`
- [ ] Тест на `player`: нет mpv → понятное исключение (мок)
- [ ] Проверка из Python-консоли: `Player().play(station.url)` играет

### Этап 2 — CLI

- [ ] `cli.py`: `argparse`, команды `list`, `play <slug>`, `stop`
- [ ] `python -m radio_record list` печатает станции
- [ ] `python -m radio_record play record` играет
- [ ] Обработка ошибок: нет mpv, неизвестная станция → сообщение и код 1
- [ ] `pyproject.toml` + entry point `radio-record`

### Этап 3 — Портфолио-минимум

- [ ] README: что это, как поставить mpv, как запустить, пример вывода
- [ ] GitHub Actions: `pytest` + `ruff`
- [ ] Лицензия MIT
- [ ] Скриншот/пример вывода в README

### Этап 4 — GUI

- [ ] PySide6: `QMainWindow`, сайдбар `QListWidget`, список станций
- [ ] Кнопки play/pause/stop, блок «сейчас играет»
- [ ] `QThread` для mpv, `QTimer` для обновления статуса
- [ ] QSS в стиле iTunes: серый сайдбар, белый список, синие акценты
- [ ] `QSettings`: громкость, последняя станция
- [ ] Импорт `stations`/`player` без переписывания бэкенда

### Этап 5 — Потом

- [ ] Парсинг плейлиста с сайта вместо хардкода
- [ ] Запись через `ffmpeg` (`recorder.py`)
- [ ] «Сейчас играет» из ICVY-тегов через mpv IPC
- [ ] Упаковка в AUR (`PKGBUILD`)
- [ ] Тёмная тема

## ⚠️ Грабли

- **GUI в 5–10 раз дольше CLI.** Не начинать с GUI, пока бэкенд не работает.
- **`player.py` не должен печатать.** Ошибки — через исключения, чтобы GUI мог показать диалог.
- **`mpv` может не быть.** Проверять `shutil.which("mpv")` и давать понятное сообщение.
- **Потоки в Qt.** Воспроизведение и HTTP — в `QThread`, иначе UI замирает.
- **QSS слабее CSS.** Нет flexbox/grid, iTunes-стиль делается через layout'ы и стили виджетов.
- **Не парсить сайт на первой версии.** Хардкод станций, парсинг — когда CLI работает.
- **Лицензия Qt.** PySide6 (LGPL) — можно MIT для проекта. PyQt6 (GPL) — «заразит» проект.

## 🔗 Ссылки

- `radio-record-cli` (AUR) — существующий CLI для Радио Рекорд, для сравнения.
- `radioactive` — универсальный CLI-плеер.
- PySide6 examples — `pyside6-examples`, раздел `widgets/`.
- Qt for Python docs — doc.qt.io/qtforpython.
- KDE Developer — develop.kde.org (если потом плагины).

## ✅ Критерий готовности для портфолио

- CLI ставится и работает: `radio-record list`, `radio-record play record`.
- Тесты зелёные, CI проходит.
- README с примером и описанием.
- GUI (если успеешь): скриншот, запуск, выбор станции, play/pause.