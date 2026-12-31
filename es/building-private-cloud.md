---
layout: article
title: "Cómo monté mi propia nube privada"
date: 2026-12-31
lang: es
locale: es
language_name: Español
translation_key: building-private-cloud
permalink: /es/journal/building-private-cloud/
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

Llevo más de 20 años trabajando como arquitecto de sistemas y especialista en Linux. He pasado más de 17 años en entornos de grandes empresas y más de 12 en el sector financiero. He visto de todo, bueno y malo, en infraestructura, operaciones de TI, administración de bases de datos, almacenamiento y redes, en los equipos de desarrollo y, por supuesto, en las áreas de negocio.

Ahora puedo poner en práctica toda esa experiencia a la velocidad del rayo. ¡Ya tengo en marcha mi propia nube privada!

## De un contenedor a 35

Hace dos semanas escribí sobre [mi primer contenedor con K3s](/es/journal/first-container/). Era BMConHub, el catálogo de imágenes que aparece en el centro del diagrama. Hoy tengo **35 contenedores funcionando en 31 pods**.

[![K3s ejecuta 35 contenedores en 31 pods. En cuatro pods de MyCount conviven un colector y HAProxy. Las siete tareas programadas se muestran aparte.]({{ '/images/2026-12-31-private-cloud.es.svg' | relative_url }})]({{ '/images/2026-12-31-private-cloud.es.svg' | relative_url }})

¿Por qué hay cuatro contenedores más que pods? Fíjense en MyCount. Tengo dos pods que registran las visitas a mis sitios web en el entorno de desarrollo y otros dos en producción. En cada uno de esos cuatro pods se ejecutan un colector y HAProxy. Las siete tareas programadas que aparecen al pie del diagrama quedan fuera de la cuenta de 35.

## Mi propio departamento de TI

La verdad es que **sí** me entusiasma montar un departamento de TI ágil, donde los agentes de IA que trabajan en mis distintos proyectos puedan solicitar por su cuenta lo que necesitan. También tengo ganas de volver a desarrollar aplicaciones.

El trabajo de infraestructura puede parecer una tarea ingrata, pero cuando todo está bien montado y funciona como la seda, el tiempo cunde mucho más. Con ayuda de la IA, los despliegues de infraestructura han sido rapidísimos y han salido muy bien. *Astra 6.3* sabe mucho de TI.

*Astra 6.3* me sigue sorprendiendo por la calidad de los resultados y por el rigor con que pone a prueba el entorno. ¡Qué grata sorpresa encontrarme con los códigos QR y la autenticación de dos factores! Curiosamente, yo también andaba pensando en la 2FA.

Que nadie se imagine que ha sido tan fácil. Me ha tocado definir los procesos, las convenciones y las pautas que hay en cualquier departamento de informática. Todos esos procedimientos, formales e informales, que se siguen en cualquier oficina.

Cuando uno sabe qué pedirle a la IA y cómo trabajar con ella, descubre lo exigente que es con todo lo que hay que preparar de antemano. Con cada iteración doy un paso más, el entorno ofrece más posibilidades y la arquitectura crece de forma ordenada y coherente.

No será un *modelo del mundo*, ¡pero me ha quedado un ecosistema de lo más interesante!
