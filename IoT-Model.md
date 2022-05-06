# Sensor BME280

## Información
![AR0442-Sensor-de-Presion-atmosferica-BME280-v5](https://user-images.githubusercontent.com/51141370/167049489-6f3abb06-9d5f-4735-8821-ba9b36ebc93a.jpg)  
Es un sensor de monitoreo ambiental ideal para aplicaciones de drones en IoT. El sensor BME280 integra en un solo dispositivo sensores de presión atmosférica, temperatura y humedad relativa, con gran precisión, bajo consumo energético y un formato ultra compacto. Basado en tecnología BOSCH piezo-resistiva con gran robustez EMC, alta precisión y linealidad, así como con estabilidad a largo plazo. Se conecta directamente a un microcontrolador a través de I2C o SPI.  

Este tipo de sensores pueden ser utilizados para calcular la altitud con gran precisión (barómetro), por lo que es un sensor muy utilizado en sistemas de Autopiloto para Drones (UAVs) entregando medidas de altitud con una precisión de hasta 1m. Otras aplicaciones son: Monitoreo de clima, Internet de las Cosas, Monitor de salud/fitness, Automatización del hogar o Domótica y Aire acondicionado.

## Especificaciones técnicas
* Voltaje de Operación: 1.8V - 3.3V DC
* Interfaz de comunicación: I2C o SPI (3.3V)
* Rango de Presión: 300 a 1100 hPa (0.3-1.1bar)
* Resolución: 0.16 Pa
* Precisión absoluta: 1 hPa
* Rango de Temperatura: -40°C a 85°C
* Resolución de temperatura: 0.01°C
* Precisión Temperatura: 1°C
* Rango de Humedad Relativa: 0-100% RH
* Precisión de HR: +-3%
* Rango de altura medible: 0-9100 metros
* Ultra-bajo consumo de energía
* Completamente calibrado
* Frecuencia de Muestreo: 157 Hz (máx.)

## Datasheet
[BME280](https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BME280-DS002.pdf)

# Embedded System (HW, SW)

## Información
![sistemasembebidos](https://user-images.githubusercontent.com/51141370/167050291-1bad8047-f8ef-4cda-a4c4-972aa35ebca9.jpg)  

Un sistema embebido es un sistema de computación diseñado para realizar funciones específicas, y cuyos componentes se encuentran integrados en una placa base. El procesamiento central del sistema se lleva a cabo gracias a un microcontrolador, es decir, un microprocesador que incluye además interfaces de entrada/salida, así como una memoria de tamaño reducido en el mismo chip.

Estos sistemas pueden ser programados directamente en el lenguaje ensamblador del microcontrolador o microprocesador o utilizando otros lenguajes como C o C++ mediante compiladores específicos.

Son diseñados generalmente para su utilización en tareas que impliquen una computación en tiempo real, pero también destacan otros casos como son Arduino y Raspberry Pi, cuyo fin está más orientado al diseño y desarrollo de aplicaciones y prototipos con sistemas embebidos desde entornos gráficos.

# Connectivity (phycomm tech, comm protocol, app protocol)

## Phycomm tech
Es un router inalámbrico (combinado Alámbrico/Inalámbrico) siendo así un dispositivo de conexión de red diseñado específicamente para las pequeñas empresas, oficina y requisitos de red del hogar. Tiene antenas externas que proporcionan un mejor rendimiento inalámbrico, mejores tasas de transmisión, tiene tecnología de la estabilidad que evita automáticamente los conflictos de canal con la función de selección de canal.

### Características
* Proporciona tasas de transmisión de hasta 300 Mbps
* Proporciona cinco puertos 10/100Mbps auto-negotiation WAN/LAN
* Antenas externas que proporcionar señal omnidireccional estable y cobertura inalámbrica superior
* Se puede controlar a través de una aplicación de gestión remota en el teléfono celular en cualquier momento y en cualquier lugar
* Desactivación de etiquetado de gestión de terminal: terminales de acceso, red, vigilancia y control de velocidad
* La interfaz de red puede conectar cualquier dispositivo alámbrico, como un Smart TV, reproductor multimedia, juego de consola o PC a su red Wifi, trabaja como un puente de medios.

### Especificaciones
* Flash: 32 MB
* SDRAM: 256 MB
* Circuito integrado: mt7628nn
* Botón: WPS & Reset
* Frecuencia de banda: 2.4 GHz
* Estándar: IEEE 802.11b/g/n
* Antenas: 5dBi desmontable omnidireccional × 4
* Puertos: 1 x 10/100Mbps puerto WAN, LAN 4 x 10/100Mbps puerto.

## Comm protocol
Un protocolo es un conjunto de reglas: los protocolos de red son estándares y políticas formales, conformados por restricciones, procedimientos y formatos que definen el intercambio de paquetes de información para lograr la comunicación entre dos servidores o más dispositivos a través de una red.

Los protocolos de red incluyen mecanismos para que los dispositivos se identifiquen y establezcan conexiones entre sí, así como reglas de formato que especifican cómo se forman los paquetes y los datos en los mensajes enviados y recibidos. Algunos protocolos admiten el reconocimiento de mensajes y la compresión de datos diseñados para una comunicación de red confiable de alto rendimiento.

### Tipos de protocolos de red
Los protocolos para la transmisión de datos en internet más importantes son TCP (Protocolo de Control de Transmisión) e IP (Protocolo de Internet). De manera conjunta (TCP/IP) podemos enlazar los dispositivos que acceden a la red, algunos otros protocolos de comunicación asociados a internet son POP, SMTP y HTTP.

Estos los utilizamos prácticamente todos los días. Estos protocolos permiten la transmisión de datos desde nuestros dispositivos para navegar a través de los sitios, enviar correos electrónicos, escuchar música online, etc.

### El modelo OSI 
Organiza conceptualmente a las familias de protocolos de red en capas de red específicas. Este Sistema de Interconexión Abierto tiene por objetivo establecer un contexto en el cual basar las arquitecturas de comunicación entre diferentes sistemas.

A continuación listamos algunos de los protocolos de red más conocidos, según las capas del modelo OSI:

### Protocolos de la capa 1 - Capa física
* USB: Universal Serial Bus
* Ethernet: Ethernet physical layer
* DSL: Digital subscriber line
* Etherloop: Combinación de Ethernet and DSL
* Infrared: Infrared radiation
* Frame Relay
* SDH: Jerarquía digital síncrona
* SONET: Red óptica sincronizada

### Protocolos de la capa 2 - Enlace de datos
* DCAP: Protocolo de acceso del cliente de la conmutación de la transmisión de datos
* FDDI: Interfaz de distribución de datos en fibra
* HDLC: Control de enlace de datos de alto nivel
* LAPD: Protocolo de acceso de enlace para los canales
* PPP: Protocolo punto a punto
* STP (Spanning Tree Protocol): protocolo del árbol esparcido
* VTP VLAN: trunking virtual protocol para LAN virtual
* MPLS: Conmutación multiprotocolo de la etiqueta

### Protocolos de la capa 3 - Red
* ARP: Protocolo de resolución de direcciones
* BGP: Protocolo de frontera de entrada
* ICMP: Protocolo de mensaje de control de Internet
* IPv4: Protocolo de internet versión 4
* IPv6: Protocolo de internet versión 6
* IPX: Red interna del intercambio del paquete
* OSPF: Abrir la trayectoria más corta primero
* RARP: Protocolo de resolución de direcciones inverso

### Protocolos de la capa 4 - Transporte
* IL: Convertido originalmente como capa de transporte para 9P
* SPX: Intercambio ordenado del paquete
* SCTP: Protocolo de la transmisión del control de la corriente
* TCP: Protocolo del control de la transmisión
* UDP: Protocolo de datagramas de usuario
* iSCSI: Interfaz de sistema de computadora pequeña de Internet iSCSI
* DCCP: Protocolo de control de congestión de datagramas

### Protocolos de la capa 5 - Sesión

* NFS: Red de sistema de archivos
* SMB: Bloque del mensaje del servidor
* RPC: Llamada a procedimiento remoto
* SDP: Protocolo directo de sockets
* SMB: Bloque de mensajes del servidor
* SMPP: Mensaje corto punto a punto

### Protocolos de la capa 6- Presentación
* TLS: Seguridad de la capa de transporte
* SSL: Capa de conexión segura
* XDR: Extenal data representation
* MIME: Multipurpose Internet Mail Extensions

### Protocolos de la capa 7 - Aplicación
* DHCP: Protocolo de configuración dinámica de host
* DNS: Domain Name System
* HTTP: Protocolo de transferencia de hipertexto
* HTTPS: Protocolo de transferencia de hipertexto seguro
* POP3: Protocolo de oficina de correo
* SMTP: protocolo de transferencia simple de correo
* Telnet: Protocolo de telecomunicaciones de red

# Data analytic

## Azure
Azure IoT Hub y Azure Digital Twins proporcionan los bloques de creación para que las empresas construyan soluciones personalizadas para escenarios de IoT complejos. Esta solución es ideal para las empresas que tienen experiencia con dispositivos y soluciones en la nube.