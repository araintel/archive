---
titulo: "Cardputer ZERO y la nueva frontera de los dispositivos portátiles de hacking"
slug: "cardputer-zero-y-la-nueva-frontera-de-los-dispositivos-portatiles-de-hacking"
tipo: post
estado: publish
autor: "Christian Figueras Viscor"
fecha_publicacion: "2026-11-22 23:54:40"
fecha_publicacion_iso: "2026-11-22T23:54:40+00:00"
fecha_modificacion: "2026-11-23 20:23:44"
fecha_modificacion_iso: "2026-11-23T20:23:44+00:00"
categoria_especifica: articulo
etiquetas: ["ciberseguridad", "hacking", "tecnología"]
dificultad: "Fácil"
imagen_destacada: "ARAINTEL_Cardputer_ZERO_Nmap_WordPress_16x9.jpg"
imagen_destacada_alt: ""
imagen_destacada_fuente: ""
---


![](images/ARAINTEL_Cardputer_ZERO_Nmap_WordPress_16x9-2.jpg)

*Lo que comenzó como herramientas basadas en microcontroladores, diseñadas para experimentar con protocolos y dispositivos electrónicos, están evolucionando hacia ordenadores de bolsillo del tamaño de una tarjeta de crédito, capaces de ejecutar Linux, herramientas de diagnóstico y aplicaciones de ciberseguridad. En este articulo analizamos la evolución y nuevas tendencias tecnológicas de los dispositivos de hacking portátiles.*

## Del microcontrolador al ordenador de bolsillo

Durante años, los dispositivos de hardware hacking han permitido investigar protocolos de comunicación, interactuar con sistemas electrónicos y realizar pruebas de seguridad sin necesidad de transportar un ordenador convencional.

**El pionero y el rey actual del concepto de estos equipos, el Flipper Zero, allá por 2020** hizo popular este tipo de hardware mediante el uso de herramientas especializadas en radiofrecuencia, RFID, NFC e infrarrojos.

Sin embargo, la evolución de las plataformas embebidas y microcontroladores están cambiando estas capacidades. Los nuevos procesadores, las interfaces de expansión y los sistemas operativos Linux permiten trasladar herramientas de administración, diagnóstico y análisis de seguridad a dispositivos cada vez más compactos.** El Cardputer ZERO representa uno de los ejemplos más recientes de esta transición.** A fecha de redacción del articulo solo hay contabilizados aproximadamente **14.000 unidades del ZERO** y aun no esta a la venta para el publico general. Se pondrá a la venta a partir del **mes de diciembre de 2026**.

A continuación vamos a describir y analizar los dispositivos portátiles de M5Stack y Flipper Devices, que hay disponibles para usarlos en auditorias de ciberseguridad.

## La evolución de M5Stack: del Cardputer al ZERO

El **Cardputer original**, Cardputer a secas, fue presentado en **2023**, utilizaba un **microcontrolador ESP32-S3** de doble núcleo a 240 MHz. Incorporaba WIFI, Bluetooth, pantalla, teclado, infrarrojos y ranura microSD. Abajo se muestra una imagen del equipo ejecutando el firmware Bruce:

![](images/ARINTEL_Cardputer_05.jpg)

Su atractivo era la posibilidad de desarrollar y ejecutar firmware personalizado. **Proyectos comunitarios como Bruce**, un custom firmware especializado en seguridad ofensiva, orientaron las capacidades de este hardware hacia la experimentación de seguridad en redes inalámbricas, señales RF y periféricos electrónicos.

En** 2025** llegó el **Cardputer ADV**, que **mantuvo la arquitectura ESP32-S3**, pero solo mejoró el audio, la batería, los sensores y añadió conectores de expansión GPIO.

Ambos modelos estaban orientados a ejecutar aplicaciones embebidas. Podían realizar tareas específicas de seguridad, pero estaban limitados al firmware que se instalaba. **Llegamos al 2026, el Cardputer ZERO cambia esta arquitectura**.

![](images/ARINTEL_Cardputer_ZERO.jpg)

