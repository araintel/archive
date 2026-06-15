---
titulo: "Stegsnow/SNOW: Qué es y cómo explotar la esteganografía de espacios en blanco"
slug: "stegsnow-una-herramienta-de-esteganografia-para-ocultar-informacion-en-espacios-en-blanco"
tipo: post
estado: publish
autor: "Ruben Marcu"
fecha_publicacion: "2025-11-21 21:53:00"
fecha_publicacion_iso: "2025-11-21T21:53:00+00:00"
fecha_modificacion: "2025-11-23 00:42:46"
fecha_modificacion_iso: "2025-11-23T00:42:46+00:00"
categoria_especifica: articulo
categorias: ["Ciberinteligencia", "Ciberseguridad"]
imagen_destacada: "2ba0f7c508ae4af77b5737e06fdc3dc4-scaled.avif"
imagen_destacada_alt: ""
imagen_destacada_fuente: ""
---


![](images/2ba0f7c508ae4af77b5737e06fdc3dc4-scaled-2.avif)
*SNOW, una herramienta de esteganografía para ocultar información en espacios en blanco*

Aprovechando mi última subida al valle de Aragón para disfrutar de las últimas nevadas, me he propuesto contaros acerca de [SNOW](https://darkside.com.au/snow/) (también conocido como [stegsnow](https://www.kali.org/tools/stegsnow/)), una herramienta que **explota la "naturaleza esteganográfica de los espacios en blanco"**.

Si no recuerdas que es la [esteganografía](http://dle.rae.es/esteganografía), se trata de la técnica criptográfica que consiste en ocultar mensajes en archivos digitales. En este contexto, SNOW —siglas de *Steganographic Nature Of Whitespace*— **es un programa desarrollado por Matthew Kwan **en 1996 utilizado para ocultar mensajes en texto ASCII o para extraer dichos mensajes.

SNOW se aprovecha de que l**os espacios y las tabulaciones al final de las líneas son invisibles para la mayoría de los visores de texto**. Esto permite ocultar mensajes sin modificar la apariencia del archivo y, por tanto, pasar desapercibidos durante una lectura normal.

![](images/24839fa32ebdce439f29c1e0a1f3bf05-edited.avif)
*Extracción de una flag de un texto codificado con  SNOW (ejemplo sin contraseña).*

**Cabe destacar que SNOW aplica una [compresión Huffman](https://es.khanacademy.org/computing/ap-computer-science-principles/x2d2f703b37b450a3:digital-information/x2d2f703b37b450a3:lossless-data-compression/a/bit-compression) básica** para reducir el tamaño del mensaje porque el canal de ocultación ofrece muy poco espacio. Para mas dudas consultar la página web de como funciona internamente SNOW.

En caso de querer proteger el contenido secreto con contraseña, el programa **hace uso del [cifrado ICE](https://darkside.com.au/ice/) —desarrollado por el propio Kwan—**, ofreciendo una capa de confidencialidad extra.

Una vez compilado, **el uso de SNOW se basa en combinar unos pocos parámetros**. A continuación os dejo algunos ejemplos:

```
# 1) Ocultar una cadena `-m` comprimida `-C` y protegida `-p`
snow -C -m "Mensaje secreto muy importante" -p "contraseñaFuerte" infile.txt outfile.txt

# 2) Extraer ese mismo mensaje comprimido y cifrado, también en modo silencioso
snow -C -Q -p "contraseñaFuerte" outfile.txt

# 3) Estimar la capacidad de almacenamiento del archivo, teniendo en cuenta líneas de hasta 72 caracteres
snow -S -l 72 infile.txt

# 4) Ocultar el contenido completo de un archivo dentro de otro `-f`, con compresión y cifrado por contraseña
snow -C -f mensaje.txt -p "otraClave123" infile.txt outfile.txt
```

## Cómo detectar textos codificados con Stegsnow y usos

La forma más sencilla de detectar archivos ocultos con SNOW es conseguir ver el patrón de tabulaciones. En nuestra opinión, la forma más sencilla de hacerlo es a través de comandos como **cat -A** en linux o **cat -vet** en macOS. Recuerda que en windows deberás descargar bash ya que no viene por defecto.

![](images/c83565e4461a59424b60dba762c63b31.avif)
***cat -A** quienessomos.txt*

No obstante, no os recomiendo confiar vuestra privacidad a esta herramienta si no es acompañada de otras herramientas de criptografia/esteganografía.

Actualmente existen numerosos [programas](https://github.com/cyberpoul/StegsnowBruteForcer) para hacer ataques de diccionario o de fuerza bruta a ficheros cifrado con ICE**, que pese a no estar roto, se considera hoy criptográficamente obsoleto debido a la combinación de una clave relativamente corta y un tamaño de bloque de solo 64 bits**.

**Sí que os la recomiendo para establecer marcas de agua**, ya que, salvo que un *cracker* conozca la herramienta y se tome el tiempo para analizarla, en un principio solo tú podrás comprobar la autenticidad de un archivo cuya autoría conoces. **Es una forma interesante de comprobar quien puede estar robándote contenido, ya que aunque desaparezcan los metadatos, el mensaje oculto seguirá allí.**

## Instalación e instrucciones disponibles

SNOW puede instalarse de varias formas, aunque l**a opción más sencilla es descargar el [código fuente](https://darkside.com.au/snow/snow.zip) y compilar el programa**. El único problema que he tenido con el código es que una vez descomprimido el código, al intentar compilarlo con *make*, me daba el error *"implicit declaration of function 'strcmp"*. Para solucionarlo, me bastó** con incluir la cabecera "string.h" en "main.c".**

![](images/45ee59b1639546f1787276a9f54e41b3-scaled.avif)
***basta con incluir la cabecera string.h en main.c***

Como curiosidad, **todo el ecosistema creado por Kwan gira en torno a la nieve y el hielo**: el programa se llama SNOW, el cifrado que utiliza se llama ICE y hasta su logotipo juega con la misma temática.

A simple vista solo se ve la palabra SNOW sobre un fondo blanco, pero en realidad esconde la silueta de un oso polar "en medio de una tormenta de nieve" en palabras de Kwan, indistinguible para el ojo humano sin la configuración de blancos precisa.

![](images/119d23cb834b238c75dcb12d5a872f79-scaled.avif)
*A simple vista solo se ve la palabra SNOW sobre un fondo blanco, pero en realidad esconde la silueta de un oso polar "en medio de una tormenta de nieve*

Con lo visto en este artículo, os animo a hacer el reto CTF "[snowfile](https://araintel.com/ctf/)".

## Sobre Matthew Kwan

[Matthew Kwan](https://www.metropolis.ooo/about-us), creador de SNOW ([Darkside Technologies](https://darkside.com.au)), es graduado en Informática por la Universidad de Melbourne y comenzó su formación en criptografía en 1991 en el Centre for Computer Security Research de la Australian Defence Force Academy, donde trabajó como *codebreaker* y participó en el criptoanálisis y rediseño del [cifrado LOKI](https://www.scribd.com/document/54475041/informeLOKI).

![](images/6699705192f9b2fc5e2de10c8f18f5b5.avif)

Ha sido *hedge fund quant*, cofundador de MessageMedia y *senior software engineer *en Google. También es MBA por Melbourne Business School y doctorado en *Geospatial Science* por la RMIT University.

Síguenos en [araintel.com](https://araintel.com)
