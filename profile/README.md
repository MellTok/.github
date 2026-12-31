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
  <a href="https://melltok.130-193-35-62.sslip.io/"><img src="button-site.svg" alt="Открыть MellTok — облачная бета" height="42"></a>
</p>

<p align="center">
  <a href="https://github.com/MellTok/MellTok/stargazers"><img src="https://img.shields.io/github/stars/MellTok/MellTok?style=flat-square&amp;label=Stars&amp;color=cf3048" alt="Звёзды GitHub"></a>
  <a href="https://github.com/MellTok/MellTok/releases"><img src="https://img.shields.io/github/v/release/MellTok/MellTok?style=flat-square&amp;label=Release&amp;color=cf3048" alt="Последний релиз"></a>
  <a href="https://github.com/MellTok/MellTok/actions/workflows/build.yml"><img src="https://github.com/MellTok/MellTok/actions/workflows/build.yml/badge.svg?branch=main" alt="Статус сборки main"></a>
</p>

<p align="center"><strong>MellTok — нарезки со стримов Меллстроя.</strong><br>Листайте Shorts, находите эпизоды по кадру или описанию и собирайте любимые моменты в коллекции.</p>

[Запустить локально](https://github.com/MellTok/MellTok/blob/main/docs/development.md) · [Новости проекта](https://t.me/MellTokMellTok) · [Открыть облачную бету](https://melltok.130-193-35-62.sslip.io/). Регистрация по приглашениям. Видеозаписи в репозиторий не входят.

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
| **Офлайн** | Просмотр заранее сохранённых видео в локальном режиме |
| **Управление** | Импорт из Telegram, ручная загрузка и контент-центр |

## Дорожная карта

**Цель:** автономная работа MellTok в Yandex Cloud; сайт и библиотека доступны круглосуточно, тяжёлый ИИ работает на ноутбуке по запросу.

| Этап | Результат | Статус |
| --- | --- | --- |
| **1.0.0** | Личный или закрытый запуск | ✅ Выпущено |
| **31–38** | Облачный профиль, удалённый AI worker и безопасная очередь | ✅ В main |
| **39 / Y0** | Бюджетный профиль 2 vCPU / 4 ГиБ RAM / 50 ГиБ SSD | ✅ Локально проверено |
| **Y1** | Закрытый доступ, приглашения и сессии | ✅ В main и на сервере |
| **Y2–Y4** | Надёжность импортёра, AI-очереди, реакций и прогресса | ✅ В main, CI пройден |
| **Y5–Y7** | Целостность медиа, мониторинг и шифрованные резервные копии | ✅ На VPS, бэкап восстановлен и мониторинг включён |
| **Y8** | Тестовый VPS в Yandex Cloud | ✅ VPS запущен, HTTPS работает |
| **Y9** | Поиск и рекомендации; PWA на устройствах | 🟢 Сайт доступен; приёмка PWA продолжается |
| **Y10** | Перенос данных, приёмка и следующий релиз | 🟢 Перенос выполнен; облачная бета |

[Актуальный план Y0–Y10 →](https://github.com/MellTok/MellTok/blob/main/docs/yandex-cloud-roadmap.md) · [Общий план автономного развёртывания →](https://github.com/MellTok/MellTok/blob/main/docs/cloud-ai-plan.md)

<sub>Статус на 31.12.2026: код интегрирован в main; каталог перенесён, HTTPS и закрытый доступ проверены. Приватный AI worker подключён; независимое восстановление облачного бэкапа проверено. Приёмка PWA продолжается.</sub>

MellTok 1.1.0 — облачная бета. [Инструкция для пользователей](https://github.com/MellTok/MellTok/blob/main/docs/cloud-user-guide.md). Открытая регистрация не заявлена.

## Проект и контакты

<p align="center">
  <a href="https://t.me/MellTokMellTok">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="MellTok-promo.png">
      <img src="MellTok-promo.gif" width="700" alt="MellTok: &#1041;&#1086;&#1083;&#1100;&#1096;&#1077; &#1074;&#1080;&#1076;&#1077;&#1086; &#1074; MellTok">
    </picture>
  </a>
</p>
<p align="center"><sub>Облачная бета запущена. Доступ по приглашениям.</sub></p>

- [Telegram](https://t.me/MellTokMellTok) — новости, изменения и скриншоты.
- [TikTok](https://www.tiktok.com/@sloppy4249) (@sloppy4249).
- [MellTok/MellTok](https://github.com/MellTok/MellTok) — репозиторий проекта.
- [Руководство по запуску](https://github.com/MellTok/MellTok/blob/main/docs/runtime-guide.md) · [Для разработчиков](https://github.com/MellTok/MellTok/blob/main/docs/development.md)
- [Сообщить о проблеме](https://github.com/MellTok/MellTok/issues) · [Политика безопасности](https://github.com/MellTok/MellTok/security/policy)

---

<p align="center"><sub>© MellTok. Исходный код и материалы — согласно <a href="https://github.com/MellTok/MellTok/blob/main/LICENSE">условиям проекта</a>.</sub></p>
