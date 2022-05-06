# Raspberry Pi Azure IoT Online Simulator
## Información
### Ejemplo de simulación por medio de Raspberry Pi, usando un sensor de temperatura y humedad, y un led que simula su funcionamiento.
<img width="960" alt="rp2" src="https://user-images.githubusercontent.com/56776638/167054223-e2cca766-d899-403b-9497-6d6a0097a2ec.png">

# Centro de IoT
## Información
### Se crea un centro de IoT para poder correr la simulación.
<img width="950" alt="ws6c" src="https://user-images.githubusercontent.com/56776638/167053764-f3cfd96c-2597-4420-bb9a-ccdbcb747227.png">
<img width="941" alt="ws6cc" src="https://user-images.githubusercontent.com/56776638/167053765-ae7a89b0-7f00-4b07-97e6-0de0c4f8f22f.png">

# Device
## Información
### Por medio del dispositivo y con la Cadena de conexión principal, se hace la debida conexión entre Azure y la simulación.
<img width="960" alt="ws6d" src="https://user-images.githubusercontent.com/56776638/167053789-61d74bcf-2771-494a-8cd1-adb19db88fd1.png">
<img width="939" alt="ws6" src="https://user-images.githubusercontent.com/56776638/167053761-f34b0f02-bf9c-42f5-bccb-d8849725f2bf.png">

# Raspberry Pi Azure IoT Online Simulator
## Información
### Se ingresa la Cadena de conexión principal para que funcione la simulación.
    const connectionString = '[Your IoT hub device connection string]';
### De esta forma se conecta con el dispositivo de Azure

<img width="948" alt="rp1" src="https://user-images.githubusercontent.com/56776638/167053806-cad6bc91-af10-446f-a25a-b8d13c17c727.png">

# Respuesta del programa
## Información
### El programa inicia su funcionamiento, acá podemos observar los mensajes que muestra, esto hace referencia a los datos que estaría obteniendo el sensor de la temperatura y la humedad.
<img width="445" alt="m1" src="https://user-images.githubusercontent.com/56776638/167053984-bb882a83-5806-4579-ae26-c825b3f29500.png">
<img width="449" alt="m2" src="https://user-images.githubusercontent.com/56776638/167054014-00952e9c-11c0-4c13-83cf-4554d36ebf1e.png">
