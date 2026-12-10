<div align="center">

# 🦉 HopsWheel

**Колесо фортуны для раздачи призов вашим гостям**

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-336791?logo=postgresql)](https://www.postgresql.org)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)](https://docs.docker.com/compose)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.txt)

</div>

---

## 📖 О проекте

**HopsWheel** — веб-приложение для бара "Рыжая сова". Администратор
настраивает список призов и их шансы выпадения, а бармен запускает колесо
и видит, кому и что выпало. Призы могут быть любыми: от скидки на товар
до «одобрительного взгляда» и гренок.

<!-- ЭКРАН ВХОДА -->
<p align="center">
  <img src="https://raw.githubusercontent.com/TheHarmont/HopsWheel/assets/assets/login.png" alt="Экран входа «Рыжая Сова»" width="700">
  <br><em>Экран входа</em>
</p>

## ✨ Возможности

- 🎡 **Колесо фортуны** — яркое вращающееся колесо с секторами призов и анимацией прокрутки
- 🎁 **Управление призами** — создание, редактирование и удаление; настраиваемый шанс выпадения каждого приза (шкала 1–10: 1 — редко, 10 — часто); активация/деактивация
- 📜 **История вращений** — журнал выпавших призов
- 👥 **Управление пользователями** — создание аккаунтов с ролями (admin, barman), активация/деактивация, поиск по имени
- 🔐 **Авторизация** — вход по логину и паролю

<!-- КОЛЕСО -->
<p align="center">
  <img src="https://raw.githubusercontent.com/TheHarmont/HopsWheel/assets/assets/wheel.png" alt="Колесо фортуны" width="800">
  <br><em>Колесо фортуны с историей вращений и списком призов</em>
</p>

<!-- УПРАВЛЕНИЕ ПРИЗАМИ -->
<p align="center">
  <img src="https://raw.githubusercontent.com/TheHarmont/HopsWheel/assets/assets/prizes.png" alt="Управление призами" width="800">
  <br><em>Управление призами: шанс выпадения, редактирование, удаление</em>
</p>

<!-- УПРАВЛЕНИЕ ПОЛЬЗОВАТЕЛЯМИ -->
<p align="center">
  <img src="https://raw.githubusercontent.com/TheHarmont/HopsWheel/assets/assets/users.png" alt="Управление пользователями" width="800">
  <br><em>Управление пользователями и ролями</em>
</p>

## 🛠 Стек технологий

| Часть | Технология |
|---|---|
| Фронтенд | React, JavaScript, CSS |
| Бэкенд | ASP.NET Core Web.Api (C#), MediatR, CQRS, DI |
| База данных | PostgreSQL 17 |
| Инфраструктура | Docker, Docker Compose |
| Админка БД (опционально) | pgAdmin |

## 🚀 Быстрый старт

Установите [Docker](https://docs.docker.com/get-docker/) и Docker Compose, затем:

```bash
git clone https://github.com/TheHarmont/HopsWheel.git
cd HopsWheel
docker compose up
