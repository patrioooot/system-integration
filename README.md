# Интеграция систем (Apache Camel + PostgreSQL)
Проект для курса по интеграции систем. Забирает детали из CMS, сохраняет историю в PostgreSQL и отправляет CSV-отчёт в Report API.
## Что внутри
- `compose.yaml` — запуск PostgreSQL и приложения
- `Dockerfile` — сборка приложения на Java 21 и Apache Camel
- `pom.xml` — зависимости (Camel, Jackson, PostgreSQL)
- `src/main/java/course/stock/` — код приложения:
- `Main.java` — команды `collect` и `submit`, маршруты Camel
- `CourseApi.java` — постраничное чтение CMS, получение токена, отправка CSV
- `Inventory.java` — работа с PostgreSQL и формирование CSV
- `Part.java` — модель детали
- `DemoServer.java` — локальный эмулятор для демо-режима
- `.env.example` — шаблон настроек, `.env.demo` — настройки демо
## Запуск
```sh
cp .env.example .env
docker compose -p stock9-course run --build --rm app collect
docker compose -p stock9-course run --rm app submit
```
