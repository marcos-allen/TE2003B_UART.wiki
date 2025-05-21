---

## Condiciones de operación del experimento

Las condiciones de operación del experimento son aquellas que se necesitan para operar y ejecutar de manera correcta el programa realizado. Estas son las siguientes:

- Se debe tener instaladas las herramientas necesarias para la ejecución del código en ambos dispositivos (Arduino y Raspberry Pi)
- En la Raspberry Pi, se debe contar con el paquete `pyserial`<sub>1</sub> para la recepción de datos vía UART

- También se requieren comandos de ejecución específicos para verificar la conexión del dispositivo UART y correr el script de recepción:
   - Para Verificar dispositivo UART conectado por USB: 
     ```bash $ dmesg | grep tty ```

   - Para Ejecutar script en Python: 
     ```$ python3 python uart.py ```

- Se necesita acceso a la terminal donde se ejecutará el programa

### Especificaciones del sistema

- **Dispositivo receptor:** Raspberry Pi 4  
- **Sistema operativo:** Raspbian Raspberry Pi OS (Legacy, 32-bit) Full, Debian Bullseye. 
- **Modo del sistema operativo:** 32 bits  
- **Arquitectura del procesador:** ARMv8  
- **Lenguaje usado en Raspberry:** Python 3  
- **Librerías empleadas:** `pyserial`

### Requisitos en el Arduino (emisor)

- IDE de Arduino instalado
- Código (sketch) en Arduino listo para cargar que envía 7 mensajes secuenciales 
- Cable USB A a USB B para comunicación UART  

<sub>1</sub> `pyserial` es una librería de Python que permite establecer comunicación serial UART entre la computadora o Raspberry Pi y dispositivos externos como microcontroladores. Facilita la apertura, lectura y escritura en puertos seriales (/dev/tty* en Linux), lo que permite recibir o enviar datos fácilmente a través de scripts en Python, sin necesidad de programación de bajo nivel