M5Stack ha sustituido el microcontrolador ESP32-S3 por un **Raspberry Pi Compute Module 0 (CM0)**, transformando el dispositivo en un pequeño ordenador Linux. Esto cambia la manera de utilizar este equipo.

## Cardputer ZERO: Linux en 95 gramos

**Pasamos de usar un firmware personalizado a ejecutar un sistema operativo.** De un microcontrolador con el custom firmware BRUCE al sistema Raspberry OS. El nuevo modelo incorpora un procesador ARM de cuatro núcleos Cortex-A53 a 1 GHz y 512 MB de RAM. Pantalla de 1,9 pulgadas, teclado de 46 teclas, WIFI de 2,4 GHz, puerto Ethernet 10/100 Mbps, puertos USB y almacenamiento microSD.

![](images/ARINTEL_Cardputer_04-1.jpg)

La versión estándar incluye una tarjeta de 32 GB con el sistema Raspberry OS. También integra una cámara de 8 megapíxeles, sensores de movimiento, infrarrojos y conexiones de expansión UART, I²C, SPI y GPIO. Con unas dimensiones de 84 × 54 milímetros y un peso aproximado de 95 gramos, con este formato tan reducido reúne funcionalidades que antes requerían montar una placa de desarrollo con varios periféricos. Abajo se muestra una comparativa de la parte trasera de ambos equipos.

![](images/ARINTEL_Cardputer_01.jpg)

Comparativa de la parte superior de ambos equipos.

![](images/ARINTEL_Cardputer_02.jpg)

Comparativa de la parte lateral de los equipos.

![](images/ARINTEL_Cardputer_03.jpg)

El Cardputer ZERO se distingue especialmente por ejecutar aplicaciones Linux, utilizar la terminal, programar en Python y establecer conexiones con otros sistemas. Pero sus 512 MB de memoria RAM son un gran limite. No está diseñado para cargas de trabajo pesadas ni para sustituir completamente a un portátil de pentesting.

## ¿Qué aporta realmente el Cardputer ZERO a una auditoría de seguridad?

Que el Cardputer ZERO ejecute Linux no significa que puede sustituir a un portátil profesional de pentesting. Su principal aportación es la de **permitir realizar determinadas verificaciones de seguridad, diagnósticos y tareas de administración directamente sobre el terreno**, utilizando un equipo pequeño, autónomo y ampliable.

### -Auditoría de redes y verificación de políticas de seguridad

En una auditoría autorizada, el ZERO puede utilizarse para identificar dispositivos, comprobar conectividad y ejecutar herramientas ligeras como Nmap. Otros usos serian verificar la resolución DNS, revisar certificados TLS, comprobar puertos accesibles y documentar servicios expuestos. Además en redes segmentadas, se podría usar para conectar por cable a un switch o router de una empresa y comprobar la conectividad de las VLAN o incluso; conectarse a una VLAN autorizada y comprobar qué servidores o servicios resultan accesibles, comparando los resultados con las políticas de firewall. La prueba no certificaría por sí sola una arquitectura Zero Trust, pero es un buen punto de partida para encontrar evidencias concretas sobre la aplicación de las restricciones de acceso.

### -Hardware hacking y seguridad IoT

Uno de sus elementos diferenciadores respecto a un portatil para pentesting es la combinación de Linux con interfaces UART, I²C, SPI y GPIO. Esto permite plantear pruebas sobre consolas de depuración, comunicaciones entre sensores, configuraciones de dispositivos embebidos y otras interfaces físicas presentes en equipos IoT y equipos industriales.

### -Administración y recogida de evidencias

Otra aplicación práctica es utilizar el ZERO como terminal SSH para acceder a routers, firewalls, servidores Linux o sensores IDS. Un técnico puede consultar el estado de un servicio, revisar registros o realizar un diagnóstico inicial sin desplegar un portátil. Para tareas de respuesta a incidentes resulta útil como herramienta de triaje, aunque no sustituye una estación forense completa. También puede recopilar resultados y, con herramientas compatibles como tcpdump, efectuar capturas puntuales de tráfico.

