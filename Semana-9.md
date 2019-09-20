# 17/9/19
* Continuamos viendo el tema de patrones de diseño.
## Patrones de diseño.
### Behavioral Patterns
**Observer**

Ejemplo del libro en la biblioteca.

_Aplica:_
1. Cuando una abstracción tiene dos ejemplos.
2. Muchos dependen de uno.
3. Necesita notificar a los otros pero no saben cuántos son ni los otros saben cuántos otros son.
4. Cuando un objeto debe notificar otros sin saber cuando me están referenciando
_Consecuencias:_
*Desacoplar: Eliminar una dependencia

**Cadena de responsabilidad:**

_Propósito:_

Evita el acoplamiento entre el que envía y el que recibe.
Ejemplo Call Center

_Aplica:_

1. Un request puede ser atendido por varios
2. Cuando no se especifica el receptor

_Consecuencias:_
1. Elimina el acoplamiento.
2. Permite distribuir responsabilidad entre los objetos.
3. Existe la posibilidad de que una solicitud no sea atendida.

### ¿Cómo seleccionar un patrón de diseño?
¿Hay flexibilidad?
¿Hay acoplamiento?


## Calidad en el software

* QA, QC y Testing
* QA y QC son los dos importantes. 

### Quality Assurance

Actividades diseñadas para asegurar que el **proceso** de desarrollo o de mantenimiento es adecuado y tiene como objetivo garantizar que se cumplan los objetivos del sistema.

### Quality Control

Conjunto de actividades diseñadas para evaluar el **producto** que se está diseñando.
->Auditorías

### Testing

Una de las actividades de QA

* Estándares de calidad
* Requerimientos funcionales: Qué debe hacer el sistema
* No funcionales: Cómo debe hacerlo

**ISO/IEC 9126-1 Software Quality**

Define atributos internos y externos

Funcionalidad, confiabilidad, usabilidad, eficiencia, manteneabilidad y portabilidad.

Internos: son relacionados con la estructura y atributos estáticos.

Externos: Cómo el sistema debe comportarse ante ciertas circunstancias.


# 19/9/19

## Algoritmos genéticos

* John Henry Holland, proceso biológicos de evolución
* Basado en conceptos como Selección Natural, Herencia Hereditaria, y Mutaciones.
* Heuristico
* Utiliza el factor de las búsquedas random para optimizar problemas, no es totalmente random
* Random + Análisis histórico genético
* Simula el proceso de selección natural

Que tiene que estar definido?

* Representación genética para el dominio de la solución
* Función de fitness para evaluar el dominio de solución

Conceptos importantes:

* Células(cadena de ADN)
* Cromosoma: Conjunto de genes (bloques de ADN)
* Genotipo: Conjunto de genes responsables de una característica especial.
* Mutación: Errores durante la reproducción.
* Fitness: Qué tanto se puede reproducir un individuo antes de morir.

¿Cómo funciona?

* Inicia con una población random
* En cada generación se calcula el fitness a cada individuo 
* De cada generación se seleccionan los mejores individuos para que se reproduzcan entre ellos.
* Algunos individuos son descartados de la nueva población y solo quedan los de la nueva generación.

¿Cuando se detiene?
 
* Poniendo un máximo de generaciones.
* Cuando no se ven cambios genéticos en las nuevas generaciones.
* Cuando el objetivo es llegar a un tipo de individuo en específico (Puede pasar que nunca se encuentre).

Mas definiciones
* Individuo: Una posible solución.
* Población: Un grupo con todos los individuos.
* Search Space: Todas las posibles soluciones que se pueden evaluar en un problema.(Solo algunas soluciones son las correctas).
* Cromosoma: Huella.
* Rasgo: Aspecto de un individuo.
* Genoma: Colección de cromosomas por un individuo.

Representación de las soluciones

* Representación de una solución en arreglos de bits.


Vectores de bits: 

* Arreglas que guardan bits(No desperdicia espacio).
* Para compresion y encriptación

Fitness Function

* Nos permite definir cuales soluciones tienen más posibilidad de sobrevivir o de reproducirse
* Ejemplo del algoritmo de la mochila: 

**Importante:**

Flujo: Población inicial-> Fitness -> Cruzar -> Mutación/Inversión a algunos -> Los nuevos se introducen en la solución.

Población inicial: Totalmente random, la población puede crecer o mantenerse, se pueden definir sectores donde se va a busca la solución.

Selección: Los individuos son seleccionados a partir de su valor fitness

Reproducción: Se hace mediante el crucec, la mutación y la inversion, para cada nueva solución se selecciona un par de padres.

Mutación: Bit random y le agregamos un 1, baja probabilidad. 

Inversión: Se selecciona una cadena de bits y se le saca complemento.




 




