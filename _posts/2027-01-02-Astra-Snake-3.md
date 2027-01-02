---
title: "Astra Plays Snake, Part 3 — Who Taught the Network?"
date: 2027-01-02 05:00:00 -0500
lang: en
language_name: English
translation_key: astra-snake-3
permalink: /journal/astra-snake-3/
category: journal
tags: [Blog, AI, Snake Game, Reinforcement Learning, Astra 6.3]
---

I thought I knew exactly what was missing from my instructions to Astra. I added this sentence.

> The neural network itself must learn to choose the snake's moves.

In [Part 1]({% post_url 2027-01-02-Astra-Snake-1 %}), Astra had managed to dispense with training altogether. In [Part 2]({% post_url 2027-01-02-Astra-Snake-2 %}), she'd filled the board with a snake following a route she'd worked out herself.

I gave her another US$5 for inference and waited to see what sort of neural network she'd come up with.

She came back with two. And a teacher.

## The answer key

Have a look at this little piece of Python from the training module.

```python
if not large and tail_clear and food_clear:
    d = 1
else:
    d = 0 if east else 2
```

Here, 1 means south. We're partway along a row. Should the snake take a shortcut down to the next row or carry on in the direction it's going?

I'd seen the same idea in the program that solved the game. This time, though, the code was in a function called `examples()`.

Astra had taken the strategy she'd worked out and turned it into **1,728 practice questions, complete with answers**. She trained a neural network to answer them. Once it could get every one right with a comfortable margin, she stopped giving it lessons.

[![A programmed teacher trains the navigation network. Rewards from games train a smaller fallback. During play, the selected network scores three moves for Snake Lab.]({{ '/images/2027-01-02-astra-teacher.en.svg' | relative_url }})]({{ '/images/2027-01-02-astra-teacher.en.svg' | relative_url }})

During a game, the teacher is out of the picture. The program keeps track of the snake's body and gives the network 14 clues, including whether it's on an odd or even row and where the tail is relative to the head. The network scores the four compass directions. You can't put a snake in reverse, so only three scores go back to Snake Lab.

What if the program loses track of the snake? That's where the second network comes in. It learns from the rewards the snake actually earns, using moves saved in replay memory. Between them the two networks have just **1,253 adjustable weights and biases**.

## A second use for the clock

My favourite bit of the submission has to do with a number that stops at 127.

That's as long a snake as you can describe with the seven bits Snake Lab sets aside for its length. In the previous experiment Astra stopped taking shortcuts at that point. This time she wanted to keep taking them until the snake was 200 squares long.

Remember the move limit that gave her so much grief in Part 1? Snake Lab tells the model what fraction of its moves it has left.

Suppose you've made 10,000 moves and the counter says you've got half your allowance left. Your total allowance must be 20,000 moves. At 100 moves per square, how long is your snake?

**200 squares.**

She'd turned the clock into a tape measure.

## Back on Neuromancer

I had to change the name of one argument in her configuration checker to get Snake Lab to accept the submission. That was the extent of my contribution to the Python.

Astra had already trained a version in JavaScript. Before we ran the PyTorch version she told me to expect 2,648,894 moves across the three simulations.

| Seed | Games | Moves | High score | Full boards |
| ---: | ---: | ---: | ---: | ---: |
| 1970 | 1,500 | 874,276 | 397 | 17 |
| 42137 | 1,500 | 890,630 | 397 | 17 |
| 8675309 | 1,500 | 883,988 | 397 | 17 |

Go ahead and add up the third column. 🙂

The first perfect game came at exactly the same point as last time, game 1,484, when Snake Lab stopped inserting random moves. Once again we had an average high score of **397**, the most you can score on this board.

I'd have missed something interesting if I'd stopped there. I matched up the 51 winning games with the same game seeds from Part 2. **The neural version used fewer moves in every single one.** The average fell from 23,703 to 21,325 moves per win, a saving of about 10%.

I'd love to be able to give the neural network credit for that. But we'd also changed how long the snake kept taking shortcuts. Astra later told me she’d tried switching the cutoff back to 127 in her JavaScript version. Her average went back up to 23,958 moves. We haven’t run that variation on Neuromancer.

## When did the snake learn to play?

I sent the results back to Astra and asked her what she'd like to know that Snake Lab couldn't tell her.

Her answer sent me back to the training records. The trainer reports a number after every game that measures how well the navigation network agrees with its teacher. On the first run, that number reached its final value after game **25**. On the other two runs it was game **27** and game **23**.

So what was the snake doing for the next 1,450 games?

We know that Snake Lab was still throwing in random moves. We don't know how early the network could have won if we'd left it alone. Here's what Astra asked for.

> I would like to periodically evaluate a frozen copy of the network with exploration disabled, using a separate collection of game seeds, without affecting training, replay memory or the training random number streams.

I like that question a lot better than asking whether we should let her run for another 1,500 games.

The submission cost US$3.61 and the follow-up cost US$1.21. Between the two sessions we used 5,377,900 tokens, including 5,222,356 cached input tokens. That left 18 cents of the five dollars.

I started this series wondering how well Astra could teach a neural network to play Snake. I've got my answer. She worked out how to play the game, wrote a lesson plan and taught it to a network small enough to run on one CPU core.

What I'd like to know now is how much of that lesson plan we can take away before the snake has to figure things out for itself.

*Ax3l 6.x experiment UC-06-11 · [Part 1 — Running out of moves]({% post_url 2027-01-02-Astra-Snake-1 %}) · [Part 2 — The first perfect game]({% post_url 2027-01-02-Astra-Snake-2 %}) · [Part 4 — The snake that had never won]({% post_url 2027-01-02-Astra-Snake-4 %})*
