---
layout: single
author_profile: true
title: "全速运转的软件开发生命周期"
date: 2026-12-18
lang: zh-CN
locale: zh-CN
language_name: 简体中文
translation_key: high-speed-sdlc
permalink: /zh-CN/journal/high-speed-sdlc/
category: journal
tags:
  - Blog
  - AI SDLC
  - SDLC
---

2026 年 11 月初，[谷歌改了给新版模型起名的规矩](https://dev.to/evgenii_zinner/why-did-google-swap-version-numbers-for-the-periodic-table-gemini-4-hydrogen-neon-and-carbon-4gfa)。一夜之间，这些模型就有了新名字，分别叫 Argon（氩）、Carbon（碳）、Neon（氖）和 Hydrogen（氢）。他们肯定是听说了我在做的事，偷走了我的点子 ;) 这份名单我早就从头到尾用过一遍了。

说实话，我还真没想到，给版本起名得时不时换个新主题，居然这么费脑筋。眼下我正挨个儿用地质学术语，比如 [Slate](https://github.com/NadimGhaznavi/bmforge/releases/tag/v0.27.0)（板岩）、[Talus](https://github.com/NadimGhaznavi/bmsmtp/releases/tag/v0.2.0)（岩屑堆）和 [Uplift](https://github.com/NadimGhaznavi/ax3l/releases/tag/v5.2.5)（隆升）。

我经常发新版本。[过去 60 天里，我给 20 个项目一共发布了 334 个版本](/zh-CN/journal/high-speed-recent-releases/)。我干活快，效率极高，做成了不少事。搭建、升级、维护和优化计算环境，这些活儿我干了差不多 35 年。如今，我把 AI 也融入了自己的工作流程。

现在，不管做什么技术活儿，我都像背上了喷气背包。

![每月发布的版本数](/images/2026-12-18-releases-per-month.png)

光看上面这张图，根本看不出我这段时间到底做了多少事。

AI 擅长写代码，搞基础设施也是一把好手。我在企业 IT 领域干了二十多年，主要跟 Linux 打交道。好的 IT 基础设施应该是什么样，我心里非常、非常清楚。AI 当了一回我的部署专家，用了不到一个小时就部署好了 FreeIPA、一个 K3s 集群和一个数据库集群。

可这并不意味着一切就绪，可以直接开用了。举个例子，我想用一个容器来查看 K3s 私有镜像仓库里的内容，光是搭建和配置这个容器就花了我将近 8 个小时。动手之前，我得先定好一系列规矩，比如访问凭据该怎么管理。前期要做的工作可不少。

我开发 [BMForge](https://bmforge.osoyalce.com)，就是为了让 AI 干活的方式符合我对企业运作方式的设想。BMForge 把我自己定下的标准提炼成 AI 技能，再把这些技能部署到我所有的项目中。这样一来，从编写软件到把软件部署到我的环境里，都有了统一的做法。

每做一个新项目，我都会顺手更新、完善 BMForge。我对这些技能进行版本管理，给每个版本打上标签。这样一轮接一轮，事情就越做越好，速度嘛，自然也越来越快。

| 元素 | 代码仓库 | Git 标签 | 版本名称 |
|---|---|---|---|
| 锕 | bmforge | [v0.17.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.17.1) | Actinium |
| 镅 | devlog | [v0.11.0](https://github.com/NadimGhaznavi/devlog/tree/v0.11.0) | Americium |
| 锑 | bmforge | [v0.12.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.2) | Antimony |
| 氩 | hydra_router | [v0.12.10](https://github.com/NadimGhaznavi/hydra_router/tree/v0.12.10) | Argon |
| 氩 | bmforge | [v0.6.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.6.0) | Argon |
| 砷 | devlog | [v0.4.0](https://github.com/NadimGhaznavi/devlog/tree/v0.4.0) | Arsenic |
| 砹 | bmforge | [v0.16.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.16.0) | Astatine |
| 钡 | bmforge | [v0.13.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.13.0) | Barium |
| 锫 | bmforge | [v0.18.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.18.0) | Berkelium |
| 铍 | r3el | [v6.11.0](https://github.com/NadimGhaznavi/r3el/tree/v6.11.0) | Beryllium |
| 铋 | snake-web-code | [v5.0.3](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.3) | Bismuth |
| 𬭛 | bmforge | [v0.21.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.0) | Bohrium |
| 硼 | bmforge | [v0.3.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.3.0) | Boron |
| 溴 | devlog | [v0.4.2](https://github.com/NadimGhaznavi/devlog/tree/v0.4.2) | Bromine |
| 镉 | bmforge | [v0.12.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.0) | Cadmium |
| 铯 | devlog | [v0.8.0](https://github.com/NadimGhaznavi/devlog/tree/v0.8.0) | Caesium |
| 钙 | bmforge | [v0.8.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.8.0) | Calcium |
| 锎 | NadimGhaznavi | [v0.1.2](https://github.com/NadimGhaznavi/NadimGhaznavi/tree/v0.1.2) | Californium |
| 碳 | cmdb | [v1.6.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.6.0) | Carbon |
| 铈 | r3el | [v6.11.1](https://github.com/NadimGhaznavi/r3el/tree/v6.11.1) | Cerium |
| 氯 | bmforge | [v0.5.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.5.0) | Chlorine |
| 铬 | devlog | [v0.2.1](https://github.com/NadimGhaznavi/devlog/tree/v0.2.1) | Chromium |
| 钴 | devlog | [v0.3.1](https://github.com/NadimGhaznavi/devlog/tree/v0.3.1) | Cobalt |
| 鿔 | mycount | [v3.1.0](https://github.com/NadimGhaznavi/mycount/tree/v3.1.0) | Copernicium |
| 铜 | bmforge | [v0.10.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.10.0) | Copper |
| 锔 | devlog | [v0.11.1](https://github.com/NadimGhaznavi/devlog/tree/v0.11.1) | Curium |
| 𫟼 | bmforge | [v0.21.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.2) | Darmstadtium |
| 𬭊 | bmcyber | [v0.2.0](https://github.com/NadimGhaznavi/bmcyber/tree/v0.2.0) | Dubnium |
| 镝 | disk-ha | [v2.4.1](https://github.com/NadimGhaznavi/disk-ha/tree/v2.4.1) | Dysprosium |
| 锿 | devlog | [v0.12.0](https://github.com/NadimGhaznavi/devlog/tree/v0.12.0) | Einsteinium |
| 铒 | bmdynip | [v2.3.1](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.1) | Erbium |
| 铕 | devlog | [v0.10.0](https://github.com/NadimGhaznavi/devlog/tree/v0.10.0) | Europium |
| 镄 | bmforge | [v0.19.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.19.0) | Fermium |
| 𫓧 | mycount | [v3.1.2](https://github.com/NadimGhaznavi/mycount/tree/v3.1.2) | Flerovium |
| 氟 | cmdb | [v1.8.1](https://github.com/NadimGhaznavi/cmdb/tree/v1.8.1) | Fluorine |
| 钫 | devlog | [v0.10.7](https://github.com/NadimGhaznavi/devlog/tree/v0.10.7) | Francium |
| 钆 | mycount | [v2.8.0](https://github.com/NadimGhaznavi/mycount/tree/v2.8.0) | Gadolinium |
| 镓 | devlog | [v0.3.4](https://github.com/NadimGhaznavi/devlog/tree/v0.3.4) | Gallium |
| 锗 | bmforge | [v0.11.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.11.0) | Germanium |
| 金 | bmdynip | [v2.3.2](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.2) | Gold |
| 铪 | devlog | [v0.10.1](https://github.com/NadimGhaznavi/devlog/tree/v0.10.1) | Hafnium |
| 𬭶 | bmcyber | [v0.3.1](https://github.com/NadimGhaznavi/bmcyber/tree/v0.3.1) | Hassium |
| 氦 | bmgeoip | [v1.4.0](https://github.com/NadimGhaznavi/bmgeoip/tree/v1.4.0) | Helium |
| 钬 | bmgeoip | [v1.4.1](https://github.com/NadimGhaznavi/bmgeoip/tree/v1.4.1) | Holmium |
| 氢 | bmdynip | [v2.3.0](https://github.com/NadimGhaznavi/bmdynip/tree/v2.3.0) | Hydrogen |
| 铟 | devlog | [v0.7.0](https://github.com/NadimGhaznavi/devlog/tree/v0.7.0) | Indium |
| 碘 | cmdb | [v1.11.1](https://github.com/NadimGhaznavi/cmdb/tree/v1.11.1) | Iodine |
| 铱 | mycount | [v2.9.1](https://github.com/NadimGhaznavi/mycount/tree/v2.9.1) | Iridium |
| 铁 | devlog | [v0.3.0](https://github.com/NadimGhaznavi/devlog/tree/v0.3.0) | Iron |
| 氪 | devlog | [v0.4.3](https://github.com/NadimGhaznavi/devlog/tree/v0.4.3) | Krypton |
| 镧 | bmforge | [v0.14.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.14.0) | Lanthanum |
| 铹 | devlog | [v0.12.1](https://github.com/NadimGhaznavi/devlog/tree/v0.12.1) | Lawrencium |
| 铅 | snake-web-code | [v5.0.2](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.2) | Lead |
| 锂 | disk-ha | [v2.4.0](https://github.com/NadimGhaznavi/disk-ha/tree/v2.4.0) | Lithium |
| 𫟷 | bmforge | [v0.22.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.22.2) | Livermorium |
| 镥 | mycount | [v2.8.1](https://github.com/NadimGhaznavi/mycount/tree/v2.8.1) | Lutetium |
| 镁 | cmdb | [v1.10.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.10.0) | Magnesium |
| 锰 | cmdb | [v1.11.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.11.0) | Manganese |
| 鿏 | bmforge | [v0.21.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.21.1) | Meitnerium |
| 钔 | bmforge | [v0.19.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.19.1) | Mendelevium |
| 汞 | snake-web-code | [v5.0.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.0) | Mercury |
| 钼 | devlog | [v0.5.5](https://github.com/NadimGhaznavi/devlog/tree/v0.5.5) | Molybdenum |
| 镆 | bmforge | [v0.22.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.22.0) | Moscovium |
| 钕 | devlog | [v0.9.1](https://github.com/NadimGhaznavi/devlog/tree/v0.9.1) | Neodymium |
| 氖 | mycount | [v2.6.1](https://github.com/NadimGhaznavi/mycount/tree/v2.6.1) | Neon |
| 镎 | devlog | [v0.10.9](https://github.com/NadimGhaznavi/devlog/tree/v0.10.9) | Neptunium |
| 镍 | devlog | [v0.3.2](https://github.com/NadimGhaznavi/devlog/tree/v0.3.2) | Nickel |
| 鿭 | mycount | [v3.1.1](https://github.com/NadimGhaznavi/mycount/tree/v3.1.1) | Nihonium |
| 铌 | devlog | [v0.5.4](https://github.com/NadimGhaznavi/devlog/tree/v0.5.4) | Niobium |
| 氮 | cmdb | [v1.7.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.7.0) | Nitrogen |
| 锘 | bmcyber | [v0.1.0](https://github.com/NadimGhaznavi/bmcyber/tree/v0.1.0) | Nobelium |
| 鿫 | devlog | [v0.13.0](https://github.com/NadimGhaznavi/devlog/tree/v0.13.0) | Oganesson |
| 锇 | NadimGhaznavi | [v0.1.1](https://github.com/NadimGhaznavi/NadimGhaznavi/tree/v0.1.1) | Osmium |
| 氧 | cmdb | [v1.8.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.8.0) | Oxygen |
| 钯 | devlog | [v0.6.0](https://github.com/NadimGhaznavi/devlog/tree/v0.6.0) | Palladium |
| 磷 | bmforge | [v0.4.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.4.1) | Phosphorus |
| 铂 | r3el | [v6.12.0](https://github.com/NadimGhaznavi/r3el/tree/v6.12.0) | Platinum |
| 钚 | devlog | [v0.10.10](https://github.com/NadimGhaznavi/devlog/tree/v0.10.10) | Plutonium |
| 钋 | devlog | [v0.10.3](https://github.com/NadimGhaznavi/devlog/tree/v0.10.3) | Polonium |
| 钾 | bmforge | [v0.7.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.7.0) | Potassium |
| 镨 | devlog | [v0.9.0](https://github.com/NadimGhaznavi/devlog/tree/v0.9.0) | Praseodymium |
| 钷 | devlog | [v0.9.2](https://github.com/NadimGhaznavi/devlog/tree/v0.9.2) | Promethium |
| 镤 | snake-web-code | [v5.0.5](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.5) | Protactinium |
| 镭 | devlog | [v0.10.8](https://github.com/NadimGhaznavi/devlog/tree/v0.10.8) | Radium |
| 氡 | devlog | [v0.10.6](https://github.com/NadimGhaznavi/devlog/tree/v0.10.6) | Radon |
| 铼 | NadimGhaznavi | [v0.1.0](https://github.com/NadimGhaznavi/NadimGhaznavi/tree/v0.1.0) | Rhenium |
| 铑 | bmforge | [v0.11.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.11.1) | Rhodium |
| 𬬭 | mycount | [v3.0.0](https://github.com/NadimGhaznavi/mycount/tree/v3.0.0) | Roentgenium |
| 铷 | devlog | [v0.4.4](https://github.com/NadimGhaznavi/devlog/tree/v0.4.4) | Rubidium |
| 钌 | devlog | [v0.5.7](https://github.com/NadimGhaznavi/devlog/tree/v0.5.7) | Ruthenium |
| 𬬻 | bmforge | [v0.20.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.20.0) | Rutherfordium |
| 钐 | devlog | [v0.9.3](https://github.com/NadimGhaznavi/devlog/tree/v0.9.3) | Samarium |
| 钪 | bmforge | [v0.8.2](https://github.com/NadimGhaznavi/bmforge/tree/v0.8.2) | Scandium |
| 𬭳 | bmcyber | [v0.3.0](https://github.com/NadimGhaznavi/bmcyber/tree/v0.3.0) | Seaborgium |
| 硒 | devlog | [v0.4.1](https://github.com/NadimGhaznavi/devlog/tree/v0.4.1) | Selenium |
| 硅 | bmforge | [v0.4.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.4.0) | Silicon |
| 银 | mycount | [v2.7.0](https://github.com/NadimGhaznavi/mycount/tree/v2.7.0) | Silver |
| 钠 | cmdb | [v1.9.0](https://github.com/NadimGhaznavi/cmdb/tree/v1.9.0) | Sodium |
| 锶 | devlog | [v0.5.0](https://github.com/NadimGhaznavi/devlog/tree/v0.5.0) | Strontium |
| 硫 | snake-web-code | [v4.4.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v4.4.0) | Sulfur |
| 钽 | bmforge | [v0.15.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.15.0) | Tantalum |
| 可能是锝 | devlog | [v0.5.6](https://github.com/NadimGhaznavi/devlog/tree/v0.5.6) | Technelium |
| 碲 | bmforge | [v0.12.3](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.3) | Tellurium |
| 鿬 | mycount | [v3.2.0](https://github.com/NadimGhaznavi/mycount/tree/v3.2.0) | Tennessine |
| 铽 | bmforge | [v0.14.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.14.1) | Terbium |
| 铊 | snake-web-code | [v5.0.1](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.1) | Thallium |
| 钍 | snake-web-code | [v5.0.4](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.0.4) | Thorium |
| 铥 | bmca | [v1.0.1](https://github.com/NadimGhaznavi/bmca/tree/v1.0.1) | Thulium |
| 铥 | ax3l | [v3.1.2](https://github.com/NadimGhaznavi/ax3l/tree/v3.1.2) | Thulium |
| 锡 | bmforge | [v0.12.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.12.1) | Tin |
| 钛 | bmforge | [v0.9.0](https://github.com/NadimGhaznavi/bmforge/tree/v0.9.0) | Titanium |
| 钨 | mycount | [v2.9.0](https://github.com/NadimGhaznavi/mycount/tree/v2.9.0) | Tungsten |
| 铀 | snake-web-code | [v5.1.0](https://github.com/NadimGhaznavi/snake-web-code/tree/v5.1.0) | Uranium |
| 钒 | devlog | [v0.2.0](https://github.com/NadimGhaznavi/devlog/tree/v0.2.0) | Vanadium |
| 氙 | devlog | [v0.7.1](https://github.com/NadimGhaznavi/devlog/tree/v0.7.1) | Xenon |
| 镱 | r3el | [v0.11.2](https://github.com/NadimGhaznavi/r3el/tree/v0.11.2) | Ytterbium |
| 钇 | devlog | [v0.5.1](https://github.com/NadimGhaznavi/devlog/tree/v0.5.1) | Yttrium |
| 锌 | bmforge | [v0.10.1](https://github.com/NadimGhaznavi/bmforge/tree/v0.10.1) | Zinc |
| 锆 | devlog | [v0.5.3](https://github.com/NadimGhaznavi/devlog/tree/v0.5.3) | Zirconium |
