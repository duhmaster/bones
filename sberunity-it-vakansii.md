# SberUnity: ИТ-стартапы и вакансии под профиль CTO / Head of Engineering

Источник: карточки стартапов с SberUnity (этап развития). Профиль: ~18 лет инженерии, ~8 лет CTO/HoE, продуктовые платформы, AI-SDLC, PHP/Laravel + современный фронт, SQL/Redis/очереди/K8s.

## Короткий вывод

Из списка почти все компании с тегами GenAI / AI/ML / SaaS / NLP — ИТ. Открытых вакансий уровня CTO / Head of Engineering / tech lead у проверенных имён на Хабр Карьере, HireSeeker и публичном поиске нет. На этапе развития роль техлида обычно у фаундера; набор идёт через холодный аутрич и SberUnity-профиль компании.

Единственная найденная публичная вакансия у имени из списка (Entera / entera.pro) — менеджер по внедрению и обучение, уровень и смысл далеко от CTO.

## Фильтр ИТ

По тегам из карточек: ~400 из ~430 — ИТ (есть SaaS, AI/ML, GenAI, Data, IoT и т.п.). Жёстко не-ИТ (хим, материалы, renewable без софта) — меньшинство.

Ядро под профиль (GenAI + SaaS + AI/ML, часто No Code / NLP):

| Компания | Теги | Заметка |
|---|---|---|
| OUTSEE | AI/ML, SaaS, GenAI, NLP, CV | Высокий скоринг по тегам |
| OPSAI Studio | GenAI, AI/ML, SaaS, NLP, No Code | Агентская / no-code платформа |
| Metabot (карточка SberUnity) | AI/ML, GenAI, SaaS, NLP, No Code | Не путать с старым metabot.ru |
| TenderNet / ТендерИМ | SaaS, AI/ML, NLP, GenAI | Тендеры + GenAI |
| TMS | Data, GenAI, AI/ML, SaaS, NLP | B2B SaaS |
| Steppo, Sales Agent, Noya AI | GenAI + speech + SaaS | Голосовые / sales-агенты |
| Платформа Сэндбоксер | AI/ML, GenAI, NLP… | Enterprise AI-агенты, Москва, ~20 чел. |
| Оркестра, Лия, Айва, Аихаб, Агентек, LABRICA | GenAI + SaaS | Агенты / NLP / no-code |
| Fair Lab, CTRLDOC, Lumio, Orlime AI | GenAI + SaaS | Документы / AI-платформы |
| ZapuskAI, Chatix, FinDock, FIBRA AI | GenAI + SaaS / No Code | Продуктовые AI-SaaS |
| Entera | CV, NLP, Big Data, SaaS | DocAI, зрелее многих; entera.pro |
| MentorAI, Jhelper, RAIS, DigDevel, Whisperer | GenAI / AI + SaaS | Меньше сигналов зрелости |
| EL CRM, ComfortMDM, Taipy | SaaS / GenAI | B2B софт |

Полный ранжированный список (~400) сохранён локально в среде агента: `/tmp/sberunity_it.json` (score, name, tags).

## Проверка вакансий (публичные источники)

Проверено по именам топа (поиск + Хабр Карьера + выборка работодателей):

| Компания | Результат |
|---|---|
| Сэндбоксер (Sandboxer) | Хабр Карьера: компания есть, **вакансий 0**. Стек Python/React, AI-агенты для enterprise — по смыслу близок к AI-SDLC, набор закрыт |
| Chatix | HireSeeker: **0 открытых**; была архивная support-роль |
| ZapuskAI / Запускай | Хабр: **вакансий нет** |
| Entera (entera.pro) | hh: есть **внедрение / обучение**, не CTO и не engineering leadership |
| Остальные топ GenAI/SaaS из таблицы | Публичных CTO / HoE / «руководитель разработки» по имени компании не найдено |

Ограничение: API hh.ru из среды отдаёт 403, часть по работодателям — через веб-поиск и карьерные страницы. Часть стартапов нанимает только через Telegram / личные контакты / форму на SberUnity.

## Кому писать вхолодную (приоритет)

По совпадению с профилем (продукт + GenAI/SaaS + платформа, а не разовый CV-пет-проект):

1. **Сэндбоксер** — AI-агенты и платформа для enterprise, без VC, рост с выручки; вакансий нет → письмо фаундеру / через [career.habr.com/companies/sandboxer](https://career.habr.com/companies/sandboxer).
2. **Entera** — зрелый DocAI SaaS; следить за engineering-ролями на [spb.hh.ru/employer/3615039](https://spb.hh.ru/employer/3615039) и сайте entera.pro.
3. **Агентек, LABRICA, OPSAI Studio, Metabot (SberUnity), CTRLDOC, Fair Lab, Orlime AI, Noya AI, ZapuskAI, Chatix** — карточки SberUnity + сайт/Telegram основателей.
4. **TenderNet / ТендерИМ, TMS, Sales Agent, Steppo** — B2B процессы, где опыт платформ и KTLO/SLO полезен.

Шаблон касания: 5–7 предложений — кто ты, какой этап компаний ты закрывал (CTO), что можешь дать на growth (команда, AI-SDLC, платформа, стабильность продa), ссылка на LinkedIn / резюме. Без просьбы «посмотрите вакансии», если их нет: предложить созвон на 20 минут.

## Что не гнаться

Карточки с Chemical / New Materials / Renewable / Additive без сильного софт-ядра — мимо профиля. Gamification / AR/VR / Robotics без SaaS — слабый матч, если нет явного product engineering leadership.

## Практический следующий шаг

1. Взять 10–15 имён из приоритета выше.
2. Найти фаундера / CTO на SberUnity и LinkedIn.
3. Отправить короткое письмо; параллельно подписаться на Хабр/hh по Entera и Сэндбоксер.
4. Параллельно рынок вне списка: открытые CTO/HoE с PHP/Laravel и AI-SDLC встречаются чаще у зрелых продуктовых компаний, чем у growth-стартапов SberUnity.

Дата проверки: 7 декабря 2026 (Asia/Tomsk).
