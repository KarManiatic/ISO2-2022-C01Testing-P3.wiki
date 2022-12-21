# Estado inicial tras la ejecución de PMD/Findbugs

Tras realizar la ejecución de los plugins sobre el proyecto, obtenemos los informes generados por estos. 
Así, según PMD, los errores a mejorar del código serían los siguientes:

_Clase Asignar Cuenta_

- En las líneas 9, 11, 13, 18, 20, 21 y 22 existen variables que podrían ser declaradas final por su naturaleza, ya que en esta versión son local pero son utilizadas una única vez y además ya están asignadas, no cambian durante la ejecución.

- En las líneas 25, 28, 31, 34, 37, 40 se realiza un retorno de un String, cuando debería de haber un único return, al final de todo el método, con el resultado.

 - En las líneas 25, 28, 31, 34, 37, 40 dentro de la estructura de if...else, debería de cerrarse con llaves, cosa que no se hace.

_Clase Cliente_

- Marca que los parámetros introducidos al constructor deberían de establecerse como final, cosa que no es así.

Según FindBugs, que indica 3 bugs, los errores a mejorar del código serían los siguientes:

- Es el mismo error en las 3 ocasiones, relacionado con las variables que se establecen en la clase AsignarCuenta para inicializar el objeto Cliente y poder ejecutar el main. Esta deberían ser final por su naturaleza, pero no lo son.


# Informe de diagnóstico

## Análisis exploratorio de los cambios

## Criterio de prioridad

## Análisis de viabilidad

## Asignación de tareas

## Plan de mantenimiento

## Registro de aprobación

# Informe de ejecución 

## Uso de ramas para cambios en mantenimiento