### -Un ejemplo defensivo: comprobar un IDS

Imaginemos una infraestructura de laboratorio protegida por un firewall y monitorizada mediante Suricata. El Cardputer ZERO podría realizar una comprobación controlada de conectividad o reconocimiento desde un segmento autorizado. Después, el auditor contrastar el resultado con las reglas del firewall y los registros del IDS. El objetivo sería comprobar si el tráfico llegó al destino, si el firewall aplicó la política esperada y si Suricata registró alguna actividad.

### -Automatización e inteligencia artificial

Linux permite utilizar scripts Python y Bash para automatizar pruebas mediante y normalizar los resultados. La integración con servicios externos de IA también abre posibilidades para consultar agentes de inteligencia artificial que ayuden a interpretar registros, ejecutar pruebas con los resultados obtenidos desde el ZERO y preparar informes. No obstante, sus 512 MB de RAM hacen imposible la ejecución de un SLM local con los modelos IA disponibles ahora.

### -Su salida HDMI, presentaciones técnicas y panel de monitorización.

El Cardputer ZERO incorpora una salida HDMI con soporte de hasta 1080p a 30. Se puede conectar a un proyector o monitor y hacer una presentación técnica. Se pueden preparar diapositivas en otro ordenador, exportarlas a PDF o hacerlo con imágenes y reproducirlas para la presentación. También se pueden mostrar comandos Linux y hacer demostraciones en directo. Otro ejemplo de uso de su salida HDMI es usarlo en un monitor externo como un panel de monitorización de sistemas y servicios. Un escenario de uso seria, estar en una nave industrial en un escritorio monitorizando servicios, si necesitas ir a una maquina donde ha saltado una alerta te puedes llevar el equipo y podrías seguir monitorizando los sistemas de manera portátil desde el ZERO. Lo único que limitaría este uso seria la batería y mantener la conectividad wifi del equipo, ya sea con un hotspot desde tu móvil o a través de la red de la empresa.

*Estos han sido los casos de uso que hemos creado acorde a las capacidades del equipo pero pueden darse otros escenarios distintos y, conforme vaya ampliando la comunidad y el software, tener utilidades mas sofisticadas y complejas. Como por ejemplo, llegar a correr Kali Linux en el equipo. A continuación seguimos con los equipos de la marca FLIPPER.*

## Flipper Zero: menos potencia, mayor especialización

![](images/Flipper_Zero.jpg)

El Flipper Zero tiene una filosofía distinta, muy de la fecha cuando se fabrico, el año 2020. Utiliza un** microcontrolador STM32WB55** y reúne componentes destinados a trabajar directamente con protocolos físicos: radio Sub-GHz, NFC, RFID de 125 kHz, infrarrojos e iButton. Estas funciones forman parte de su diseño y para algunos escenarios de RF no requiere añadir módulos externos como si era necesario para el Cardputer original, el ADV o Cardputer ZERO. Por esto, un procesador más potente no convierte automáticamente al Cardputer ZERO en una alternativa superior.

El Flipper Zero mantiene ventajas para investigar protocolos RF. El Cardputer ZERO ofrece un entorno más flexible para ejecutar software Linux, programar y realizar diagnóstico de redes. **Son dispositivos complementarios, no sustitutos directos.**

## Flipper One: el siguiente salto de procesamiento

![](images/ARAINTEL_Flipper_One_WordPress_16x9.jpg)

Flipper Devices está desarrollando el Flipper One como una plataforma Linux de mayor capacidad al estilo del Cardputer ZERO. A diferencia del Cardputer ZERO, su arquitectura utiliza un procesador principal Rockchip RK3576 de ocho núcleos ARM, acompañado de un microcontrolador Raspberry Pi RP2350B para determinadas funciones auxiliares. Las especificaciones publicadas contemplan 8 GB de RAM LPDDR5, almacenamiento interno de 64 GB, WIFI 6E, dos conexiones Ethernet Gigabit y expansión M.2. También incorpora una unidad de procesamiento neuronal anunciada con una capacidad de hasta 6 TOPS.

