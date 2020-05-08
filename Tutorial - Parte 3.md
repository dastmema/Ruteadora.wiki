<!-- TODO: Examinar y corregir esta pagina -->
# Editando y creando codigo G
En la [parte anterior][parte2] se generaron los archivos de fabricación [GERBER][], los cuales son necesarios para esta parte.

Con el archivo en formato gerber, se puede proceder a la generación del código G que dicta como se debe mover la ruteadora de forma que pueda fabricar la pcb.

> El programa usado en este tutorial es FlatCAM, el cual se puede encontrar en la sección de [Programas][] de esta wiki.

Para comenzar a editar los archivos gerber generados en la anterior sección, abra FlatCAM y vaya a `file->Open->Open Gerber ...`, abra los archivos `Gerber_BoardOutline.GKO` y `Gerber_TopLayer.GTL`, ahora vaya a `file->Open->Open Excellon ...` y abra el archivo `Gerber_Drill_PTH.DRL`, en FlatCam debera ver lo siguiente:

![FlatcamView][img-flatcam]

Lo primero que se necesita hacer es eliminar los elementos innecesarios, para esto busque la pestaña _project_ y de click derecho en `Gerber_Drill_PTH.DRL`, seleccione _edit_, los circulos rojos de la anterior imagen se convertiran en unas cruces, seleccione las cuatro exteriores al circuito y presione suprimir, presione `ctrl+s` para guardar los cambios, aparecera un nuevo archivo con sufijo `_edit`, elimine el que no tiene este sufijo y repita este procedimiento para el archivo `Gerber_TopLayer.GTL`, debera obtener lo siguiente:

![EditFlatcam][img-flatedit]

Como uno de los conectores que se va a usar es de montaje superficial y el otro es de agujero pasante, entonces en la disposición en que se encuentran el gerber con las pistas y el gerber con las posiciones de los agujeros hacen que estén reflejados en X, para poder corregir esto vaya a `Tool->Command Line`, copie y pegue la linea `mirror Gerber_Drill_PTH.DRL_edit -box Gerber_BoardOutline.GKO -axis x` y la linea `mirror Gerber_TopLayer.GTL_edit  -box Gerber_BoardOutline.GKO -axis x`, recuerde presionar enter después de cada linea, el resultado debe ser el siguiente:

![mirrorFlatCAM][img-flatmirr]

El siguiente paso es generar un objeto geometría con el cual FlatCAM genera el codigo G. De click izquierdo en el archivo *Gerber_TopLayer.GTL_edit* y vaya a la pestaña *Selected*, busque el parámetro *Tool dia*(diametro de la herramienta) y coloque 0.2mm, presione *FULL Geo*, con esto FlatCAM genera un objeto geometría en el cual se puede visualizar cual va a ser el camino que va a tomar la ruteadora, el resultado debe ser el siguiente:

![geometryFlatCAM][img-flatgeo]

Ahora para generar el objeto geometría del corte en los limites de la placa, de click izquierdo en el archivo *Gerber_BoardOutline.GKO*, vaya a la pestaña *Selected* y presione *Cutout Tool*, se abrira una nueva pestaña y en esta coloque en los parámetros: 

+ *Tool dia*: 4 (mm).
+ *Gap size*: 0,4 (mm), es el tamaño del espaciamiento entre cortes.
+ *Gaps*: 4, es el tipo de espaciamiento. 

Presione *FULL Geo*. El resultado debe ser el siguiente:

![fullgeo][fullgeo]

El siguiente elemento a generar es el código G para los agujeros pasantes. De click izquierdo en el archivo *Gerber_Drill_PTH.DRL_edit*, vaya a la pestaña *Selected*, coloque en los parametros:

+ *Cut Z*: -2.2 (mm), es el desplazamiento en Z para realizar el corte.
+ *Travel Z*: 5 (mm), es el desplazamiento en Z para posicionar la herramienta en otro punto sin realizar corte.
+ *End move Z*: 50 (mm), es la posición en Z de la herramienta cuando termina.
+ *Feedrate Z*: 3 (mm/min), es la velocidad del movimiento en Z cuando realiza la perforación.
+ *Spindle speed*: 12000 (RPM), es la velocidad del huso.

y presione *Create Drills GCode*. Ahora, genere el código G para las pistas. De click izquierdo en el archivo *Gerber_TopLayer.GTL_edit_iso*, vaya a la pestaña *Selected*, coloque en los parámetros:

+ *Cut Z*: -0.3 (mm), es la profundidad necesaria para que la herramienta pueda quitar la capa de cobre.
+ *Travel Z*: 5 (mm).
+ *End move Z*: 50 (mm).
+ *Feedrate X-Y*: 10 (mm/min), es la velocidad del movimiento sobre el plano X-Y.
+ *Feedrate Z*: 3 (mm/min).
+ *Spindle speed*: 12000 (RPM).

y presione *Generate*. Ahora, genere el código G para realizar el corte del exterior del circuito. De click izquierdo en el archivo *Gerber_BoardOutline.GKO_cutout*, vaya a la pestaña *Selected*, coloque en los parámetros:

+ *Cut Z*: -2 (mm), es la profundidad necesaria para que la herramienta pueda cortar la pcb.
+ *Travel Z*: 5 (mm).
+ *End move Z*: 50 (mm).
+ *Feedrate X-Y*: 3 (mm/min).
+ *Feedrate Z*: 3 (mm/min).
+ *Spindle speed*: 12000 (RPM).

y presione *Generate*. Con lo realizado hasta ahora el resultado es el siguiente:

![gcode][]

Note que en la pestaña *project* del panel izquierdo, en la categoria *CNC Job* deben haber 3 archivos: *Gerber_TopLayer.GTL_edit_iso_cnc*, *Gerber_Drill_PTH.DRL_edit_cnc* y *Gerber_BoardOutline.GKO_cutout_cnc*, que son respectivamente el codigo G de las pistas, los agujeros pasantes y el corte de los bordes. De click izquierdo en cada uno, seleccione *save* y guarde el archivo como pistas, agujeros y corte respectivamente.

Estos archivos generados son el código G, que serán usados en la [parte 4](Tutorial---Parte-4) del tutorial.

---
<!-- Seccion de enlaces de referencia --->
[parte2]: Tutorial---Parte-2 "Parte 2"

[gerber]: gerber

[programas]: Programas

[img-flatcam]: https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/flatcam_gerber_USBA_USBB.png
    "Vista de flatcam"

[img-flatedit]: https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/flatcam_gerber1_USBA_USBB.png
    "Edicion FlatCAM"

[img-flatmirr]: https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/flatcam_gerber2_USBA_USBB.png
    "Mirror"

[img-flatgeo]: https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/flatcam_geo1_USBA_USBB.png 
    "Geometry"

[fullgeo]: https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/flatcam_geo2_USBA_USBB.png

[gcode]: https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/flatcam_gcode_USBA_USBB.png