---
layout: article
title: "Cómo gestionar la productividad de la IA"
date: 2026-12-25
lang: es
locale: es
language_name: Español
translation_key: managing-ai-productivity
permalink: /es/journal/managing-ai-productivity/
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

La semana pasada conté cómo [publiqué 334 versiones de 20 proyectos en 60 días](/es/journal/high-speed-sdlc/). Gracias a la IA soy **MUCHO** más productivo.

Entonces caí en la cuenta de que también me toca dar soporte a los 20 proyectos.

## ¿Quién paga el soporte?

Supongamos que en una tarde de *vibe coding* consigo montar una aplicación bastante impresionante y que la empresa la usa durante cinco años. ¿Cuánto dinero me he ahorrado?

Depende de a qué dedique los próximos cinco años.

Cuando calculo el **coste total de propiedad (TCO)**, esa tarde es la primera partida de una factura larguísima. Hay que contar la infraestructura, las actualizaciones, la corrección de errores y el tiempo que pierde la gente cuando la aplicación deja de funcionar. Y ahora hay que sumar lo que cuestan los tokens de IA que consumo para darle soporte.

Pensemos en algo tan cotidiano como conectarse a una base de datos. Supongamos que la IA escribe el código para hacerlo en una aplicación y que en la siguiente se le ocurre una forma un poco distinta de hacerlo. Las dos funcionan. Ahora imaginemos que la he dejado hacer eso 20 veces y que tengo que cambiar la forma en que esas aplicaciones reaccionan cuando se corta la conexión con la base de datos.

El contador ya está en marcha antes de que la IA escriba una sola línea de código para solucionar el problema. Gasta un montón de tokens leyendo el código y averiguando cómo funciona cada una de las implementaciones. Luego tiene que escribir las correcciones y probarlas. Y cada hora que paso revisando y desplegando esos cambios es una hora que no puedo dedicar a otra cosa.

Eso es la deriva arquitectónica. El tiempo que me ahorré al desarrollar el software puedo acabar pagándolo con creces al darle soporte.

## Mi casa, mis reglas

En [Bear & Moose](https://www.osoyalce.com/) estoy montando un entorno informático estandarizado con una nube privada de K3s, FreeIPA y un clúster de MariaDB Galera. También necesito una forma de explicarle a la IA cómo quiero que construya mis aplicaciones. Ahí entra en juego [BMForge](/es/journal/bm-forge-project/). He plasmado mis decisiones de arquitectura y mi forma de aplicar el *Proceso Unificado de Desarrollo de Software* en una serie de skills de IA que utilizo en todos mis proyectos.

Por ejemplo, el skill de bases de datos de BMForge le indica a la IA que use en cada aplicación una copia sin modificar del mismo gestor de bases de datos, `DbMgr.py`. Cada aplicación tiene su propio código SQL. El gestor se encarga de la conexión.

Ahora solo tengo que averiguar una vez cómo resolver el problema del corte de conexión. Sigo teniendo que probar y desplegar la solución en cada aplicación afectada, pero ¿cuántas veces quiero pagarle a la IA para que averigüe cómo me conecto a MariaDB?

Con una me basta.

Montar toda esta infraestructura también cuesta tiempo y tokens. Al final del día no tengo una aplicación nueva y vistosa que enseñar. Lo que espero a cambio es que la factura del soporte de los 20 proyectos sea más baja año tras año.

Astra 6.3 me ha ayudado muchísimo con la administración de sistemas y el despliegue de la infraestructura. La IA ayudándome a sacarle partido a la IA.

¡A lo mejor la mejora recursiva de la infraestructura, o *RII* por sus siglas en inglés, es lo próximo que se pone de moda! No lo descarto.
