---
title: "Building a Private Cloud"
date: 2026-12-31
lang: en
language_name: English
translation_key: building-private-cloud
permalink: /journal/building-private-cloud/
category: journal
tags:
  - Blog
  - K3s
  - FreeIPA
  - Infrastructure
  - Cloud
  - IT Ops
  - AI Skills
  - Authorization
  - SDLC
  - Astra 6.3
---

I'm a systems architect and Linux systems professional with 20+ years of experience, including 17+ years in large enterprise environments and 12+ years in the financial services sector. I've seen the good and the bad in infrastructure, IT operations, database administration, storage and networking, on the app teams and, of course, on the business side.

Now I'm able to apply that experience at lightning speed. I've rolled out my own private cloud!

## From one container to 35

Two weeks ago I wrote about [my first container with K3s]({% post_url 2026-12-17-First-Container %}). That's BMConHub, the image catalog in the middle of the diagram. Today I've got **35 containers running in 31 pods**.

[![K3s runs 35 containers in 31 pods. Four MyCount pods each pair a collector with HAProxy. Seven scheduled jobs are shown separately.]({{ '/images/2026-12-31-private-cloud.en.svg' | relative_url }})]({{ '/images/2026-12-31-private-cloud.en.svg' | relative_url }})

Why four more containers than pods? Look at MyCount. I've got two pods collecting website traffic in development and two in production. Each of those four pods runs a collector alongside HAProxy. The seven scheduled jobs at the bottom are separate from the 35.

## My own IT department

To be honest, it **is** exciting to build out a streamlined, self-serve IT department for the AI agents I have working across various projects. I'd also like to get back to application development.

Infrastructure work can seem like an unrewarding chore, but when it's deployed well and runs smoothly, it's another force multiplier. AI-assisted infrastructure rollouts have been super fast and well executed. *Astra 6.3* is a skilled IT resource.

*Astra 6.3* continues to surprise me with the quality of the results and the systematic testing of the environment. QR codes and two-factor authentication were a pleasant surprise. Oddly enough, I was actually thinking about 2FA!

Don't imagine that it's as easy as that. It hasn't been. I've had to hammer out the processes, conventions and guidelines that exist in any computing shop. All of the informal and formal procedures that happen in any office.

AI as a worker is pretty demanding when it comes to prerequisites, that is, if you know how to ask and engage with it. At the end of each iteration, I move forward, the environment becomes richer, and the architecture is extended in a clean and coherent manner.

It's not a *world model*, but it's a pretty cool ecosystem!
