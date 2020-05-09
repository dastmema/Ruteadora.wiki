<!-- TODO: Revisar y corregir esta página -->
# Fabricación de la PCB
Se debe comenzar realizando el grabado de las pistas, para esto vaya al recuadro "File" y presione *Open*, en la ventana busque el archivo *pistas.nc* y abralo, la interfaz de **OpenCNCPilot** debera estar como se muestra a continuación:

![alt text](https://github.com/cap-repositories/Ruteadora/blob/master/miscelanea/imagenes/tracks_opencncpilot_USBA_USBB.PNG "opencncpilot heightmap end")

Ahora vaya al recuadro "Edit", desplieguelo y presione *Apply HeightMap*, luego vaya al recuadro "File" y presione *Start*, la ruteadora debera comenzar a realizar el grabado de las pistas. Si en algún momento nota que algo no anda bien y quiere parar el proceso, presione *Pause* y luego *Hold* o *Soft Reset*, en caso de que quiera limpiar el *buffer*, luego vuelva a cargar el archivo con las pistas, aplique el mapa de alturas e inicie el proceso.

Una vez la ruteadora haya terminado las pistas, utilice la función de *Jogging* para colocar el spindle en una posición en la que pueda cambiar la fresa (solo mueva la ruteadora en Z) y coloque la broca de 1mm (recuerde que la broca se debe instalar con el collet de 3mm), como esta herramienta puede ser un poco más grande que la fresa debera ajustar el cero de la ruteadora, para esto posicione el spindle de forma que toque ligeramente la pcb, como se muestra a continuación:

![alt text](https://github.com/cap-repositories/Ruteadora/blob/master/miscelanea/imagenes/zero_agujerospcb_USBA_USBB.png "zero broca")

Vaya al recuadro "Manual" (minimize los recuadros necesarios) y presione *Zero (G10)*, luego abra el archivo *agujeros.nc* de la misma forma en la que abrio el archivo *pistas.nc* anteriormente y presione *Start*.

Cuando la ruteadora haya acabado de hacer los agujeros pasantes, nuevamente coloque el spindle en una posición que pueda cambiar la broca por la fresa de 4mm (recuerde que la fresa se debe instalar con el collet de 6mm) y posicione el spindle de forma que toque ligeramente la pcb, como se muestra a continuación:

![alt text](https://github.com/cap-repositories/Ruteadora/blob/master/miscelanea/imagenes/zero_cortepcb_USBA_USBB.png "zero fresa")

y nuevamente ajuste el cero presionando *Zero (G10)*, luego abra el archivo *corte.nc* de la misma forma en la que abrio el archivo *pistas.nc* anteriormente y presione *Start*. Cuando la ruteadora acabe podra retirar el recorte de la pcb, al lijarlo y quitar el exceso de material debera quedar de la siguiente forma:

![alt text](https://github.com/cap-repositories/Ruteadora/blob/master/miscelanea/imagenes/pcbFinal_USBA_USBB.png "pcb final")
