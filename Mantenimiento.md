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

## Estudio de los posibles cambios

Los posibles cambios al sistema para solucionar los problemas detectados anteriormente con los plugins serían los siguientes:
**PC:**Posible cambio.

- PC1 - En el método comprobar (al que pertenecen las líneas 9, 11, 13, 18, 20, 21 y 22), donde teníamos un return por cada if, se puede crear una variable de tipo String, que sea a lo que se asigna el valor de salida y al final del método, un único return que devuelva esa variable.

- PC2 - En el método comprobar, añadir a cada if...else, sus correspondientes llaves de inicio y fin, para cumplir con el formato.

- PC3 - En la clase AsignarCuenta, poner como final aquellas variables utilizadas como un valor que no cambia durante la ejecución (edad, estudiante, independizado).

- PC4 - En la clase Cliente, cambiar la nomenclatura de las variables que se introducen como parámetro al constructor, pues se pueden confundir con los atributos de la clase. 

Con estos cambios se satisfarían todos los criterios propuestos por PMD/Findbugs para mejorar el código.  

## Análisis de viabilidad

Para cada cambio, la viabilidad será diferente, por lo que analizaremos estos de forma individual:

- PC1: Para realizar este cambio, supondría la creación de una nueva variable y la sustitución de todos los return por una asignación de el valor deseado a esta.  Además, es sencillo de implementar por lo que es viable, ya que cambiaría el funcionamiento del programa pero no el resultado con un esfuerzo pequeño.

- PC2: Para realizar este cambio, supondría añadir llaves como una medida de formato, por lo que es un esfuerzo mínimo en pro de la legibilidad del código, por lo que es viable.

- PC3: Para realizar este cambio, supondría cambiar el tipo de las tres variables, haciéndolas de acuerdo a su naturaleza. Es un cambio sencillo y que no supone esfuerzo superior, por lo que es viable.

- Pc4: Para realizar este cambio, tendríamos que cambiar los nombres de los parámetros introducidos en el constructor. De nuevo, no es un cambio que suponga gran esfuerzo, por lo que es viable.

En resumen, los cuatro cambios propuestos son viables, por lo que se realizarán en su totalidad. El orden se define en las secciones siguientes.

## Criterio de prioridad

El criterio de prioridad se ha organizado de acuerdo al nivel de esfuerzo de solución del error. Por ello, se producirán primero aquellos cambios que supongan más esfuerzo y más tarde aquellos con un esfuerzo mínimo.

|PC|Prioridad|
|:-:|:-:|
|PC1|1|
|PC2|2|
|PC3|3|
|PC4|4|

## Asignación de tareas

Las tareas a realizar para los cambios serían las siguientes:

- T1 (Clase AsignarCuenta/método comprobar): Creación de una nueva variable de tipo String y sustitución de todos los return por una asignación de el valor deseado a esta variable. Añadir return al final del método.

- T2 (Clase AsignarCuenta/método comprobar): Añadir llaves a cada if...else como medida de formato.

- T3 (Clase AsignarCuenta): Cambiar el tipo de las tres variables edad, estudiante e independizado a final. Recolocarlas de acuerdo a su nueva condición.

- T4 (Clase Cliente): Cambiar los nombres de los parámetros introducidos en el constructor.

La asignación de tareas, se acuerda en el equipo de la siguiente forma:

- T1 - Carlos Romero Navarro

- T2 - Víctor Ortega Gómez

- T3 - Carlos Romero Navarro

- T4 - Víctor Ortega Gómez

## Plan de mantenimiento

El plan de mantenimiento se acuerda a día 21/12/2022, con fecha de inicio y final ese mismo día, por el esfuerzo estimado de realización, que se estima en 2h, pero puede ser menor. Así, el plan de mantenimiento comenzaría a las 16:30h de ese día y terminaría a las 19:00h. 
Las tareas, con sus duraciones, se expresan en la siguiente tabla:

|TAREA|ENCARGADO|DURACIÓN|HORA LÍMITE|
|:-:|:-:|:-:|:-:|
|T1|Carlos|30min|17:00h|
|T2|Víctor|30min|17:30h|
|T3|Carlos|30min|18:00h|
|T4|Víctor|30min|18:30h|
|Informes|Víctor y Carlos|30min|19:00h|

Todas estas tareas están trazadas mediante los Issues abiertos y se realizarán sobre la rama Mantenimiento. En caso de ser exitosas, se realizará un Pull Request hacia la rama main, para generar una nueva versión.

Se han tenido en cuenta a la hora de planificar los conflictos que puedan surgir, principalmente por la edición de una misma clase. Por ello, no se podrán pasar a una tarea sin haber terminado la anterior, para poder trabajar sobre el incremento de la anterior tarea realizada por el compañero.

## Registro de aprobación

El registro de aprobación es aprobado por los integrantes del equipo a día 21/12/2022. 
Se crean los issues y se realizan todas las tareas, cerrando los issues correspondientes a la milestone "Mantenimiento".
A continuación podemos ver una captura que verifica que todos los issues están cerrados, así como los incrementos mediante commits:
*NOTA*: Tras algunos problemas a la hora de subir los informes, hay 1 commit sobre la rama Mantenimiento que es el incremento real de esta.
 
![image](https://user-images.githubusercontent.com/92088673/208957903-d6318046-2fbd-4744-bb69-ef804cca020b.png)

![image](https://user-images.githubusercontent.com/92088673/208958001-ae17071f-40b9-44ff-a220-18a5c469c483.png)

# Informe de ejecución 

## Uso de ramas para cambios en mantenimiento

Para tratar con el mantenimiento, se crea la rama Mantenimiento, que contendrá los informes y cambios correspondientes a los incrementos de estos. A su vez, en caso de que los cambios sean fructíferos, se planteará la opción de realizar un pull&request hacia la rama main, con el objetivo de incrementar esta hasta su versión 1.0.0, ya con el mantenimiento comprobado.

**Actualización:** Se decide crear un nueva rama, Pruebas, que contendrá la copia del main antes del merge con Mantenimiento, para que quede constancia del estado inicial del sistema, tras la primera iteración relacionada con la creación y las pruebas iniciales. 

## Estado del sistema tras los cambios

Tras realizar la ejecución de los plugins sobre el proyecto, obtenemos los informes generados por estos. Como era de esperar, los cambios realizados han solucionado los problemas relacionados de la T1, T2 y T3, aunque el problema relacionado con la T4 no ha sido solucionado. Tras un pequeño análisis, el equipo no ha sido capaz de encontrar solución a este, por lo que se planteará para futuros mantenimientos, en los que un equipo con mayor experiencia pueda llegar a una solución. 

En cuanto a los nuevos errores encontrados, son errores de formato que de ser solucionados, generarían errores de funcionamiento del sistema, por lo que se decide ignorarlos, ya que no son críticos para el sistema. Esto sería un resumen de toda la información proporcionada por la herramienta PMD.

En la herramienta Findbugs, vemos un cambio muy importante, ya que pasamos de tener 3 bugs maliciosos con prioridad media, a haberlos solucionado, mediante la tarea T3. 

Añadido a esto, tras los cambios, la cobertura de sentencias pasa de un 85% a un 86,6%, que no es un cambio significativo, pero es un dato a destacar. 
