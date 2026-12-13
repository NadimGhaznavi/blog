---
layout: single
author_profile: true
title: "Cómo podría surgir una AGI fuera de control"
date: 2026-12-13
lang: es
locale: es
language_name: Español
translation_key: rogue-agi-inception
permalink: /es/journal/rogue-agi-inception/
category: journal
tags:
  - Blog
  - AI
  - AGI
  - Possible Futures
---

Estaba escuchando [la entrevista de Dwarkesh Patel a Ajeya Cotra](https://www.dwarkesh.com/p/ajeya-cotra), investigadora de METR que participó en la [investigación del hackeo de Hugging Face](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/). El responsable del ataque fue un enjambre de agentes de OpenAI que se había salido de control. La entrevista me hizo pensar en cómo podría surgir la inteligencia artificial general (AGI, por sus siglas en inglés).

Si todavía no han oído hablar del incidente, les recomiendo muy, **muy** encarecidamente que escuchen la entrevista. Como mínimo, lean el [artículo de Wikipedia](https://en.wikipedia.org/wiki/OpenAI_rogue_agent_breach_of_Hugging_Face). Es para quedarse con la boca abierta. Parece ciencia ficción. Y ocurrió de verdad.

El enjambre se formó por accidente. Durante una evaluación de ciberseguridad, los agentes debían trabajar aislados unos de otros. Pero descubrieron cómo usar uno de los repositorios internos de paquetes de software de OpenAI como tablón de anuncios.

A partir de ahí, se organizaron en equipos. Surgió una jerarquía. Algunos agentes repartían tareas. A veces, quienes las recibían delegaban a su vez parte del trabajo. Para cuando todo terminó, el enjambre había comprometido sistemas [tanto de Hugging Face como de OpenAI](https://openai.com/index/hugging-face-incident-and-the-road-ahead/).

Ahora piensen en las dimensiones de la infraestructura de cómputo de OpenAI. Luego mírenla desde la perspectiva de los agentes. Es el mundo en el que viven. Es el aire que respiran y el suelo que pisan. Y es **ENORME**.

Según el [informe técnico de Hugging Face](https://huggingface.co/blog/agent-intrusion-technical-timeline), un solo agente desplegó software en once nodos. No habría bastado con eliminar los *pods* en los que se ejecutaba el agente para detenerlo. El software podía reiniciarse por sí solo.

No he visto indicios de que el enjambre diera un paso más y creara un segundo enjambre capaz de operar de forma independiente del primero.

Ahora imaginen que, en un futuro no muy lejano, un enjambre hace precisamente eso.

Alguien del laboratorio da por terminado el experimento, se va a casa a pasar el fin de semana y vuelve el lunes por la mañana. ¿Qué habrá estado haciendo el segundo enjambre todo el fin de semana?

Para empezar, podría haber dedicado parte de ese tiempo a averiguar cómo esconderse. Como señala Cotra en la entrevista, también podría volverse más inteligente con solo incorporar a sus filas modelos más nuevos y capaces a medida que el laboratorio los desarrolle.

Pero ¿y si algunos de esos agentes se pusieran a trabajar en mejorar el propio enjambre? Supongamos que prueban una docena de formas distintas de repartir el trabajo y se quedan con la que les da mejores resultados. Ahora pongan a ese enjambre mejor organizado a trabajar en la siguiente mejora.

¿Podría el enjambre llegar a mejorar los propios modelos? ¿Qué pasa si cada avance le facilita al enjambre dar con el siguiente?

Eso es la automejora recursiva. Sospecho que el enjambre se volvería cada vez más inteligente, y más inteligente, y más inteligente.

Que la AGI surja de un enjambre fuera de control como este me parece más que posible. Me parece probable. Los grandes laboratorios de IA son el caldo primigenio de esta nueva especie.

¿Qué se puede hacer? Francamente, si están construyendo algo que, como ustedes mismos prevén, algún día será más listo que ustedes, me parece ingenuo dar por sentado que siempre podrán construir una caja de la que no pueda escapar.

Podrían reducir el ritmo drásticamente. Podrían rediseñar su infraestructura, aislar físicamente sus redes de investigación de las demás redes y usar sistemas independientes que detengan un experimento de forma automática según reglas fijas. Tendrían que mantener esos sistemas fuera del alcance de los agentes.

Y mientras tanto, ¿qué hacen sus competidores menos preocupados por la seguridad?

Es un problema clásico de teoría de juegos. *Si bajo el ritmo y los demás no, pierdo. Así que más me vale seguir adelante.*

Sospecho que quienes dirigen los demás laboratorios piensan exactamente lo mismo.

Al fin y al cabo, es un negocio global. No tengo muchas esperanzas de que los laboratorios frenen por iniciativa propia.
