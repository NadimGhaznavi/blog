---
title: "High Speed Software Development Lifecycle"
date: 2026-12-18
lang: en
language_name: English
translation_key: high-speed-sdlc
permalink: /journal/high-speed-sdlc/
category: journal
tags:
  - Blog
  - AI SDLC
  - SDLC
---

Back in early November 2026, Google changed it's naming convention for it's model release names[1](https://dev.to/evgenii_zinner/why-did-google-swap-version-numbers-for-the-periodic-table-gemini-4-hydrogen-neon-and-carbon-4gfa). Suddenly they were branded as Argon, Carbon, Neon, and Hydrogen. They obviously heard about my work and stole my idea ;) I worked my way through that list ages ago.

Frankly, it's a weird challenge to come up with new name types. Right now I'm working my way through geology related terms ([Slate](https://github.com/NadimGhaznavi/bmforge/releases/tag/v0.27.0), [Talus](https://github.com/NadimGhaznavi/bmsmtp/releases/tag/v0.2.0), [Uplift](https://github.com/NadimGhaznavi/ax3l/releases/tag/v5.2.5)).

I release often. I've cut [334 releases across 20 projects in the last 60 days]({% post_url 2026-12-18-recent-releases %}). I am high-speed, I am extremely productive, I've done. I've been building, upgrading, supporting and optimzing computing environments for about 35 years. With AI integrated into my workflow.

I now have a jetpack for all of my technical work.

![Releases per month](/images/2026-12-18-releases-per-month.png)

The image above really doesn't begin to capture the work I've been doing.

AI isn't just good at code, it's good at infrastructure as well. With over two decades of enterprise IT experience working primarily with Linux, I have a very, very clear picture of what good computing infrastructure looks like. AI has acted as a deployment specialist able to deploy FreeIPA, a K3s cluster, and a database cluster in less than an hour.

That doesn't mean you're ready to go. For example, I took the better part of 8 hours to setup and configure a container to view my private K3s images repository. To do that, I first needed to define my policies with respect to credentials, for example. There'a lot of up-front work. 

I created [BMForge](https://bmforge.osoyalce.com) to bridge the gap between my vision of how an enterprise should operate and how AI does the work. It distills my human standards into AI skills that are deployed into all of my projects. This provides a standard way not only to write software, but also how to deploy it in my environment.

As I work on new projects, I update and refine BMForge. Skills are versioned and tagged and so I have a continuous loop that just makes things better and better, not to mention faster and faster.

| Element | Repository | Git tag | Release name |
|---|---|---|---|
| Actinium | bmforge | [v0.17.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.17.1) | Actinium |
| Americium | devlog | [v0.11.0](https://github.com/NadimGhaznavi/devlog/tree/v0.11.0) | Americium |
| Antimony | bmforge | [v0.12.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.2) | Antimony |
| Argon | hydra_router | [v0.12.10](https://github.com/NadimGhaznavi/hydra_router/tree/v0.12.10) | Argon |
| Argon | bmforge | [v0.6.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.6.0) | Argon |
| Arsenic | devlog | [v0.4.0](https://github.com/NadimGhaznavi/devlog/tree/v0.4.0) | Arsenic |
| Astatine | bmforge | [v0.16.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.16.0) | Astatine |
| Barium | bmforge | [v0.13.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.13.0) | Barium |
| Berkelium | bmforge | [v0.18.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.18.0) | Berkelium |
| Beryllium | r3el | [v6.11.0](https://github.com/NadimGhaznavi/r3el/tree/v6.11.0) | Beryllium |
| Bismuth | snake-web-code | [v5.0.3](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.3) | Bismuth |
| Bohrium | bmforge | [v0.21.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.0) | Bohrium |
| Boron | bmforge | [v0.3.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.3.0) | Boron |
| Bromine | devlog | [v0.4.2](https://github.com/NadimGhaznavi/devlog/tree/v0.4.2) | Bromine |
| Cadmium | bmforge | [v0.12.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.0) | Cadmium |
| Caesium | devlog | [v0.8.0](https://github.com/NadimGhaznavi/devlog/tree/v0.8.0) | Caesium |
| Calcium | bmforge | [v0.8.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.8.0) | Calcium |
| Californium | NadimGhaznavi | [v0.1.2](https://github.com/NadimGhaznavi/NadimGhaznavi/tree/v0.1.2) | Californium |
| Carbon | cmdb | [v1.6.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.6.0) | Carbon |
| Cerium | r3el | [v6.11.1](https://github.com/NadimGhaznavi/r3el/tree/v6.11.1) | Cerium |
| Chlorine | bmforge | [v0.5.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.5.0) | Chlorine |
| Chromium | devlog | [v0.2.1](https://github.com/NadimGhaznavi/devlog/tree/v0.2.1) | Chromium |
| Cobalt | devlog | [v0.3.1](https://github.com/NadimGhaznavi/devlog/tree/v0.3.1) | Cobalt |
| Copernicium | mycount | [v3.1.0](https://github.com/NadimGhaznavi/mycount/tree/v3.1.0) | Copernicium |
| Copper | bmforge | [v0.10.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.10.0) | Copper |
| Curium | devlog | [v0.11.1](https://github.com/NadimGhaznavi/devlog/tree/v0.11.1) | Curium |
| Darmstadtium | bmforge | [v0.21.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.2) | Darmstadtium |
| Dubnium | bmcyber | [v0.2.0](https://github.com/NadimGhaznavi/bmcyber/tree/v0.2.0) | Dubnium |
| Dysprosium | disk-ha | [v2.4.1](https://github.com/NadimGhaznavi/disk-ha/tree/v2.4.1) | Dysprosium |
| Einsteinium | devlog | [v0.12.0](https://github.com/NadimGhaznavi/devlog/tree/v0.12.0) | Einsteinium |
| Erbium | bmdynip | [v2.3.1](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.1) | Erbium |
| Europium | devlog | [v0.10.0](https://github.com/NadimGhaznavi/devlog/tree/v0.10.0) | Europium |
| Fermium | bmforge | [v0.19.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.19.0) | Fermium |
| Flerovium | mycount | [v3.1.2](https://github.com/NadimGhaznavi/mycount/tree/v3.1.2) | Flerovium |
| Fluorine | cmdb | [v1.8.1](https://github.com/NadimGhaznavi/cmdb/tree/v1.8.1) | Fluorine |
| Francium | devlog | [v0.10.7](https://github.com/NadimGhaznavi/devlog/tree/v0.10.7) | Francium |
| Gadolinium | mycount | [v2.8.0](https://github.com/NadimGhaznavi/mycount/tree/v2.8.0) | Gadolinium |
| Gallium | devlog | [v0.3.4](https://github.com/NadimGhaznavi/devlog/tree/v0.3.4) | Gallium |
| Germanium | bmforge | [v0.11.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.11.0) | Germanium |
| Gold | bmdynip | [v2.3.2](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.2) | Gold |
| Hafnium | devlog | [v0.10.1](https://github.com/NadimGhaznavi/devlog/tree/v0.10.1) | Hafnium |
| Hassium | bmcyber | [v0.3.1](https://github.com/NadimGhaznavi/bmcyber/tree/v0.3.1) | Hassium |
| Helium | bmgeoip | [v1.4.0](https://github.com/NadimGhaznavi/bmgeoip/tree/v1.4.0) | Helium |
| Holmium | bmgeoip | [v1.4.1](https://github.com/NadimGhaznavi/bmgeoip/tree/v1.4.1) | Holmium |
| Hydrogen | bmdynip | [v2.3.0](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.0) | Hydrogen |
| Indium | devlog | [v0.7.0](https://github.com/NadimGhaznavi/devlog/tree/v0.7.0) | Indium |
| Iodine | cmdb | [v1.11.1](https://github.com/NadimGhaznavi/cmdb/tree/v1.11.1) | Iodine |
| Iridium | mycount | [v2.9.1](https://github.com/NadimGhaznavi/mycount/tree/v2.9.1) | Iridium |
| Iron | devlog | [v0.3.0](https://github.com/NadimGhaznavi/devlog/tree/v0.3.0) | Iron |
| Krypton | devlog | [v0.4.3](https://github.com/NadimGhaznavi/devlog/tree/v0.4.3) | Krypton |
| Lanthanum | bmforge | [v0.14.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.14.0) | Lanthanum |
| Lawrencium | devlog | [v0.12.1](https://github.com/NadimGhaznavi/devlog/tree/v0.12.1) | Lawrencium |
| Lead | snake-web-code | [v5.0.2](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.2) | Lead |
| Lithium | disk-ha | [v2.4.0](https://github.com/NadimGhaznavi/disk-ha/tree/v2.4.0) | Lithium |
| Livermorium | bmforge | [v0.22.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.22.2) | Livermorium |
| Lutetium | mycount | [v2.8.1](https://github.com/NadimGhaznavi/mycount/tree/v2.8.1) | Lutetium |
| Magnesium | cmdb | [v1.10.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.10.0) | Magnesium |
| Manganese | cmdb | [v1.11.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.11.0) | Manganese |
| Meitnerium | bmforge | [v0.21.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.1) | Meitnerium |
| Mendelevium | bmforge | [v0.19.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.19.1) | Mendelevium |
| Mercury | snake-web-code | [v5.0.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.0) | Mercury |
| Molybdenum | devlog | [v0.5.5](https://github.com/NadimGhaznavi/devlog/tree/v0.5.5) | Molybdenum |
| Moscovium | bmforge | [v0.22.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.22.0) | Moscovium |
| Neodymium | devlog | [v0.9.1](https://github.com/NadimGhaznavi/devlog/tree/v0.9.1) | Neodymium |
| Neon | mycount | [v2.6.1](https://github.com/NadimGhaznavi/mycount/tree/v2.6.1) | Neon |
| Neptunium | devlog | [v0.10.9](https://github.com/NadimGhaznavi/devlog/tree/v0.10.9) | Neptunium |
| Nickel | devlog | [v0.3.2](https://github.com/NadimGhaznavi/devlog/tree/v0.3.2) | Nickel |
| Nihonium | mycount | [v3.1.1](https://github.com/NadimGhaznavi/mycount/tree/v3.1.1) | Nihonium |
| Niobium | devlog | [v0.5.4](https://github.com/NadimGhaznavi/devlog/tree/v0.5.4) | Niobium |
| Nitrogen | cmdb | [v1.7.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.7.0) | Nitrogen |
| Nobelium | bmcyber | [v0.1.0](https://github.com/NadimGhaznavi/bmcyber/tree/v0.1.0) | Nobelium |
| Oganesson | devlog | [v0.13.0](https://github.com/NadimGhaznavi/devlog/tree/v0.13.0) | Oganesson |
| Osmium | NadimGhaznavi | [v0.1.1](https://github.com/NadimGhaznavi/NadimGhaznavi/tree/v0.1.1) | Osmium |
| Oxygen | cmdb | [v1.8.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.8.0) | Oxygen |
| Palladium | devlog | [v0.6.0](https://github.com/NadimGhaznavi/devlog/tree/v0.6.0) | Palladium |
| Phosphorus | bmforge | [v0.4.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.4.1) | Phosphorus |
| Platinum | r3el | [v6.12.0](https://github.com/NadimGhaznavi/r3el/tree/v6.12.0) | Platinum |
| Plutonium | devlog | [v0.10.10](https://github.com/NadimGhaznavi/devlog/tree/v0.10.10) | Plutonium |
| Polonium | devlog | [v0.10.3](https://github.com/NadimGhaznavi/devlog/tree/v0.10.3) | Polonium |
| Potassium | bmforge | [v0.7.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.7.0) | Potassium |
| Praseodymium | devlog | [v0.9.0](https://github.com/NadimGhaznavi/devlog/tree/v0.9.0) | Praseodymium |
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
| Selenium | devlog | [v0.4.1](https://github.com/NadimGhaznavi/devlog/tree/v0.4.1) | Selenium |
| Silicon | bmforge | [v0.4.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.4.0) | Silicon |
| Silver | mycount | [v2.7.0](https://github.com/NadimGhaznavi/mycount/tree/v2.7.0) | Silver |
| Sodium | cmdb | [v1.9.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.9.0) | Sodium |
| Strontium | devlog | [v0.5.0](https://github.com/NadimGhaznavi/devlog/tree/v0.5.0) | Strontium |
| Sulfur | snake-web-code | [v4.4.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v4.4.0) | Sulfur |
| Tantalum | bmforge | [v0.15.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.15.0) | Tantalum |
| Technetium (likely) | devlog | [v0.5.6](https://github.com/NadimGhaznavi/devlog/tree/v0.5.6) | Technelium |
| Tellurium | bmforge | [v0.12.3](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.3) | Tellurium |
| Tennessine | mycount | [v3.2.0](https://github.com/NadimGhaznavi/mycount/tree/v3.2.0) | Tennessine |
| Terbium | bmforge | [v0.14.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.14.1) | Terbium |
| Thallium | snake-web-code | [v5.0.1](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.1) | Thallium |
| Thorium | snake-web-code | [v5.0.4](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.4) | Thorium |
| Thulium | bmca | [v1.0.1](https://github.com/NadimGhaznavi/bmca/tree/v1.0.1) | Thulium |
| Thulium | ax3l | [v3.1.2](https://github.com/NadimGhaznavi/ax3l/tree/v3.1.2) | Thulium |
| Tin | bmforge | [v0.12.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.1) | Tin |
| Titanium | bmforge | [v0.9.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.9.0) | Titanium |
| Tungsten | mycount | [v2.9.0](https://github.com/NadimGhaznavi/mycount/tree/v2.9.0) | Tungsten |
| Uranium | snake-web-code | [v5.1.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.1.0) | Uranium |
| Vanadium | devlog | [v0.2.0](https://github.com/NadimGhaznavi/devlog/tree/v0.2.0) | Vanadium |
| Xenon | devlog | [v0.7.1](https://github.com/NadimGhaznavi/devlog/tree/v0.7.1) | Xenon |
| Ytterbium | r3el | [v0.11.2](https://github.com/NadimGhaznavi/r3el/tree/v0.11.2) | Ytterbium |
| Yttrium | devlog | [v0.5.1](https://github.com/NadimGhaznavi/devlog/tree/v0.5.1) | Yttrium |
| Zinc | bmforge | [v0.10.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.10.1) | Zinc |
| Zirconium | devlog | [v0.5.3](https://github.com/NadimGhaznavi/devlog/tree/v0.5.3) | Zirconium |
