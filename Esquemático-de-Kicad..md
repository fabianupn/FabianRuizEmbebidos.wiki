**En este Sección se realiza una breve descripción del Diseño en Kicad. **
La tarjeta del embebido, esta compuesta por una Onion Omega2+, un microprocesador STM32f722z y una FPGA sparatan 6.
Se  realizo unos diagramas de bloques para cada seccion. la secciones son. 

1. Potencia (Conexión de reguladores y entradas)  
2. Onion Omega 2+ (Este tiene las conexiones de la Onion)
3. Microprocesador STM32F722z (Capacitores de filtrado en la fuente, conexión de IMU "acelero metro 3D, salidas de propósito general)
4. FPGA Spartan (Capacitores, Conexión de interruptores, LED de pruebas, salidas de propósito general)
5. Modulador análogos (Los moduladores análogos MAX2830 y MAX5864, integrado que produce varios CLK).

///////////////////////////////////////////////////////////////////////////////////////////////////////////////
# Kicad
//////////////////////////////////////////////////////////////////////////////////////////////////////////////
Es una Herramienta para diseñar PCB libres. el cual puede realizar diseños hasta de 32 capas, tiene un gran librerías de footprint y también un visualizador 3D el cual puede importar sus cad, diseñándolo en FreeCad. 

**Instalar Kicad**

```
sudo add-apt-repository --yes ppa:js-reynaud/kicad-5
sudo apt update
apt list
sudo apt install kicad
sudo apt-get install kicad-locale-es
```
**A continuación imágenes del la PCB terminada. **

Figura del diagrama de Bloques.

![image](https://user-images.githubusercontent.com/50634168/61913329-645b2100-af02-11e9-8ab4-ae10ce673e5c.png)

Figura del esquemático. 
=========================================CAPA SUPERIOR==========================================================

![image](https://user-images.githubusercontent.com/50634168/61922017-b319b280-af24-11e9-9c8d-f3b3ad432276.png)

![image](https://user-images.githubusercontent.com/50634168/61922093-ea885f00-af24-11e9-8374-48ccddf57b17.png)

=========================================CAPA INFERIOR==========================================================

![image](https://user-images.githubusercontent.com/50634168/61922167-26bbbf80-af25-11e9-833a-0dd82aaae336.png)

![image](https://user-images.githubusercontent.com/50634168/61922226-4bb03280-af25-11e9-9247-251920a712a9.png)

**PROCESO DE ENSAMBLE**

Los componetes se compraron en digikey (EEUU) y se importaron desde un casillero. Dichos componentes se soldaron en un laboratorio especial que contaba con horno, estaciones de soldadura, microscopio y otros herramientas ara su soldadura. 

la PCB si diseño a un bajo costo por una empresa China, la cual como minimo hizo 5 PCB el link de la pagina se cita a continuación. 

> https://jlcpcb.com

**Imagenes Producto final**

![image](https://user-images.githubusercontent.com/50634168/61922678-e8270480-af26-11e9-8e4e-2f1588acd6ad.png)


  

