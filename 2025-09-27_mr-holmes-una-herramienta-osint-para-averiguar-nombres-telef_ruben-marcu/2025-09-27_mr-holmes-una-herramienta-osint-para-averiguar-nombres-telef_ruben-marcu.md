---
titulo: "Mr.Holmes, una herramienta OSINT para averiguar nombres, teléfonos y mucho más"
slug: "mr-holmes-una-herramienta-osint-para-averigar-lo-que-sea-de-quien-sea"
tipo: post
estado: publish
autor: "Ruben Marcu"
fecha_publicacion: "2025-09-27 20:40:29"
fecha_publicacion_iso: "2025-09-27T20:40:29+00:00"
fecha_modificacion: "2025-10-04 04:25:51"
fecha_modificacion_iso: "2025-10-04T04:25:51+00:00"
categoria_especifica: articulo
categorias: ["Ciberinteligencia", "Ciberseguridad", "Inteligencia", "OSINT"]
imagen_destacada: "6f7fd555ec8dd708fa775d181a2f5715-scaled.avif"
imagen_destacada_alt: ""
imagen_destacada_fuente: ""
---


https://www.youtube.com/watch?v=iKeVYrJvxAA

[Mr. Holmes](https://github.com/Lucksi/Mr.Holmes) es una herramienta de recopilación de información en fuentes abiertas (OSINT) desarrollada por Luca Garofalo [(lucksi)](http://linkedin.com/in/lucksi). **Su propósito es facilitar la búsqueda de datos relacionados con dominios, nombres de usuario y números de teléfono, entre otros,** a partir de fuentes de información públicas en la red.

El programa recurre a distintas técnicas, entre ellas el uso de Google dorks para afinar las consultas, así como la integración de proxies con el fin de garantizar el anonimato en las peticiones. Además, incorpora una API de WhoIS que permite ampliar la información sobre los dominios consultados.

## **Instalar Mr. Holmes**

Para instalar Mr. Holmes en Linux o macOS solo clona el repositorio, entra en la carpeta del proyecto y ejecuta el script de instalación. Para evitar problema con las librerías de Python, crea y activa antes un entorno. Luego instala las dependencias con pip3 install -y lanzar la aplicación.

```
git clone https://github.com/Lucksi/Mr.Holmes
sudo apt-get update
cd Mr.Holmes
python3 -m venv .lib_venv
sudo chmod +x install.sh
sudo bash install.sh
source .lib_venv/bin/activate
pip3 install -r requirements.txt
python3 MrHolmes.py
```

En Windows, basta con clonar el repositorio, acceder a la carpeta y ejecutar el Install.cmd.

```
git clone https://github.com/Lucksi/Mr.Holmes
cd Mr.Holmes
Install.cmd
```

![](images/5c9d55ba3070c80c997c32ce9dab7125-scaled.avif)
*Mr.Holmes desde la temrinal*

Mr.Holmes nos permite buscar de cuentas en redes sociales, buscar número de teléfono, investigar dominios e IPs, escanear puertos, buscar mails, generar dorks y búscar personas reales además de algunas funcionalidades internas. Nuestro target va a ser Aragón Inteligencia, no obstante, lo más probable es que no nos ofrezca tanta información por ser muy recientes y no haber estado expuestos a ninguna brecha de seguridad. **Recordad que cuanto más utilizado sea un username y más antiguo sea, más posibilidades hay de ser vulnerables a este tipo de herramientas de recolección de huellas digitales. **

## **Búsqueda de usuarios con Mr.Holmes**

Como podéis comprobar, la herramienta encuentra @aragoninteligencia en threads, facebook y otras redes sociales y páginas web. **Lo cierto es que el 90% son falsos positivios, pues en este caso solo estamos en las dos primeras redes sociales. ** Esto se debe a que la cuenta es reciente.

![](images/870e939efb36816e8701a99eb1753891-scaled.avif)

En el caso de mi nombre de usuario, logró listar más de 5 redes sociales en las que me encontraba, y eso que cuido mi privacidad. En el caso de gente que utilice siempre el mismo nombre de usuario desde hace más de seis años, lo más probable es que el resultado sea más exacto.

## **Búsqueda de usuarios con Mr.Holmes**

Lo cierto es que el módulo de búsqueda de números de teléfono no funcionó bien. En ese sentido recomendamos herramientas como [TrueCaller Bot](https://araintel.com/articulos/truecaller-bot-en-telegram-una-nueva-herramienta-ciudadana-contra-el-spam-el-acoso-y-el-fraude-telefonico/) que permiten la posibilidad de conocer la identidad de la persona detrás de un numero de teléfono.

## **Búsqueda de dominios con Mr.Holmes**

Mr.Holmes realizó un reconocimiento de araintel.com, resolviendo su IP y obteniendo su geolocalización junto a ISP/organización y AS, y generó y guardó un enlace de Google Maps con las coordenadas. A continuación intentó un WHOIS y recuperó datos del registro: registrador, fechas de creación/expiración, servidores DNS y firma DNSSEC; los datos personales del registrante aparecieron protegidos por privacidad como es habitual.

## **Conclusión**

Mr.Holmes es una herramienta bastante completa para OSINT y que ofrece varios módulos y formas de configurarse. Recordamos que este tipo de herramientas solo son para uso educación y que por nada del mundo se debe vulnerar la privacidad del resto. **Como contramedida a este tipo de herramientas, está utilizan un nombre de usuario diferente en cada red social, así como el evitar da nuestro número de teléfono a entidades que no vayan a ser capaz de proteger nuestros datos. **
