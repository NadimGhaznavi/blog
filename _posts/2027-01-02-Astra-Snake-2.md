---
title: "Astra Plays Snake, Part 2 — The First Perfect Game"
date: 2027-01-02 04:15:00 -0500
lang: en
language_name: English
translation_key: astra-snake-2
permalink: /journal/astra-snake-2/
category: journal
tags: [Blog, AI, Snake Game, Reinforcement Learning, Astra 6.3]
---

Before I ran her Python code, Astra told me the snake would fill the board on move **24,887 of game 66**.

I had to go and look at the [actual report](https://github.com/NadimGhaznavi/ax3l/blob/v6.0.5/evaluation/uc06-10/integration/runs/1970.json).

| Game | Score | Moves | What happened |
| ---: | ---: | ---: | --- |
| 1 | 0 | 72 | Hit the wall |
| 65 | 78 | 2,329 | Bit itself |
| 66 | 397 | 24,887 | Filled the board |

She'd given me all three rows in advance. Every number matched.

## What changed since the first attempt?

In [Part 1]({% post_url 2027-01-02-Astra-Snake-1 %}), I'd given Astra a written description of Snake Lab's programming interface. She'd come back with a long list of perfectly reasonable questions.

This time I gave her a read-only copy of the source. All of it. Ax3l presented a table of contents with a link to each file, including the three places where her own Python modules would plug in. She could read whatever she wanted and query earlier simulations through Snake Lab's reporting service.

I gave her US$5 to spend on OpenAI calls. Her session had no Python runner and she couldn't launch a simulation on Neuromancer herself.

So she wrote her own version of the simulator in JavaScript.

In one of her progress reports she told me she'd reproduced all 59 random moves in a 61-move game we'd recorded. Then she used it to work on the problem of getting to the food before the snake ran out of moves.

## A very short shortcut

Picture two neighbouring rows of the board. You're halfway across one of them and the food is one square directly below you. If you're following the sweep, you have to go all the way to the end of the row, turn and come all the way back.

At the snake's starting position that's 19 moves. You could get there in one.

The tricky part is deciding when you can do that without getting ahead of your tail or sailing past the food. Astra wrote the geometry for the shortcuts and trained a small table of reward estimates to interpret the food signals. The [controller](https://github.com/NadimGhaznavi/ax3l/blob/v6.0.5/evaluation/uc06-10/model.py) stopped taking shortcuts when the snake reached length 127, the largest number its seven-bit length reading could represent.

The 66-game test used an accelerated schedule for phasing out random moves. It was a quick way to check that the Python implementation worked. It didn't count towards the score.

## Game 1,484

For the real test, Astra went back to the same three seeds and the same 1,500 games per seed. She predicted that all three snakes would first fill the board in game 1,484. Have a look at the last 34 games of the first run.

[![Scores in games 1,467 to 1,483 vary from 20 to 146. All 17 games starting at 1,484 score 397.]({{ '/images/2027-01-02-astra-perfect.en.svg' | relative_url }})]({{ '/images/2027-01-02-astra-perfect.en.svg' | relative_url }})

That abrupt change has a very mundane explanation. In game 1,483, Snake Lab still had about a one in a thousand chance of substituting a random action on each move. A winning game takes over 20,000 moves. That's a lot of opportunities for someone else to grab the steering wheel.

In game 1,484 the probability dropped to zero. From there to the end, the snake filled the board **51 times in 51 games** across the three runs.

The average high score was **397**. The median score across all 4,500 games was **12**. Both numbers are worth keeping in mind when you're reading about a high score.

## Did she solve it?

Yes. There are 400 squares on the board and the snake starts out occupying three. There's nowhere to put piece of food number 398.

The bill for Astra’s work came to US$3.57. By then I'd started wondering how I'd managed to spend all that time building a reinforcement learning platform and still hadn't got around to asking Astra to train a neural network.

I kept the scores in the record, marked the run as outside the neural network experiment and went back to read my instructions.

*Ax3l 6.x experiment UC-06-10 · [Astra's progress reports](https://github.com/NadimGhaznavi/ax3l/blob/v6.0.5/evaluation/uc06-10/updates.md) · [Part 3 — Who taught the network?]({% post_url 2027-01-02-Astra-Snake-3 %})*
