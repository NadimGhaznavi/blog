---
layout: single
author_profile: true
title: "Simple Snake: Una introducción sencilla al aprendizaje por refuerzo"
date: 2026-11-29
lang: es
locale: es
language_name: Español
translation_key: simple-snake-project
permalink: /es/journal/simple-snake-project/
category: journal
tags:
  - Blog
  - AI
  - Snake Game
  - Reinforcement Learning
  - Educational
---

Por si no se han dado cuenta, he creado varios proyectos de aprendizaje por refuerzo (RL, por sus siglas en inglés) con el juego Snake. Me gusta porque, para un proyecto de IA, es bastante sencillo. Esta última semana le conté a una de mis hijas sobre mi último proyecto de Snake con IA, en el que un modelo de lenguaje pequeño (LLM) ajusta la IA de Snake. De alguna manera terminé prometiéndole una aplicación de Snake con la que pudiera experimentar con el aprendizaje por refuerzo. Así nació el [proyecto Simple Snake](https://simplesnake.osoyalce.com).

![Captura de pantalla de SimpleSnake](/images/2026-11-29-simplesnake.png)

Quise que todo fuera lo más sencillo posible. Volví al [código de Patrick Loeber para Snake con IA](https://github.com/patrickloeber/snake-ai-pytorch) y lo refactoricé con mis [habilidades de IA de BMForge](https://bmforge.osoyalce.com). También añadí comentarios detallados al código con enlaces a la documentación de Python y PyTorch, por si a alguien le dan ganas de modificar el código.

La aplicación está pensada para que cualquiera pueda experimentar con el aprendizaje por refuerzo sin saber programar. Basta con editar unos archivos de texto que contienen los parámetros de RL. Pensé en permitir que se ajustaran desde la propia aplicación, pero quería que el programa fuera lo más sencillo posible.

Me llevó algo menos de tres horas. Dediqué parte de ese tiempo a instalar Windows 11 desde cero en una máquina virtual y a conseguir que la aplicación funcionara allí. Al final lo logré.

Si les interesa el aprendizaje por refuerzo y no saben por dónde empezar, échenle un vistazo a [SimpleSnake](https://simplesnake.osoyalce.com). Si les gusta, ¡pueden darle una estrella al [repositorio](https://github.com/NadimGhaznavi/simple-snake)! 🙂
