//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
INSTALANDO OPENOCD SOBRE ONION-OMEGA2
//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

Para programar el micro STM32F7x es necesario contar con la cadena de herramientas para usar el protocolo JTAG, en este caso se utilizó el programa OPENOCD.

Inicialmente se debe contar con una cadena de herramientas, las cuales se pueden instalar con el comando:

>$ sudo apt-get install -y git wget subversion build-essential libncurses5-dev zlib1g-dev gawk flex quilt git-core unzip libssl-dev python-dev python-pip libxml-parser-perl

Una vez se tengan las herramientas debidamente instaladas, se realiza los pasos necesarios para instalar el OpenOCD. Primero se debe contar con la cadena de herramientas para el uso del sistema embebido Onion-Omega2. Por lo tanto se debe clonar el siguiente repositorio:

>$ git clone https://github.com/OnionIoT/source.git

Luego nos ubicamos en la carpeta source
cd source
Ahora se debe realizar una actualización de los feeds, que se hace con el comando:

>$ scripts/feeds update -a

Luego de esto, instalamos la herramienta openocd para que se encuentre disponible dentro de la configuración del kernel.

>$ scripts/feeds install openocd

Luego ejecutamos en source el.

 > source$ make menuconfig

En el menu de configuración se debe navegar, primero hasta la sección "Utilities" para luego buscar y seleccionar el openocd. Salir del menu de configuración y realizar el respectivo make

![](https://user-images.githubusercontent.com/50634168/61765554-2a273d80-ada3-11e9-8fbe-f8be3f19848b.png)

> source$ make

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
Modificacion para la familia de los STM32F7x
/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
Primero se debe ir a la dirección descrita continuación.

>$ cd source/build_dir/target-mipsel_24kc_musl/openocd-0.10.0
Luego allí buscamos el archivo del stm32f2x ejecutado en c.

>$ find . -iname stm32f2x.c

debe aparecer en la siguiente dirección

>./src/flash/nor/stm32f2x.c

luego editamos el el archivo en .C utilizando el gedit como se muestra continuación.

> $ gedit ./src/flash/nor/stm32f2x.c 

Allí modificar el archivo anterior
como dice en gnu-mcu-eclipse/openocd#10

Añadir en el primer case lo siguiente:

```
case 0x452:	/* F72x/73x */
     max_flash_size_in_kb = 512;
     max_sector_size_in_kb = 128;
     flash_size_reg = 0x1FF0F442;
     stm32x_info->has_extra_options = true;
     stm32x_info->has_boot_addr = true;
     break;
```


En el segundo case agregar lo siguiente
```
case 0x452:
    device_str = "STM32F7[2|3]x";
       switch (rev_id) {
          case 0x1000:
             rev_str = "A";
             break;
       }
       break;
Luego hacer make en /source.

```
===================== **En caso de Reinstalar openocd**==============================
se re escribirá el

`openocd_v0.10.0-1_mipsel_24kc.ipk`

Luego estando en la onion en caso de tener otro `openocd.ipk` se remueve con el siguiente comando.

> root@Omega-xxxx:~# rm openocd_v0.10.0-1_mipsel_24kc.ipk

Si ya se había instalado con anterioridad se debe borrar la instalación en caso de no saber comandos en opkg puede buscarlos de la siguiente manera.

> root@Omega-xxxx:~# opkg --help


Para remover cualquier instalación solo basta con ejecutar el siguiente código.

> root@Omega-xxxx:~# opkg remove openocd

===============================================================================

**Continuamos con la instalación**

Luego vamos a la carpeta principal donde están los .ipk

cd source/staging_dir/packages/ramips

Estando allí se pasa el archivo a la Onion con la siguiente linea.

> $ scp openocd_v0.10.0-1_mipsel_24kc.ipk root@192.168.3.1:

luego nos conectamos a la onion con

> $ ssh root@192.168.3.1:

Teniendo en cuenta que de se debe estar conectado a la red wifi que genera la Onion.
luego se instala de la siguiente manera.

> root@Omega-xxxx:~# opkg install openocd_v0.10.0-1_mipsel_24kc.ipk

Luego hay que realizar el mismo procedimiento con otras librerías importantes, entonces sobre la misma dirección donde están los ipk. buscamos la siguientes librerías y las enviamos con el comando

> $ scp <libreria> root@192.168.3.1:

* libusb-1.0
* libusb-compat
* libftdi1
* hidapi
En caso de no encontralas tan facilmente sobre `/source `ejecutamos el siguiente código.

> $ find -iname *.ipk | grep <librería>

luego de encontradas se envían a la onion y se instala.

> root@Omega-xxxx:~# opkg install libreria.ipk
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////