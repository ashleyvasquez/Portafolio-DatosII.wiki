# 13/8/19
## El profe explica el tema de punteros y realizamos apuntes sobre este.
* El programador manipula la memoria.
* Apunta a un espacio de memoria donde está guardado el valor.
* Es un tipo de dato especial.
* El espacio de un puntero es siempre el de un integer.
* Se especifica el tipo de dato para saber el espacio al que se va a apuntar.
* _&_ : Asignar el valor a un puntero.
* _*_ : Obtener el valor de un puntero.
* Es importante inicializar siempre los punteros.
* Dereferenciar un puntero: Obtener el valor al que apunta.

## Realizamos una actividad en parejas para comentar que imprime el siguiente código:

`int data = 55;
int* dataPtr = &data;
printf(data);
printf(dataPtr);
printf(*dataPtr)`

* Imprimió lo siguiente:
1. 55
2. Dirección 
3. 55

##  El profesor explicar el tema Sharing en punteros, tomamos apuntes sobre este.
* Cuando más de un puntero apunta a la misma data.
* Puede ser Shallow Copy o Deep Copy.

**Shallow Copy:**
El segundo puntero copia la dirección a la que apunta el primer puntero, por lo que los dos apuntan al mismo espacio de memoria.

**Deep Copy:**
El segundo puntero copia la data a la que apuntaba el primer puntero, puede ser Memcpy o Strcpy.


