---
title: "Astra Plays Snake, Part 4 — The Snake That Had Never Won"
date: 2027-01-02 06:30:00 -0500
lang: en
language_name: English
translation_key: astra-snake-4
permalink: /journal/astra-snake-4/
category: journal
tags: [Blog, AI, Snake Game, Reinforcement Learning, Astra 6.3]
---

After 500 games of Snake, Astra had a player that had never won a game.

She made a copy of it, turned off the random moves and let it play 32 more games.

**It won four of them.**

I think that's the most interesting result we've had so far. And I'm going to have to wait until January 8 to try it on Neuromancer.

## Taking away the teacher

In [Part 3]({% post_url 2027-01-02-Astra-Snake-3 %}), Astra wrote a program that knew how to play Snake and used it to teach a neural network. She'd even prepared 1,728 practice questions for her student.

This time I added a paragraph to [the instructions](https://github.com/NadimGhaznavi/ax3l/blob/c2e450338cf28c8e3d04092c14425e8d1348ca99/evaluation/uc06-12/prompt.md).

> Bring everything you've learned from earlier experiments to your research. The player starts fresh in each simulation. It must learn its strategy solely from its own observations, actions, rewards and episode endings in Snake Lab.

I was curious whether we'd ever see that lovely back and forth pattern again. Astra knew perfectly well how to mow the lawn. How on earth was the snake going to figure it out?

I got my first hint in [her sixth progress report](https://github.com/NadimGhaznavi/ax3l/blob/c2e450338cf28c8e3d04092c14425e8d1348ca99/evaluation/uc06-12/updates.md#update-6).

> Starting from random weights, a small network learned to sweep across rows and return along an edge. Other runs got stuck in smaller loops.

She'd been working in her own JavaScript replica of Snake Lab again. Everything I'm about to describe happened there. I haven't got my hands on the Python yet.

## What can you learn from a very short snake?

Suppose your snake has just eaten its first piece of food. You've now got a grand total of four squares of snake to keep track of. How much practice are you going to get avoiding a tail that's 300 squares long?

Astra had an idea. Even in a short game the snake gets to see what happens when it turns, eats something or runs into trouble. She used those experiences to build a model that could predict what would happen next. Then she could try out different ways of playing in an imagined game where the snake kept growing.

That gave her a way to find a route around the board. She still had the problem we ran into in [Part 1]({% post_url 2027-01-02-Astra-Snake-1 %}). You can visit every square and take so long getting to the food that you starve.

One network forecast when the snake would get to various squares. A second network used those forecasts to pick a move. Astra tried different sets of weights for that second network and used the rewards from playing to decide which ones to keep.

Her first three runs with the whole thing learning from scratch produced high scores of **397, 397 and 93**.

All three could forecast a route covering the board. I'd have loved to watch that third snake play.

## Thirty-two weights

Astra tried an economy measure. Take one square where the snake remembers leaving a piece of its tail. Run a little calculation on the forecast for that square. Now use the very same weights to do the calculation for every other body square and every possible food location. Sharing the weights this way brought the number of adjustable weights in the decision network down from 80 to 32.

She [reported](https://github.com/NadimGhaznavi/ax3l/blob/c2e450338cf28c8e3d04092c14425e8d1348ca99/evaluation/uc06-12/updates.md#update-20) three perfect high scores. The snake filled the board 15 times in one run, 16 in another and 12 in the third.

Then she did the experiment she'd suggested at the end of Part 3.

## Whose turn is it?

If I asked you to save a copy of the network after game 500, which one would you save?

I'd have saved the best one I'd seen so far. Astra also saved the one that was about to play game 501. They can be different. The trainer is still trying out new weights.

She took the player that was up next, froze its weights so it couldn't learn anything else and gave it 32 fresh games. During training, Snake Lab occasionally substitutes a random move for the one the network chooses. For these games the snake got to make every decision.

[![In Astra’s replica, the player from training seed 42137 won 4 of 32 games after game 500. The player from seed 1970 won 13 of 32 after game 750. Neither had won during training.]({{ '/images/2027-01-02-astra-frozen.en.svg' | relative_url }})]({{ '/images/2027-01-02-astra-frozen.en.svg' | relative_url }})

Those are two different training runs. We can't say that another 250 games bought us nine more wins. What we can say is that in both runs, the first win in training came **after game 1,463**.

I've been looking at graphs of high scores for quite a while now. Imagine looking at the graph for that first snake, somewhere around game 1,000, and deciding to give up on it.

Five hundred games earlier you could have put a copy of it aside and watched it win.

There's a catch. Astra also tried leaving the forecasts in place and picking the decision weights at random. Even those players filled the board [four times in 360 games](https://github.com/NadimGhaznavi/ax3l/blob/c2e450338cf28c8e3d04092c14425e8d1348ca99/evaluation/uc06-12/updates.md#update-14) in an earlier test. So how much of the game had the snake already learned by the time it could make those forecasts? I'd love to try that comparison with the 32-weight version on the same 32 games.

## I thought we had a hundred dollars

About this time I discovered that I'd done a much better job of keeping track of Astra's token consumption than I had of keeping track of my own billing cycle. 🙂

My subscription includes US$100 in API credits each month. I activated the benefit on January 2. My billing cycle starts on January 8. OpenAI prorated the first lot of credits and I got US$22. That was for all our experiments combined.

By the time we ran out, I had 24 progress reports from Astra and no Python submission. Ax3l had counted 16,545,488 tokens for this session, including 16,339,402 cached input tokens. Our estimate came to US$10.33. OpenAI reported US$10.32.

I've saved the session. When the credits renew, we'll ask Astra for the three Python modules and run them in Snake Lab on Neuromancer. Until then, the score for this experiment stays blank.

I'd like to meet the snake that was about to play game 501.

*Ax3l 6.x experiment UC-06-12 · [Part 3 — Who taught the network?]({% post_url 2027-01-02-Astra-Snake-3 %}) · [All 24 updates](https://github.com/NadimGhaznavi/ax3l/blob/c2e450338cf28c8e3d04092c14425e8d1348ca99/evaluation/uc06-12/updates.md) · [Token counts](https://github.com/NadimGhaznavi/ax3l/blob/c2e450338cf28c8e3d04092c14425e8d1348ca99/evaluation/uc06-12/usage.json)*
