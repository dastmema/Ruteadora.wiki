<!-- TODO: Revisar y corregir esta wiki -->
# Preparando el entorno
Para realizar el grabado de las pistas, los agujeros pasantes y el corte de la pcb, como se ha configurado en los pasos anteriores, va a necesitar una "fresa v 30 grados para collect de 3mm", una "broca 1mm para collet de 3mm" y una "fresa de 4mm para collet de 6mm", estos elementos se muestran en la siguiente imagen:

![alt](https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/broca_fresas_USBA_USBB.png)

Y para colocar estas herramientas va a necesitar un collet para fresas de 3mm y otro para fresas de 6mm:

![alt](https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/collects_USBA_USBB.png)

La ruteadora tiene dos interruptores para controlar la energía que llega a los motores de movimiento, asegurese de que estos esten encendidos y además asegurese de desconectar el motor donde van las fresas, como se muestra en la imagen:

![alt](https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/encenderRuteadora_USBA_USBB.png)

Conecte el cable USB (del arduino) en una computadora y abra OpenCNCPilot, una vez se abra la interfaz, a la derecha encontrara un recuadro que tiene como titulo "Machine", desplieguelo y presione Connect:

![alt](https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/connect_opencncpilot_USBA_USBB.PNG)

revise si en recuadro del centro aparece un boton con el texto Alarm: 

![alt](https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/alarm_opencncpilot_USBA_USBB.PNG)

este mensaje aparece cuando se resetea el arduino o cuando se encuentra un fallo y para poder manipular la ruteadora se debe cambiar este estado, para cambiar el estado presione el boton y debera cambiar de Alarm a Idle.ahora se debe llevar la ruteadora a los puntos de referencia, para hacer esto asegurese que no se encuentren elementos que puedan obstaculizar el movimiento de la ruteadora, luego presione Home Machine:

![alt](https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/home_opencncpilot_USBA_USBB.PNG)

la ruteadora comenzara a buscar los puntos de referencia, note que en el recuadro "Machine" comenzara a llenarse el buffer:

![alt](https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/buffer_opencncpilot_USBA_USBB.PNG)

Una vez la ruteadora haya encontrado los puntos de referencia esta debera detenerse y el buffer debera estar vacio. Utilice los sujetadores que se encuentran en la ruteadora:

![alt](https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/sujetadorpcb_USBA_USBB.png)

Y sujete la pcb a la ruteadora, asegurese de colocar una pedazo de madera debajo de la pcb y que esta quede bastante firme para evitar que en la etapa de corte se mueva. La pcb puede quedar de la siguiente forma:

![alt](https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/sujetarpcb_USBA_USBB.png)

Ahora instale la "fresa v" (recuerde que la fresa se debe instalar con el collet de 3mm) y conecte los caimanes como se muestra en la imagen:

![alt](https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/colocar_probadores_USBA_USBB.png)

Estos son utilizados para determinar el mapa de altura de la pcb. El siguiente paso es posicionar los motores de la ruteadora, en el recuadro con titulo "Manual", desplieguelo y presione en Jogging Keyboard Focus, mantenga el mouse sobre este boton para ver las instrucciones de uso, utilizando la función de Jogging posicione la ruteadora de forma que tenga suficiente espacio para hacer la tarea de corte, cuando la fresa toque la pcb en la interfaz grafica de OpenCNCPilot aparecera el texto "Probe" en rojo, cuando considere que la ruteadora ya esta en la posición correcta vaya al recuadro "Manual" y presione Zero (G10) luego presione Send para hacer que la posición actual de la ruteadora sea el cero relativo a las tareas que se realizaran posteriormente, en la siguiente imagen se muestra como podría quedar posicionada la ruteadora:

![alt](https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/heightmap_USBA_USBB.png)

Para verificar que el espacio es suficiente vaya al recuadro File, desplieguelo y presione Open para cargar el codigo corte.nc, la interfaz de OpenCNCPilot debera estar como se muestra a continuación:

![alt](https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/punto_inicial_USBA_USB_B.png)

Utilizando la función de Jogging, levante del spindle de forma que el texto "Probe" desaparezca y mueva la ruteadora para verificar que el cero relativo es adecuado, si no cambielo y vuelva a verificar, una vez encuentre el cero adecuado anote los parámetros MX, MY y MZ en el recuadro central, con estos podrá volver a posicionar la ruteadora en el cero relativo que selecciono en caso de que tenga desconectar o reiniciar la ruteadora (recuerde primero encontrar los puntos de referencia utilizando el boton Home Machine). Ahora vaya al recuadro "Probing", desplieguelo y presione Create new, se abrira una ventana, en esta presione Size From GCode y presione Ok, deberan aparecer unos puntos rojos y unas lineas verdes como se muestra a continuación:

![alt](https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/heightmap_opencncpilot_USBA_USBB.PNG)

Estas son utilizadas por el software para mover la herramienta y crear el mapa de altura con el cual se realizan las correcciones al codigo G necesarias para grabar a la profundidad que se programó. En el recuadro "Probing" presione el boton "Run" y la ruteadora comenzará a seguir los puntos rojos y encontrara la diferencia de altura con respecto al cero de referencia que tiene cada punto, una vez haya acabado este proceso la interfaz de OpenCNCPilot debera estar como se muestra a continuación:

![alt](https://github.com/cap-repositories/Ruteadora/raw/master/miscelanea/imagenes/heightmap_end_opencncpilot_USBA_USBB.PNG)

Vaya al recuadro "Probing" y presione Save, se abrira una ventana con la cual podrá crear un archivo con la información del mapa de alturas de forma que si se pierde esta información la pueda cargar utilizando el boton Load en el recuadro "Probing". Por ultimo retire los caimanes de prueba, conecte el spindle (que desconectó previamente) y la ruteadora estará lista para realizar el grabado de las pistas.

Con eso listo, se puede proceder a la [parte 5](Tutorial---Parte-5) del tutorial.
