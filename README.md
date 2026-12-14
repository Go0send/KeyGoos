<div align="center">

<img src="./desktop-flow.svg" width="960" alt="KeyGoos — виртуальные рабочие столы Windows 11">

<a href="https://github.com/Go0send/KeyGoos/releases/latest/download/KeyGoos.exe"><img width="310" alt="Скачать KeyGoos.exe для Windows 11 x64" src="https://img.shields.io/badge/Windows_11_x64-%E2%86%93_%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C_.exe-75f1de?style=flat&amp;labelColor=14213d"></a>

<a href="#русский"><img width="83" alt="Русский" src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-28486a?style=flat"></a> <a href="#english"><img width="74" alt="English" src="https://img.shields.io/badge/English-28486a?style=flat"></a> <a href="https://github.com/Go0send/KeyGoos/releases"><img width="77" alt="Релизы" src="https://img.shields.io/badge/%D0%A0%D0%B5%D0%BB%D0%B8%D0%B7%D1%8B-192e48?style=flat"></a> <a href="https://github.com/Go0send/KeyGoos/issues"><img width="197" alt="Сообщить об ошибке" src="https://img.shields.io/badge/%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B8%D1%82%D1%8C%20%D0%BE%D0%B1%20%D0%BE%D1%88%D0%B8%D0%B1%D0%BA%D0%B5-192e48?style=flat"></a>

<a href="https://github.com/Go0send/KeyGoos/releases/latest"><img width="119" alt="Релиз" src="https://img.shields.io/github/v/release/Go0send/KeyGoos?label=%D1%80%D0%B5%D0%BB%D0%B8%D0%B7&amp;color=75f1de&amp;labelColor=233350"></a> <a href="https://github.com/Go0send/KeyGoos/releases"><img width="127" alt="Скачивания" src="https://img.shields.io/github/downloads/Go0send/KeyGoos/total?label=%D1%81%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F&amp;color=8db6ff&amp;labelColor=233350"></a> <a href="https://github.com/Go0send/KeyGoos/stargazers"><img width="92" alt="Звёзды" src="https://img.shields.io/github/stars/Go0send/KeyGoos?style=flat&amp;label=%D0%B7%D0%B2%D1%91%D0%B7%D0%B4%D1%8B&amp;color=75f1de&amp;labelColor=233350"></a>

<img src="./overview.svg" width="960" alt="Alt и цифра переключают стол, Shift переносит окно, меню в трее помогает найти приложение">

</div>

## Русский

**KeyGoos** — утилита на **Rust** для виртуальных рабочих столов **Windows 11 x64**. Можно держать браузер на первом столе, редактор на втором, а чаты на третьем и переходить к ним без открытия Win + Tab.

