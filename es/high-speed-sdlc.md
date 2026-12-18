---
layout: single
author_profile: true
title: "El ciclo de vida del desarrollo de software a toda velocidad"
date: 2026-12-18
lang: es
locale: es
language_name: Español
translation_key: high-speed-sdlc
permalink: /es/journal/high-speed-sdlc/
category: journal
tags:
  - Blog
  - AI SDLC
  - SDLC
---

A principios de noviembre de 2026, [Google cambió la forma de nombrar las nuevas versiones de sus modelos](https://dev.to/evgenii_zinner/why-did-google-swap-version-numbers-for-the-periodic-table-gemini-4-hydrogen-neon-and-carbon-4gfa). De repente se llamaban Argon, Carbon, Neon y Hydrogen. Está claro que se enteraron de lo que andaba haciendo y me robaron la idea ;) Yo ya había agotado esa lista hacía siglos.

La verdad, ¿quién iba a pensar que costaría tanto dar con un tema nuevo cada vez que se me acaban los nombres? Ahora voy por los términos de geología ([Slate](https://github.com/NadimGhaznavi/bmforge/releases/tag/v0.27.0), [Talus](https://github.com/NadimGhaznavi/bmsmtp/releases/tag/v0.2.0), [Uplift](https://github.com/NadimGhaznavi/ax3l/releases/tag/v5.2.5)).

Publico versiones a menudo. [En los últimos 60 días he publicado 334 versiones de 20 proyectos](/es/journal/high-speed-recent-releases/). Trabajo a toda velocidad, soy sumamente productivo y saco un montón de trabajo adelante. Llevo unos 35 años montando, actualizando, manteniendo y optimizando entornos informáticos. Ahora la IA forma parte de mi flujo de trabajo.

Ahora, cada vez que me pongo con una tarea técnica, es como si llevara una mochila propulsora.

![Versiones publicadas por mes](/images/2026-12-18-releases-per-month.png)

La gráfica de arriba apenas da una idea de todo lo que he estado haciendo.

A la IA se le da bien programar y también se le da bien la infraestructura. Llevo más de dos décadas trabajando en informática empresarial, principalmente con Linux, y tengo muy, muy claro cómo debe ser una buena infraestructura informática. La IA hizo de especialista en despliegues y en menos de una hora me instaló FreeIPA, un clúster de K3s y otro de bases de datos.

Eso no quiere decir que ya esté todo listo. Por ejemplo, tardé casi ocho horas en instalar y configurar un contenedor que me permitiera ver el contenido de mi repositorio privado de imágenes para K3s. Antes tuve que definir, entre otras cosas, mis políticas de gestión de credenciales. Hay mucho trabajo previo.

Creé [BMForge](https://bmforge.osoyalce.com) para que la forma en que la IA hace el trabajo se ajuste a mi visión de cómo debería funcionar una empresa. BMForge convierte mis propios estándares en skills de IA que se instalan en todos mis proyectos. Así tengo una forma estándar tanto de escribir software como de desplegarlo en mi entorno.

A medida que trabajo en nuevos proyectos, voy actualizando y puliendo BMForge. Llevo un control de las versiones de los skills y etiqueto cada una. Así se forma un ciclo en el que cada vez hago las cosas mejor. Y, por supuesto, cada vez más rápido.

| Elemento | Repositorio | Etiqueta de Git | Nombre de la versión |
|---|---|---|---|
| Actinio | bmforge | [v0.17.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.17.1) | Actinium |
| Americio | devlog | [v0.11.0](https://github.com/NadimGhaznavi/devlog/tree/v0.11.0) | Americium |
| Antimonio | bmforge | [v0.12.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.2) | Antimony |
| Argón | hydra_router | [v0.12.10](https://github.com/NadimGhaznavi/hydra_router/tree/v0.12.10) | Argon |
| Argón | bmforge | [v0.6.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.6.0) | Argon |
| Arsénico | devlog | [v0.4.0](https://github.com/NadimGhaznavi/devlog/tree/v0.4.0) | Arsenic |
| Astato | bmforge | [v0.16.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.16.0) | Astatine |
| Bario | bmforge | [v0.13.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.13.0) | Barium |
| Berkelio | bmforge | [v0.18.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.18.0) | Berkelium |
| Berilio | r3el | [v6.11.0](https://github.com/NadimGhaznavi/r3el/tree/v6.11.0) | Beryllium |
| Bismuto | snake-web-code | [v5.0.3](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.3) | Bismuth |
| Bohrio | bmforge | [v0.21.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.0) | Bohrium |
| Boro | bmforge | [v0.3.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.3.0) | Boron |
| Bromo | devlog | [v0.4.2](https://github.com/NadimGhaznavi/devlog/tree/v0.4.2) | Bromine |
| Cadmio | bmforge | [v0.12.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.0) | Cadmium |
| Cesio | devlog | [v0.8.0](https://github.com/NadimGhaznavi/devlog/tree/v0.8.0) | Caesium |
| Calcio | bmforge | [v0.8.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.8.0) | Calcium |
| Californio | NadimGhaznavi | [v0.1.2](https://github.com/NadimGhaznavi/NadimGhaznavi/tree/v0.1.2) | Californium |
| Carbono | cmdb | [v1.6.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.6.0) | Carbon |
| Cerio | r3el | [v6.11.1](https://github.com/NadimGhaznavi/r3el/tree/v6.11.1) | Cerium |
| Cloro | bmforge | [v0.5.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.5.0) | Chlorine |
| Cromo | devlog | [v0.2.1](https://github.com/NadimGhaznavi/devlog/tree/v0.2.1) | Chromium |
| Cobalto | devlog | [v0.3.1](https://github.com/NadimGhaznavi/devlog/tree/v0.3.1) | Cobalt |
| Copernicio | mycount | [v3.1.0](https://github.com/NadimGhaznavi/mycount/tree/v3.1.0) | Copernicium |
| Cobre | bmforge | [v0.10.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.10.0) | Copper |
| Curio | devlog | [v0.11.1](https://github.com/NadimGhaznavi/devlog/tree/v0.11.1) | Curium |
| Darmstatio | bmforge | [v0.21.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.2) | Darmstadtium |
| Dubnio | bmcyber | [v0.2.0](https://github.com/NadimGhaznavi/bmcyber/tree/v0.2.0) | Dubnium |
| Disprosio | disk-ha | [v2.4.1](https://github.com/NadimGhaznavi/disk-ha/tree/v2.4.1) | Dysprosium |
| Einstenio | devlog | [v0.12.0](https://github.com/NadimGhaznavi/devlog/tree/v0.12.0) | Einsteinium |
| Erbio | bmdynip | [v2.3.1](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.1) | Erbium |
| Europio | devlog | [v0.10.0](https://github.com/NadimGhaznavi/devlog/tree/v0.10.0) | Europium |
| Fermio | bmforge | [v0.19.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.19.0) | Fermium |
| Flerovio | mycount | [v3.1.2](https://github.com/NadimGhaznavi/mycount/tree/v3.1.2) | Flerovium |
| Flúor | cmdb | [v1.8.1](https://github.com/NadimGhaznavi/cmdb/tree/v1.8.1) | Fluorine |
| Francio | devlog | [v0.10.7](https://github.com/NadimGhaznavi/devlog/tree/v0.10.7) | Francium |
| Gadolinio | mycount | [v2.8.0](https://github.com/NadimGhaznavi/mycount/tree/v2.8.0) | Gadolinium |
| Galio | devlog | [v0.3.4](https://github.com/NadimGhaznavi/devlog/tree/v0.3.4) | Gallium |
| Germanio | bmforge | [v0.11.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.11.0) | Germanium |
| Oro | bmdynip | [v2.3.2](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.2) | Gold |
| Hafnio | devlog | [v0.10.1](https://github.com/NadimGhaznavi/devlog/tree/v0.10.1) | Hafnium |
| Hasio | bmcyber | [v0.3.1](https://github.com/NadimGhaznavi/bmcyber/tree/v0.3.1) | Hassium |
| Helio | bmgeoip | [v1.4.0](https://github.com/NadimGhaznavi/bmgeoip/tree/v1.4.0) | Helium |
| Holmio | bmgeoip | [v1.4.1](https://github.com/NadimGhaznavi/bmgeoip/tree/v1.4.1) | Holmium |
| Hidrógeno | bmdynip | [v2.3.0](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.0) | Hydrogen |
| Indio | devlog | [v0.7.0](https://github.com/NadimGhaznavi/devlog/tree/v0.7.0) | Indium |
| Yodo | cmdb | [v1.11.1](https://github.com/NadimGhaznavi/cmdb/tree/v1.11.1) | Iodine |
| Iridio | mycount | [v2.9.1](https://github.com/NadimGhaznavi/mycount/tree/v2.9.1) | Iridium |
| Hierro | devlog | [v0.3.0](https://github.com/NadimGhaznavi/devlog/tree/v0.3.0) | Iron |
| Kriptón | devlog | [v0.4.3](https://github.com/NadimGhaznavi/devlog/tree/v0.4.3) | Krypton |
| Lantano | bmforge | [v0.14.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.14.0) | Lanthanum |
| Lawrencio | devlog | [v0.12.1](https://github.com/NadimGhaznavi/devlog/tree/v0.12.1) | Lawrencium |
| Plomo | snake-web-code | [v5.0.2](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.2) | Lead |
| Litio | disk-ha | [v2.4.0](https://github.com/NadimGhaznavi/disk-ha/tree/v2.4.0) | Lithium |
| Livermorio | bmforge | [v0.22.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.22.2) | Livermorium |
| Lutecio | mycount | [v2.8.1](https://github.com/NadimGhaznavi/mycount/tree/v2.8.1) | Lutetium |
| Magnesio | cmdb | [v1.10.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.10.0) | Magnesium |
| Manganeso | cmdb | [v1.11.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.11.0) | Manganese |
| Meitnerio | bmforge | [v0.21.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.1) | Meitnerium |
| Mendelevio | bmforge | [v0.19.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.19.1) | Mendelevium |
| Mercurio | snake-web-code | [v5.0.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.0) | Mercury |
| Molibdeno | devlog | [v0.5.5](https://github.com/NadimGhaznavi/devlog/tree/v0.5.5) | Molybdenum |
| Moscovio | bmforge | [v0.22.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.22.0) | Moscovium |
| Neodimio | devlog | [v0.9.1](https://github.com/NadimGhaznavi/devlog/tree/v0.9.1) | Neodymium |
| Neón | mycount | [v2.6.1](https://github.com/NadimGhaznavi/mycount/tree/v2.6.1) | Neon |
| Neptunio | devlog | [v0.10.9](https://github.com/NadimGhaznavi/devlog/tree/v0.10.9) | Neptunium |
| Níquel | devlog | [v0.3.2](https://github.com/NadimGhaznavi/devlog/tree/v0.3.2) | Nickel |
| Nihonio | mycount | [v3.1.1](https://github.com/NadimGhaznavi/mycount/tree/v3.1.1) | Nihonium |
| Niobio | devlog | [v0.5.4](https://github.com/NadimGhaznavi/devlog/tree/v0.5.4) | Niobium |
| Nitrógeno | cmdb | [v1.7.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.7.0) | Nitrogen |
| Nobelio | bmcyber | [v0.1.0](https://github.com/NadimGhaznavi/bmcyber/tree/v0.1.0) | Nobelium |
| Oganesón | devlog | [v0.13.0](https://github.com/NadimGhaznavi/devlog/tree/v0.13.0) | Oganesson |
| Osmio | NadimGhaznavi | [v0.1.1](https://github.com/NadimGhaznavi/NadimGhaznavi/tree/v0.1.1) | Osmium |
| Oxígeno | cmdb | [v1.8.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.8.0) | Oxygen |
| Paladio | devlog | [v0.6.0](https://github.com/NadimGhaznavi/devlog/tree/v0.6.0) | Palladium |
| Fósforo | bmforge | [v0.4.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.4.1) | Phosphorus |
| Platino | r3el | [v6.12.0](https://github.com/NadimGhaznavi/r3el/tree/v6.12.0) | Platinum |
| Plutonio | devlog | [v0.10.10](https://github.com/NadimGhaznavi/devlog/tree/v0.10.10) | Plutonium |
| Polonio | devlog | [v0.10.3](https://github.com/NadimGhaznavi/devlog/tree/v0.10.3) | Polonium |
| Potasio | bmforge | [v0.7.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.7.0) | Potassium |
| Praseodimio | devlog | [v0.9.0](https://github.com/NadimGhaznavi/devlog/tree/v0.9.0) | Praseodymium |
| Prometio | devlog | [v0.9.2](https://github.com/NadimGhaznavi/devlog/tree/v0.9.2) | Promethium |
| Protactinio | snake-web-code | [v5.0.5](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.5) | Protactinium |
| Radio | devlog | [v0.10.8](https://github.com/NadimGhaznavi/devlog/tree/v0.10.8) | Radium |
| Radón | devlog | [v0.10.6](https://github.com/NadimGhaznavi/devlog/tree/v0.10.6) | Radon |
| Renio | NadimGhaznavi | [v0.1.0](https://github.com/NadimGhaznavi/NadimGhaznavi/tree/v0.1.0) | Rhenium |
| Rodio | bmforge | [v0.11.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.11.1) | Rhodium |
| Roentgenio | mycount | [v3.0.0](https://github.com/NadimGhaznavi/mycount/tree/v3.0.0) | Roentgenium |
| Rubidio | devlog | [v0.4.4](https://github.com/NadimGhaznavi/devlog/tree/v0.4.4) | Rubidium |
| Rutenio | devlog | [v0.5.7](https://github.com/NadimGhaznavi/devlog/tree/v0.5.7) | Ruthenium |
| Rutherfordio | bmforge | [v0.20.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.20.0) | Rutherfordium |
| Samario | devlog | [v0.9.3](https://github.com/NadimGhaznavi/devlog/tree/v0.9.3) | Samarium |
| Escandio | bmforge | [v0.8.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.8.2) | Scandium |
| Seaborgio | bmcyber | [v0.3.0](https://github.com/NadimGhaznavi/bmcyber/tree/v0.3.0) | Seaborgium |
| Selenio | devlog | [v0.4.1](https://github.com/NadimGhaznavi/devlog/tree/v0.4.1) | Selenium |
| Silicio | bmforge | [v0.4.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.4.0) | Silicon |
| Plata | mycount | [v2.7.0](https://github.com/NadimGhaznavi/mycount/tree/v2.7.0) | Silver |
| Sodio | cmdb | [v1.9.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.9.0) | Sodium |
| Estroncio | devlog | [v0.5.0](https://github.com/NadimGhaznavi/devlog/tree/v0.5.0) | Strontium |
| Azufre | snake-web-code | [v4.4.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v4.4.0) | Sulfur |
| Tantalio | bmforge | [v0.15.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.15.0) | Tantalum |
| Probablemente tecnecio | devlog | [v0.5.6](https://github.com/NadimGhaznavi/devlog/tree/v0.5.6) | Technelium |
| Telurio | bmforge | [v0.12.3](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.3) | Tellurium |
| Teneso | mycount | [v3.2.0](https://github.com/NadimGhaznavi/mycount/tree/v3.2.0) | Tennessine |
| Terbio | bmforge | [v0.14.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.14.1) | Terbium |
| Talio | snake-web-code | [v5.0.1](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.1) | Thallium |
| Torio | snake-web-code | [v5.0.4](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.4) | Thorium |
| Tulio | bmca | [v1.0.1](https://github.com/NadimGhaznavi/bmca/tree/v1.0.1) | Thulium |
| Tulio | ax3l | [v3.1.2](https://github.com/NadimGhaznavi/ax3l/tree/v3.1.2) | Thulium |
| Estaño | bmforge | [v0.12.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.1) | Tin |
| Titanio | bmforge | [v0.9.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.9.0) | Titanium |
| Wolframio | mycount | [v2.9.0](https://github.com/NadimGhaznavi/mycount/tree/v2.9.0) | Tungsten |
| Uranio | snake-web-code | [v5.1.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.1.0) | Uranium |
| Vanadio | devlog | [v0.2.0](https://github.com/NadimGhaznavi/devlog/tree/v0.2.0) | Vanadium |
| Xenón | devlog | [v0.7.1](https://github.com/NadimGhaznavi/devlog/tree/v0.7.1) | Xenon |
| Iterbio | r3el | [v0.11.2](https://github.com/NadimGhaznavi/r3el/tree/v0.11.2) | Ytterbium |
| Itrio | devlog | [v0.5.1](https://github.com/NadimGhaznavi/devlog/tree/v0.5.1) | Yttrium |
| Zinc | bmforge | [v0.10.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.10.1) | Zinc |
| Circonio | devlog | [v0.5.3](https://github.com/NadimGhaznavi/devlog/tree/v0.5.3) | Zirconium |
