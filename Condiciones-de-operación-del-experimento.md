Las condiciones de operación del experimento son aquellas que se necesitan para operar y ejecutar de manera correcta el programa realizado. Estas son las siguientes: 
Se debe tener instaladas las herramientas de compilación GNU que incluyen GCC y GNU assembler
También se requieren comandos de ejecución que en este caso son: 
$ as -g -mfpu=vfpv2 -o [file_name].o [file_name].s 
$ gcc -o [file_name] [file_name].o
$ ./[file_name]
Así mismo se necesita acceso a la terminal donde se ejecutará el programa Raspberry pi 4, y tiene instalado el Raspbian Raspberry Pi OS (Legacy, 32-bit) Full, Debian Bullseye.
Arquitectura del procesador: ARMv8
Modo del sistema operativo: 32 bits

