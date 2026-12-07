---
title: 'Práctica 2: Instalación de Tomcat.'
---

# Práctica 2: Instalación de Tomcat

## Introducción

Recordamos que estamos en el apartado de "Despliegue de aplicaciones Java" y, com ya vimos en la teoría, Tomcat es una de las opciones para este tipo de despliegues.

En esta práctica vamos a instalar el servidor de aplicaciones Apache Tomcat en su última versión disponible.

Si consultamos el apartado de [versiones de Tomcat](https://tomcat.apache.org/whichversion.html){:target="_blank"} en su página oficial, veremos que cada versión de Tomcat implementa una versión concreta de la especificación de servlets y exige una versión mínima de Java. En el momento de redactar esta práctica, la última versión estable es la 10.1, que necesita Java 11 o posterior. Esto puede hacer que algunas aplicaciones .war desarrolladas para versiones anteriores den problemas al desplegarlas, y nos servirá para ver la importancia de usar las mismas versiones en desarrollo y en despliegue, y de acordar entre desarrolladores y encargados de despliegue cualquier actualización antes de llevarla a cabo.

El cambio que más nos va a afectar no viene de Java, sino de la especificación de servlets. Oracle cedió Java EE a la Fundación Eclipse, que la continuó con el nombre de **Jakarta EE**, pero no cedió la marca «Java». Por eso, en Jakarta EE 9 todos los paquetes *"javax.\*"* se renombraron a *"jakarta.\*"*. Tomcat 9 todavía usa *"javax.\*"*; desde Tomcat 10 se usa *"jakarta.\*"*.

Por tanto, una aplicación escrita con *"javax.\*"* no funciona en Tomcat 10, aunque la versión de Java sea la correcta. Si el paquete a desplegar ya está compilado, poco podemos hacer, salvo desplegarlo en un Tomcat 9. Pero si disponemos del código fuente y nos da un error de compilación, podemos mirar si usa los paquetes *"javax.\*"*, sustituirlos por *"jakarta.\*"* y volver a compilar.

### Instalación de Tomcat

Esta práctica es muy sencilla y va a consistir en realizar la instalación del servidor de aplicaciones Tomcat, en una máquina virtual Debian.

![](../img/tomcat-logo.png)

#### Creación de la máquina virtual

Para empezar, entra en AWS Academy y crea un nuevo EC2 Debian con estas características. 

* Llámale PTomcat.
* Dale los recursos que te ofrece por defecto.
* El acceso al servidor Tomcat se realiza por el puerto TCP 8080. Puedes modificar el Grupo de seguridad ahora para permitir el acceso por http, https y TCP 8080 ahora o editarlo más tarde.

#### Instalación de Java

Una vez creada, entra como administrador y vamos a instalar Java en primer lugar.

1. Comprobar si está instalado:
    
    ```sh
    java --version
    ```
   
    En caso de no estarlo lo indicará

2. De no estar instalado lo haremos con:
   
    ```sh
    sudo apt-get update && sudo apt-get upgrade
    sudo apt-get install default-jdk
    sudo apt-get install default-jre
    ```

    Volver a comprobar: `java --version`

    Debería aparecer una pantalla como esta:

    ![](P3_1/01.png)


Una vez Java instalado pasamos a la instalación del servidor TOMCAT propiamente dicho.

#### Instalación de Apache Tomcat

Se puede hacer tanto con el administrador de paquetes `apt` como de forma manual. La <u>forma más recomendable</u> por su sencillez es la primera.

Ejecutamos

```sh
sudo apt-get install -y tomcat10 tomcat10-admin
```

Comprobamos si está instalado

```sh 
systemctl status tomcat10
```

Y comproblamos que está correctamente instalado.

![](P3_1/02.png)

Presionaremos la tecla q para volver al prompt.

Ahora **comprueba que tienes acceso al servidor** escribiendo en un navegador en tu equipo local `http://IP_SERVIDOR:8080` debe aparecer la siguiente pantalla. Fíjate que estamos accediendo por http (no https) y por el puerto 8080. Si no modificaste el Grupo de Seguridad en AWS para permitir el acceso a este puerto, hazlo ahora.

![](P3_1/03.png)

#### Gestionar de forma gráfica Tomcat y creación de usuario de Tomcat.

Para gestionar Tomcat de forma gráfica, tenemos un interfaz gráfico al que se accede mediante **`http://IP_SERVIDOR:8080/manager`**. 

Si intentas acceder verás que te pide un usuario y una contraseña y no podrás acceder. Hemos de crear un usuario de Tomcat con esos permisos. 

Vamos a crearlo modificando el archivo `/etc/tomcat10/tomcat-users.xml` (con el
editor que quieras).

Merece la pena dedicarle un tiempo a leer ese fichero. Verás que Tomcat tiene una serie de roles administrativos predefinidos. Hemos de activar aquellos que queramos y luego asignarlos a los usuarios que deseemos. 
Para poder tener acceso al:

* **"Gestor de Aplicaciones Web de Tomcat"** deberemos activar el rol **"manager-gui"**.
* **"Gestor de Máquina Virtual de Tomcat"** necesitaremos activar el rol **"admin-gui"**.

```sh
sudo nano /etc/tomcat10/tomcat-users.xml
```
Añade las siguientes líneas antes del cierre </tomcat users>.

```sh
  <role rolename="manager-gui"/>
  <role rolename="admin-gui"/>
  <user username="admin" password="ieselcaminas" roles="admin-gui,manager-gui"/>
```
Así pues, crearemos un usuario llamado "**admin**" con password "**ieselcaminas**" al que le asignaremos esos dos roles, **admin-gui** y **manager-gui**. 

Reinicia tomcat: `sudo systemctl restart tomcat10`

Comprueba el estado: `sudo systemctl status tomcat10`

Accede ahora a `http://IP_SERVIDOR:8080/manager`, introduce el usuario y contraseña creado y deberías acceder al "Gestor de Aplicaciones Web de Tomcat".

![](P3_1/04.png)

Accede ahora a `http://IP_SERVIDOR:8080/host-manager`, introduce el usuario y contraseña creado y deberías acceder al "Gestor de Máquina Virtual de Tomcat".

![](P3_1/05.png)

