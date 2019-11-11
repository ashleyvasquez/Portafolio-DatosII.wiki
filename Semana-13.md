# 15/10/19

## File System
User Abstraction <=OS=> Hardware

`¿Que es?` Abstracción de la información que está almacenada en el disco.

* Los files son unidades lógicas creadas por procesos.
* Un disco tiene muchos archivos.
* La información de los archivos debe de ser persistente.
* La parte del sistema operativo que permite interactuar con los archivos es el **File System**.
* Tipos: Ext2, Ext3(Linux), NTFS(Window), FAT, FAT32(DOS, Window), CDFS(CD Rom).
* Requerimentos: Persistencia, Rapidez, Tamaño, Opción de compartir, protección, fácil de usar, acceso aleatorio.
### Terminología: 
Disco: Almacenaje permanente
Sector: La unidad más pequeña de un disco o FS.
Volumen:Nombre de un conjunto de bloques.
Superbloque: Donde el FS almacena la información crítica.

### Files 
Es una abstracción que provee una forma de almacenar información en un discco de manera que se pueda leer cuando sea necesario.

### File Structure

* Byte se secuencia
* Records de tamaño fijo
* Árbol de record

### File Types
* Regular files: cotiene información del usuario
* Directorios: Archivos especiales para darle seguimiento o saber donde se encuentran los archivos.
* Archivos de caracteres especiales: Relacionado a I/O
* Binary files: Permiten ejecutar programas

### File Access
**Acceso secuencial:**
* En los primeros sistemas operativos.
* Permite leer bytes o records en cualquier orden.

### File System Implementation
**Layout de un file System**

* Master Boot Record

**Files**

* Localización continua
Problema: Fragmentación

* Lista enlazada
Problema: No hay acceso random

* I -Nodes (index-nodes):Asociar cada archivo a una estructura de datos que lista los atributos

# 17/10/19
## Algoritmos de compresión 
* La compresión es útil porque reduce el uso de almacenamiento y optimiza el tiempo de referencia.

### Sin perdida
 Elimina datos redundantes, reducen los bits, la data original puede ser reconstruida a partir de la data comprimida.
* Huffman Code: Asigna códigos binarios lo más corto posibles a los caracteres que se presentan más frecuente en la data, loa que se presentan menos se le asignan códigos binarios más largos, el primer paso es obtener estadísticas de simbolos y esos se organizan en una lista de acuerdo a la probabilidad de que aparezcan en el documento, además construye un árbol.
Se ordenan en una lista de primero los que tengan menos probabilidad de aparecer.
Se toman los dos que tiene menos probabilidad, se suman y se asocian a un nodo con el nombre N1  

### Con perdida
 Reducen bits y cuando se descomprime no se obtiene el original. Lo que se utilizan son métodos que permite aproximaciones no exactas del contenido original embargo con técnicas bien diseñadas reducían la degradación del producto final. Utilizada en compresión de datos de multimedia.





