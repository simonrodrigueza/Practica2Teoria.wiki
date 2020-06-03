## **1. Inicialmente mostrará la siguiente pantalla:**

![](https://github.com/simonrodrigueza/Practica2Teoria/blob/master/imagenes/inicial.png)

Inicia disponible para ingresar las producciones de la gramática, lo guiará paso por paso habilitando y deshabilitando botones para que solo ingrese de manera correcta los Terminales y No Terminales.

Lo primero que debe ingresar será el símbolo del lado izquierdo de la producción y luego tendrá la opción de ingresar tantos terminales o no terminales como lo desee, hasta que de click en el botón siguiente producción y de esta forma guarda la producción.

Luego tendrá la opción de terminar gramática o agregar otra producción. 

## **Puntos a tener en cuenta:**

* Los NO TERMINALES a pesar de que deja entrar mayúsculas o minúsculas y de un solo carácter, se guardarán después como mayúsculas. De igual manera con los TERMINALES se convertirán en minúsculas para evitar errores en los algoritmos creados para el manejo de estos. 

* Debe presionar primero el botón de Siguiente Producción para que lo deje terminar el ingreso de la gramática y pasar a la siguiente ventana.

* No permite que la primera producción se defina como landa ($) esto con el fin de evitar que  la gramática este conformada solo por una producción de esa forma.

* Por último, recuerde definir cada uno de los no terminales que agregue al lado derecho, de lo contrario, no será una gramática valida y aparecerá el siguiente mensaje. 

![](https://github.com/simonrodrigueza/Practica2Teoria/blob/master/imagenes/manejoError.png)

### Luego de ingresar toda la gramática, el programa mostrara todos los conjuntos que se realizaron para poder determinar si la gramática es S, Q o LL(1) y tambien dice que tipo de gramática es.


![](https://github.com/simonrodrigueza/Practica2Teoria/blob/master/imagenes/gramaticayconjuntos.png)

![](https://github.com/simonrodrigueza/Practica2Teoria/blob/master/imagenes/conjuntosseleccion.png)

### Cuando muestra todos los conjuntos y determina que gramática es, tendrá la opción de ver el autómata, solo si la gramática es S, Q o LL(1). 

Si esta ejecutando el proyecto desde NetBeans, en la consola podrá ver mucho mejor la tabla. 

![](https://github.com/simonrodrigueza/Practica2Teoria/blob/master/imagenes/tablaautomata.png)

### En el autómata se encuentra el número la instrucción que va ejecutar, dependiente del símbolo en la pila que corresponde a las filas y los símbolos de entrada que corresponden a las columnas, luego despliega la lista de lo que significa cada número. 

![](https://github.com/simonrodrigueza/Practica2Teoria/blob/master/imagenes/instruccionesautomata.png)


### ### Por último, tendrá la opción de ingresar una nueva gramática o cerrar proyecto. 


