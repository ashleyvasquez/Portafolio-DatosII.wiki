# 10/9/19

* Vemos y comentamos ejemplos sobre Profesional vs Empírico
## POO
Paradigma orientado a objetos

### Herencia: 
Transmite atributos de una clase padre a una clase hija, incluye toda la operación de los datos del padre
### Clase abstracta:
Define una interfaz común para las subclases, no tiene instancia, métodos que no están definidos(no esta el detalle) se llaman métodos abstractos.
### Override: 
Capacidad de heredar de una clase padre y reescribir el comportamiento.
### Overload: 
Dos métodos con el mismo nombre pero con argumentos diferentes, ya sea en cantidad o tipo.
### Polimorfismo: 
Tratar objetos diferentes como iguales cuando son creados a partir de una misma clase padre. Dynamic Binding sustituir objetos que tienen interfaces iguales 
### Acoplamiento: 
Dependencia entre dos módulos o clases de un sistema.(Baja)
### Cohesión: 
Dependencia entre los componentes de una misma clase.(Alta)

# UML
Lenguaje estándar para escribir software
Está muy relacionado con POO 

* Realizamos la Actividad #1 del portafolio.

# 12/9/19
_¿Por qué es necesario modelar?_
Para mitigar riesgos
## Tipos de modelos UML
* Modelo funcional
* Modelos de Objetos
* Modelo Dinámico

## Modelo Funcional
* Diagrama de casos de uso. 
## Modelo de objetos:
* Diagrama de clases
* Diagrama de componentes
* Deployment diagram
## Modelo dinámico
* Diagrama de secuencia

# Patrones de diseño
Solución reutilizable general a un problema común en un contexto específico.
* Regularidad discernible
* Reutilizar soluciones que hayan servido en el pasado
* Una forma de resolver el problema
* Conocido a nivel mundial
* Cada patrón tiene nombre, problema, solución y consecuencias.
* Tienen propósito y alcance
## Creacional
Encapsula el conocimiento de clases concretas y oculta como se crean las instancias.
### Builder
 Crea las partes por separado.
## Estructural
Composición entre objetos y clases
### Facade
Interfaz unificada de un conjunto de interfaces complejas
### Adapter
Dos clases u objetos incompatibles puedan trabajar juntos.