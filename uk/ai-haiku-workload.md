---
layout: article
title: "Завдання для ШІ: писати хайку"
date: 2027-01-01
lang: uk
locale: uk
language_name: Українська
translation_key: ai-haiku-workload
permalink: /uk/journal/ai-haiku-workload/
category: journal
tags:
  - Blog
  - Infrastructure
  - Cloud
  - IT Ops
  - AI Skills
  - Astra 6.3
  - OpenAI
---

Досі я заходив у свій обліковий запис ChatGPT здебільшого тоді, коли мені потрібна була допомога зі створенням застосунків, інфраструктури чи сервісів. Я також створював середовища для роботи ШІ-агентів і вже не раз проводив експерименти, що тривали місяцями ([Ax3l v3.x](https://ax3l.osoyalce.com/ver3.x/) та [Ax3l v5.x](https://ax3l.osoyalce.com/)). Тоді бюджет токенів був необмежений, бо все працювало на невеликій локальній моделі [Qwen 3.5 9B](https://huggingface.co/Qwen/Qwen3.5-9B)). Qwen 3.5 — витривалий маленький поні. Поруч із ним Astra 6.3 — наче ракета, що летить на Марс.

Я маю підписку на ChatGPT Pro й хотів спробувати використовувати ChatGPT як рушій інференсу для своїх ШІ-застосунків. Вирішив почати обережно, у контрольованих умовах. Тож ось що я побудував.

![Haiku на моєму комп’ютері отримує заголовки новин через RSS і надсилає запити на інференс безпосередньо до OpenAI Responses API. Сервіс у K3s веде облік використаних токенів у Galera.](/images/2027-01-01-openai-inference-call.png)

OpenAI вимагає реєструвати застосунки з відкритим кодом, які використовують її серверну інфраструктуру. Така архітектура дає мені змогу дотримуватися умов користування сервісом і водночас вести локальний облік. Ось приклад запуску з командного рядка.

```
dan@sally:/opt/prod/haiku/bin$ ./haiku
BBC World · 2026-12-31 20:15 UTC
Russia and Ukraine exchange more prisoners as new year ceasefire holds despite claims of violations
https://www.bbc.co.uk/news/articles/ckz66dxqwvqyo?at_medium=RSS&at_campaign=rss

New Year’s morning light
A hand clears the frosted glass
A mother waves back

Haiku · gpt-6.3-astra · c7493200-5db7-4e4a-99a9-4018dde4171b
Tokens · 70 in + 97 out = 167 total (0 cached, 73 reasoning)
Timing · 3887 ms to first text · 4014 ms total
dan@sally:/opt/prod/haiku/bin$
```

*Росія та Україна обмінялися ще однією групою полонених. Попри повідомлення про порушення, новорічне перемир’я триває.*

> Світло новорічного ранку<br>
> Рука стирає іній зі скла<br>
> Мати махає у відповідь

![Панель Bear & Moose AI показує, що за 24 години Haiku витратив 501 токен на три запити. Використано 17 % ліміту облікового запису OpenAI.](/images/2027-01-01-inference-usage.png)

Круто, еге ж? 🧾
