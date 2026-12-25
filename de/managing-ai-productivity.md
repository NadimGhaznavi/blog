---
layout: article
title: "Die Produktivität der KI in die richtigen Bahnen lenken"
date: 2026-12-25
lang: de
locale: de
language_name: Deutsch
translation_key: managing-ai-productivity
permalink: /de/journal/managing-ai-productivity/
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

Letzte Woche habe ich darüber geschrieben, dass ich [in 60 Tagen 334 Releases für 20 Projekte herausgebracht habe](/de/journal/high-speed-sdlc/). Mit KI bin ich **VIEL** produktiver geworden.

Da ist mir eingefallen, dass ich ja auch alle 20 Projekte betreuen darf.

## Wer bezahlt den Support?

Angenommen, ich stelle mit Vibe Coding an einem Nachmittag eine ziemlich beeindruckende Anwendung auf die Beine und das Unternehmen nutzt sie fünf Jahre lang. Wie viel Geld habe ich gespart?

Kommt darauf an, womit ich die nächsten fünf Jahre verbringe.

Wenn ich die **Gesamtkosten über die Nutzungsdauer (Total Cost of Ownership, TCO)** berechne, ist dieser Nachmittag der erste Posten auf einer ziemlich langen Rechnung. Da wären die Infrastruktur, die Upgrades, die Fehlerbehebung und die Zeit, die den Leuten bei einem Ausfall der Anwendung verloren geht. Und jetzt kommen noch die Kosten für die KI-Tokens hinzu, die ich für den Support verbrauche.

Nehmen wir etwas so Banales wie den Aufbau einer Datenbankverbindung. Die KI schreibt mir den passenden Code für eine Anwendung. Bei der nächsten fällt ihr ein etwas anderer Weg ein. Beides funktioniert. Jetzt stellen wir uns mal vor, ich hätte sie das 20 Mal machen lassen und müsste nun ändern, wie die Anwendungen auf einen Abbruch der Datenbankverbindung reagieren.

Der Zähler läuft schon, bevor die KI auch nur eine Zeile Code für die Fehlerbehebung geschrieben hat. Sie verbraucht jede Menge Tokens, um den Code zu lesen und herauszufinden, wie die einzelnen Varianten funktionieren. Dann muss sie die Korrekturen schreiben und testen. Und jede Stunde, die ich damit verbringe, die Änderungen zu prüfen und auszurollen, fehlt mir für andere Arbeiten.

Das ist Architekturdrift. Bei der Entwicklung habe ich einmal Zeit gespart. Für den Support kann leicht ein Vielfaches davon draufgehen.

## Mein Haus, meine Regeln

Bei [Bear & Moose](https://www.osoyalce.com/) baue ich gerade eine einheitliche IT-Umgebung mit einer privaten K3s-Cloud, FreeIPA und einem MariaDB-Galera-Cluster auf. Ich muss der KI auch vermitteln können, wie sie meine Anwendungen aufbauen soll. Da kommt [BMForge](/de/journal/bm-forge-project/) ins Spiel. Ich habe meine Architekturentscheidungen und meine Art, den *Unified Software Development Process* anzuwenden, in KI-Skills verpackt, die ich projektübergreifend einsetze.

Der Datenbank-Skill von BMForge gibt der KI zum Beispiel vor, in jeder Anwendung eine unveränderte Kopie desselben Datenbankmanagers zu verwenden, nämlich `DbMgr.py`. Der SQL-Code gehört zur jeweiligen Anwendung. Um die Verbindung kümmert sich der Datenbankmanager.

Jetzt muss ich mir nur einmal überlegen, wie ich das Problem mit dem Verbindungsabbruch löse. Ich muss die Lösung immer noch in jeder betroffenen Anwendung testen und ausrollen. Aber wie oft will ich die KI dafür bezahlen, herauszufinden, wie ich eine Verbindung zu MariaDB herstelle?

Einmal reicht mir völlig.

Der Aufbau der ganzen Infrastruktur kostet natürlich auch Zeit und Tokens. Am Ende des Tages kann ich dafür keine schicke neue App vorzeigen. Was ich mir davon verspreche, sind niedrigere Supportkosten für alle 20 Projekte, Jahr für Jahr.

Astra 6.3 hat mir bei der Systemadministration und beim Aufbau der Infrastruktur eine Menge Arbeit abgenommen. KI hilft mir, KI in die richtigen Bahnen zu lenken.

Vielleicht wird *RII* (Recursive Infrastructure Improvement), also die rekursive Verbesserung der Infrastruktur, ja das nächste große Ding! Ausschließen würde ich das nicht.
