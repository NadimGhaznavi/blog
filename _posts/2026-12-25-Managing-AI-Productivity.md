---
title: "Managing AI Productivity"
date: 2026-12-25
lang: en
language_name: English
translation_key: managing-ai-productivity
permalink: /journal/managing-ai-productivity/
category: journal
tags:
  - Blog
  - K3s
  - FreeIPA
  - SDLC
  - AI
  - BMForge
  - TCO
---

Last week I wrote about cutting [334 releases across 20 projects in 60 days]({% post_url 2026-12-18-High-Speed-SDLC %}). AI has made me a **LOT** more productive.

It occurred to me that I also get to support all 20 projects.

## Who's paying for support?

Suppose I can vibe code a pretty impressive application in an afternoon and the business runs it for five years. How much money did I save?

That depends on how I spend the next five years.

When I work out the **total cost of ownership (TCO)**, that afternoon is the first entry on a very long bill. There's the infrastructure, the upgrades, the bug fixes and the time people lose when the application is down. And now there's the cost of the AI tokens I use to support it.

Take something as mundane as connecting to a database. Suppose AI writes the code to do that in one application, then comes up with a slightly different way of doing it in the next. Both work. Now imagine I've let it do that 20 times and I need to change how those applications handle a dropped database connection.

The meter starts running before AI writes a single line of the fix. It burns through tokens reading the code and figuring out how each implementation works. Then it has to write and test the fixes. Meanwhile, every hour I spend reviewing and rolling out those changes is an hour I'm unavailable to work on something else.

That's architectural drift. I saved time writing the software once. I can spend those savings many times over supporting it.

## My house, my rules

At [Bear & Moose](https://www.osoyalce.com/) I'm building out a standard computing environment around a K3s private cloud, FreeIPA and a MariaDB Galera cluster. I also need a way to tell AI how I want my applications built. That's where [BMForge]({% post_url 2026-10-25-BMForge-Project %}) comes in. I've packaged my architectural decisions and the way I use the *Unified Software Development Process* into AI skills that I deploy across my projects.

For example, the BMForge database skill tells AI to use an unchanged copy of the same database manager, `DbMgr.py`, in each application. The application owns its SQL. The database manager handles the connection.

Now I can work out the fix for that dropped connection once. I still have to test and deploy it in every affected application, but how many times do I want to pay AI to figure out how I connect to MariaDB?

Once sounds good to me.

Building all of this infrastructure takes time and tokens too. There's no flashy new app to show for it at the end of the day. The payoff I'm looking for is a lower support bill across all 20 projects, year after year.

I've had a lot of help from Astra 6.3 with the systems administration and infrastructure rollout. AI helping to harness AI.

Maybe *RII*, recursive infrastructure improvement, will be the next big thing! I'm not ruling it out.
