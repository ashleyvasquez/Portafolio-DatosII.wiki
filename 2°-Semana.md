# 30/7/2019
## Realizamos una actividad en grupos para leer cada grupo un tema diferente de la Gestión de Memoria y luego compartirlo.
### Sin abstracción de memoria: 
Las primeras computadoras tenían solo memoria física, se manejaban por un conjunto de direcciones que contenían un número de bits. Se corría el riesgo de eliminar registros de la memoria física y provocar muchos problemas. Se podía dar la multiprogramación con intercambios con el disco. Se utiliza la reubicación estática pero era poco eficiente. 
### Espacio de direcciones: 
Noción de espacio de memoria, varios programas al mismo tiempo, se utiliza el registro base y el registro límite. Tenía el problema de que necesitaba todo el programa en la memoria. Se utiliza el intercambio con el disco duro.Lo que se utiliza se envía a la RAM.
### Memoria Virtual: 
Los programas crecen, por lo que se dividen en páginas que tienen un tamaño fijo y un rango pequeño de direcciones. No se carga todo el programa en la memoria, se utiliza el MMU que convierte las direcciones virtuales en físicas. El fallo de página se da cuando se hace referenca a una dirección que no existe, para solucionarlo se crea un marco de página que sea poco utilizado y se relocaliza.

## El profe nos explica conceptos con la ayuda de una pesentación de power point.
###  Sistema Operativo: 
Software, se sitúa por encima del hardware, procesa información, gestiona procesos, la memoria, el disco y los dispositivos de entrada y de salida.
### Gestión de memoria: 
Asignar y/o liberar espacio.
* Nos asignó la tarea de investigar sobre Heap y Stack.
