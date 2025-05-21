## Diseño de la solución propuesta
---
La metodología que se usó en este proyecto fue la siguiente:

1. **Preparación del entorno de trabajo:**
   - Se verificará que tanto la Raspberry Pi como el Arduino estuvieran correctamente alimentados y funcionales.
   - Se instalarán las herramientas necesarias en la Raspberry Pi (por ejemplo, para el uso de Python con `pyserial` ``` pip install pyserial ```.

2. **Conexión física de los dispositivos:**
   - Se conectará el Arduino a la Raspberry Pi utilizando un cable USB, el cual habilita un puerto serial (UART) virtual.
   - Se identificará el puerto UART disponible en la Raspberry mediante el comando:
     ```
     ls /dev/ttyUSB* 
     ```
   - Se verificará la velocidad de transmisión (baud rate) en ambos dispositivos, en este caso **9600 bps**.

3. **Programación del Arduino:**
   - Se cargará un sketch que envía de forma secuencial 7 mensajes a través del puerto serial.
   - Se incluirán retardos entre mensajes (```delay(5000)```) para facilitar la lectura en la Raspberry.

4. **Lectura de datos en la Raspberry Pi:**
   - Se desarrollará un script en Python para leer los datos recibidos por UART
   - Se imprimirá los mensajes en la terminal una vez finalizada cada transmisión

5. **Verificación de la comunicación:**
   - Se monitoreará la salida en la terminal de la Raspberry Pi para confirmar que los 7 mensajes se recibieran correctamente. 


## Entradas y Salidas
---
### I/O en Arduino UNO
- **Salida**
   - Salida digital: Mensajes enviados a través de la comunicación serial
        - Ej: `"Mensaje 1"`, `"Mensaje 2"`, ..., `"Mensaje 7"`.


### I/O en Raspberry Pi
- **Entradas**
   - Entrada digital: Mensajes recibidos del Arduino UNO

- **Salidas**
   - Salida de software: Texto mostrado en terminal para interactuar con el usuario

### Visualización
  - Visualización de los mensajes recibidos en orden, sin errores de transmisión.

