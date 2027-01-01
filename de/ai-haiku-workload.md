---
layout: article
title: "Haikus als Aufgabe für die KI"
date: 2027-01-01
lang: de
locale: de
language_name: Deutsch
translation_key: ai-haiku-workload
permalink: /de/journal/ai-haiku-workload/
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

Bisher habe ich mein ChatGPT-Konto vor allem genutzt, um Dinge zu bauen. Anwendungen, Infrastruktur, Dienste. Ich habe auch schon mehrfach Laufzeitumgebungen für KI-Agenten gebaut und monatelang Experimente damit laufen lassen ([Ax3l v3.x](https://ax3l.osoyalce.com/ver3.x/) und [Ax3l v5.x](https://ax3l.osoyalce.com/)). Dabei hatte ich ein unbegrenztes Tokenbudget, denn ich habe das kleine Modell [Qwen 3.5 9B](https://huggingface.co/Qwen/Qwen3.5-9B)) lokal betrieben. Qwen 3.5 ist ein robustes kleines Pony. Daneben wirkt Astra 6.3 wie eine Rakete auf dem Weg zum Mars.

Ich habe ein ChatGPT-Pro-Abo und wollte vorsichtig und unter kontrollierten Bedingungen ausprobieren, wie sich ChatGPT damit als Inferenz-Backend für meine KI-Anwendungen schlägt. Also habe ich das hier gebaut.

![Haiku ruft auf meinem Rechner Schlagzeilen per RSS ab und schickt Anfragen direkt an die OpenAI Responses API. Ein Dienst in K3s erfasst den Verbrauch und speichert ihn in Galera.](/images/2027-01-01-openai-inference-call.png)

OpenAI verlangt, dass man eine Open-Source-Anwendung registriert, wenn sie das Backend von OpenAI nutzt. Mit dieser Architektur halte ich mich an die Nutzungsbedingungen und kann gleichzeitig den Verbrauch lokal erfassen. So sieht ein Aufruf auf der Kommandozeile aus.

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

*Russland und die Ukraine tauschen weitere Gefangene aus. Trotz Berichten über Verstöße hält die Waffenruhe zum Jahreswechsel.*

> Neujahrsmorgenlicht<br>
> Eine Hand wischt Reif vom Glas<br>
> Mutter winkt zurück

![Das Dashboard von Bear & Moose AI zeigt 501 Token für drei Haiku-Aufrufe in 24 Stunden. 17 % des OpenAI-Kontingents des Kontos sind verbraucht.](/images/2027-01-01-inference-usage.png)

Schon cool, oder? 🧾
