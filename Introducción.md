# ATC SIMULATOR

## Descripción del proyecto

Este proyecto consiste en simular el trabajo de un controlador aéreo y la gestión que realiza para manejar el espacio aéreo.

La idea que pretendo es construir algo parecido a este juego: http://www.atc-sim.com/

Como metodología de trabajo, intentaré definir una serie de iteraciones previos al desarrollo, con el fin de conseguir el objetivo final.

## Iteraciones

### Iteración nº 1: Inicialización del proyecto

La idea es usar python como lenguaje principal, y usar pygame para poder construir todo el escenario.

* Estado: FINALIZADO
* Fecha de finalización: 25/09/2020

### Iteración nº 2: Construcción del escenario

El escenario consta de varias partes: 
- **El espacio aéreo**: es el área principal del juego, por donde los aviones circularán
- **La zona de generación**: es el área, no visible, donde se generarán los aviones que sobrevolarán posteriormente el espacio aéreo. Dentro de esta zona se incluye el aeropuerto, que está dentro del espacio aéreo, de donde despegarán aviones. Sólo habrá un aeropuerto, inicialmente.
- **Checkpoints o puntos de referencia en el espacio aéreo:** son puntos diferenciables en el espacio aéreo, propios de la orografía de la zona, puntos de interés, y que el controlador podrá usar como puntos de referencia para controlar los aviones.

