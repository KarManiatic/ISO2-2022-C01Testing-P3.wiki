# Informe general
En este apartado de la wiki, se explica al estrategia y casos de prueba asignados para el ejercicio 3. 

## Estrategia

La estrategia que hemos seguido para conseguir la cobertura del 75% en sentencias, hemos elegido usar el nivel de cobertura de condición. Esto lo hemos hecho así porque prácticamente la totalidad de funcionalidades del programa se basa en una condición if. De esta forma, si conseguimos pasar por todas las condiciones, podremos pasar esa cantidad de cobertura.
Para los valores de prueba, hemos elegido clases de equivalencia, valores límites (variable pesada) y conjetura de errores. Esto se puede ver mejor en el siguiente punto.

## Casos de prueba

Para elegir los casos de prueba, siguiendo la estrategia formada anteriormente, hemos seleccionado dos casos de prueba por cada condición (uno que entrase y otro que no) y después, comparando los casos elegidos, hemos combinado para minimizar las pruebas. 
Por la naturaleza del sistema, la mayoría de ocasiones donde se dan fallos, dan aciertos en otras condiciones del programa, por lo que no habría errores como tal, si no que representan un resultado diferente. 
En las siguientes capturas, se puede ver el proceso seguido para llegar a los casos de prueba finales:

_Valores de prueba_

![image](https://user-images.githubusercontent.com/92088673/208875605-fa616e2c-d41a-487a-b319-6b372860830a.png)

_Tablas de verdad de cada condición a comprobar_

![image](https://user-images.githubusercontent.com/92088673/208875651-a14731f4-7359-414b-b5ef-fecf397f4277.png)
![image](https://user-images.githubusercontent.com/92088673/208875718-8e1f4576-8e5c-487f-ba0a-0273d2fb9718.png)

_Casos de prueba (antes y después de la combinación)_

![image](https://user-images.githubusercontent.com/92088673/208875809-07172726-5bbe-4c19-a942-fb913c955b51.png)

# Soluciones para pasar los tests
En nuestro caso, en la primera ejecución ya se pasaron todos los tests, por lo que no han hecho falta soluciones en el código para poder pasar los tests. Fuera de eso, sí que es verdad que se hicieron revisiones, ya que en un primer lugar no sabíamos si se comprobaban todas las condiciones, al eliminar dos casos de prueba por estar repetidos. Como decíamos antes, por la naturaleza del programa, pese que a que se pudiesen eliminar casos por estar repetidos, estos pueden ser soluciones de otras condiciones, por lo que revisamos este factor. Tras la revisión, obtenemos una cobertura del proyecto del 85%. 

# Informe Surefire

Los resultados generados con Surefire son los siguientes:

![image](https://user-images.githubusercontent.com/92088673/208873012-853231ef-8872-4920-97f8-ab48f703354a.png)
![image](https://user-images.githubusercontent.com/92088673/208873076-acaaf977-40ff-4049-8a65-88fe5d2af49a.png)

# Informe Jacoco

Los resultados generados con Jacoco son los siguientes:

_Informes de cobertura_
![image](https://user-images.githubusercontent.com/92088673/208873218-e99f8430-2110-40a3-a559-5d005eec14aa.png)
![image](https://user-images.githubusercontent.com/92088673/208873256-024d920a-32a1-42cc-b72f-3e70e8b2a603.png)

_Informe de la clase AsignarCuenta_
![image](https://user-images.githubusercontent.com/92088673/208873307-ecae551c-b9a8-4db4-b356-16578e8d5018.png)
![image](https://user-images.githubusercontent.com/92088673/208873395-31e80127-6f62-4f20-866c-e85ffa22335d.png)

_Informe de la clase Cliente_
![image](https://user-images.githubusercontent.com/92088673/208873345-c2c568fa-5411-4fd2-b228-8ce3cf770447.png)
![image](https://user-images.githubusercontent.com/92088673/208873485-60476ef1-524b-49b7-83a6-3b1244400c03.png)

