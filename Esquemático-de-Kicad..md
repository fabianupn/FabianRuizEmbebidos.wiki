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
Es una Herramienta para diseñar PCB libres. 

**Instalar Kicad**

```
sudo add-apt-repository --yes ppa:js-reynaud/kicad-5
sudo apt update
apt list
sudo apt install kicad
sudo apt-get install kicad-locale-es
```

Figura del diagrama de Bloques.
![image](https://user-images.githubusercontent.com/50634168/61913329-645b2100-af02-11e9-8ab4-ae10ce673e5c.png)

Figura del esquemático. 

![image](https://user-images.githubusercontent.com/50634168/61913650-61acfb80-af03-11e9-93e9-5e81f9ab953d.png)



