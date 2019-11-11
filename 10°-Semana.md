# 24/09/19
## Técnicas de diseño de algoritmos:
* Divide y vencerás
* Backtracking
* Dynamic programming
* Greedy algorithms
* Genetic algorithms

### Divide y vencerás

Dividir los problemas a subproblemas para solucionar de menos a más, llegar a un caso base para que a partir de la combinación de estas soluciones van a ayudar a resolver los problemas más grandes.

_Características_

1. Debe poder hacerse recursividad.
2. Es bastante eficiente.

_Ejemplos_

1. Binary Search
2. MergeSort

### Backtracking
Permite sistemáticamente probar varias secuencias de decisiones

_Características_
1. Lenguajes como Prolog
2. Se puede ver como un árbol
3. También utiliza la recursividad
4. El espacio del problema consiste en nodos y acciones.

_Ejemplo_
1. Algoritmo de las ocho reinas

# 26/9/19

### Programación dinámica

_Características_

1. Debería poder resolver los subproblemas varias veces por lo que tiene soluciones de casos base reutilizables para varios subproblemas(Top Down) mientras que con divide y vencerás los subproblemas se dividen como casos base únicos, son diferentes entre ellos(Bottom-up).
2. Memorización: Guardar los problemas resuletos para cuando se vuelvan a necesitar.

_Ejemplos_

1. Encontrar la cadena mas larga que sea igual en dos strings
2. Algoritmo de la mochila

### Algoritmos Voraces

Siempre hace la selección que luce mejor en el momento

_Características_

1. Puede o encontrar la mejor respuesta.
2. No son precisos pero son rápidos

_Ejemplo_

1. Algoritmo Dijkstra: Encontrar el camino más corto de un nodo a cualquiera de los otros

_Requisitos_

1. Set de candidatos de cada solucion creada
2. Selection function 
3. Funcion objetiva que asigne un valor a la solucion parcial.

### Algoritmos probabilísticos

Toma una decisión  con un factor random, siempre que tenga un mismo input es probable que tenga resultados diferentes.No son deterministicos.

_Categorías_
* Numéricos: 90% probabilidad de una respuesta correcta
* Las Vegas: Totalmente random, indica si es posible o no encontrar solución al problema.
* Monte Carlo: Tiene alto grado de probabilidad de encontrar la respuesta correcta y mientras más se ejecute aumenta esa probabilidad.




 








