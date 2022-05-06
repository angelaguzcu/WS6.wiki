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

## Especificaciones
* Flash: 32 MB
* SDRAM: 256 MB
* Circuito integrado: mt7628nn
* Botón: WPS & Reset
* Frecuencia de banda: 2.4 GHz
* Estándar: IEEE 802.11b/g/n
* Antenas: 5dBi desmontable omnidireccional × 4
* Puertos: 1 x 10/100Mbps puerto WAN, LAN 4 x 10/100Mbps puerto.

# Data analytic
## (IoT Platform)