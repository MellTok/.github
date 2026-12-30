<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="banner-light.png">
    <img alt="MellTok — твои видео, твоя лента, твоя библиотека" src="banner-dark.png" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/MellTok/MellTok"><img src="button-source.svg" alt="Исходный код" height="42"></a>
  <a href="https://t.me/MellTokMellTok"><img src="button-telegram.svg" alt="Telegram" height="42"></a>
  <a href="https://www.tiktok.com/@sloppy4249"><img src="button-tiktok.svg" alt="TikTok" height="42"></a>
  <img src="button-site.svg" alt="Сайт — скоро" height="42">
</p>

<p align="center">
  <a href="https://github.com/MellTok/MellTok/stargazers"><img src="https://img.shields.io/github/stars/MellTok/MellTok?style=flat-square&amp;label=Stars&amp;color=cf3048" alt="Звёзды GitHub"></a>
  <a href="https://github.com/MellTok/MellTok/releases"><img src="https://img.shields.io/github/v/release/MellTok/MellTok?style=flat-square&amp;label=Release&amp;color=cf3048" alt="Последний релиз"></a>
  <a href="https://github.com/MellTok/MellTok/actions/workflows/build.yml"><img src="https://github.com/MellTok/MellTok/actions/workflows/build.yml/badge.svg?branch=main" alt="Статус сборки main"></a>
</p>

<p align="center"><strong>MellTok — нарезки со стримов Меллстроя.</strong><br>Листайте Shorts, находите эпизоды по кадру или описанию и собирайте любимые моменты в коллекции.</p>

[Запустить локально](https://github.com/MellTok/MellTok/blob/main/docs/development.md) · [Новости проекта](https://t.me/MellTokMellTok) · Публичный сайт пока недоступен. Видеозаписи в репозиторий не входят.

## Интерфейс

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="desktop-red.png">
    <img src="MellTok-interface.gif" width="900" alt="Демонстрация MellTok: лента и плеер, поиск, Shorts на телефоне">
  </picture>
</p>
<p align="center"><sub>Демонстрационный каталог · <a href="desktop-red.png">ПК</a> · <a href="mobile-red.png">Телефон</a></sub></p>

## Технологический стек

<p>
  <img src="https://img.shields.io/badge/Kotlin-24212b?style=flat-square&amp;logo=kotlin&amp;logoColor=A97BFF" alt="Kotlin">
  <img src="https://img.shields.io/badge/Spring%20Boot-24212b?style=flat-square&amp;logo=springboot&amp;logoColor=6DB33F" alt="Spring Boot">
  <img src="https://img.shields.io/badge/React-24212b?style=flat-square&amp;logo=react&amp;logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-24212b?style=flat-square&amp;logo=typescript&amp;logoColor=71A7EF" alt="TypeScript">
  <img src="https://img.shields.io/badge/PostgreSQL-24212b?style=flat-square&amp;logo=postgresql&amp;logoColor=7EAEDD" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Python-24212b?style=flat-square&amp;logo=python&amp;logoColor=FFD343" alt="Python">
  <img src="https://img.shields.io/badge/Docker-24212b?style=flat-square&amp;logo=docker&amp;logoColor=2496ED" alt="Docker">
</p>

## Возможности

| | |
| --- | --- |
| **Просмотр** | Вертикальная лента Shorts и обычный плеер |
| **Умный поиск** | Поиск по описаниям, тегам и похожим кадрам |
| **Персонализация** | Рекомендации, история, избранное и коллекции |
| **Доступ с устройств** | Адаптивный веб-интерфейс и устанавливаемое PWA |
| **Офлайн** | Просмотр заранее сохранённых видео |
| **Управление** | Импорт из Telegram, ручная загрузка и контент-центр |

## Дорожная карта

**Цель:** автономная работа MellTok в Yandex Cloud; сайт и библиотека доступны круглосуточно, тяжёлый ИИ работает на ноутбуке по запросу.

| Этап | Результат | Статус |
| --- | --- | --- |
| **1.0.0** | Личный или закрытый запуск | ✅ Выпущено |
| **31–38** | Облачный профиль, удалённый AI worker и безопасная очередь | ✅ В main |
| **39 / Y0** | Бюджетный профиль 2 vCPU / 4 ГиБ RAM / 50 ГиБ SSD | ✅ Локально проверено |
| **Y1** | Закрытый доступ, приглашения и сессии | 🟢 В рабочей ветке |
| **Y2–Y4** | Надёжность импортёра, AI-очереди, реакций и прогресса | 🟡 Ожидается результат разработки и проверки |
| **Y5–Y7** | Целостность медиа, мониторинг и шифрованные резервные копии | 🟢 В рабочей ветке; локальные тесты пройдены |
| **Y8** | Тестовый VPS в Yandex Cloud | ○ После интеграции и проверок |
| **Y9** | Поиск и рекомендации; PWA на устройствах | 🟢 Локальные замеры пройдены; VPS и устройства впереди |
| **Y10** | Перенос данных, приёмка и следующий релиз | 🟢 Локальные репетиции пройдены; реальный перенос впереди |

[Актуальный план Y0–Y10 →](https://github.com/MellTok/MellTok/blob/feat/cloud-backup-monitoring/docs/yandex-cloud-roadmap.md) · [Общий план автономного развёртывания →](https://github.com/MellTok/MellTok/blob/main/docs/cloud-ai-plan.md)

<sub>Статус на 30.12.2026. Y0/Y1/Y5–Y7 и локальные части Y9/Y10 подтверждены испытаниями в рабочей ветке; в main пока не влиты. Реальный VPS и перенос рабочего каталога ещё не выполнены.</sub>

Выпуск [MellTok 1.0.0](https://github.com/MellTok/MellTok/releases/tag/v1.0.0) предназначен для локального или закрытого развёртывания. Открытый публичный запуск пока не заявлен.

## Проект и контакты

<p align="center">
  <a href="https://t.me/MellTokMellTok">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="MellTok-promo.png">
      <img src="MellTok-promo.gif" width="700" alt="MellTok: &#1041;&#1086;&#1083;&#1100;&#1096;&#1077; &#1074;&#1080;&#1076;&#1077;&#1086; &#1074; MellTok">
    </picture>
  </a>
</p>
<p align="center"><sub>&#1055;&#1086;&#1082;&#1072; &#1089;&#1072;&#1081;&#1090; &#1075;&#1086;&#1090;&#1086;&#1074;&#1080;&#1090;&#1089;&#1103;, &#1085;&#1086;&#1074;&#1086;&#1089;&#1090;&#1080; &#1079;&#1072;&#1087;&#1091;&#1089;&#1082;&#1072; &#1074; Telegram.</sub></p>

- [Telegram](https://t.me/MellTokMellTok) — новости, изменения и скриншоты.
- [TikTok](https://www.tiktok.com/@sloppy4249) (@sloppy4249).
- [MellTok/MellTok](https://github.com/MellTok/MellTok) — репозиторий проекта.
- [Руководство по запуску](https://github.com/MellTok/MellTok/blob/main/docs/runtime-guide.md) · [Для разработчиков](https://github.com/MellTok/MellTok/blob/main/docs/development.md)
- [Сообщить о проблеме](https://github.com/MellTok/MellTok/issues) · [Политика безопасности](https://github.com/MellTok/MellTok/security/policy)

---

<p align="center"><sub>© MellTok. Исходный код и материалы — согласно <a href="https://github.com/MellTok/MellTok/blob/main/LICENSE">условиям проекта</a>.</sub></p>
