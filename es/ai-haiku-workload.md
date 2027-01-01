---
layout: article
title: "Una tarea para la IA: escribir haikus"
date: 2027-01-01
lang: es
locale: es
language_name: Español
translation_key: ai-haiku-workload
permalink: /es/journal/ai-haiku-workload/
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

Hasta ahora he usado mi cuenta de ChatGPT sobre todo para que me ayude a crear cosas. Aplicaciones, infraestructura, servicios. También he montado entornos de ejecución para agentes de IA y en más de una ocasión he dejado experimentos en marcha durante meses ([Ax3l v3.x](https://ax3l.osoyalce.com/ver3.x/) y [Ax3l v5.x](https://ax3l.osoyalce.com/)). En esos casos tenía un presupuesto de tokens ilimitado porque todo funcionaba con un modelo pequeño que ejecutaba en local, [Qwen 3.5 9B](https://huggingface.co/Qwen/Qwen3.5-9B)). Qwen 3.5 es un poni pequeño y resistente. A su lado, Astra 6.3 parece un cohete rumbo a Marte.

Tengo una suscripción a ChatGPT Pro y quería probar, con cuidado y en condiciones controladas, qué tal funcionaba ChatGPT como motor de inferencia para mis tareas de IA. Así que monté esto.

![Desde mi equipo, Haiku obtiene titulares por RSS y envía las solicitudes de inferencia directamente a la API Responses de OpenAI. Un servicio en K3s registra el consumo en Galera.](/images/2027-01-01-openai-inference-call.png)

OpenAI exige que registres tu aplicación de código abierto si usa su backend. Con esta arquitectura cumplo las condiciones del servicio y a la vez llevo un registro local del consumo. Así se ve cuando lo ejecuto desde la línea de comandos.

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

*Rusia y Ucrania intercambian más prisioneros. La tregua de Año Nuevo se mantiene pese a las denuncias de incumplimiento.*

> Luz de Año Nuevo<br>
> Una mano quita la escarcha del cristal<br>
> Una madre devuelve el saludo

![El panel de Bear & Moose AI muestra 501 tokens en tres llamadas de Haiku en 24 horas. La cuenta ha consumido el 17 % de su cuota de OpenAI.](/images/2027-01-01-inference-usage.png)

¡Qué pasada! ¿A que sí? 🧾
