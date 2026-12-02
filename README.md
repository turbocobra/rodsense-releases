# RodSense — родительский контроль для Windows и macOS

<p align="center">
  <a href="https://github.com/turbocobra/rodsense-releases/releases/latest"><img src="https://img.shields.io/github/v/release/turbocobra/rodsense-releases?display_name=tag&label=version" alt="Latest version" /></a>
  <img src="https://img.shields.io/github/release-date/turbocobra/rodsense-releases?label=released" alt="Release date" />
  <img src="https://img.shields.io/github/downloads/turbocobra/rodsense-releases/total?label=downloads" alt="Downloads" />
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-0078D6?logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/macOS-12%2B%20(M1--M4)-000000?logo=apple&logoColor=white" alt="macOS" />
</p>

**RodSense** — система баланса экранного времени и родительского контроля для домашнего компьютера: суточные лимиты, честная очередь между детьми, режим сна и защита от обхода. Работает локально на компьютере ребёнка, родитель управляет с веб-панели.

Этот репозиторий — официальный центр загрузок RodSense для Windows и macOS.

---

## Скачать

**Актуальная версия: [Releases → Latest](https://github.com/turbocobra/rodsense-releases/releases/latest)**

| Платформа | Установщик |
| --- | --- |
| Windows 10 / 11 (64-bit) | [RodSense-latest.exe](https://github.com/turbocobra/rodsense-releases/releases/latest/download/RodSense-latest.exe) · [.msi](https://github.com/turbocobra/rodsense-releases/releases) |
| macOS 12+ (Apple Silicon M1–M4) | [RodSense-latest.dmg](https://github.com/turbocobra/rodsense-releases/releases/latest/download/RodSense-latest.dmg) |

Родительская панель: [rodsense.ru](https://rodsense.ru).

---

## Обновления

Агент обновляется сам через встроенный механизм — вручную скачивать ничего не нужно. Файлы `latest.json`, `*.sig` и `SHA256SUMS.txt` в разделе Assets служебные: они используются механизмом фонового автообновления и не предназначены для ручной установки.

В списке релизов остаются все версии, но файлы доступны только у актуальной. Устаревшие версии помечаются как снятые с публикации: это история изменений, а не точка загрузки. Причины такого ограничения — безопасность: неподдерживаемые сборки не должны ставиться на новые устройства.

---

## Возможности

- **Лимиты экранного времени** — суточный лимит, перерывы, предупреждения перед завершением сессии.
- **Очередь игроков** — автоматическая передача хода между детьми по таймеру, с подтверждением PIN-кодом.
- **Режим сна** — блокировка компьютера в часы отдыха, отдельные шаблоны для будней и выходных.
- **Бонусное время** — начисление по итогам договорённостей: учёба, домашние дела, спорт.
- **Защита от обхода** — контроль системного времени, процессов и автозапуска; семейный DNS-фильтр.
- **Веб-панель родителя** — статус устройства, очередь, события и удалённые изменения правил.

---

## Системные требования

- **Windows**: Windows 10 (1903+) или Windows 11, 64-bit.
- **macOS**: macOS 12 (Monterey) и новее, Apple Silicon (M1 / M2 / M3 / M4).

---

## Обратная связь

Вопросы, ошибки и предложения — в [GitHub Issues](https://github.com/turbocobra/rodsense-releases/issues). Мы читаем каждое обращение.

---

## English

**RodSense** is a parenting tool for screen-time balance and parental control on a home computer: daily limits, a fair queue between kids, sleep mode and tamper protection. It runs locally on the child's PC and is managed from the parent web panel.

This repository is the official download hub for RodSense on Windows and macOS.

**Download the current version: [Releases → Latest](https://github.com/turbocobra/rodsense-releases/releases/latest)**

| Platform | Installer |
| --- | --- |
| Windows 10 / 11 (64-bit) | [RodSense-latest.exe](https://github.com/turbocobra/rodsense-releases/releases/latest/download/RodSense-latest.exe) |
| macOS 12+ (Apple Silicon M1–M4) | [RodSense-latest.dmg](https://github.com/turbocobra/rodsense-releases/releases/latest/download/RodSense-latest.dmg) |

The agent updates itself in the background. Files such as `latest.json`, `*.sig` and `SHA256SUMS.txt` in Assets are technical and used by the built-in auto-updater — you do not need to download them manually.

Older releases stay in the list as a changelog, but their installers are removed on purpose so that only the supported build can be installed. Parent panel: [rodsense.ru](https://rodsense.ru).

---

© 2026 RodSense. Все права защищены. / All rights reserved.
