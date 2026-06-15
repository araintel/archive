---
titulo: "Análisis estático y extracción de Índices de Compromiso con 4N4LDetector y PESCAN"
slug: "4n4l-detector-pescan"
tipo: post
estado: publish
autor: "Ruben Marcu"
fecha_publicacion: "2025-01-16 12:10:16"
fecha_publicacion_iso: "2025-01-16T12:10:16+00:00"
fecha_modificacion: "2026-06-07 15:11:53"
fecha_modificacion_iso: "2026-06-07T15:11:53+00:00"
categoria_especifica: articulo
etiquetas: ["4n4l", "análisis", "compromiso", "estático", "iocs", "pescan", "reversing"]
dificultad: "Medio"
imagen_destacada: "ARAGON-INTELIGENCIA-19-3.png"
imagen_destacada_alt: ""
imagen_destacada_fuente: ""
---


![](images/ARAGON-INTELIGENCIA-19.png)
*Imagotipos de las herramientas. ARAINTEL*

[4N4LDetecto](https://github.com/4n0nym0us/4n4lDetector.git)[r ](http://linkedin.com/in/enelpc)es una herramienta avanzada diseñada por Germán Sánchez Garcés ([enelpc](http://linkedin.com/in/enelpc)) para el análisis estático de ejecutables, bibliotecas, controladores y volcados de memoria en Windows. Su finalidad principal es ofrecer un diagnóstico de los archivos analizados para identificar posibles amenazas mediante la extracción de indicadores clave de compromiso y la evaluación de estructuras internas. [PEscan](https://pescan.io) es su versión web premium uxuizada.

## **¿Qué es un IOC?**

Un IOC (Indicador Clave de Compromiso) es un artefacto o evidencia que puede indicar que un binario o sistema ha sido comprometido o está en proceso de serlo por un atacante. Los IOCs son utilizados principalmente en ciberseguridad para identificar, rastrear y responder a incidentes de seguridad y pueden ser de diversas formas.

Pueden ser desde direcciones IPs maliciosas asociadas a servers C2, hashes categorizados como maliciosos, nombres de archivos hasta registros del sistema (entre otros). Estos indicadores ayudan a los profesionales de la seguridad a detectar y mitigar ataques, como intrusiones de malware o acceso no autorizado.

## **¿Cómo funciona 4N4LDetctor?**

![](images/Captura-de-pantalla-2025-01-16-a-las-13.48.27.png)
*ARAINTEL*

4N4L realiza un análisis del PE header (encabezado del ejecutable), de la las secciones y otros aspectos internos de los archivos, revisando los strings y detectando patrones de obfuscación, cifrado y empaquetado. También identifica puntos de entrada inusuales, funciones maliciosas y patrones polimórficos, anti-VM y anti-debuggin sin la necesidad de ejecutar los archivos y poner el riesgo el sistema.

La herramienta es compatible con una amplia gama de arquitecturas, desde 32 bits (x86, ARMv7) hasta 64 bits (x64, ARMv8), incluyendo formatos menos comunes como EFI Byte Code, MIPS y Alpha AXP. Esto asegura que pueda analizar una variedad de binarios, lo que la hace útil en entornos de investigación forense y detección de malware.

## **¿Cómo funciona PEscan?**

Solo dropea el binario y espera a que PEscan genere el reporte. Adjuntamos un fichero malicioso de prueba.

![](images/Captura-de-pantalla-2025-01-16-a-las-13.46.09.png)
*ARAINTEL*

El análisis te devolverá un output similar a este:

> Ver esta publicación en Instagram
> 
> [Una publicación compartida de Aragón Inteligencia (@araintelx)](https://www.instagram.com/p/DFJoDRYKLT6/?utm_source=ig_embed&utm_campaign=loading)
