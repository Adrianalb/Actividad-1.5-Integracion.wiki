# Actividad 1.5

La Actividad consiste en desarrollar el código de paralelización para resolver de forma numérica ∫ (1/x) dx como limite inferior de integración = 1 y superior = 2. Se debe de considerar 1×10^8 puntos en el intervalo de integración. 

## Code

### Librerias:

`#include<stdio.h>`

`#include "omp.h"`

### Variables del codigo:

`static long num_pasos=100000000;`

`double paso;`

`int i, nthreads; `

`double res, sum[NUM_THREADS];`

`paso= (2.0-1.0)/num_pasos;`


## Threats:

Se definio el número de 600 threats ya que ese es el número optimo para una computadora con Windows 10, 16GB de RAM, 4 nucleos y procesador Intel core i7 septima generación.


`#define NUM_THREADS 600`

![](https://github.com/Adrianalb/Actividad-1.4-threads/blob/main/grafica.JPG)

Evidencia de número optimo de Threads. 

## Ejecutando el código

![](https://github.com/Adrianalb/Actividad-1.5-Integracion/blob/main/ejecuci%C3%B3n.JPG)

Tomó **0.2050 segundos** en obtener el resultado

El resultado fue de **0.693147 **

Comparando con la resolución de la integral de manera analitica, se obtuvo el sigueinte resultado:

![](https://github.com/Adrianalb/Actividad-1.5-Integracion/blob/main/integral.JPG)
