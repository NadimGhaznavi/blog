---
layout: single
author_profile: true
title: "Життєвий цикл розробки ПЗ на повній швидкості"
date: 2026-12-18
lang: uk
locale: uk
language_name: Українська
translation_key: high-speed-sdlc
permalink: /uk/journal/high-speed-sdlc/
category: journal
tags:
  - Blog
  - AI SDLC
  - SDLC
---

На початку листопада 2026 року [Google змінив підхід до вибору назв для нових версій своїх моделей](https://dev.to/evgenii_zinner/why-did-google-swap-version-numbers-for-the-periodic-table-gemini-4-hydrogen-neon-and-carbon-4gfa). Раптом моделі стали називатися Argon, Carbon, Neon і Hydrogen. Певно, у Google прознали, над чим я працюю, і поцупили мою ідею ;) Я ж той список вичерпав ще бозна-коли.

Чесно кажучи, я й не думав, що буде так непросто вигадувати все нові й нові теми для назв. Зараз я перебираю геологічні терміни ([Slate](https://github.com/NadimGhaznavi/bmforge/releases/tag/v0.27.0), [Talus](https://github.com/NadimGhaznavi/bmsmtp/releases/tag/v0.2.0), [Uplift](https://github.com/NadimGhaznavi/ax3l/releases/tag/v5.2.5)).

Я часто випускаю нові версії. [За останні 60 днів у мене вийшло 334 релізи у 20 проєктах](/uk/journal/high-speed-recent-releases/). Працюю на повній швидкості, надзвичайно продуктивно й багато встигаю. Уже близько 35 років я створюю, оновлюю, підтримую й оптимізую ІТ-середовища. А віднедавна до мого робочого процесу долучився й ШІ.

За яке б технічне завдання я тепер не взявся, у мене за плечима наче реактивний ранець.

![Кількість релізів за місяцями](/images/2026-12-18-releases-per-month.png)

Цей графік не дає й приблизного уявлення про все, над чим я працював.

ШІ добре пише код і так само добре дає собі раду з інфраструктурою. Я понад два десятиліття працюю в корпоративному ІТ, переважно з Linux, тож дуже, дуже добре уявляю, якою має бути якісна ІТ-інфраструктура. ШІ взяв на себе роль фахівця з розгортання й менш ніж за годину розгорнув для мене FreeIPA, кластер K3s і кластер баз даних.

Та це ще не означає, що все готове до роботи. Наприклад, я витратив майже вісім годин, щоб встановити й налаштувати контейнер для перегляду вмісту мого приватного репозиторію образів для K3s. Спершу мені довелося, зокрема, визначити правила роботи з обліковими даними. Підготовчої роботи тут чимало.

Я створив [BMForge](https://bmforge.osoyalce.com), щоб узгодити те, як ШІ виконує роботу, з моїм баченням того, як має працювати підприємство. BMForge перетворює мої власні стандарти на навички ШІ, які я впроваджую в усіх своїх проєктах. Так я маю єдиний підхід і до написання програмного забезпечення, і до його розгортання у своєму середовищі.

Працюючи над новими проєктами, я постійно оновлюю й удосконалюю BMForge. Я веду облік версій навичок і позначаю кожну версію тегом. Так утворюється безперервний цикл, і з кожним обертом усе виходить дедалі краще. А про те, наскільки швидше, годі й казати.

| Елемент | Репозиторій | Тег Git | Назва релізу |
|---|---|---|---|
| Актиній | bmforge | [v0.17.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.17.1) | Actinium |
| Америцій | devlog | [v0.11.0](https://github.com/NadimGhaznavi/devlog/tree/v0.11.0) | Americium |
| Стибій | bmforge | [v0.12.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.2) | Antimony |
| Аргон | hydra_router | [v0.12.10](https://github.com/NadimGhaznavi/hydra_router/tree/v0.12.10) | Argon |
| Аргон | bmforge | [v0.6.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.6.0) | Argon |
| Арсен | devlog | [v0.4.0](https://github.com/NadimGhaznavi/devlog/tree/v0.4.0) | Arsenic |
| Астат | bmforge | [v0.16.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.16.0) | Astatine |
| Барій | bmforge | [v0.13.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.13.0) | Barium |
| Берклій | bmforge | [v0.18.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.18.0) | Berkelium |
| Берилій | r3el | [v6.11.0](https://github.com/NadimGhaznavi/r3el/tree/v6.11.0) | Beryllium |
| Бісмут | snake-web-code | [v5.0.3](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.3) | Bismuth |
| Борій | bmforge | [v0.21.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.0) | Bohrium |
| Бор | bmforge | [v0.3.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.3.0) | Boron |
| Бром | devlog | [v0.4.2](https://github.com/NadimGhaznavi/devlog/tree/v0.4.2) | Bromine |
| Кадмій | bmforge | [v0.12.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.0) | Cadmium |
| Цезій | devlog | [v0.8.0](https://github.com/NadimGhaznavi/devlog/tree/v0.8.0) | Caesium |
| Кальцій | bmforge | [v0.8.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.8.0) | Calcium |
| Каліфорній | NadimGhaznavi | [v0.1.2](https://github.com/NadimGhaznavi/NadimGhaznavi/tree/v0.1.2) | Californium |
| Карбон | cmdb | [v1.6.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.6.0) | Carbon |
| Церій | r3el | [v6.11.1](https://github.com/NadimGhaznavi/r3el/tree/v6.11.1) | Cerium |
| Хлор | bmforge | [v0.5.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.5.0) | Chlorine |
| Хром | devlog | [v0.2.1](https://github.com/NadimGhaznavi/devlog/tree/v0.2.1) | Chromium |
| Кобальт | devlog | [v0.3.1](https://github.com/NadimGhaznavi/devlog/tree/v0.3.1) | Cobalt |
| Коперницій | mycount | [v3.1.0](https://github.com/NadimGhaznavi/mycount/tree/v3.1.0) | Copernicium |
| Купрум | bmforge | [v0.10.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.10.0) | Copper |
| Кюрій | devlog | [v0.11.1](https://github.com/NadimGhaznavi/devlog/tree/v0.11.1) | Curium |
| Дармштадтій | bmforge | [v0.21.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.2) | Darmstadtium |
| Дубній | bmcyber | [v0.2.0](https://github.com/NadimGhaznavi/bmcyber/tree/v0.2.0) | Dubnium |
| Диспрозій | disk-ha | [v2.4.1](https://github.com/NadimGhaznavi/disk-ha/tree/v2.4.1) | Dysprosium |
| Ейнштейній | devlog | [v0.12.0](https://github.com/NadimGhaznavi/devlog/tree/v0.12.0) | Einsteinium |
| Ербій | bmdynip | [v2.3.1](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.1) | Erbium |
| Європій | devlog | [v0.10.0](https://github.com/NadimGhaznavi/devlog/tree/v0.10.0) | Europium |
| Фермій | bmforge | [v0.19.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.19.0) | Fermium |
| Флеровій | mycount | [v3.1.2](https://github.com/NadimGhaznavi/mycount/tree/v3.1.2) | Flerovium |
| Флуор | cmdb | [v1.8.1](https://github.com/NadimGhaznavi/cmdb/tree/v1.8.1) | Fluorine |
| Францій | devlog | [v0.10.7](https://github.com/NadimGhaznavi/devlog/tree/v0.10.7) | Francium |
| Гадоліній | mycount | [v2.8.0](https://github.com/NadimGhaznavi/mycount/tree/v2.8.0) | Gadolinium |
| Галій | devlog | [v0.3.4](https://github.com/NadimGhaznavi/devlog/tree/v0.3.4) | Gallium |
| Германій | bmforge | [v0.11.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.11.0) | Germanium |
| Аурум | bmdynip | [v2.3.2](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.2) | Gold |
| Гафній | devlog | [v0.10.1](https://github.com/NadimGhaznavi/devlog/tree/v0.10.1) | Hafnium |
| Гасій | bmcyber | [v0.3.1](https://github.com/NadimGhaznavi/bmcyber/tree/v0.3.1) | Hassium |
| Гелій | bmgeoip | [v1.4.0](https://github.com/NadimGhaznavi/bmgeoip/tree/v1.4.0) | Helium |
| Гольмій | bmgeoip | [v1.4.1](https://github.com/NadimGhaznavi/bmgeoip/tree/v1.4.1) | Holmium |
| Гідроген | bmdynip | [v2.3.0](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.0) | Hydrogen |
| Індій | devlog | [v0.7.0](https://github.com/NadimGhaznavi/devlog/tree/v0.7.0) | Indium |
| Йод | cmdb | [v1.11.1](https://github.com/NadimGhaznavi/cmdb/tree/v1.11.1) | Iodine |
| Іридій | mycount | [v2.9.1](https://github.com/NadimGhaznavi/mycount/tree/v2.9.1) | Iridium |
| Ферум | devlog | [v0.3.0](https://github.com/NadimGhaznavi/devlog/tree/v0.3.0) | Iron |
| Криптон | devlog | [v0.4.3](https://github.com/NadimGhaznavi/devlog/tree/v0.4.3) | Krypton |
| Лантан | bmforge | [v0.14.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.14.0) | Lanthanum |
| Лоуренсій | devlog | [v0.12.1](https://github.com/NadimGhaznavi/devlog/tree/v0.12.1) | Lawrencium |
| Плюмбум | snake-web-code | [v5.0.2](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.2) | Lead |
| Літій | disk-ha | [v2.4.0](https://github.com/NadimGhaznavi/disk-ha/tree/v2.4.0) | Lithium |
| Ліверморій | bmforge | [v0.22.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.22.2) | Livermorium |
| Лютецій | mycount | [v2.8.1](https://github.com/NadimGhaznavi/mycount/tree/v2.8.1) | Lutetium |
| Магній | cmdb | [v1.10.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.10.0) | Magnesium |
| Манган | cmdb | [v1.11.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.11.0) | Manganese |
| Майтнерій | bmforge | [v0.21.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.1) | Meitnerium |
| Менделевій | bmforge | [v0.19.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.19.1) | Mendelevium |
| Меркурій | snake-web-code | [v5.0.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.0) | Mercury |
| Молібден | devlog | [v0.5.5](https://github.com/NadimGhaznavi/devlog/tree/v0.5.5) | Molybdenum |
| Московій | bmforge | [v0.22.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.22.0) | Moscovium |
| Неодим | devlog | [v0.9.1](https://github.com/NadimGhaznavi/devlog/tree/v0.9.1) | Neodymium |
| Неон | mycount | [v2.6.1](https://github.com/NadimGhaznavi/mycount/tree/v2.6.1) | Neon |
| Нептуній | devlog | [v0.10.9](https://github.com/NadimGhaznavi/devlog/tree/v0.10.9) | Neptunium |
| Нікель | devlog | [v0.3.2](https://github.com/NadimGhaznavi/devlog/tree/v0.3.2) | Nickel |
| Ніхоній | mycount | [v3.1.1](https://github.com/NadimGhaznavi/mycount/tree/v3.1.1) | Nihonium |
| Ніобій | devlog | [v0.5.4](https://github.com/NadimGhaznavi/devlog/tree/v0.5.4) | Niobium |
| Нітроген | cmdb | [v1.7.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.7.0) | Nitrogen |
| Нобелій | bmcyber | [v0.1.0](https://github.com/NadimGhaznavi/bmcyber/tree/v0.1.0) | Nobelium |
| Оганесон | devlog | [v0.13.0](https://github.com/NadimGhaznavi/devlog/tree/v0.13.0) | Oganesson |
| Осмій | NadimGhaznavi | [v0.1.1](https://github.com/NadimGhaznavi/NadimGhaznavi/tree/v0.1.1) | Osmium |
| Оксиген | cmdb | [v1.8.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.8.0) | Oxygen |
| Паладій | devlog | [v0.6.0](https://github.com/NadimGhaznavi/devlog/tree/v0.6.0) | Palladium |
| Фосфор | bmforge | [v0.4.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.4.1) | Phosphorus |
| Платина | r3el | [v6.12.0](https://github.com/NadimGhaznavi/r3el/tree/v6.12.0) | Platinum |
| Плутоній | devlog | [v0.10.10](https://github.com/NadimGhaznavi/devlog/tree/v0.10.10) | Plutonium |
| Полоній | devlog | [v0.10.3](https://github.com/NadimGhaznavi/devlog/tree/v0.10.3) | Polonium |
| Калій | bmforge | [v0.7.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.7.0) | Potassium |
| Празеодим | devlog | [v0.9.0](https://github.com/NadimGhaznavi/devlog/tree/v0.9.0) | Praseodymium |
| Прометій | devlog | [v0.9.2](https://github.com/NadimGhaznavi/devlog/tree/v0.9.2) | Promethium |
| Протактиній | snake-web-code | [v5.0.5](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.5) | Protactinium |
| Радій | devlog | [v0.10.8](https://github.com/NadimGhaznavi/devlog/tree/v0.10.8) | Radium |
| Радон | devlog | [v0.10.6](https://github.com/NadimGhaznavi/devlog/tree/v0.10.6) | Radon |
| Реній | NadimGhaznavi | [v0.1.0](https://github.com/NadimGhaznavi/NadimGhaznavi/tree/v0.1.0) | Rhenium |
| Родій | bmforge | [v0.11.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.11.1) | Rhodium |
| Рентгеній | mycount | [v3.0.0](https://github.com/NadimGhaznavi/mycount/tree/v3.0.0) | Roentgenium |
| Рубідій | devlog | [v0.4.4](https://github.com/NadimGhaznavi/devlog/tree/v0.4.4) | Rubidium |
| Рутеній | devlog | [v0.5.7](https://github.com/NadimGhaznavi/devlog/tree/v0.5.7) | Ruthenium |
| Резерфордій | bmforge | [v0.20.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.20.0) | Rutherfordium |
| Самарій | devlog | [v0.9.3](https://github.com/NadimGhaznavi/devlog/tree/v0.9.3) | Samarium |
| Скандій | bmforge | [v0.8.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.8.2) | Scandium |
| Сиборгій | bmcyber | [v0.3.0](https://github.com/NadimGhaznavi/bmcyber/tree/v0.3.0) | Seaborgium |
| Селен | devlog | [v0.4.1](https://github.com/NadimGhaznavi/devlog/tree/v0.4.1) | Selenium |
| Силіцій | bmforge | [v0.4.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.4.0) | Silicon |
| Аргентум | mycount | [v2.7.0](https://github.com/NadimGhaznavi/mycount/tree/v2.7.0) | Silver |
| Натрій | cmdb | [v1.9.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.9.0) | Sodium |
| Стронцій | devlog | [v0.5.0](https://github.com/NadimGhaznavi/devlog/tree/v0.5.0) | Strontium |
| Сульфур | snake-web-code | [v4.4.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v4.4.0) | Sulfur |
| Тантал | bmforge | [v0.15.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.15.0) | Tantalum |
| Імовірно, Технецій | devlog | [v0.5.6](https://github.com/NadimGhaznavi/devlog/tree/v0.5.6) | Technelium |
| Телур | bmforge | [v0.12.3](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.3) | Tellurium |
| Теннессин | mycount | [v3.2.0](https://github.com/NadimGhaznavi/mycount/tree/v3.2.0) | Tennessine |
| Тербій | bmforge | [v0.14.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.14.1) | Terbium |
| Талій | snake-web-code | [v5.0.1](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.1) | Thallium |
| Торій | snake-web-code | [v5.0.4](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.4) | Thorium |
| Тулій | bmca | [v1.0.1](https://github.com/NadimGhaznavi/bmca/tree/v1.0.1) | Thulium |
| Тулій | ax3l | [v3.1.2](https://github.com/NadimGhaznavi/ax3l/tree/v3.1.2) | Thulium |
| Станум | bmforge | [v0.12.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.1) | Tin |
| Титан | bmforge | [v0.9.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.9.0) | Titanium |
| Вольфрам | mycount | [v2.9.0](https://github.com/NadimGhaznavi/mycount/tree/v2.9.0) | Tungsten |
| Уран | snake-web-code | [v5.1.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.1.0) | Uranium |
| Ванадій | devlog | [v0.2.0](https://github.com/NadimGhaznavi/devlog/tree/v0.2.0) | Vanadium |
| Ксенон | devlog | [v0.7.1](https://github.com/NadimGhaznavi/devlog/tree/v0.7.1) | Xenon |
| Ітербій | r3el | [v0.11.2](https://github.com/NadimGhaznavi/r3el/tree/v0.11.2) | Ytterbium |
| Ітрій | devlog | [v0.5.1](https://github.com/NadimGhaznavi/devlog/tree/v0.5.1) | Yttrium |
| Цинк | bmforge | [v0.10.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.10.1) | Zinc |
| Цирконій | devlog | [v0.5.3](https://github.com/NadimGhaznavi/devlog/tree/v0.5.3) | Zirconium |
