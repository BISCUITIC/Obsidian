---
tags:
  - sql
  - sql-server
  - installation
---

# Установка MS SQL Server 2022

MS SQL Server поставляется в нескольких редакциях (Developer, Express, Standard, Enterprise):
- **Developer** — полнофункциональная бесплатная редакция для разработки и тестирования (лицензия не позволяет использовать в production).
- **Express** — бесплатная редакция для небольших приложений с ограничением на размер базы данных (до 10 ГБ на БД) и аппаратные ресурсы.

**Основные шаги установки:**
1. Запуск инсталлятора и выбор типа установки (Custom / Basic / Download Media).
2. Выбор компонентов (Database Engine Services — ядро СУБД обязательно).
3. Настройка экземпляра (Instance configuration): Named instance (именованный) или Default instance (по умолчанию `MSSQLSERVER`).
4. Настройка службы (Service Accounts) и режима аутентификации (Authentication Mode): рекомендуется **Mixed Mode** (Windows Authentication + SQL Server Authentication) с заданием пароля для учетной записи `sa` (System Administrator).
	