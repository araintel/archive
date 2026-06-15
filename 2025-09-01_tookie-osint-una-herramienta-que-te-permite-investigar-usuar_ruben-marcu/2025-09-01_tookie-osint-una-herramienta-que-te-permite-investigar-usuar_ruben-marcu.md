---
titulo: "Tookie OSINT, una herramienta que te permite investigar usuarios"
slug: "investigalos-a-todos-con-tookie-osint"
tipo: post
estado: publish
autor: "Ruben Marcu"
fecha_publicacion: "2025-09-01 08:01:34"
fecha_publicacion_iso: "2025-09-01T08:01:34+00:00"
fecha_modificacion: "2025-11-08 01:05:34"
fecha_modificacion_iso: "2025-11-08T01:05:34+00:00"
categoria_especifica: articulo
categorias: ["Ciberseguridad", "OSINT"]
imagen_destacada: "79c9245132207b6f7d2d9326212c4470.avif"
imagen_destacada_alt: ""
imagen_destacada_fuente: ""
---


![](images/79c9245132207b6f7d2d9326212c4470-2.avif)

[Tookie-OSINT](https://github.com/Alfredredbird/tookie-osint) es una herramienta OSINT con interfaz gráfica fácil de usar creada por [Alfredbird](https://github.com/Alfredredbird) y que **permite descubrir nombres de usuario en diferentes sitios web**, de forma similar a Sherlock. Tiene una tasa de éxito cercana al 80 % y fue desarrollada de manera colaborativa entre el autor y su comunidad.

**Su finalidad es apoyar a programadores principiantes y pentesters en sus primeros pasos en el mundo del OSINT, y no se responsabiliza por sus usos maliciosos.** Este artículo es una versión individual del artículo [Fuentes Abiertas OSINT 2025](https://araintel.com/articulos/fuentes-abiertas-osint-2025/) escrito junto a Óscar Racero.

## **Cómo instalar Tookie OSINT**

El primer paso es crear un entorno virtual para gestionar las dependencias de Python. Abre tu terminal y navega a la carpeta donde deseas trabajar. Ejecuta el siguiente comando para crear un entorno virtual llamado env (o como más te guste).

```
 python3 -m venv env
```

Luego, activa el entorno virtual con el comando source env/bin/activate. Una vez activado, verás que tu terminal muestra (env) en la linea de comando. Ahora necesitas clonar el repositorio de Tookie-OSINT desde GitHub. Clona el repositorio utilizando Git con el comando 

```
git clone https://github.com/alfredredbird/tookie-osint.git 
```

y navega al directorio de Tookie-OSINT con cd tookie-osint. Tookie-OSINT necesita varias dependencias de Python que están listadas en el archivo requirements.txt. Las dependencias que utiliza son cryptography, colorama, requests, richconsole, alive\_progress, torrequest, tqdm, bs4 y selenium. Para instalar todas, puedes utilizar

```
pip install -r requirements.txt
```

Ahora que Tookie-OSINT está instalado y configurado, puedes comenzar a usarlo. Para ejecutar Tookie-OSINT y comenzar a analizar plataformas, ejecuta el siguiente comando

```
 python3 tookie-osint
```

Para ver todas las opciones, agrega la flag -h al comando. Tookie-OSINT también incluye una interfaz gráfica basada en web para facilitar el análisis. Para acceder a esta interfaz, ejecuta el siguiente comando. Esto abrirá el navegador y podrás comenzar a usar la herramienta a través de la interfaz gráfica.

```
 python3 tookie-osint -w
```

![](images/Captura-de-pantalla-2025-01-13-a-las-22.02.07-edited-2.png)

```
–help: Menu
-s: Para iniciar
-f: Hacerlo más rápido (pero menos profundo)
-S: Descarga una página web
```

Como veréis en la imagen de abajo, la herramienta posibilita recopilar datos de usuarios e incluso copiar páginas web. La herramienta lleva abandonada desde febrero de 2025 y no parece que el autor vaya a implementar nuevas soluciones, en este caso recomendamos otras herramientas más potentes como [Mr.Holmes](https://araintel.com/ciberseguridad/mr-holmes-una-herramienta-osint-para-averigar-lo-que-sea-de-quien-sea/). **Recordad que es no ético/ilegal utilizar esta herramienta con fines no éticos**; **preguntad antes a vuestro objetivo si se deja ser testeado . **

![](images/Captura-de-pantalla-2025-01-13-a-las-22.26.10-edited-1.png)
