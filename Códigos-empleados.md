Para poder realizar la transmisión de manera correcta se debe seguir los siguientes códigos.

## Código en Arduino
---
Se crea un código en el IDE de Arduino, dentro del `setup()` se habilita la comunicación serial y se estable la velocidad en baudios del envío de datos, que es de 9600, esta parte del código solo ejecutara una vez
```c
void setup() {
  // open the serial port at 9600 bps:
  Serial.begin(9600);
}
```

Dentro del `loop()` se usa `Serial.println()` para colocar el mensaje a enviar. Dicho mensaje se envía con un salto de línea, esto con el motivo de que la Raspberry Pi detecte este salto de línea. Después con `delay()` agregamos un retardo de 5 segundos (5000 ms).
```c
void loop() {
  // Mensaje 1
  Serial.println("Hola mundo");
  delay(5000);
}
```
Dentro del `loop()` se deben incluir los 7 mensajes a enviar, cabe mencionar que después de cada mensaje debe haber un retardo de 5 segundos (5000 ms).
```c
void loop() {

  // Mensaje 1
  Serial.println("Hola mundo");
  delay(5000);
  // Mensaje 2
  Serial.println("Equipo 4");
  delay(5000);
  // Mensaje 3
  Serial.println("Tania");
  delay(5000);
  // Mensaje 4
  Serial.println("Jose");
  delay(5000);
  // Mensaje 5
  Serial.println("Marcos");
  delay(5000);
  // Mensaje 6
  Serial.println("Reto MBot");
  delay(5000);
  // Mensaje 7
  Serial.println("Ultimo mensaje ");
  delay(5000);
}
```
## Código en Python
---
Se desglosa el código a ejecutarse en la Raspberry Pi para recibir los datos e imprimirlos en terminal. Primeramente, abrimos una terminal e instalamos la librería `pyserial` para poder importarla después.
```bash
pip install pyserial
```
Después se crea un código de Python en donde se importan las librerías a utilizar, que nos permitirá usar la comunicación serial y el tiempo.
```python
import serial 
import time
```
Abrimos la conexión con el puerto serial USB a una velocidad de 9600 baudios. Este será el canal de comunicación entre la Raspberry Pi y el Arduino. Posteriormente, usamos `print()` para imprimir en la terminal el nombre del puerto USB. Cabe recalcar que esto se realizara solo una vez durante la ejecución del programa.
```python
s = serial.Serial('/dev/ttyUSB0', 9600)
print(s.name)
```
Posteriormente, se crea un bucle infinito para leer constantemente desde el puerto serial. Se utiliza `x = s.readline()` para leer una línea completa hasta detectar un salto de línea `(\n)`. La función `.decode()` permite decodificar los datos recibidos para que se interpreten correctamente; es decir, si se recibe un salto de línea, se mostrará como tal (un salto de línea) en lugar de como el texto literal (" ... \n"). 
Después se imprime la línea leída usando `print(x, end="")`, el argumento `end=""` se utiliza para eliminar el salto de línea automático que Python agrega al imprimir, ya que el mensaje enviado desde Arduino ya incluye un salto de línea. De esta manera, evitamos duplicar el salto de línea. 
Finalmente, se agregó `s.close()`, el cual permite cerrar la comunicación serial una vez que se salga de bucle. Sin embargo, debido a las condiciones del entorno y al propósito del programa (lectura indefinida de los datos), se espera que el bucle nunca se rompa, por lo que esta línea nunca se ejecutara en una operación normal del programa.
```python
while (True):
	x = s.readline().decode('utf-8')
	print(x, end="")
s.close()
```