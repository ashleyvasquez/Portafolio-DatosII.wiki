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












 