Estas características sitúan al Flipper One en una categoría diferente, con mayor margen para multitarea, análisis de redes, periféricos externos, aplicaciones Linux mas exigentes y el uso de IA local con modelos SLM.** Flipper también está apostando por combinar Linux, mayor procesamiento ARM, mas RAM e incluir unidades NPU en un dispositivo igual de portátil.**

## El futuro ¿La inteligencia artificial?

La incorporación de procesadores ARM más potentes y sistemas Linux abre una nueva etapa para estos dispositivos. La integración de herramientas de inteligencia artificial capaces de asistir en el análisis de redes, interpretar registros, identificar anomalías y automatizar tareas.** El futuro de estos dispositivos podria estar menos relacionado en ejecutar herramientas de hacking individuales y más con convertirse en asistentes de IA portátiles para ayudar en la auditoria y analisis de sistemas, capaces de combinar sensores, comunicaciones y automatización con modelos de inteligencia artificial.**

Sin embargo, existe una diferencia importante entre ejecutar IA localmente y utilizar el dispositivo como terminal de acceso a un modelo alojado en otro equipo. Los 512 MB de RAM del Cardputer ZERO limitan la primera opción, pero permiten explorar la segunda mediante conexiones a servidores que ejecuten modelos SLM en local.

El Flipper One, con una arquitectura más potente y aceleración específica con NPU para IA, podría ampliar estas posibilidades, ejecutando modelos SLM en el propio equipo.

## La nueva frontera de los dispositivos portátiles de hacking

La evolución del Cardputer original al ZERO y el desarrollo del Flipper One muestran cómo los dispositivos portátiles de hacking están ampliando sus capacidades. Esta transición también introduce nuevas exigencias de seguridad. Un dispositivo Linux que almacena credenciales y accede a infraestructuras necesita actualizaciones, configuración segura y protección frente a accesos no autorizados. **La nueva frontera del hardware hacking esta en trasladar capacidades de investigación y diagnóstico que antes requerían un ordenador convencional a equipos que podemos llevar en el bolsillo.**

En ARAINTEL, estamos haciendo un laboratorio de investigación donde pondremos a prueba el ZERO y nos permitirá evaluar hasta qué punto sus capacidades son efectivas en entornos reales. **El verdadero valor de una herramienta de ciberseguridad portátil no lo determina lo que puede ejecutar, sino lo que un investigador puede demostrar con ella.**

---

### Fuentes principales

1\.[Flipper Devices — Desarrollo de Flipper OS](https://blog.flipper.net/flipper-os-the-operating-system-for-flipper-one/).

2\.[M5Stack — Documentación oficial de Cardputer](https://docs.m5stack.com/en/core/Cardputer).

3\.[M5Stack — Documentación oficial de Cardputer ADV](https://docs.m5stack.com/en/core/Cardputer-Adv).

[4.M5Stack — Cardputer ZERO: especificaciones y guías](https://docs.m5stack.com/en/CardputerZero).

[5.Raspberry Pi — Compute Module Zero](https://www.raspberrypi.com/products/compute-module-zero/).

[6.M5Stack — Presentación oficial de Cardputer ZERO, mayo de 2026](https://shop.m5stack.com/blogs/news/m5stack-launches-cardputerzero-a-pocket-sized-linux-computer-for-makers-and-developers).

[7.Bruce — Repositorio de firmware comunitario](https://github.com/BruceDevices/firmware).

[8.Flipper Devices — Flipper Zero](https://flipper.net/products/flipper-zero).

[9.Flipper Devices — Flipper One](https://flipper.net/pages/flipper-one/).

[10.Flipper One — Especificaciones técnicas oficiales](https://docs.flipper.net/one/general/tech-specs).

[11.Flipper Devices — Flipper One, arquitectura y filosofía](https://blog.flipper.net/flipper-one-we-need-your-help/).
