# ATC SIMULATOR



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

**Esquema del escenario:**

``![Esquema principal](https://github.com/emiliosmoreno/atc-simulator/blob/master/documentacion/img/esquema.PNG)

