---
titulo: "Covert channel: Seguimiento de fraude en canales encubiertos en Blockchain"
slug: "canales-encubiertos-blockchain"
tipo: post
estado: publish
autor: "Ruben Marcu"
fecha_publicacion: "2024-11-06 22:10:39"
fecha_publicacion_iso: "2024-11-06T22:10:39+00:00"
fecha_modificacion: "2026-06-07 14:40:47"
fecha_modificacion_iso: "2026-06-07T14:40:47+00:00"
categoria_especifica: articulo
etiquetas: ["blockchain", "crypto", "fraude"]
dificultad: "Fácil"
imagen_destacada: "Diseno-sin-titulo-3-2048x1152-2.png"
imagen_destacada_alt: ""
imagen_destacada_fuente: ""
---


![](images/Diseno-sin-titulo-3.png)
*ARAINTEL*

**Desde hace tiempo se ha demostrado que los canales abiertos u overt channels en protocolos de red tradicionales son inseguros y fáciles de interceptar. Esto causa que se vean expuestas las identidades de sus emisores y receptores, en especial tras la irrupción de herramientas de análisis de tráfico basadas en IA. **Por ello, cada vez más usuarios recurren a comunicarse por medio de canales encubiertos.

Un canal encubierto o covert channel es un canal no convencional utilizado para transferir información entre dos o mas usuarios, información generalmente codificada o encriptada para que solo el emisor y receptor previstos sean capaces de interpretar. En los últimos años, [el auge de las cadenas de bloques y la existencia de redes P2P, anónimas y difíciles de rastrear,](http://Tao Zhang, Bingyu Li, Yan Zhu, Tianxu Han, Qianhong Wu, Covert channels in blockchain and blockchain based covert communication: Overview, state-of-the-art, and future directions, Computer Communications, Volume 205, 2023, Pages 136-146, ISSN 0140-3664, https://www.sciencedirect.com/science/article/pii/S0140366423001147.) han popularizado la aparición de esquemas de comunicación encubierta en criptodivisas como Bitcoin, Ethereum, Monero o Zcash.

![](images/1727694516870-edited.jpeg)

### **Caso práctico**

En este artículo desarrollo un caso práctico de comunicación encubierta a través de Blockchain. Para ello, resuelvo el CTF (ya inactivo) "Mushroom Kingdom" de la plataforma ATENEA del [CCN-CERT Centro Criptológico Nacional](https://www.linkedin.com/company/ccncert/). Haciendo un OSINT muy sencillo (no necesitamos ni dorking) hallamos su perfil [about.me](http://about.me/) [https://about.me/capitant0ad](https://about.me/capitant0ad).

![](images/1727695166134-edited.png)

La chain **32FRUjkbkj7WucGJU6dmtJ2HU3RLx4VQVd** es una dirección de billetera de criptomonedas cuya actividad despierta interés debido a su comportamiento inusual. A través de herramientas como [HashXP](https://hashxp.org/en/address/32FRUjkbkj7WucGJU6dmtJ2HU3RLx4VQVd#google_vignette) y el [explorador de Blockchain.com](https://www.blockchain.com/explorer/addresses/btc/32FRUjkbkj7WucGJU6dmtJ2HU3RLx4VQVd), es posible observar las transacciones asociadas a:

[https://hashxp.org/en/address/32FRUjkbkj7WucGJU6dmtJ2HU3RLx4VQVd#google\_vignette](https://hashxp.org/en/address/32FRUjkbkj7WucGJU6dmtJ2HU3RLx4VQVd#google_vignette) y [https://www.blockchain.com/explorer/addresses/btc/32FRUjkbkj7WucGJU6dmtJ2HU3RLx4VQVd](https://www.blockchain.com/explorer/addresses/btc/32FRUjkbkj7WucGJU6dmtJ2HU3RLx4VQVd)

![](images/1727695738684.png)

Vemos que, sospechosamente, las tres transacciones se hicieron el mismo día el 08 Sep 2021 12:19:21 GMT+1. Lo siguiente es analizar el json de la última transacción:

[https://www.blockchain.com/explorer/transactions/btc/8cba53d4b5e632a273b26ea69603e6b4718935dae490c67763c310c6f06a3c51](https://www.blockchain.com/explorer/transactions/btc/8cba53d4b5e632a273b26ea69603e6b4718935dae490c67763c310c6f06a3c51)

En dicha transacción encontramos la solución a este caso práctico de comunicación encubierta en redes P2P (Toadstool2021).
