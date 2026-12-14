<div align="center">

<img src="./keygoos.svg" width="108" height="108" alt="KeyGoos">

# KeyGoos

Переключай рабочие столы Windows 11 по номеру и бери активное окно с собой.

**[Русский](#русский)** &nbsp; · &nbsp; **[English](#english)**

[![Релиз](https://img.shields.io/github/v/release/Go0send/KeyGoos?label=релиз&color=75f1de&labelColor=233350)](https://github.com/Go0send/KeyGoos/releases/latest) [![Скачивания](https://img.shields.io/github/downloads/Go0send/KeyGoos/total?label=скачивания&color=8db6ff&labelColor=233350)](https://github.com/Go0send/KeyGoos/releases) [![Звёзды](https://img.shields.io/github/stars/Go0send/KeyGoos?style=flat&label=звёзды&color=75f1de&labelColor=233350)](https://github.com/Go0send/KeyGoos/stargazers)

[![Скачать KeyGoos.exe для Windows 11 x64](https://img.shields.io/badge/Windows_11_x64-↓_Скачать_.exe-75f1de?style=for-the-badge&labelColor=14213d)](https://github.com/Go0send/KeyGoos/releases/latest/download/KeyGoos.exe)

</div>

## Русский

KeyGoos — небольшая утилита на **Rust**, созданная с одной целью — упростить переключение между виртуальными рабочими столами **Windows 11**.

| Горячие клавиши | Действие |
| --- | --- |
| <kbd>Alt</kbd> + <kbd>1–9</kbd> | Перейти на рабочий стол по номеру |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>1–9</kbd> | Перенести активное окно и перейти вместе с ним |

Например, нажми **Alt + 2**, чтобы перейти на второй стол, или **Alt + Shift + 2**, чтобы взять текущее окно с собой.

### Расход ресурсов

**19,35 МиБ ОЗУ** · **0,02 % ЦП** · **299 КиБ на диске**

Средние значения для KeyGoos 1.0.1 за 30 секунд в трее без переключения столов. Память измерена по рабочему набору процесса, нагрузка на ЦП — по всем 16 логическим процессорам тестового ПК.

## English

KeyGoos is a lightweight utility written in **Rust** to make switching between virtual desktops in **Windows 11** easier.

[Download KeyGoos.exe for Windows 11 x64](https://github.com/Go0send/KeyGoos/releases/latest/download/KeyGoos.exe)

| Keyboard shortcut | Action |
| --- | --- |
| <kbd>Alt</kbd> + <kbd>1–9</kbd> | Switch to a desktop by number |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>1–9</kbd> | Move the active window to the selected desktop and switch to it |

For example, press **Alt + 2** to switch to desktop 2, or **Alt + Shift + 2** to take the active window with you.

### Resource usage

**19.35 MiB RAM** · **0.02% CPU** · **299 KiB executable**

Memory and CPU usage were averaged over 30 seconds with KeyGoos 1.0.1 idle in the system tray. Memory reflects the process working set. CPU usage is the share of total capacity across 16 logical processors.
