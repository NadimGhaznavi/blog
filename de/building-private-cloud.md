---
layout: article
title: "Wie ich meine eigene Private Cloud aufgebaut habe"
date: 2026-12-31
lang: de
locale: de
language_name: Deutsch
translation_key: building-private-cloud
permalink: /de/journal/building-private-cloud/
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

Ich arbeite seit über 20 Jahren als Systemarchitekt und Linux-Spezialist, davon über 17 Jahre in der IT großer Unternehmen und über 12 Jahre in der Finanzbranche. Ich habe viel Gutes und Schlechtes gesehen, ob bei der Infrastruktur, im IT-Betrieb, in der Datenbankadministration, bei Speicher und Netzwerken, in den Entwicklungsteams oder natürlich in den Fachabteilungen.

Heute kann ich diese Erfahrung in Rekordzeit in die Praxis umsetzen. Meine eigene Private Cloud läuft!

## Von einem Container auf 35

Vor zwei Wochen habe ich über [meinen ersten Container mit K3s](/de/journal/first-container/) geschrieben. Das war BMConHub, der Image-Katalog in der Mitte der Grafik. Heute laufen bei mir **35 Container in 31 Pods**.

[![In K3s laufen 35 Container in 31 Pods. In vier MyCount-Pods laufen jeweils ein Collector und HAProxy. Sieben geplante Jobs sind separat aufgeführt.]({{ '/images/2026-12-31-private-cloud.de.svg' | relative_url }})]({{ '/images/2026-12-31-private-cloud.de.svg' | relative_url }})

Wieso vier Container mehr als Pods? Schaut euch mal MyCount an. In der Entwicklungsumgebung erfassen zwei Pods die Zugriffe auf meine Websites, im Produktivbetrieb ebenfalls zwei. In jedem dieser vier Pods läuft neben dem Collector auch HAProxy. Die sieben geplanten Jobs ganz unten habe ich bei den 35 nicht mitgezählt.

## Meine eigene IT-Abteilung

Ehrlich gesagt macht es mir **wirklich** Spaß, eine schlanke IT-Abteilung aufzubauen, bei der sich die KI-Agenten, die ich in meinen Projekten einsetze, selbst bedienen können. Ich würde allerdings auch gern mal wieder Anwendungen entwickeln.

Die Arbeit an der Infrastruktur kann einem ziemlich undankbar vorkommen. Wenn man sie aber ordentlich aufsetzt und alles rundläuft, schafft man gleich viel mehr. Mit KI-Unterstützung liefen die Rollouts bisher rasend schnell und sauber ab. *Astra 6.3* versteht sein IT-Handwerk.

*Astra 6.3* überrascht mich immer wieder mit der Qualität der Ergebnisse und damit, wie systematisch es die Umgebung testet. Über die QR-Codes und die Zwei-Faktor-Authentifizierung habe ich mich besonders gefreut. Witzigerweise hatte ich gerade selbst über 2FA nachgedacht!

So einfach, wie das klingt, war es allerdings nicht. Ich musste die Abläufe, Konventionen und Richtlinien ausarbeiten, die es in jeder IT-Abteilung gibt. Eben all die geschriebenen und ungeschriebenen Regeln, nach denen man in einem Büro arbeitet.

Wer weiß, wie man einer KI die richtigen Fragen stellt und mit ihr zusammenarbeitet, merkt schnell, wie viel sie an Vorarbeit verlangt. Mit jeder Iteration komme ich ein Stück weiter, die Umgebung bietet mehr und die Architektur wächst, ohne dass ich den roten Faden verliere.

Zum *Weltmodell* reicht es noch nicht, aber ein ziemlich cooles Ökosystem ist es schon!
