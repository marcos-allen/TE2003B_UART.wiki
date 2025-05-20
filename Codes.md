## Envío de datos desde el arduino
Para el envio de datos se segue el siguiente codigo en arduino

## Codigo en Arduino
Dentro del setup se habilita la comunicacion seria y se estable la velocidad en baudios del envio de datos, que es de 6600, esta parte del codigo solo ejecutara una vez.
```c
void setup() {
  // open the serial port at 9600 bps:
  Serial.begin(9600);
}
```

Dentro del loop se usa Serial.println para colocar el mensaje a enviar. Dicho mensaje se envia con un salto de linea, esto con el motivo de que la raspberry detecte este salto de linea. Despues agregamos un retardo de 5 segundos.
```c
void loop() {
  // Mensaje 1
  Serial.println("Hola mundo");
  delay(5000);
}
```
Dentro del loop se deben incluir los 7 mensajes a enviar, cabe mencionar que despues de cada mensaje debe haber un retardo de 5 segundos.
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
## Codigo en Python
Se desgloza el codigo para recibir los datos e imprimirlos en pantalla. Primeramnete se debe instalar la libreria pyserial para poder importarla despues.
```bash
pip install pyserial
```
Se importan las librerias a utilizar, que nos permiten usar la comunicacion serial y el tiempo.
```python
import serial 
import time
```
Abrimos la conexión con el puerto serial USB a una velocidad de 9600 baudios. Este sera el canal de comunicacion entre la raspberry y el arduino. Para posteriormente imprima en terminal el nombre del puerto USB.
```python
s = serial.Serial('/dev/ttyUSB0', 9600)
print(s.name)
```
Posterior a eso, entra a un bucle infinito para leer constantemente del  puerto serial. Se usa s.readline() para leer una linea hasta detectar un salto de linea ("\n"), y el decode permite decodificar los datos leidos para que se vean correctamente, es decir si se recibe un salto de linea se interpreta ccomo tal, en ves de "\n". Despues se imprime la linea leida y usamos end="" para elimiar el salto de linea de python ya que el mensaje desde arduino ya incluye un salto de linea, y con esto evitamos duplicar el salto de linea. En casos extremos y que que el programa se salga del buble infinito, se usa s.close() para cerrar la comunicación serial.
```python
while (True):
	x = s.readline().decode('utf-8')
	print(x, end="")
s.close()
```