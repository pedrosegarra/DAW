---
title: 'Práctica 9 - Aplicación Python con Flask en Docker'
---

# Práctica 9: Aplicación Python con Flask en Docker

Ya hemos visto como usar imágenes de terceros para crear aplicaciones y servicios. Y en la unidad de contenedores (Ud2) vimos cómo crear imágenes propias usando `docker build` y el fichero `Dockerfile`. Pero, ¿y si queremos hacer una imagen de nuestra aplicación para distribuirla?

Vamos primero a recordar brevemente el proceso de creación de una imagen propia sobre la que desarrollaremos nuestra aplicación. Aunque podríamos hacerla partiendo de cero, es un esfuerzo que no tiene sentido. Existe ya imágenes base para crear las nuestras y es mucho más fácil crear una imagen basándose en otra que hacerlo todo nosotros.

Podemos partir de una imagen base que parte de un lenguaje de programación (_python_, _php_) o de alguna distribución (_ubuntu_, _debian_).

## Recordando el Dockerfile

![docker build](P3_8/docker_build_run.png)
Fuente: [https://nilesh93.medium.com/practical-guide-on-writing-a-dockerfile-for-your-application-89376f88b3b5](https://nilesh93.medium.com/practical-guide-on-writing-a-dockerfile-for-your-application-89376f88b3b5)

Los _Dockerfile_ son los archivos que contienen las instrucciones que crean las imágenes. Deben estar guardados dentro de un _build context_, es decir, un directorio. Este directorio es el que contiene todos los archivos necesarios para construir nuestra imagen, de ahí lo de _build context_.

Creamos nuestro _build context_

```sh
mkdir -p  ~/Sites/hello-world
cd ~/Sites/hello-world
echo "hello" > hello
```

Dentro de este directorio crearemos un archivo llamado _Dockerfile_ con este contenido:

```env
FROM busybox
COPY /hello /
RUN cat /hello
```

| Directiva | Explicación |
|--|--|
| FROM | Indica la imagen base sobre la que se basa esta imagen |
| COPY | Copia un archivo del _build context_ y lo guarda en la imagen |
| RUN | Ejecuta el comando indicado durante el proceso de creación de imagen. |

Ahora para crear nuestra imagen usaremos `docker build`.

```sh
docker build -t helloapp:v1 .
```

El parámetro `-t` nos permite etiquetar la imagen con un nombre y una versión. El `.` indica que el _build context_ es el directorio actual. No olvides el punto final que casi no se ve.

El resultado de ejecutar lo anterior sería:

```console
$ docker build -t helloapp:v1 .
Sending build context to Docker daemon  3.072kB
Step 1/3 : FROM busybox
latest: Pulling from library/busybox
8c5a7da1afbc: Pull complete 
Digest: sha256:cb63aa0641a885f54de20f61d152187419e8f6b159ed11a251a09d115fdff9bd
Status: Downloaded newer image for busybox:latest
    ---> e1ddd7948a1c
Step 2/3 : COPY /hello /
    ---> 8a092965dbc9
Step 3/3 : RUN cat /hello
    ---> Running in 83b5498790ca
hello
Removing intermediate container 83b5498790ca
    ---> f738f117d4b6
Successfully built f738f117d4b6
Successfully tagged helloapp:v1
```

Y podremos ver que una nueva imagen está instalada en nuestro equipo:

```console
$ docker images
REPOSITORY   TAG  IMAGE ID      CREATED         SIZE
helloapp     v1   f738f117d4b6  40 seconds ago  1.16MB
```

## Creando aplicaciones en contenedores

Vamos a crear un aplicación en python y la vamos a guardar en un contenedor. Comenzamos creando un nuevo _build context_:

```sh
mkdir -p  ~/Sites/friendlyhello
cd ~/Sites/friendlyhello
```

El código de la aplicación es el siguiente, lo guardaremos en un archivo llamado `app.py`:

```python
from flask import Flask
from redis import Redis, RedisError
import os
import socket

# Connect to Redis
redis = Redis(host="redis", db=0, socket_connect_timeout=2, socket_timeout=2)

app = Flask(__name__)

@app.route("/")
def hello():
    try:
        visits = redis.incr("counter")
    except RedisError:
        visits = "<i>cannot connect to Redis, counter disabled</i>"

    html = "<h3>Hello {name}!</h3>" \
            "<b>Hostname:</b> {hostname}<br/>" \
            "<b>Visits:</b> {visits}"
    return html.format(name=os.getenv("NAME", "world"), hostname=socket.gethostname(),  visits=visits)

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=80)
```

Nuestra aplicación tiene una serie de dependencias (librerías de terceros) que guardaremos en el archivo _requirements.txt_:

```
Flask
Redis
gunicorn
```

Y por último definimos nuestro _Dockerfile_:

```dockerfile
# Partimos de una base oficial de Python 3
FROM python:3.12-slim

# El directorio de trabajo es desde donde se ejecuta el contenedor al iniciarse
WORKDIR /app

# Primero copiamos solo las dependencias: si no cambian, Docker reutiliza esta capa
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Después copiamos el resto del código
COPY . .

# Indicamos que este contenedor se comunica por el puerto 80/tcp
EXPOSE 80

# Declaramos una variable de entorno
ENV NAME=World

# Gunicorn es el servidor de aplicaciones, como en la práctica 8
CMD ["gunicorn", "--workers", "2", "--bind", "0.0.0.0:80", "app:app"]
```

Para conocer todas las directivas visita la [documentación oficial de Dockerfile](https://docs.docker.com/engine/reference/builder/).

En total debemos tener 3 archivos:

```console
$ ls
app.py  Dockerfile  requirements.txt
```

Ahora construimos la imagen de nuestra aplicación:

```sh
docker build -t friendlyhello .
```

Y comprobamos que está creada:

```console
$ docker image ls
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
friendlyhello       latest              88a822b3107c        56 seconds ago      132MB
```

### Probar nuestro contenedor

Vamos a arrancar nuestro contenedor y probar la aplicación:

```sh
docker run --rm -p 4000:80 friendlyhello
```

!!! tip
    Normalmente los contenedores son de usar y tirar, sobre todo cuando hacemos pruebas. El parámetro `--rm` borra automáticamente un contenedor cuando se para. Recordemos que los datos volátiles siempre se deben guardar en volúmenes.

Lo que arranca la aplicación Flask:

```console
$ docker run --rm -p 4000:80 friendlyhello
[...] [1] [INFO] Starting gunicorn 23.0.0
[...] [1] [INFO] Listening at: http://0.0.0.0:80 (1)
[...] [1] [INFO] Using worker: sync
[...] [7] [INFO] Booting worker with pid: 7
[...] [8] [INFO] Booting worker with pid: 8
```

Comprobamos en el puerto 4000 si efectivamente está iniciada o no: [http://localhost:4000](http://localhost:4000).

Obtendremos un mensaje como este:

    Hello World!

    Hostname: 0367b056e66e
    Visits: cannot connect to Redis, counter disabled

Ya tenemos una imagen lista para ser usada. Pulsamos `Control+C` para interrumpir y borrar nuestro contenedor.

### Creando la aplicación

En este caso nuestro contenedor no funciona por sí mismo. Es muy habitual que dependamos de servicios para poder iniciar la aplicación, habitualmente bases de datos. En este caso necesitamos una base de datos _Redis_ que no tenemos.

Como vimos en el apartado anterior, vamos a aprovechar las características de _Compose_ para levantar nuestra aplicación.

Vamos a crear el siguiente archivo _compose.yaml_:

```yaml
services:
    web:
        build: .
        ports:
            - "4000:80"
    redis:
        image: redis
        volumes:
            - "datos:/data"
        command: redis-server --appendonly yes
volumes:
    datos:
```

La novedad respecto a la [guía](T02-GuiaServidorWebYAplicaciones.md) es que en un servicio podemos indicar una imagen ya hecha (parámetro `image`) o un _build context_ para construirla (parámetro `build`). 

Esta es una manera de integrar las dos herramientas que nos proporciona _Docker_: la creación de imágenes y la composición de aplicaciones con servicios.

Ahora ya podemos lanzarla con 

```
docker compose up --build
```

Accede ahora con el navegador a [http://localhost:4000/](http://localhost:4000/) y comprueba como tras cada nuevo acceso se va incrementando el contador.

Recuerda parar los contenedores y borrarlos con   

```
docker compose stop
docker compose down
```

Los mensajes del contador están en el volumen `datos`, que `down` no borra: si vuelves a arrancar, el contador sigue donde lo dejaste. Si quieres empezar de cero, bórralo también con `down -v`:

```
docker compose down -v
```


### Balanceo de carga

Ahora vamos a poner varios contenedores de la aplicación detrás de un balanceador de carga. Usaremos **Nginx**, igual que en la guía: el servidor web va delante y reparte las peticiones entre los servidores de aplicaciones que tiene detrás.

Crea en la misma carpeta el fichero _nginx.conf_:

```nginx
server {
    listen 80;

    resolver 127.0.0.11 valid=5s;
    set $backend web:80;

    location / {
        proxy_pass http://$backend;
    }
}
```

`web` es el nombre del servicio de la aplicación. Cuando hay varias réplicas, el DNS interno de Docker (`127.0.0.11`) devuelve la IP de todas, y Nginx va repartiendo las peticiones entre ellas. Gracias a la variable `$backend`, vuelve a preguntar cada 5 segundos, así que se entera si el número de réplicas cambia.

Y modifica el _compose.yaml_:

```yaml
services:
    web:
        build: .
    redis:
        image: redis
        volumes:
            - "datos:/data"
        command: redis-server --appendonly yes
    lb:
        image: nginx:1.27-alpine
        ports:
            - "4000:80"
        volumes:
            - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
        depends_on:
            - web
volumes:
    datos:
```

En este caso, el servicio `web` no va a tener acceso al exterior (hemos eliminado el parámetro `ports`). En su lugar hemos añadido un balanceador de carga, el servicio `lb`, que es el único que publica un puerto.

Vamos a arrancar esta nueva aplicación, pero esta vez con cinco contenedores del servicio `web`:

```console
$ docker compose up -d --build --scale web=5
[+] Running 9/9
 ✔ Network friendlyhello_default    Created
 ✔ Volume "friendlyhello_datos"     Created
 ✔ Container friendlyhello-redis-1  Started
 ✔ Container friendlyhello-web-1    Started
 ✔ Container friendlyhello-web-2    Started
 ✔ Container friendlyhello-web-3    Started
 ✔ Container friendlyhello-web-4    Started
 ✔ Container friendlyhello-web-5    Started
 ✔ Container friendlyhello-lb-1     Started
```

Podemos comprobar que del servicio `web` se han iniciado 5 instancias, cada una con su sufijo numérico. Si usamos `docker ps` para ver los contenedores, tendremos algo así:

```console
$ docker ps
CONTAINER ID  IMAGE               [...]   PORTS                   NAMES
77acae1d0567  nginx:1.27-alpine   [...]   0.0.0.0:4000->80/tcp    friendlyhello-lb-1
5f12fb8b80c8  friendlyhello-web   [...]   80/tcp                  friendlyhello-web-5
fb0024591665  friendlyhello-web   [...]   80/tcp                  friendlyhello-web-2
a20d20bdd129  friendlyhello-web   [...]   80/tcp                  friendlyhello-web-4
53d7db212df8  friendlyhello-web   [...]   80/tcp                  friendlyhello-web-3
41218dbbb882  friendlyhello-web   [...]   80/tcp                  friendlyhello-web-1
06f5bf6ed070  redis               [...]   6379/tcp                friendlyhello-redis-1
```

Vamos a fijarnos en el `CONTAINER ID` y vamos a volver a abrir nuestra aplicación: [http://localhost:4000](http://localhost:4000).

Si en esta ocasión vamos recargando la página, veremos cómo cambian los _hostnames_, que a su vez coinciden con los identificadores de los contenedores anteriores. El contador, en cambio, sigue subiendo de uno en uno: todos los contenedores guardan las visitas en el mismo Redis.

!!! tip "Lo mismo que en la guía"
    Es el esquema de todo el tema: Nginx delante y los servidores de aplicaciones detrás, sin publicar ningún puerto. La diferencia es que aquí Nginx no habla FastCGI con PHP-FPM, sino HTTP con Gunicorn, y en vez de uno tiene cinco.

!!! info
    Esta no es la manera adecuada de hacer balanceo de carga, puesto que todos los contenedores están en la misma máquina, lo cual no tiene sentido. Solo es una demostración. Para hacer balanceo de carga real necesitaríamos tener o emular un clúster de máquinas y crear un enjambre (_swarm_).

Recuerda parar los contenedores y borrarlos con:

```
docker compose down
```

Si además quieres borrar el contador, añade `-v` para eliminar también el volumen `datos`.

## Compartir imágenes

Si tenemos una imagen que queramos compartir, necesitamos usar un registro. Existe incluso una imagen que nos permite crear uno propio, pero vamos a usar el repositorio público de _Docker_. Esto ya lo viste en la unidad de contenedores (Ud2), pero vamos a recordarlo.

Los pasos son:

1. Crear una cuenta de usuario en el [repositorio oficial de _Docker_](https://hub.docker.com) si no la tenemos ya.
1. Pulsar sobre el botón "_Create Repository +_".
1. En el formulario hay que rellenar solo un dato obligatoriamente: el nombre. Usaremos el de la imagen: _friendlyhello_.

    Nuestro nombre de usuario es el namespace y es obligatorio que tenga uno. Si estuvieramos en alguna organización podríamos elegir entre varios. El resto de campos lo dejamos como está por el momento. La cuenta gratuita solo deja tener un repositorio privado, asi que no lo malgastaremos aquí.

1. Ahora tenemos que conectar nuestro cliente de _Docker_ con nuestra cuenta en el _Hub_. Usamos el comando `docker login`.

    ```console
    $ docker login
    Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com to create one.
    Username: username
    Password: ********
    WARNING! Your password will be stored unencrypted in /home/sergio/.docker/config.json.
    Configure a credential helper to remove this warning. See
    https://docs.docker.com/engine/reference/commandline/login/#credentials-store
    ```

    !!! danger
        Las claves se guardan sin cifrar. Hay que configurar un almacen de claves o recordar hacer `docker logout` para borrarla.

        Visita [la web de referencia para saber como crear un almacen](https://docs.docker.com/engine/reference/commandline/login/#credentials-store).

1. Para que las imágenes se puedan guardar, tenemos que etiquetarla con el mismo nombre que tengamos en nuestro repositorio más el _namespace_. Si nuestra cuenta es '_username_' y el repositorio es '_friendlyhello_', debemos crear la imagen con la etiqueta '_username/friendlyhello_'.

        $ docker build -t username/friendlyhello .

    !!! tip
        Por defecto ya hemos dicho que la etiqueta si no se indica es _latest_. Podemos indicar más de una etiqueta para indicar versiones:

            $ docker build -t username/friendlyhello -t username/friendlyhello:0.1.0 .

        En la próxima que hagamos le subimos la versión en la etiqueta:

            $ docker build -t username/friendlyhello -t username/friendlyhello:0.2.0 .

        De esta manera nuestra imagen aparecerá con tres etiquetas: _latest_ y _0.2.0_ que serán la misma en realidad, y _0.1.0_.

1. Ahora ya podemos enviar nuestra imagen:

        $ docker push username/friendlyhello



