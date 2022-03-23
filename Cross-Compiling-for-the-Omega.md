//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
### Actualizacion del Firmware

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
Antes de realizar la compilación cruzada se debe actualizar el firmware el cual viene desactualizada, se puede actualizar de dos formas diferentes una puede ser mediante la coneccion wifi utilizando el propio navegador.

https://docs.onion.io/omega2-docs/first-time-setup.html

la otra opcion en caso de errores es por Terminal, se envia el firmware .bin y se instala. en el siguiente link se explica el proceso detalladamente del proceso.

https://docs.onion.io/omega2-docs/updating-the-omega-using-console.html

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
/////////////////////////////////////////////////
Compilación cruzada para el omega
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
La compilación cruzada solo significa compilar un ejecutable destinado a una plataforma que es diferente de aquella en la que se realiza la compilación. En este caso, utilizará la computadora, que probablemente se ejecuta en el conjunto de instrucciones x86, para compilar un archivo ejecutable para Omega. Para mas información se pueden dirigir y continuar la receta como indica en la siguiente pagina.

https://docs.onion.io/omega2-docs/cross-compiling.html

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
*
Corrección de posibles errores. 

/////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

Durante la construcción del compilador Cruzado genera errores, `make -j8 V=s` Este espacio para la posible solución de estos mismos. 
1. Siempre hacer el proceso detallado inicial como muestra el enlace  [cross-compiling-Onion_Omega2+](https://docs.onion.io/omega2-docs/cross-compiling.html)

2. Posibles errores 

Si genera el siguiente error

```
/usr/include/asm-generic/int-ll64.h:31:42: error: conflicting types for '__u64'
   31 | __extension__ typedef unsigned long long __u64;
      |                                          ^~~~~
In file included from <command-line>:
././include/compiler.h:69:18: note: previous declaration of '__u64' was here
   69 | typedef uint64_t __u64;
      |                  ^~~~~
make[5]: *** [scripts/Makefile.host:116: tools/mkenvimage.o] Error 1
make[4]: *** [Makefile:1509: tools-only] Error 2
make[4]: Leaving directory '/home/user/Downloads/openwrt/build_dir/host/u-boot-2018.03'
make[3]: *** [Makefile:47: /home/user/Downloads/openwrt/build_dir/host/u-boot-2018.03/.built] Error 2
make[3]: Leaving directory '/home/user/Downloads/openwrt/tools/mkimage'
time: tools/mkimage/compile#0.55#0.26#1.02
make[2]: *** [tools/Makefile:159: tools/mkimage/compile] Error 2
make[2]: *** Waiting for unfinished jobs....
make[3]: Leaving directory '/home/user/Downloads/openwrt/tools/gmp'
time: tools/gmp/compile#0.27#0.11#0.48
make[3]: Leaving directory '/home/user/Downloads/openwrt/tools/libelf'
time: tools/libelf/compile#0.26#0.09#0.48
make[3]: Leaving directory '/home/user/Downloads/openwrt/tools/flex'
time: tools/flex/compile#0.25#0.10#0.48
make[3]: Leaving directory '/home/user/Downloads/openwrt/tools/mklibs'
time: tools/mklibs/compile#0.25#0.09#0.45
make[2]: Leaving directory '/home/user/Downloads/openwrt'
make[1]: *** [tools/Makefile:155: /home/user/Downloads/openwrt/staging_dir/target-mipsel_24kc_musl/stamp/.tools_compile_yynyynnyyynyyyyynyynnyyyynyyyyyyyyyyyyyyynyynynnyyynnyyy] Error 2
make[1]: Leaving directory '/home/user/Downloads/openwrt'
make: *** [/home/user/Downloads/openwrt/include/toplevel.mk:218: world] Fehler 2


```


Lo que debe hacer es un parche, el cual es modificar el siguiente archivo el cual se indica con la ruta incluida. 

`cd source/tools/mkimage/patches/060-remove_kernel_includes.patch´

Entonces los cambios que se deben hacer es. 

``` 

diff --git a/tools/mkimage/patches/060-remove_kernel_includes.patch b/tools/mkimage/patches/060-remove_kernel_includes.patch
index e61d8cc496..0d69b99214 100644
--- a/tools/mkimage/patches/060-remove_kernel_includes.patch
+++ b/tools/mkimage/patches/060-remove_kernel_includes.patch
@@ -1,10 +1,9 @@
 --- a/include/compiler.h
 +++ b/include/compiler.h
-@@ -66,6 +66,11 @@ typedef uint8_t __u8;
+@@ -66,6 +66,10 @@ typedef uint8_t __u8; 
  typedef uint16_t __u16;
  typedef uint32_t __u32;
  typedef unsigned int uint;
-+typedef uint64_t __u64;
 +#ifndef linux
 +typedef int __kernel_daddr_t;
 +typedef unsigned int __kernel_ino_t;

```

Cambiar la `-@@ -66,6 +66,11 @@ typedef uint8_t __u8;` por `-@@ -66,6 +66,10 @@ typedef uint8_t __u8;` y se debe quitar `+typedef uint64_t __u64;`

Y luego hacer `make`  y Listo ya debe estar las herramientas del compilador. 
