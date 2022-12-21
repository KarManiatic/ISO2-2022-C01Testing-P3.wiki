# Estado inicial del sistema 

En las siguientes imágenes podemos observar el estado inicial del sistema a través de los informes generados por PMD y Findbugs.

_Informe PMD_

![image](https://user-images.githubusercontent.com/92088673/208961536-abe6a0b6-f854-4556-9823-0924aab42827.png)
![image](https://user-images.githubusercontent.com/92088673/208961607-7d8c03f9-ea22-495c-8ca1-14711065e5fe.png)

_Informe Findbugs_

![image](https://user-images.githubusercontent.com/92088673/208961675-6615b6e5-883a-4a39-a326-3b899366a745.png)

# Estado del sistema tras el mantenimiento

En las siguientes imágenes podemos observar el estado tras el mantenimiento del sistema a través de los informes generados por PMD y Findbugs. 

_Informe PMD_

![image](https://user-images.githubusercontent.com/92088673/208961374-95d72a68-fc97-45f1-8b03-cbce30d6fe40.png)

_Informe Findbugs_

![image](https://user-images.githubusercontent.com/92088673/208961415-8441edf4-d6d4-40fe-a301-9dd748590d91.png)

# Comparativa final de estados
 
Observando los informes presentados anteriormente, podemos observar las siguientes mejoras:

- Los errores detectados en un estado inicial con PMD, correspondientes a las tareas T1, T2 y T3, han sido solucionados, como se puede apreciar en la comparativa. Sí es verdad que aparecen nuevos errores, pero se descartan de solucionar por ir en contra de la lógica del programa. 

- Los bugs encontrados con Findbugs, un total de 3, son eliminados por completo en la T3, al establecer dichas variables como final. Por ello, pasamos de tener tres bugs maliciosos de prioridad media a eliminarlos por completo, factor que incrementa la estabilidad del programa y, por tanto, su calidad. 

- La cobertura aumenta un 1,86%, pasando de 85% en un estado inicial a un 86,6% en un estado mejorado.

- Aumenta la legibilidad del programa por cambios como los realizados en las tareas 1 y 2, que hacen un código más limpio y trazable para futuros mantenimientos.

En resumen, tras los cambios, el sistema se vuelve más robusto por cambios de seguridad; más legible, por cambios de limpieza y de mejor calidad, por los dos factores anteriores.

