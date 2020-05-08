# Creando una PCB prototipo
Al momento de elaborar el esquema del circuito se puede utilizar cualquier software de automatización de diseño electrónico ([EDA][]); no importa la robustez o complejidad del mismo, si el programa posee la capacidad de generar archivos [GERBER][], funciona para esta guía.

> En la sección de _[Programas][]_ se encuentra la información sobre el software usado en esta guía.

Como ejemplo, se creará el esquema de dos conectores USB, interconectados entre si, nombrados `USB_A` y `USB_B`:

![USB_A_y_B_en_EasyEDA][img_esquematico]

Ahora ese esquema debe crearse en una huella de circuito impreso. La mayoria de programas llaman a este proceso algo similar a `convertir a PCB`:

![conversion][img-conversion]

Esta accion suele llevar al software a la ventana de edición de PCB, donde puedes ver  y modificar el tamaño de la placa que vas a trabajar, asi como los componentes que usas en tu esquema:

![resultado_conversion][img-pcb1]

Ahora organiza los componentes como desees que queden en el circuito impreso; la mayoría de programas te muestran la placa como si la vieras desde la capa superior. En la imagen anterior, el recuadro morado representa los limites o bordes de la placa de cobre:

![componentes_acomodados][img-pcb2]

Usando la herramienta de pistas, sigue las guias para hacer  las conexiones de los pads para que coincida con el esquema del circuito. Muchos softwares proveen una ayuda en este proceso, uniendo los pads con lineas rectas para servir de guía en el momento de crear las pistas correspondientes:

![pcb-lista][img-pcb3]

Una vez lista la PCB en el software de edición, se procede a guardar y exportar los archivos de fabricación [GERBER][]:

![exportacion_gerber][img-export]

Y con esos archivos se puede proceder a la [parte 2][parte2] de este tutorial.

---
<!-- Sección de enlaces de referencia -->
[EDA]: <https://es.wikipedia.org/wiki/Automatizaci%C3%B3n_de_dise%C3%B1o_electr%C3%B3nico> "Electronic Design Automation"

[programas]: programas

[gerber]: tutorial

[img_esquematico]: https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/schematic_USBA_USBB.PNG
    "Esquema"

[img-conversion]: https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/convertPCB_USBA_USBB.png
    "Proceso de conversion en EasyEDA"

[img-pcb1]: https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/PCB1_USBA_USBB.PNG
    "Tras conversion"

[img-pcb2]: https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/PCB2_USBA_USBB.PNG
    "Componentes acomodados"

[img-pcb3]: https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/PCB3_USBA_USBB.PNG
    "PCB Lista"

[img-export]: https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/gengerber_USBA_USBB.png
    "Exportar GERBER"

[parte2]: Tutorial---Parte-2 
    "Exportando un GERBER"