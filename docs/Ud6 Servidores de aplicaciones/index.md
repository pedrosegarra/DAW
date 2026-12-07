---
title: 'Servidores de aplicaciones y despliegue'
---

# Servidores de aplicaciones y despliegue

En este tema vas a ver una idea que se repite con cualquier tecnología: **el servidor web va delante y el servidor de aplicaciones detrás**. El servidor web recibe todas las peticiones, sirve lo estático y pasa lo dinámico al servidor de aplicaciones, que ejecuta el código.

Primero lo montas con Nginx y PHP-FPM en Docker. Después lo repites con Java, Node.js y Python, y por último dejas que una plataforma en la nube ponga los servidores por ti.

![Mapa del tema: bloque común y bloques de Java, Node.js, Python y PaaS](img/mapa-ud6.svg)

## Bloque común

- [Servidores de aplicaciones](T01.md)
- [Guía: servidor web y servidor de aplicaciones con Docker](T02-GuiaServidorWebYAplicaciones.md)
- [Práctica 1: Servidor web y servidor de aplicaciones separados](P01-EjercicioServidorWebYAplicaciones.md)
- [Imágenes, contenedores y volúmenes](T03-DockerImagenesContenedoresVolumenes.md)
- [Despliegue de aplicaciones web](T04.md)

## Java

!!! tip "En la guía"
    Tomcat hace el papel de PHP-FPM: ejecuta los servlets y las JSP.

- [Despliegue de aplicaciones Java](T05.md)
- [Práctica 2: Instalación de Tomcat](P02-TomcatInstalacion.md)
- [Práctica 3: Despliegue de aplicaciones con Tomcat](P03-TomcatDespliegue.md)
- [Práctica 4: Despliegue en Tomcat con Maven](P04-TomcatMaven.md)

## Node.js

!!! tip "En la guía"
    Aquí no hay un servidor de aplicaciones aparte: la propia aplicación es el servidor.

- [Despliegue de aplicaciones JavaScript](T06.md)
- [Práctica 5: Despliegue de aplicaciones con Node Express](P05-NodeJS-Express.md)
- [Práctica 6: Dockerización de una aplicación Node.js](P06-DockerizacionNodeJs.md)
- [Práctica 7: Aplicación «clusterizada» con Node Express](P07-Cluster.md)

## Python

!!! tip "En la guía"
    Gunicorn hace el papel de PHP-FPM, y Nginx le pasa las peticiones por un socket.

- [Práctica 8: Despliegue de una aplicación Flask](P08-Flask.md)
- [Práctica 9: Aplicación Python con Flask en Docker](P09-FlaskEnDocker.md)

## PaaS

!!! tip "En la guía"
    La plataforma pone el servidor web y el de aplicaciones: tú solo subes el código.

- [Práctica 10: Despliegue en Netlify](P10-Netlify.md)
- [Práctica voluntaria 1: Despliegue en Heroku](PV01-Heroku.md)

## Y después

La integración y el despliegue continuos (CI/CD) los verás en la Unidad 7.
