---
layout: single
author_profile: true
title: "Simple Snake: Ein leichter Einstieg ins Reinforcement Learning"
date: 2026-11-29
lang: de
locale: de
language_name: Deutsch
translation_key: simple-snake-project
permalink: /de/journal/simple-snake-project/
category: journal
tags:
  - Blog
  - AI
  - Snake Game
  - Reinforcement Learning
  - Educational
---

Ihr habt vielleicht schon gemerkt, dass ich einige Projekte zum Reinforcement Learning (RL) rund um das Spiel Snake gebaut habe. Das reizt mich, weil Snake als KI-Projekt ziemlich einfach ist. In der vergangenen Woche habe ich einer meiner Töchter von meinem neuesten Snake-KI-Projekt erzählt, bei dem ein kleines LLM die Einstellungen der Snake-KI optimiert. Irgendwie kam es dabei dazu, dass ich ihr eine Snake-App versprach, mit der sie selbst mit Reinforcement Learning experimentieren kann. So entstand das [Simple-Snake-Projekt](https://simplesnake.osoyalce.com).

![Screenshot von SimpleSnake](/images/2026-11-29-simplesnake.png)

Ich wollte alles möglichst einfach halten. Also habe ich mir wieder [Patrick Loebers Snake-KI-Code](https://github.com/patrickloeber/snake-ai-pytorch) vorgenommen und ihn mit meinen [BMForge KI-Skills](https://bmforge.osoyalce.com) refaktoriert. Außerdem habe ich den Code ausführlich kommentiert und Links zur Dokumentation von Python und PyTorch eingefügt, falls jemand direkt am Code herumbasteln möchte.

Mit der App kann man auch ohne Programmierkenntnisse mit RL experimentieren. Dazu muss man nur ein paar Textdateien mit den RL-Einstellungen bearbeiten. Ich habe überlegt, die Einstellungen direkt in die App einzubauen, wollte die Software aber so einfach wie möglich halten.

Das Ganze hat etwas weniger als drei Stunden gedauert. Einen Teil der Zeit habe ich damit verbracht, die App unter Windows zum Laufen zu bringen. Dafür habe ich Windows 11 frisch in einer virtuellen Maschine installiert. Am Ende hat es geklappt.

Wenn euch Reinforcement Learning interessiert und ihr noch nicht wisst, wo ihr anfangen sollt, schaut euch [SimpleSnake](https://simplesnake.osoyalce.com) an. Wenn es euch gefällt, gebt dem [Repository](https://github.com/NadimGhaznavi/simple-snake) gerne einen Stern! 🙂