[![Первый запуск — Скачать KeyGoos.exe](./guide-ru.svg)](https://github.com/Go0send/KeyGoos/releases/latest/download/KeyGoos.exe)

<details>
<summary><b>Первый запуск и горячие клавиши текстом</b></summary>

### Первый запуск

1. [Скачай KeyGoos.exe](https://github.com/Go0send/KeyGoos/releases/latest/download/KeyGoos.exe), сохрани в постоянной папке и запусти.
2. Открой любое окно и нажми **Alt + Shift + 2**. KeyGoos создаст второй стол, если его ещё нет, и перенесёт туда окно.
3. Нажми **Alt + 1**, чтобы вернуться. Окно останется на втором столе.

### Горячие клавиши

| Задача | Сочетание | Что произойдёт |
| :--- | :--- | :--- |
| **Сменить стол** | <kbd>Alt + 1–9</kbd> | Перейдёшь на выбранный стол. Окна останутся на своих местах. |
| **Забрать окно** | <kbd>Alt + Shift + 1–9</kbd> | Активное окно перейдёт на выбранный стол вместе с тобой. |

</details>

<img src="./tray-ru.svg" width="960" alt="Меню в трее и расход ресурсов KeyGoos 1.0.1">

<details>
<summary><b>Меню и замеры в текстовом виде</b></summary>

### Меню в трее

Нажми правой кнопкой мыши на значок KeyGoos рядом с часами.

| Пункт меню | Действие |
| :--- | :--- |
| **Открытые окна** | Выбери стол, затем окно, чтобы перейти прямо к нему. |
| **Запускать с Windows** | Поставь галочку для запуска при входе в систему. Сними её, чтобы отключить автозапуск. |
| **Выход** | Заверши работу KeyGoos и освободи горячие клавиши. |
| **Удалить KeyGoos…** | Открой диалог удаления программы. |

### Расход ресурсов

| Показатель | Значение | Условия замера |
| :--- | ---: | :--- |
| Память | **19,35 МиБ** | Среднее за 30 секунд в трее без переключений |
| Размер файла | **299 КиБ** | Только KeyGoos.exe |

<sub>Замеры для версии 1.0.1. В других версиях значения могут отличаться.</sub>

</details>

### Частые вопросы

<details>
<summary><b>Куда пропал пустой рабочий стол?</b></summary>

KeyGoos автоматически закрывает пустые столы после ухода с них. Первый стол сохраняется. Когда стол удаляется, Windows может изменить номера следующих столов.

</details>

<details>
<summary><b>Что будет, если третьего стола ещё нет?</b></summary>

Нажми **Alt + 3**. KeyGoos создаст недостающие столы автоматически.

</details>

<details>
<summary><b>Закроется ли стол, если свернуть все окна?</b></summary>

Нет. KeyGoos учитывает свёрнутые окна при проверке пустых столов.

</details>

## English

**KeyGoos** is a **Rust** utility for switching between virtual desktops on **Windows 11 x64**. Keep your browser on desktop 1, your editor on 2 and chats on 3, then jump straight to any of them without opening Task View.

[![Quick start — Download KeyGoos.exe](./guide-en.svg)](https://github.com/Go0send/KeyGoos/releases/latest/download/KeyGoos.exe)

<details>
<summary><b>Quick start and shortcuts in plain text</b></summary>

### Quick start

1. [Download KeyGoos.exe](https://github.com/Go0send/KeyGoos/releases/latest/download/KeyGoos.exe), save it in a permanent folder and run it.
2. Focus a window and press **Alt + Shift + 2**. KeyGoos creates desktop 2 if needed and takes the window there.
3. Press **Alt + 1** to return. The window stays on desktop 2.

### Keyboard shortcuts

| Task | Shortcut | Result |
| :--- | :--- | :--- |
| **Switch desktops** | <kbd>Alt + 1–9</kbd> | Jump to the selected desktop. Windows stay where they are. |
| **Take a window along** | <kbd>Alt + Shift + 1–9</kbd> | Move the active window and switch to its new desktop. |

</details>

<img src="./tray-en.svg" width="960" alt="Tray controls and resource usage for KeyGoos 1.0.1">

<details>
<summary><b>Tray controls and measurements in plain text</b></summary>

### System tray

Right-click the KeyGoos icon near the clock.

| Menu item | Action |
| :--- | :--- |
| **Open windows** | Pick a desktop, then a window to focus it. |
| **Start with Windows** | Check to launch at sign-in. Uncheck to disable startup. |
| **Exit** | Close KeyGoos and release its shortcuts. |
| **Uninstall KeyGoos…** | Open the uninstall dialog. |

### Resource usage

| Metric | Value | Measurement |
| :--- | ---: | :--- |
| Memory | **19.35 MiB** | Average working set over 30 seconds idle in the tray |
| File size | **299 KiB** | KeyGoos.exe only |

<sub>Measured on version 1.0.1. Other versions may differ.</sub>

</details>

### Frequently asked questions

<details>
<summary><b>Why did an empty desktop disappear?</b></summary>

KeyGoos automatically closes empty desktops after you leave them. It keeps the first desktop. Windows may renumber subsequent desktops after one closes.

</details>

<details>
<summary><b>What if desktop 3 does not exist?</b></summary>

Press **Alt + 3**. KeyGoos creates the missing desktops automatically.

</details>

<details>
<summary><b>Does a minimized window count?</b></summary>

Yes. KeyGoos keeps desktops with minimized windows.

</details>
