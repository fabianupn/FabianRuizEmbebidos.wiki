////////////////////////////////////////////////////////////////////////////////////////////////////////////
DISEÑO DEL BLINK
/////////////////////////////////////////////////////////////////////////////////////////////////////////////

**ARCHIVO PARA EL STM32F7X**

Para esto tan solo en chibiOS hacemos el .elf para luego enviarlo a la Onion Omega2+ y compilarlo allí para que la onion programe el micro. 

En el repositorio se encuentra el ChibiOS_Fabian donde se realizaron unos cambios al reloj en cd /Board ya que se debe configurar el reloj con el cual se coloco uno diferente en Hardware y el cambio de un PLL o multiplicador de reloj para que se ejecute correctamente.

Para la compilación entramos

> cd ChibiOS_Fabian/demos/STM32/RT-STM32F722ZE-NUCLEO144$ 

Se cambia el programa main.c con los pines que se quieren
y luego se hace el make.

 > $make

En la carpeta build se compilan varias extenciones para programara el micro en este caso se utilizara el .elf se envia  a la onion Omega2+

> ....build$ scp ch.elf root@192.168.3.1:

**ARCHIVO PARA LA FPGA**

Para la FPGA tambien debemos compilar el archivo desde el computador. este se encuentra en la carpeta FPGA_blink_Fabian 

 