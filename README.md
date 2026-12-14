<div align="center">

<img src="./keygoos-banner.svg?v=2" width="920" alt="KeyGoos — виртуальные рабочие столы Windows 11">

**[Русский](#русский)** &nbsp; · &nbsp; **[English](#english)**

[![Релиз](https://img.shields.io/github/v/release/Go0send/KeyGoos?label=релиз&color=ffb397&labelColor=603d34)](https://github.com/Go0send/KeyGoos/releases/latest) [![Скачивания](https://img.shields.io/github/downloads/Go0send/KeyGoos/total?label=скачивания&color=ffb397&labelColor=603d34)](https://github.com/Go0send/KeyGoos/releases) [![Звёзды](https://img.shields.io/github/stars/Go0send/KeyGoos?style=flat&label=звёзды&color=ffb397&labelColor=603d34)](https://github.com/Go0send/KeyGoos/stargazers)

[![Скачать KeyGoos.exe для Windows 11 x64](https://img.shields.io/badge/Windows_11_x64-↓_Скачать_.exe-ffb397?style=for-the-badge&labelColor=603d34)](https://github.com/Go0send/KeyGoos/releases/latest/download/KeyGoos.exe)

</div>

## Русский

KeyGoos — небольшая утилита на **Rust**, созданная с одной целью — упростить переключение между виртуальными рабочими столами **Windows 11**.

![Alt + 1–9 — смена стола, Alt + Shift + 1–9 — перенос окна](./shortcuts.svg)

| Горячие клавиши | Действие |
| --- | --- |
| <kbd>Alt</kbd> + <kbd>1–9</kbd> | Перейти на рабочий стол по номеру |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>1–9</kbd> | Перенести активное окно и перейти вместе с ним |

### 🟠 Расход ресурсов

| Ресурс | KeyGoos 1.0.1 |
| :--- | ---: |
| Оперативная память в трее | **19,35 МиБ** |
| Размер KeyGoos.exe | **299 КиБ** |

<sub>Память указана в среднем за 30 секунд работы в трее без переключения столов.</sub>

### Частые вопросы

<details>
<summary><b>Как найти открытое окно?</b></summary>

Нажми правой кнопкой на значок в трее → **Открытые окна** → выбери стол и нужное окно.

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

KeyGoos is a lightweight utility written in **Rust** to make switching between virtual desktops in **Windows 11** easier.

[Download KeyGoos.exe for Windows 11 x64](https://github.com/Go0send/KeyGoos/releases/latest/download/KeyGoos.exe)

| Keyboard shortcut | Action |
| --- | --- |
| <kbd>Alt</kbd> + <kbd>1–9</kbd> | Switch to a desktop by number |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>1–9</kbd> | Move the active window to the selected desktop and switch to it |

For example, press **Alt + 2** to switch to desktop 2, or **Alt + Shift + 2** to take the active window with you.

### 🟠 Resource usage

| Resource | KeyGoos 1.0.1 |
| :--- | ---: |
| Memory usage while idle | **19.35 MiB** |
| KeyGoos.exe file size | **299 KiB** |

<sub>Memory usage is the average working set over 30 seconds with KeyGoos idle in the system tray.</sub>


### Frequently asked questions

<details>
<summary><b>How do I find an open window?</b></summary>

Right-click the tray icon, select **Open windows**, then choose a desktop and a window.

</details>

<details>
<summary><b>What if desktop 3 does not exist?</b></summary>

Press **Alt + 3**. KeyGoos creates the missing desktops automatically.

</details>

<details>
<summary><b>Does a minimized window count?</b></summary>

Yes. KeyGoos keeps desktops with minimized windows.

</details>
