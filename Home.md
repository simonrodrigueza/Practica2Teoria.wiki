Este programa recibe gramáticas y verifica que tipo si es S, Q o LL(1).

Tenga en cuenta que:

Gramáticas S son las gramáticas cuyas producciones son de la forma:
N->T α 
   
Gramáticas Q son las gramáticas que además de aceptar producciones de la forma S acepta producción cuyo lado derecho es landa, que para nuestro programa se identificara con el signo **$**.  N->$.

Gramáticas LL(1) son las gramáticas que además de aceptar producciones de la forma S y Q acepta producción de la forma:
N-> β.

Se debe cumplir, que los conjuntos de selección para las producciones que tienen igual lado izquierdo, sean disyuntos.

###  **Siendo:**

**N:** Un no terminal.
**T:** terminal.
**α  :** (N+T)*.
**β:** Hilera de terminales y no terminales que comienza con un no terminal.

## Para tener en cuenta:
En nuestro programa.
* Lambda equivale a $.
* Fin de secuencia es ~.
* ▼ el símbolo de pila vacía lo remplazamos por la palabra vacía.




