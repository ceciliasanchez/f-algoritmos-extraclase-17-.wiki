# UNIVERSIDAD TÉCNICA PARTICULAR DE LOJA
***
## _**Tema:** _Recursividad en Java__

***

Recursiva se denomina a la función que se llama a sí misma.

* La Recursividad es útil cuando la solución de un problema se puede expresar en términos de resolución de un problema de la misma naturaleza, aunque de menor complejidad.

* Lo que tenemos que conocer es la solución no recursiva para algún caso sencillo; denominado caso base y hacer que la división de nuestro problema acabe recurriendo a los casos base que hayamos definido.

* Como en las demostraciones por inducción, podemos considerar que tenemos resuelto el problema más simple para resolver el problema más complejo; sin tener que definir la secuencia exacta de pasos necesarios para resolver el problema.

* La recursión permite programar algoritmos aparentemente complicados con un código simple y claro, ahorrando trabajo al programador. A simple vista parece la solución perfecta para muchos problemas, pero hay que tener en cuenta que en ocasiones ralentizará el programa en exceso.  


Ejemplo:

***
La función factorial en forma recursiva:
***
![R1](https://scontent.floh1-1.fna.fbcdn.net/v/t34.0-12/26857249_1119639511506358_1227856615_n.png?oh=06f4cb8993284f77e545c0d8ba1cbce3&oe=5A5F5F63)
***

Ahora la misma función pero de forma iterativa:
***
![R2](https://scontent-ams3-1.xx.fbcdn.net/v/t34.0-12/26913632_1119643578172618_1542577253_n.png?_nc_ad=z-m&_nc_cid=0&oh=b4bd84241cfbdbe593c7b1441a3eefe1&oe=5A5F4BD3)
***

Bueno como se puede apreciar, la función iterativa sólo recorre un bucle while, mientras que la recursiva invoca un método nuevo hasta que número vale 1; esto requiere un trabajo considerablemente mayor por parte de la máquina.

## _**Recursividad vs Iteración**_
Se debe considerar los siguientes aspectos al decidir cómo implementar la solución a un problema de forma iterativao de forma resursiva:

* ### Carga Computacional
Tiempo de CPU y llamadas de memoria; asociada a llamadas recursivas.

* ### La Redundancia
Algunas soluciones recursivas resuelven el mismo problema en repetidas ocasiones.

* ### La Complejidad de la solución
En ocasiones, la solución iterativa es muy difícil de encontrar.





