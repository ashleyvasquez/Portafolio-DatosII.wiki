# 6/8/19
## El profesor nos explica el tema de Gestión de de Memoria, realizamos apuntes sobre este.
### Memory Layout
»Buscar la imagen
### Stack:
* Es una pila LIFO.
* Cada frame es una llamada de una función.
* Contiene:
    1. Espacio para variables dentro del método.
    2. Línea de retorno.
    3. Argumentos o parámetros del método.
* Interactúa indirectamente con el programador.






### Heap:
* Interactúa directamente con el programador.
* Asigna, re dimensiona y libera memoria.
* API para comunicarse con el heap:
    1. Malloc: Reserva memoria.
    2. Calloc: Reserva memoria.
    3. Realloc: Reasigna tamaño.
    4. Free: Libera memoria.

### Diferencias entre Heap y Stack:
**Heap:**                                        
* Largos bloques de memoria                   
* Estructuras grandes                      
* Variables globales                           
* Estructuras que crecen dinámicamente (Listas)

**Stack:**
* Variables pequeñas
* Variables que no crecen
* Variables locales

 