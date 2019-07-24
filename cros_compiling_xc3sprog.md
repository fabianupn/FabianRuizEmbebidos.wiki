/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
**COMPILACION CRUZADA DE  XC3SPROG**

/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
Guardar la carpeta del xc3sprog que se descarga de [https://github.com/fabianupn/FabianRuizEmbebidos/tree/master/programacion](url)    luego llevarla a la siguiente dirección. 

`cd source/package/feeds/package`

Esta lo que hace es descargar el repositorio git. Devolverse a source y ejecutar 

`$make manuconfig`

allí ir Utiliti y adicionar xc3sprog y ejecutar el Make
![image](https://user-images.githubusercontent.com/50634168/61793010-b22d3780-ade3-11e9-9cc8-6953ac0437b6.png)

`$make`

Generara error pero ya a descarga el repositorio en el cual se van a realizar algunos cambios. para visulizar los errores se usa el comando. 
`$ make V=s`

Mostrara errores de librerias estas hay que eliminarlas el llamamiento
los cuales están en los diferentes archivos de la siguiente dirección.
Entramos a la siguiente ruta. 
`$cd /source/build_dir/target-mipsel_24kc_musl/xc3sprog-2019-06-27`

luego editamos el 

> CMakeLists.txt

`xc3sprog-2019-06-27$ gedit CMakeLists.txt`

Aquí empieza la fiesta

**Se elimina los siguientes archivos de CMakeLists.tx**

```
option(USE_FTD2XX "Use FTDI libFTD2XX instead of free libftdi" ON)

find_package(libftdi)
include_directories(${LIBFTDI_INCLUDE_DIR})

if(USE_FTD2XX)
  find_package(libFTD2XX)
endif(USE_FTD2XX)

if(LIBFTD2XX_FOUND)
  include_directories(${LIBFTD2XX_INCLUDE_DIR})
  add_definitions( -DUSE_FTD2XX )
else(LIBFTD2XX_FOUND)
  set(LIBFTD2XX_LIBRARIES "")
endif(LIBFTD2XX_FOUND)

```
Luego en la parte donde están las adiciones de librerías. 

```
add_library(xc3sproglib  STATIC sysfs.cpp ioftdi.cpp iofx2.cpp 
                        devicedb.cpp jtag.cpp jedecfile.cpp bitfile.cpp 
                        iomatrixcreator.cpp iomatrixvoice.cpp iowiringpi.cpp
			iobase.cpp  progalgxc95x.cpp utilities.cpp
			progalgxcf.cpp progalgxcfp.cpp progalgxc3s.cpp
			progalgavr.cpp progalgxc2c.cpp  mapfile_xc2c.cpp
			ioxpc.cpp progalgspiflash.cpp bitrev.cpp
                        cabledb.cpp pdioverjtag.cpp xmega_pdi_nvm.cpp
                        ${CONDITIONAL_FILES} devices.h cables.h)
```


Eliminar los siguientes .cpp

 `ioftdi.cpp  ,   iomatrixcreator.cpp ,    iomatrixvoice.cpp  ,   iowiringpi.cpp.`

Luego en la linea

`set(LIBS ${LIBS} wiringPiDev wiringPi)`

Eliminar   `wiringPiDev wiringPi
`
Queda de la siguiente manera.  

> set(LIBS ${LIBS})
 
En los  _target_link_libraries_  elminar _LIBFTDI_ y _LIBFTD2XX._

Originalmente esta de la siguiente manera.
```
target_link_libraries(detectchain xc3sproglib ${LIBFTDI_LIBRARIES} ${LIBFTD2XX_LIBRARIES} ${CONDITIONAL_LIBS} ${LIBS} )

target_link_libraries(xc3sprog xc3sproglib ${LIBFTDI_LIBRARIES}  ${LIBFTD2XX_LIBRARIES} ${CONDITIONAL_LIBS}  ${LIBS} )

target_link_libraries(readdna xc3sproglib ${LIBFTDI_LIBRARIES}  ${LIBFTD2XX_LIBRARIES} ${CONDITIONAL_LIBS}  ${LIBS} )
```
y queda 

```
add_executable(xc2c_warp xc2c_warp.cpp)
target_link_libraries(xc2c_warp xc3sproglib ${CONDITIONAL_LIBS})

add_executable(detectchain detectchain.cpp cables.h devices.h)
target_link_libraries(detectchain xc3sproglib ${CONDITIONAL_LIBS} ${LIBS} )

add_executable(xc3sprog xc3sprog.cpp javr.cpp srecfile.cpp progalgavr.cpp 
			devices.h)
target_link_libraries(xc3sprog xc3sproglib ${CONDITIONAL_LIBS}  ${LIBS} )

add_executable(readdna readdna.cpp devices.h)
target_link_libraries(readdna xc3sproglib ${CONDITIONAL_LIBS}  ${LIBS} )
```
Luego desde /source ejecutar el make V=s.

_Ejecutar el make se puede hacer siempre después editar cada archivo para ir compilando y ver donde se están produciendo los errores_ 

El siguiente error sera en en el `utilities.cpp`

**Eliminar Llamados de utilities.cpp**

En 
> cd source/build_dir/target-mipsel_24kc_musl/xc3sprog-2019-06-27 

abrir utilities.cpp
>xc3sprog-2019-06-27$ gedit utilities.cpp

Eliminar todas las lineas que contengan `ioftdi.h`

`#include "ioftdi.h"
`

```
  else if(cable->cabletype == CABLE_FTDI)  
  {
      io->reset(new IOFtdi(use_ftd2xx));
      io->get()->setVerbose(verbose);
      res = io->get()->Init(cable, serial, use_freq);
  }

```

   ` case CABLE_FTDI: return "ftdi"; break;
`
Eliminar también el tipo de cable de la matrix esto se puede hacer por que es para las Rasberry.  


```
  else if(cable->cabletype == CABLE_MATRIX_CREATOR)
  {
      io->reset(new IOMatrixCreator());
      io->get()->setVerbose(verbose);
      res = io->get()->Init(cable, serial, use_freq);
  }
  else if(cable->cabletype == CABLE_MATRIX_VOICE)
  {
      io->reset(new IOMatrixVoice());
      io->get()->setVerbose(verbose);
      res = io->get()->Init(cable, serial, use_freq);
  }
```


guardar y salir a hacer `make `en `source`


**Editar el archivo readdna.cpp **

> xc3sprog-2019-06-27$ gedit readdna.cpp 

Eliminar

`#include "ioftdi.h"`

**Editar el archivo detectchain.cpp**

> gedit  detectchain.cpp 

Eliminar 

`#include "ioftdi.h"`

**Luego cambiar los pines de JTAG, por defectos se encuentran las de la Rasberry y se cambian por los de la onion omega 2+** 
Esto se realiza en 

> xc3sprog-2019-06-27$ gedit  sysfs.cpp 

cambiar 
Estos son los pines JTAG de la Rasberry 

```
const int TDIPin = 22;
const int TMSPin = 4;
const int TCKPin = 17;
const int TDOPin = 27;

```
cambiar por  los pines JTAG de la Onion omega2+

```
const int TDIPin = 2;
const int TMSPin = 11;
const int TCKPin = 3;
const int TDOPin = 17;
```
**Editar los archivos del xc3sprog.cpp**

Realizamos el comando para editar. 

> xc3sprog-2019-06-27$ gedit xc3sprog.cpp 

Eliminar 

#include "ioftdi.h"`
`

HACER MAKE  V=s en /source. 


Y YA DEBERIA GENERAR EL ` ./xc3sprog_2019-06-27-1_mipsel_24kc.ipk`

Luego buscamos el archivo 
> find -iname *.ipk | grep xc3sprog

Se envía por scp a la onion. 
> scp xc3sprog_2019-06-27-1_mipsel_24kc.ipk root@192.168.3.1:

Luego se entra a la onion por ssh.

> :~$ ssh root@192.168.3.1

y se instala 

>root@Omega-xxxx:~# opkg install  xc3sprog_2019-06-27-1_mipsel_24kc.ipk

y listo..... :)
