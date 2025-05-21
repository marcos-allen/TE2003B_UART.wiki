## Welcome to the TE2003B_UART Wiki!

**Elaborado por:**  
Tania Sofia Arrazola Bello | A01738124  
Marcos Allen Martínez Cortés | A01737939  
José Eduardo Sánchez Martínez | A01738476  

---
### Descripción
En esta actividad se implementará una comunicación UART entre un Arduino y una Raspberry Pi 4, con el objetivo de enviar y recibir mensajes a través de una interfaz serial. El Arduino funcionará como emisor, transmitiendo 7 mensajes secuenciales mediante `Serial.println()`, mientras que la Raspberry actuará como receptor, mostrando los mensajes recibidos en su terminal usando un script en Python

Las herramientas empleadas incluyen una tarjeta Arduino UNO, el IDE de Arduino para programar la placa, un cable USB para la comunicación UART, y Python 3 en la Raspberry Pi junto con la librería `pyserial`.

Por otro lado, para garantizar la validez de los resultados, se documentará el **proceso de conexión**, el **código** usado en ambos dispositivos, y se verificará en los **resultados** que todos los mensajes se reciban correctamente y en orden. Además, las **condiciones del sistema**, como el sistema operativo, arquitectura y versiones utilizadas, se especificarán para asegurar la reproducibilidad del experimento

---

A continuación se analizará la forma en la que funciona el puerto **UART** dentro de la **Raspberry Pi**.

Debemos recordar que cada uno de los puertos **USB** de la Raspberry puede ser configurado como un elemento **UART**. Esto tiene la ventaja de que podemos usar un **adaptador USB** y evitar lidiar con las diferencias de voltaje entre las terminales o pines de la Raspberry y la lógica empleada por otro microcontrolador.

En esta actividad se empleará un **Arduino UNO** como emisor de **7 diferentes mensajes** a través de **UART**. Los mensajes se recibirán en una **Raspberry Pi** y se imprimirán en la terminal al momento de finalizar la transmisión.

---

### Evidencia de la actividad

Como evidencia de la actividad, se **documenta** a continuación:

- La forma en la que conectó cada elemento de la práctica.
- El código empleado para verificar la funcionalidad de cada uno de los elementos involucrados en la transmisión y recepción de datos.
- La respuesta del sistema.


