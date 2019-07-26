///////////////////////////////////////////////////////////////////////////////////////////////////////////

**Configuración del JTAG**

///////////////////////////////////////////////////////////////////////////////////////////////////////////

Para configurar el JTAG se debe realizar los siguientes procesos. 


Una interfaz JTAG es una interfaz especial de cuatro o cinco pines agregadas a un chip, diseñada de tal manera que varios chips en una tarjeta puedan tener sus líneas JTAG conectadas, Los pines del conector son

* TDI (Entrada de Datos de Testeo)
* TDO (Salida de Datos de Testeo)
* TCK (Reloj de Testeo)
* TMS (Selector de Modo de Testeo)
* TRST (Reset de Testeo) es opcional.

1. **Configuracion de los pines físicos de la onion omega2+ con las del openocd**

Para realizar todo esto debemos entrar a la onion usando `ssh`

> ssh root@192.168.3.1

luego de estar dentro de la onion vamos a la carpeta fuente. para eso nos devolvemos una carpeta con `cd ..` y vamos a la ruta que se especifica continuación. 

> root@Omega-11A3:-#cd usr/share/openocd/scripts/interface 

A continuación creamos el archivo de configuración de pines para que la onion pueda usar el JTAG
> cp sysfsgpio-raspberrypi.cfg sysfsgpio-onion.cfg

Ahora se debe Modificar el archivo asignado los pines adecuados según el esquemático de la tarjeta para "tck tms tdi tdo" y adicionalmente para "trst". Usando la herramienta `vi` para modificar presionamos "i" y para guardar se presiona la tecla Esc y se hace el comando `:x!`.
Se modifica el .cfg con el siguiente comando.

> vi sysfsgpio-onion.cfg

Para nuestro caso, tms -> 11, tdi -> 2, tck -> 3, tdo -> 17 y trst -> 16. 

luego usamos un programa onion.cfg el cual se encarga de la estructura del JTAG y como el openocd tomara el orden para programar los del microprocesador.  
```
source [find interface/sysfsgpio-onion.cfg]
set WORKAREASIZE 0x10000
transport select "jtag"

reset_config  trst_only 
#Características de la FPGA
jtag newtap xc6sxl9 fpga \
	-irlen 6 \
	-ircapture 0x11 \
	-irmask 0x3f \
	-expected-id 0x24001093 
#Busca el STM32F7x
source [find target/stm32f7x.cfg]
init
reset_config none separate
reset halt
wait_halt
sleep 1 
program ch.elf verify reset
reset halt
reset run
shutdown
```

Para programar el FPGA necesitamos de otro archivo el cual establece la cadena JTAG programa la FPGA `sysfsgpio-onion.cfg `



```
# Config for using Onion Omega 2+ s expansion header
interface sysfsgpio

# Each of the JTAG lines need a gpio number set: tck tms tdi tdo
# Header pin numbers: 3 11 2 17
sysfsgpio_jtag_nums 3 11 2 17
sysfsgpio_trst_num 16

```
Luego hay que buscar en xc3sprog el siguiente archivo 







