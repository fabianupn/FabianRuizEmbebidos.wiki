////////////////////////////////////////////////////////////////////////////////////////////////////////////

DISEÑO DEL BLINK

/////////////////////////////////////////////////////////////////////////////////////////////////////////////

**ARCHIVO PARA EL STM32F7X**

Para esto tan solo en chibiOS hacemos el .elf para luego enviarlo a la Onion Omega2+ y compilarlo allí para que la onion programe el micro. 

En el repositorio se encuentra el ChibiOS_Fabian donde se realizaron unos cambios al reloj en cd /Board ya que se debe configurar el reloj con el cual se coloco uno diferente en Hardware y el cambio de un PLL o multiplicador de reloj para que se ejecute correctamente.

Para la compilación entramos

> cd ChibiOS_Fabian/demos/STM32/RT-STM32F722ZE-NUCLEO144

Se cambia el programa main.c con los pines que se quieren
y luego se hace el make.

 > $make

En la carpeta build se compilan varias extenciones para programara el micro en este caso se utilizara el .elf se envia  a la onion Omega2+

> ....build$ scp ch.elf root@192.168.3.1:

**ARCHIVO PARA LA FPGA**

Para la FPGA tambien debemos compilar el archivo desde el computador. este se encuentra en la carpeta FPGA_blink_Fabian, en la cuales se encuentran dos archivos de los cuales se encargan de la configuraciones del reloj y de la programación que realizara la FPGA. 
> cd FPGA_blink_Fabian

> FPGA_blink_Fabian$ make

Este creara un archivo .bin el cual se utilizara para la el blink de la Sparatan. luego se envia a la fpga.

> FPGA_blink_Fabian$ scp system.bit root@192.168.3.1:

**ARCHIVO PARA EL BLINK DE LA ONION OMEGA2+ DIRECTA**

todo los archivos `.sh` son aquello que se ejecutan en la consola, es decir los que se tenga ahí se ejecuta linea a linea. por esta razón se le dice que debe hacer con el pin que esta conectado directamente de la Onion al LED. 

```
#Onion Omega 2 Blinker
#LED in GPIO18
echo "18" >  "/sys/class/gpio/unexport"
echo "18" >  "/sys/class/gpio/export"
echo "out" > "/sys/class/gpio/gpio18/direction"
while [ 1 ]
do
echo "1" >   "/sys/class/gpio/gpio18/value"
sleep 1
echo "0" >   "/sys/class/gpio/gpio18/value"
sleep 1
done
```

**EJECUCION DEL .sh QUE EJECUTA TODOS LOS BLINK Y LAS CADENAS JTAG**
Este .sh permitirá manejar los gpio de la Onion para ejecutar los reset necesarios en los tiempos establecidos para programar el microprocesador y la FPGA. tambien ejecutando el openocd y el xc3sprog. 

A continuación se muestra como es el código `script_programa.sh` . Recordar que todo se encuentra en el repositorio. este 
```
#!/bin/sh
# BOOT0 GPIO19
# NRST GPIO15
# Boot0 = 1
echo "19" >  "/sys/class/gpio/unexport"
echo "19" >  "/sys/class/gpio/export"
echo "out" > "/sys/class/gpio/gpio19/direction"
echo "1" >   "/sys/class/gpio/gpio19/value"
sleep 1
# JTag Reset
echo "15" >  "/sys/class/gpio/unexport"
echo "15" >  "/sys/class/gpio/export"
echo "out" > "/sys/class/gpio/gpio15/direction"
echo "1" >   "/sys/class/gpio/gpio15/value"
sleep 1
echo "0" >  "/sys/class/gpio/gpio15/value"
sleep 1
# Programing FPGA
xc3sprog -c sysfsgpio -v -p2 system.bit
echo "1" >   "/sys/class/gpio/gpio15/value"
# Programing FPGA
#xc3sprog -c sysfsgpio -v -p0 system.bit
# Programing STM32
openocd -f onion.cfg
# Boot0 = 0
echo "0" >   "/sys/class/gpio/gpio19/value"
sleep 1
# JTag Reset
echo "1" >   "/sys/class/gpio/gpio15/value"
sleep 1
echo "0" >  "/sys/class/gpio/gpio15/value"
sleep 1
echo "1" >   "/sys/class/gpio/gpio15/value"
sh blink_onion.sh
```
**Imagines del Blink**

![image](https://user-images.githubusercontent.com/50634168/61926444-342d7580-af36-11e9-86b2-e47d8b7063f1.png)

![image](https://user-images.githubusercontent.com/50634168/61926513-7b1b6b00-af36-11e9-832d-c727e35a8c38.png)

![image](https://user-images.githubusercontent.com/50634168/61926567-a900af80-af36-11e9-848f-172b7198808f.png)


**LISTO POR FIN**





 