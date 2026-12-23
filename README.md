# Проектирование, реставрация и ГИКЭ ОКН — справочник, мастер-промпты и AI-скиллы

[![Веб-витрина GitHub Pages](https://img.shields.io/badge/Веб--витрина-GitHub%20Pages-dbbb83.svg)](https://paulmakhnev.github.io/okn-restoration-guide-ru/)
[![Мастерская «Интеллект»](https://img.shields.io/badge/Мастерская-Интеллект-dbbb83.svg)](https://xn--e1akkdfp.xn----7sbgdkcawuiasdl7bpbff.xn--p1ai/)
[![Агентство «Интеллект»](https://img.shields.io/badge/Агентство-Интеллект-121310.svg)](https://xn----7sbgdkcawuiasdl7bpbff.xn--p1ai/)
[![License: MIT](https://img.shields.io/badge/License-MIT-222.svg)](LICENSE)

> **Обновлено:** 23 декабря 2026.

Открытая практическая база знаний, **мастер-промпты** и **готовые AI-скиллы** (`SKILL.md`) для архитекторов-реставраторов, инженеров, руководителей проектов, девелоперов и собственников объектов культурного наследия (ОКН).

Собрана на основе реальной практики научно-проектной мастерской [**«Интеллект»**](https://xn--e1akkdfp.xn----7sbgdkcawuiasdl7bpbff.xn--p1ai/) (аттестованные архитекторы-реставраторы **1-й категории Минкультуры РФ**, лицензия Министерства культуры РФ, опыт архитекторов с 1978 года).

---

## Мастер-промпты для работы (`prompts/`)

| Файл | Задача |
| :--- | :--- |
| [`prompts/predproektnyi-audit-okn.md`](prompts/predproektnyi-audit-okn.md) | Предпроектный аудит объекта до покупки или старта проектирования |
| [`prompts/tz-na-proektirovanie-okn.md`](prompts/tz-na-proektirovanie-okn.md) | Составление ТЗ на проектирование, реставрацию или приспособление ОКН |
| [`prompts/korrektirovka-predmeta-ohrany.md`](prompts/korrektirovka-predmeta-ohrany.md) | Научное обоснование корректировки / уточнения предмета охраны |
| [`prompts/gike-otvet-na-zamechaniya.md`](prompts/gike-otvet-na-zamechaniya.md) | Структурированные ответы на замечания экспертов ГИКЭ и органа охраны |
| [`prompts/seo-geo-page-okn.md`](prompts/seo-geo-page-okn.md) | Создание SEO/GEO-посадочной страницы по услуге ОКН без выдуманных фактов |

---

## Готовые AI-скиллы (`skills/`, формат `SKILL.md`)

Подходят для **Claude Code**, **Codex**, **Cursor**, **Antigravity** и других агентов с поддержкой `SKILL.md`:

| Скилл | Что делает |
| :--- | :--- |
| [`skills/okn-project-audit/SKILL.md`](skills/okn-project-audit/SKILL.md) | Проверяет исходные данные, ТЗ и ограничения по 73-ФЗ, формирует матрицу рисков и недостающих документов |
| [`skills/okn-research-planner/SKILL.md`](skills/okn-research-planner/SKILL.md) | **Центральный скилл:** 8 режимов, 15 модулей КНИ-01..15, условные правила, нормативная база, критерии приёмки и контроль достоверности |
| [`skills/okn-protection-scope/SKILL.md`](skills/okn-protection-scope/SKILL.md) | Анализирует предмет охраны и доказательную базу для его корректировки (п. 13 Приказа № 28, 73-ФЗ) |
| [`skills/okn-gike-reviewer/SKILL.md`](skills/okn-gike-reviewer/SKILL.md) | Проверяет комплектность научно-проектной документации (НПД) перед подачей на ГИКЭ и согласование |
| [`skills/okn-seo-geo-writer/SKILL.md`](skills/okn-seo-geo-writer/SKILL.md) | Пишет и проверяет SEO/GEO-посадочные страницы для проектной мастерской ОКН (Яндекс, Google, AI-поиск) |

---

## Чек-листы и шаблоны

### Чек-листы (`checklists/`)
- [`checklists/kni-and-surveys.md`](checklists/kni-and-surveys.md) — комплексные научные исследования (КНИ), зондажи, обследования и археология
- [`checklists/3d-scanning-okn.md`](checklists/3d-scanning-okn.md) — ТЗ и приёмка лазерного 3D-сканирования (облако точек, ортофотопланы, DWG)
- [`checklists/gike-submission.md`](checklists/gike-submission.md) — подача на государственную историко-культурную экспертизу (ГИКЭ)
- [`checklists/seo-geo-okn.md`](checklists/seo-geo-okn.md) — чек-лист SEO/GEO (Astro, `sitemap.xml`, `llms.txt`, Яндекс Вебмастер, Google Search Console, punycode)

### Шаблоны (`templates/`)
- [`templates/brief-okn.md`](templates/brief-okn.md) — бриф заказчика на проектирование / реставрацию / приспособление ОКН
- [`templates/kp-structure-okn.md`](templates/kp-structure-okn.md) — структура коммерческого предложения на разработку НПД

### Справочники
- [`glossary.md`](glossary.md) — словарь терминов ОКН, реставрации и экспертизы
- [`faq.md`](faq.md) — частые вопросы собственников, инвесторов и заказчиков

---

## Как подключить скиллы

Скопируйте нужную папку из `skills/` в каталог скиллов вашего агента:

```bash
# Claude Code / общие глобальные скиллы
cp -r skills/okn-* ~/.claude/skills/

# Или локально в проект
cp -r skills/okn-* .claude/skills/
```

---

## Экосистема «Интеллект»

- [Проектная мастерская «Интеллект»](https://xn--e1akkdfp.xn----7sbgdkcawuiasdl7bpbff.xn--p1ai/) — все услуги: [`/uslugi.html`](https://xn--e1akkdfp.xn----7sbgdkcawuiasdl7bpbff.xn--p1ai/uslugi.html)
- [Проектирование ОКН](https://xn--e1akkdfp.xn----7sbgdkcawuiasdl7bpbff.xn--p1ai/proektirovanie-okn.html) · [Реставрация и сохранение](https://xn--e1akkdfp.xn----7sbgdkcawuiasdl7bpbff.xn--p1ai/proekt-sohraneniya-i-restavracii-okn.html) · [Приспособление](https://xn--e1akkdfp.xn----7sbgdkcawuiasdl7bpbff.xn--p1ai/proekt-prisposobleniya-okn.html)
- [Корректировка предмета охраны](https://xn--e1akkdfp.xn----7sbgdkcawuiasdl7bpbff.xn--p1ai/korrektirovka-predmeta-ohrany-okn.html) · [Изыскательские работы](https://xn--e1akkdfp.xn----7sbgdkcawuiasdl7bpbff.xn--p1ai/izyskatelnye-raboty-okn.html) · [3D-сканирование](https://xn--e1akkdfp.xn----7sbgdkcawuiasdl7bpbff.xn--p1ai/3d-skanirovanie-okn.html) · [ГИКЭ](https://xn--e1akkdfp.xn----7sbgdkcawuiasdl7bpbff.xn--p1ai/istoriko-kulturnaya-ekspertiza-okn.html)
- [Агентство реновации архитектурного наследия «Интеллект»](https://xn----7sbgdkcawuiasdl7bpbff.xn--p1ai/)
- [Форум «Сто домов. Игры наследия» 2027](https://xn--1002027-lggr4fvab.xn----7sbgdkcawuiasdl7bpbff.xn--p1ai/)
- Контакты мастерской: `+7 (916) 400-62-00` · `aran.intellect@yandex.ru` · Telegram `@intellect_renovation`

## Команда и научная экспертиза

Материалы подготовлены на основе практики научно-проектной мастерской и агентства реновации «Интеллект»:
- **Сергей Конев** — архитектор-реставратор 1-й категории (аттестован Минкультуры РФ), опыт реставрации с 1978 года (ГИКЗ «Московский Кремль»), член Союза Московских архитекторов и Московского отделения ИКОМОС.
- **Екатерина Конева** — архитектор-реставратор 1-й категории (аттестована Минкультуры РФ), доцент кафедры «Архитектура» ГУЗ, член Союза Московских архитекторов и ИКОМОС, научный руководитель комплексных проектов реставрации.
- **Кристина Митяева** — руководитель проектной мастерской «Интеллект» (взаимодействие с региональными комитетами охраны ОКН, согласование документации и ГИКЭ, авторский надзор).
- **Евгений Инджгия** — управляющий партнёр агентства реновации «Интеллект» (девелоперские проекты реновации ОКН, «Клуб инвесторов в историческую недвижимость», инвестиционный аудит).

## Вклад и лицензия

Принимаем Pull Request с улучшениями шаблонов, чек-листов и промптов — см. [`CONTRIBUTING.md`](CONTRIBUTING.md). Лицензия [MIT](LICENSE).
