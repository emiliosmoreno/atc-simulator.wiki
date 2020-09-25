# ATC Simulator

## Descripción del proyecto

Este proyecto consiste en simular el trabajo de un controlador aéreo y la gestión que realiza para manejar el espacio aéreo.

La idea que pretendo es construir algo parecido a este juego: http://www.atc-sim.com/

Como metodología de trabajo, intentaré definir una serie de iteraciones previos al desarrollo, con el fin de conseguir el objetivo final.

## Metodología

A modo introductorio, se ha seguido para montar esta metología, el siguiente artículo: https://nvie.com/posts/a-successful-git-branching-model/

Existirán diferentes branch de trabajo:

    **master:** Es la versión liberada

    **develop:** Es el branch de desarrollo. Cualquier funcionalidad nueva deberá partir de esta rama 

    **feature-*:** Puede existir tantas como funcionalidades en vuelo existan

    **hotfix-*:** Pueden existir tantas como errores estén abiertos. Al cerrar el bug asociado, se eliminará la rama.
