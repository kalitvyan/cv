# Константин Калитвянский

**Team Lead Backend / Tech Lead / Engineering Manager**

📍 Москва · 🌍 Remote / Гибрид · 💼 15+ лет в разработке, 6+ лет в роли тимлида/CTO

[Telegram: @kalitvyan](https://t.me/kalitvyan) · kalitvyan@yandex.ru · +7 (991) 118-18-88

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat&logo=clickhouse&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)

---

## О себе

Team Lead с 15+ годами опыта в разработке и управлении командами до 14 человек (backend, frontend, QA, аналитика). Дважды вырастал до фактического CTO без формального титула на входе — заходил в нерабочие или несуществующие продукты и вытягивал их в прод самостоятельно.

Запускал финтех и криптопродукты с high-load архитектурой, интеграциями с международными биржами. Сочетаю техническую глубину (PHP, Java, Node.js, Kubernetes) с системным подходом к people management.

Редкое для разработчика сочетание — опыт управления собственным бизнесом (генеральный директор логистической компании, 25 человек в штате, 2013–2016) до перехода в постоянную разработку. Понимаю P&L и unit-экономику не по книгам.

---

## Опыт работы — 15 лет 5 месяцев

### MobileUp — Lead Backend Developer
**Июль 2025 — настоящее время · Санкт-Петербург**

ИТ-консалтинг/аутсорс. Presales, архитектурное проектирование backend, техдизайн, координация с внешними командами, декомпозиция и техническое руководство. 5 проектов на разных стеках — от мобильных приложений до BI-аналитики на ClickHouse.

<details>
<summary><strong>Ключевой кейс — BI-конвейер аналитики (проект «Иду»)</strong></summary>

Построил конвейер аналитики, объединяющий данные из основной БД и Yandex AppMetrika в ClickHouse, с выходом в Superset и Redash для отчётности:

- Синхронизация Postgres → ClickHouse в реальном времени
- Прямая заливка данных AppMetrika (~5 млн строк/день) в ClickHouse
- Без проблем с производительностью, дедупликацией или late-arriving данными

**Честный кейс о неудаче:** превысил сроки в 2 раза на этой фиче — причина в недооценке на этапе presales (в команде не было опыта с BI) и недостаточно детальной декомпозиции. Взял ответственность на себя, объяснил клиенту причины. После этого изменил подход к оценке: больше research для незнакомых областей, закладывание рисков на уровне PM, а не только инженерной оценки.
</details>

**Стек:** PHP, Laravel, Yii2, TypeScript, NestJS, Java, Spring Boot, PostgreSQL, ClickHouse, Docker, RabbitMQ

---

### J'JO Finance — Team Lead (факт. CTO)
**Октябрь 2023 — Июнь 2025 · Сингапур · Fintech/Crypto, международный стартап**

Пришёл на Lead Backend, быстро вырос до фактического CTO — прямое подчинение фаундеру, полная техническая ответственность за продукт. На старте — нерабочий MVP без пользователей от внешней команды. **Вывел в прод и довёл до 30 000 MAU с нуля.**

<details>
<summary><strong>Ключевые результаты</strong></summary>

- **Интеграция с 12 крипто-биржами** — переписал микросервис на TypeScript с ccxt, собственный слой адаптеров под бизнес-логику. Fast Connect-интеграции (аналог OAuth) потребовали получения статуса брокера у бирж, прохождения аудита безопасности
- **Time-to-market: 4 недели → 10 дней** — построил релизный процесс с фиче-флагами, независимым деплоем фронта/бэка, дежурными по багам, полностью автоматизированным CI/CD
- **Telegram Mini App за 1 месяц** — фаундер уволил всю фронтенд-команду прямо перед стартом задачи; собрал временную команду через контакты и аутсорс, уложился в срок
- **Миграция инфраструктуры** Digital Ocean → AWS для снижения latency до бирж
- **5-уровневая реферальная система** с автовыплатами в USDT и защитой от фрода
- Руководил командой **14 человек** — найм, онбординг, performance review, увольнения
</details>

**Стек:** PHP, Laravel, Java, Spring Boot, Kubernetes, Helm, RabbitMQ, Redis, MySQL, Node.js, React, Next.js, Microservices, AWS, High Load

---

### ilink — Lead Backend Developer
**Февраль 2023 — Октябрь 2023 · Томск**

API Gateway на GraphQL поверх 10-20 микросервисов NestJS. Переход на TypeScript/NestJS. Платёжные интеграции: Stripe, крипто-платежи (TRC20).

**Стек:** PHP, Yii2, Laravel, Docker, PostgreSQL, NestJS, GraphQL, RabbitMQ, Microservices, Redis, MongoDB

---

### Логистический центр МИР — Team Lead
**Декабрь 2019 — Январь 2023 · Томск**

Запуск продукта с нуля (замена готового 1С-решения). Начинал писать продукт единолично — команда (2 бэка, 1 фронт, QA, PM, UX/UI) собиралась постепенно вокруг уже работающего кода.

<details>
<summary><strong>Детали проекта</strong></summary>

Домен: перевозки (FTL/LTL/ж-д/авиа), складское хранение, интеграция с GPS-телематикой (Movistar). Уникальное преимущество — до проекта сам управлял логистическим бизнесом, поэтому знал домен не как аналитик со стороны, а изнутри.

Построил все процессы разработки с нуля: постановка задач, требования, code review, релизный цикл, CI/CD. За весь период серьёзных инцидентов в проде не было. Ушёл, когда продукт вышел на плато стабильности.
</details>

**Стек:** PHP, Laravel, MySQL, Docker, Redis

---

### Частная практика / предпринимательская деятельность
**Март 2012 — Ноябрь 2019 · Томск**

Полный цикл веб-разработки: интернет-магазины, онлайн-аукцион, корпоративные сайты. Самостоятельное ведение проектов, работа с заказчиками.

**Стек:** PHP, Laravel, MySQL

---

### Главдоставка (филиал) — Генеральный директор
**2013 — 2016 · Томск**

Основатель и руководитель филиала логистической компании: сборные грузы, FTL, складское хранение (склад 1200 м²), **25 человек в штате**, оборот **5-10 млн руб/мес**, лидирующая позиция в регионе.

Закрыт из-за кризиса 2014 года. Все обязательства выплачены полностью, в порядке приоритета: сотрудники → водители → малые контрагенты → крупные контрагенты.

---

### Контек-Софт — Инженер-разработчик
**Сентябрь 2006 — Сентябрь 2007 · Томск**

Первый опыт коммерческой разработки: PHP, ASP.NET, Delphi.

---

## Образование

| Год | Учебное заведение | Специальность |
|---|---|---|
| 2023 | OTUS | Team Lead (повышение квалификации) |
| 2020 | Томский государственный университет | Менеджмент организации (экономический факультет) |
| 2008 | Сибирский государственный медицинский университет | Медицинская кибернетика |

---

## Навыки

**Технические:** PHP, Laravel, Yii2, TypeScript, NestJS, Java, Spring Boot, Node.js, Kubernetes, Docker, PostgreSQL, MySQL, ClickHouse, RabbitMQ, Redis, GraphQL, CI/CD, Git, Linux, Microservices, High Load

**Управленческие:** управление разработкой, построение команды с нуля (до 14 человек), найм и онбординг, performance review и KPI, presales и техническая оценка, agile (Scrum/Kanban), roadmap-планирование, работа с распределёнными и внешними командами

**Языки:** русский — родной, английский — B2

---

<p align="center"><i>Резюме на английском: <a href="./resume.en.md">resume.en.md</a></i></p>
