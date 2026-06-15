---
titulo: "Maigret bot, una herramienta OSINT para rastrear huellas digitales y crear informes"
slug: "maigret-una-herramienta-y-bot-osint-para-crear-informes-a-a-partir-de-huella-digital"
tipo: post
estado: publish
autor: "Ruben Marcu"
fecha_publicacion: "2025-09-13 00:10:28"
fecha_publicacion_iso: "2025-09-13T00:10:28+00:00"
fecha_modificacion: "2025-10-01 10:13:42"
fecha_modificacion_iso: "2025-10-01T10:13:42+00:00"
categoria_especifica: articulo
categorias: ["Ciberseguridad", "OSINT"]
imagen_destacada: "4c829a358049ef7979ad9addc50094b5.avif"
imagen_destacada_alt: ""
imagen_destacada_fuente: ""
---


![](images/4c829a358049ef7979ad9addc50094b5-2.avif)

[Maigret](https://github.com/soxoj/maigret/blob/main/README.md) es un bot y herramienta OSINT creada por [soxoj](https://soxoj.com) diseñada para buscar perfiles en línea asociados a un nombre de usuario. Su principal ventaja es su capacidad para analizar más de 2000 sitios web y plataformas en busca de información pública. Es rápida, eficiente y no requiere configuraciones complejas, ideal tanto para principiantes como para profesionales de OSINT.

Aunque existen herramientas mucho más potentes como [Mr.Holmes](https://araintel.com/ciberseguridad/mr-holmes-una-herramienta-osint-para-averigar-lo-que-sea-de-quien-sea/), tiene la ventaja de ofrecer informes elegantes. Este artículo es una versión individual del artículo [Fuentes Abiertas OSINT 2025](https://araintel.com/articulos/fuentes-abiertas-osint-2025/) escrito junto a Óscar Racero.

## **Maigret Bot** **Bot** **en** **Telegram**

Puedes invitar sencillamente a tus chats al bot a través de este [enlace](http://OSINT username checker. Based on the Maigret CLI tool https://t.me/osint_mindset/47).

![La imagen tiene un atributo ALT vacío; su nombre de archivo es Captura-de-pantalla-2025-01-14-a-las-1.22.08-edited.png](images/Captura-de-pantalla-2025-01-14-a-las-1.22.08-edited.png)

Una vez lo invites, te pedirá que escribas el nombre de usuario a investigar.

![](images/dd79073463d2cd4d376faf7139485319-edited.avif)

## **Maigret CLI**

Lo primero que vamos a hacer para tener [Maigret](https://github.com/soxoj/maigret-tg-bot) en nuestro ordenador es instalar docker en nuestra VM y agregar a nuestro user a grupo docker. Os adelanto que la instalación se puede hacer un poco larga (unos 20 o 30 minutos si no tenéis nada instalado).

```
sudo apt updatesudo apt install -y docker.iosudo systemctl enable docker --nowsudo usermod -aG docker $USER
```

Cierra y abre sesión para que surtan los cambios. A continuación ejecutaremos los siguientes comandos

```
rebootdocker pull soxoj/maigretdocker run -v /mydir:/app/reports soxoj/maigret:latest username --htmlgit clone https://github.com/soxoj/maigret.gitcd maigret (debeis estar en la carpeta donde exista el file "Dockerfile"docker build -t maigret .
```

Una vez hecho, ya solo nos tocaría ejecutarlo desde docker. Como se ha dicho antes, la instalación es algo tediosa, pero merece la pena. Revisa que tu contenedor de docker sigue activo. Luego solo debes ir a la carpeta /maigret y entrar a reports.

```
docker run -v ~/Desktop/maigret/reports:/app/reports soxoj/maigret:latest user --htmlcd reports
```

![La imagen tiene un atributo ALT vacío; su nombre de archivo es Captura-de-pantalla-2025-01-14-a-las-1.27.21-edited.png](images/Captura-de-pantalla-2025-01-14-a-las-1.27.21-edited.png)

Se habrá generado un archivo .html. Ábrelo con tu navegador. Tambien puedes guardarlo como un pdf.

```
firefox ~/Desktop/maigret/reports/user.html
```

Si no te apetece instalar nada, hay un [bot](https://t.me/osint_maigret_bot) en Telegram :)
