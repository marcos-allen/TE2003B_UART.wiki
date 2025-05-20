---
La metodología que se usó en este proyecto fue la siguiente:

1. **Preparación del entorno de trabajo:**
   - Se verifica que tanto la Raspberry Pi como el Arduino estuvieran correctamente alimentados y funcionales.
   - Se instalaron las herramientas necesarias en la Raspberry Pi (por ejemplo, para el uso de Python con `pyserial` ``` pip install pyserial ```).

2. **Conexión física de los dispositivos:**
   - Se conectó el Arduino a la Raspberry Pi utilizando un cable USB, el cual habilita un puerto serial (UART) virtual.
   - Se identificó el puerto UART disponible en la Raspberry mediante el comando:
     ```
     ls /dev/ttyUSB* 
     ```
   - Se confirmó la velocidad de transmisión (baud rate), en este caso **9600 bps**.

3. **Programación del Arduino:**
   - Se cargó un sketch que enviaba de forma secuencial 7 mensajes a través del puerto serial.
   - Se incluyeron retardos entre mensajes (```delay(5000)```) para facilitar la lectura en la Raspberry.

4. **Lectura de datos en la Raspberry Pi:**
   - Se desarrolló un script en Python para leer los datos recibidos por UART
   - Se imprimieron los mensajes en la terminal una vez finalizada la transmisión

5. **Verificación de la comunicación:**
   - Se monitoreó la salida en la terminal de la Raspberry para confirmar que los 7 mensajes se recibieran correctamente 

---

