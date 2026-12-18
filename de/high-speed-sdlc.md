---
layout: single
author_profile: true
title: "Der Softwareentwicklungszyklus im Eiltempo"
date: 2026-12-18
lang: de
locale: de
language_name: Deutsch
translation_key: high-speed-sdlc
permalink: /de/journal/high-speed-sdlc/
category: journal
tags:
  - Blog
  - AI SDLC
  - SDLC
---

Anfang November 2026 hat [Google die Namensgebung für neue Modellversionen geändert](https://dev.to/evgenii_zinner/why-did-google-swap-version-numbers-for-the-periodic-table-gemini-4-hydrogen-neon-and-carbon-4gfa). Auf einmal hießen die Modelle Argon, Carbon, Neon und Hydrogen. Die haben offensichtlich von meiner Arbeit Wind bekommen und mir die Idee geklaut ;) Die Liste hatte ich schon vor Ewigkeiten durch.

Ehrlich gesagt ist es schon eine kuriose Herausforderung, sich immer wieder neue Themen für die Namen auszudenken. Im Moment arbeite ich mich durch die Geologie ([Slate](https://github.com/NadimGhaznavi/bmforge/releases/tag/v0.27.0), [Talus](https://github.com/NadimGhaznavi/bmsmtp/releases/tag/v0.2.0), [Uplift](https://github.com/NadimGhaznavi/ax3l/releases/tag/v5.2.5)).

Ich bringe oft neue Versionen heraus. [In den letzten 60 Tagen waren es 334 Releases für 20 Projekte](/de/journal/high-speed-recent-releases/). Ich arbeite im Eiltempo, bin ausgesprochen produktiv und schaffe eine ganze Menge. Seit rund 35 Jahren baue ich IT-Umgebungen auf, bringe sie auf den neuesten Stand, betreue und optimiere sie. Inzwischen gehört KI zu meinem Arbeitsalltag.

Bei allem, was ich technisch anpacke, fühlt es sich jetzt an, als hätte ich einen Raketenrucksack umgeschnallt.

![Releases pro Monat](/images/2026-12-18-releases-per-month.png)

Die Grafik da oben zeigt nicht mal ansatzweise, woran ich alles gearbeitet habe.

KI kann viel mehr als programmieren. Auch mit Infrastruktur kennt sie sich aus. Ich arbeite seit über zwei Jahrzehnten in der Unternehmens-IT, hauptsächlich mit Linux, und habe eine sehr, sehr genaue Vorstellung davon, wie eine gute IT-Infrastruktur aussieht. Als Deployment-Spezialistin hat die KI für mich in weniger als einer Stunde FreeIPA, einen K3s-Cluster und einen Datenbankcluster aufgesetzt.

Damit ist man allerdings noch lange nicht startklar. Ich habe zum Beispiel fast acht Stunden gebraucht, um einen Container einzurichten und zu konfigurieren, mit dem ich mir den Inhalt meines privaten Image-Repositorys für K3s ansehen kann. Dafür musste ich unter anderem erst einmal festlegen, wie ich mit Zugangsdaten umgehe. Da steckt eine Menge Vorarbeit drin.

Ich habe [BMForge](https://bmforge.osoyalce.com) entwickelt, um meine Vorstellung davon, wie ein Unternehmen arbeiten sollte, mit der Arbeitsweise der KI in Einklang zu bringen. BMForge macht aus den Standards, die ich als Mensch vorgebe, KI-Skills, die in all meinen Projekten zum Einsatz kommen. So gibt es einen einheitlichen Weg, Software zu schreiben und sie in meiner Umgebung bereitzustellen.

Bei der Arbeit an neuen Projekten aktualisiere und verfeinere ich BMForge laufend. Ich versioniere die Skills und versehe jede Version mit einem Git-Tag. So schließt sich der Kreis und mit jeder Runde wird alles ein bisschen besser. Und schneller sowieso.

| Element | Repository | Git-Tag | Release-Name |
|---|---|---|---|
| Actinium | bmforge | [v0.17.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.17.1) | Actinium |
| Americium | devlog | [v0.11.0](https://github.com/NadimGhaznavi/devlog/tree/v0.11.0) | Americium |
| Antimon | bmforge | [v0.12.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.2) | Antimony |
| Argon | hydra_router | [v0.12.10](https://github.com/NadimGhaznavi/hydra_router/tree/v0.12.10) | Argon |
| Argon | bmforge | [v0.6.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.6.0) | Argon |
| Arsen | devlog | [v0.4.0](https://github.com/NadimGhaznavi/devlog/tree/v0.4.0) | Arsenic |
| Astat | bmforge | [v0.16.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.16.0) | Astatine |
| Barium | bmforge | [v0.13.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.13.0) | Barium |
| Berkelium | bmforge | [v0.18.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.18.0) | Berkelium |
| Beryllium | r3el | [v6.11.0](https://github.com/NadimGhaznavi/r3el/tree/v6.11.0) | Beryllium |
| Bismut | snake-web-code | [v5.0.3](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.3) | Bismuth |
| Bohrium | bmforge | [v0.21.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.0) | Bohrium |
| Bor | bmforge | [v0.3.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.3.0) | Boron |
| Brom | devlog | [v0.4.2](https://github.com/NadimGhaznavi/devlog/tree/v0.4.2) | Bromine |
| Cadmium | bmforge | [v0.12.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.0) | Cadmium |
| Cäsium | devlog | [v0.8.0](https://github.com/NadimGhaznavi/devlog/tree/v0.8.0) | Caesium |
| Calcium | bmforge | [v0.8.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.8.0) | Calcium |
| Californium | NadimGhaznavi | [v0.1.2](https://github.com/NadimGhaznavi/NadimGhaznavi/tree/v0.1.2) | Californium |
| Kohlenstoff | cmdb | [v1.6.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.6.0) | Carbon |
| Cer | r3el | [v6.11.1](https://github.com/NadimGhaznavi/r3el/tree/v6.11.1) | Cerium |
| Chlor | bmforge | [v0.5.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.5.0) | Chlorine |
| Chrom | devlog | [v0.2.1](https://github.com/NadimGhaznavi/devlog/tree/v0.2.1) | Chromium |
| Cobalt | devlog | [v0.3.1](https://github.com/NadimGhaznavi/devlog/tree/v0.3.1) | Cobalt |
| Copernicium | mycount | [v3.1.0](https://github.com/NadimGhaznavi/mycount/tree/v3.1.0) | Copernicium |
| Kupfer | bmforge | [v0.10.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.10.0) | Copper |
| Curium | devlog | [v0.11.1](https://github.com/NadimGhaznavi/devlog/tree/v0.11.1) | Curium |
| Darmstadtium | bmforge | [v0.21.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.2) | Darmstadtium |
| Dubnium | bmcyber | [v0.2.0](https://github.com/NadimGhaznavi/bmcyber/tree/v0.2.0) | Dubnium |
| Dysprosium | disk-ha | [v2.4.1](https://github.com/NadimGhaznavi/disk-ha/tree/v2.4.1) | Dysprosium |
| Einsteinium | devlog | [v0.12.0](https://github.com/NadimGhaznavi/devlog/tree/v0.12.0) | Einsteinium |
| Erbium | bmdynip | [v2.3.1](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.1) | Erbium |
| Europium | devlog | [v0.10.0](https://github.com/NadimGhaznavi/devlog/tree/v0.10.0) | Europium |
| Fermium | bmforge | [v0.19.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.19.0) | Fermium |
| Flerovium | mycount | [v3.1.2](https://github.com/NadimGhaznavi/mycount/tree/v3.1.2) | Flerovium |
| Fluor | cmdb | [v1.8.1](https://github.com/NadimGhaznavi/cmdb/tree/v1.8.1) | Fluorine |
| Francium | devlog | [v0.10.7](https://github.com/NadimGhaznavi/devlog/tree/v0.10.7) | Francium |
| Gadolinium | mycount | [v2.8.0](https://github.com/NadimGhaznavi/mycount/tree/v2.8.0) | Gadolinium |
| Gallium | devlog | [v0.3.4](https://github.com/NadimGhaznavi/devlog/tree/v0.3.4) | Gallium |
| Germanium | bmforge | [v0.11.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.11.0) | Germanium |
| Gold | bmdynip | [v2.3.2](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.2) | Gold |
| Hafnium | devlog | [v0.10.1](https://github.com/NadimGhaznavi/devlog/tree/v0.10.1) | Hafnium |
| Hassium | bmcyber | [v0.3.1](https://github.com/NadimGhaznavi/bmcyber/tree/v0.3.1) | Hassium |
| Helium | bmgeoip | [v1.4.0](https://github.com/NadimGhaznavi/bmgeoip/tree/v1.4.0) | Helium |
| Holmium | bmgeoip | [v1.4.1](https://github.com/NadimGhaznavi/bmgeoip/tree/v1.4.1) | Holmium |
| Wasserstoff | bmdynip | [v2.3.0](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.0) | Hydrogen |
| Indium | devlog | [v0.7.0](https://github.com/NadimGhaznavi/devlog/tree/v0.7.0) | Indium |
| Iod | cmdb | [v1.11.1](https://github.com/NadimGhaznavi/cmdb/tree/v1.11.1) | Iodine |
| Iridium | mycount | [v2.9.1](https://github.com/NadimGhaznavi/mycount/tree/v2.9.1) | Iridium |
| Eisen | devlog | [v0.3.0](https://github.com/NadimGhaznavi/devlog/tree/v0.3.0) | Iron |
| Krypton | devlog | [v0.4.3](https://github.com/NadimGhaznavi/devlog/tree/v0.4.3) | Krypton |
| Lanthan | bmforge | [v0.14.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.14.0) | Lanthanum |
| Lawrencium | devlog | [v0.12.1](https://github.com/NadimGhaznavi/devlog/tree/v0.12.1) | Lawrencium |
| Blei | snake-web-code | [v5.0.2](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.2) | Lead |
| Lithium | disk-ha | [v2.4.0](https://github.com/NadimGhaznavi/disk-ha/tree/v2.4.0) | Lithium |
| Livermorium | bmforge | [v0.22.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.22.2) | Livermorium |
| Lutetium | mycount | [v2.8.1](https://github.com/NadimGhaznavi/mycount/tree/v2.8.1) | Lutetium |
| Magnesium | cmdb | [v1.10.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.10.0) | Magnesium |
| Mangan | cmdb | [v1.11.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.11.0) | Manganese |
| Meitnerium | bmforge | [v0.21.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.1) | Meitnerium |
| Mendelevium | bmforge | [v0.19.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.19.1) | Mendelevium |
| Quecksilber | snake-web-code | [v5.0.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.0) | Mercury |
| Molybdän | devlog | [v0.5.5](https://github.com/NadimGhaznavi/devlog/tree/v0.5.5) | Molybdenum |
| Moscovium | bmforge | [v0.22.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.22.0) | Moscovium |
| Neodym | devlog | [v0.9.1](https://github.com/NadimGhaznavi/devlog/tree/v0.9.1) | Neodymium |
| Neon | mycount | [v2.6.1](https://github.com/NadimGhaznavi/mycount/tree/v2.6.1) | Neon |
| Neptunium | devlog | [v0.10.9](https://github.com/NadimGhaznavi/devlog/tree/v0.10.9) | Neptunium |
| Nickel | devlog | [v0.3.2](https://github.com/NadimGhaznavi/devlog/tree/v0.3.2) | Nickel |
| Nihonium | mycount | [v3.1.1](https://github.com/NadimGhaznavi/mycount/tree/v3.1.1) | Nihonium |
| Niob | devlog | [v0.5.4](https://github.com/NadimGhaznavi/devlog/tree/v0.5.4) | Niobium |
| Stickstoff | cmdb | [v1.7.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.7.0) | Nitrogen |
| Nobelium | bmcyber | [v0.1.0](https://github.com/NadimGhaznavi/bmcyber/tree/v0.1.0) | Nobelium |
| Oganesson | devlog | [v0.13.0](https://github.com/NadimGhaznavi/devlog/tree/v0.13.0) | Oganesson |
| Osmium | NadimGhaznavi | [v0.1.1](https://github.com/NadimGhaznavi/NadimGhaznavi/tree/v0.1.1) | Osmium |
| Sauerstoff | cmdb | [v1.8.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.8.0) | Oxygen |
| Palladium | devlog | [v0.6.0](https://github.com/NadimGhaznavi/devlog/tree/v0.6.0) | Palladium |
| Phosphor | bmforge | [v0.4.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.4.1) | Phosphorus |
| Platin | r3el | [v6.12.0](https://github.com/NadimGhaznavi/r3el/tree/v6.12.0) | Platinum |
| Plutonium | devlog | [v0.10.10](https://github.com/NadimGhaznavi/devlog/tree/v0.10.10) | Plutonium |
| Polonium | devlog | [v0.10.3](https://github.com/NadimGhaznavi/devlog/tree/v0.10.3) | Polonium |
| Kalium | bmforge | [v0.7.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.7.0) | Potassium |
| Praseodym | devlog | [v0.9.0](https://github.com/NadimGhaznavi/devlog/tree/v0.9.0) | Praseodymium |
| Promethium | devlog | [v0.9.2](https://github.com/NadimGhaznavi/devlog/tree/v0.9.2) | Promethium |
| Protactinium | snake-web-code | [v5.0.5](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.5) | Protactinium |
| Radium | devlog | [v0.10.8](https://github.com/NadimGhaznavi/devlog/tree/v0.10.8) | Radium |
| Radon | devlog | [v0.10.6](https://github.com/NadimGhaznavi/devlog/tree/v0.10.6) | Radon |
| Rhenium | NadimGhaznavi | [v0.1.0](https://github.com/NadimGhaznavi/NadimGhaznavi/tree/v0.1.0) | Rhenium |
| Rhodium | bmforge | [v0.11.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.11.1) | Rhodium |
| Roentgenium | mycount | [v3.0.0](https://github.com/NadimGhaznavi/mycount/tree/v3.0.0) | Roentgenium |
| Rubidium | devlog | [v0.4.4](https://github.com/NadimGhaznavi/devlog/tree/v0.4.4) | Rubidium |
| Ruthenium | devlog | [v0.5.7](https://github.com/NadimGhaznavi/devlog/tree/v0.5.7) | Ruthenium |
| Rutherfordium | bmforge | [v0.20.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.20.0) | Rutherfordium |
| Samarium | devlog | [v0.9.3](https://github.com/NadimGhaznavi/devlog/tree/v0.9.3) | Samarium |
| Scandium | bmforge | [v0.8.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.8.2) | Scandium |
| Seaborgium | bmcyber | [v0.3.0](https://github.com/NadimGhaznavi/bmcyber/tree/v0.3.0) | Seaborgium |
| Selen | devlog | [v0.4.1](https://github.com/NadimGhaznavi/devlog/tree/v0.4.1) | Selenium |
| Silicium | bmforge | [v0.4.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.4.0) | Silicon |
| Silber | mycount | [v2.7.0](https://github.com/NadimGhaznavi/mycount/tree/v2.7.0) | Silver |
| Natrium | cmdb | [v1.9.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.9.0) | Sodium |
| Strontium | devlog | [v0.5.0](https://github.com/NadimGhaznavi/devlog/tree/v0.5.0) | Strontium |
| Schwefel | snake-web-code | [v4.4.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v4.4.0) | Sulfur |
| Tantal | bmforge | [v0.15.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.15.0) | Tantalum |
| Vermutlich Technetium | devlog | [v0.5.6](https://github.com/NadimGhaznavi/devlog/tree/v0.5.6) | Technelium |
| Tellur | bmforge | [v0.12.3](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.3) | Tellurium |
| Tenness | mycount | [v3.2.0](https://github.com/NadimGhaznavi/mycount/tree/v3.2.0) | Tennessine |
| Terbium | bmforge | [v0.14.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.14.1) | Terbium |
| Thallium | snake-web-code | [v5.0.1](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.1) | Thallium |
| Thorium | snake-web-code | [v5.0.4](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.4) | Thorium |
| Thulium | bmca | [v1.0.1](https://github.com/NadimGhaznavi/bmca/tree/v1.0.1) | Thulium |
| Thulium | ax3l | [v3.1.2](https://github.com/NadimGhaznavi/ax3l/tree/v3.1.2) | Thulium |
| Zinn | bmforge | [v0.12.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.1) | Tin |
| Titan | bmforge | [v0.9.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.9.0) | Titanium |
| Wolfram | mycount | [v2.9.0](https://github.com/NadimGhaznavi/mycount/tree/v2.9.0) | Tungsten |
| Uran | snake-web-code | [v5.1.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.1.0) | Uranium |
| Vanadium | devlog | [v0.2.0](https://github.com/NadimGhaznavi/devlog/tree/v0.2.0) | Vanadium |
| Xenon | devlog | [v0.7.1](https://github.com/NadimGhaznavi/devlog/tree/v0.7.1) | Xenon |
| Ytterbium | r3el | [v0.11.2](https://github.com/NadimGhaznavi/r3el/tree/v0.11.2) | Ytterbium |
| Yttrium | devlog | [v0.5.1](https://github.com/NadimGhaznavi/devlog/tree/v0.5.1) | Yttrium |
| Zink | bmforge | [v0.10.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.10.1) | Zinc |
| Zirconium | devlog | [v0.5.3](https://github.com/NadimGhaznavi/devlog/tree/v0.5.3) | Zirconium |
