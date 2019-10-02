# 1/10/19
## Estructuras de Almacenamiento Interno 
* Se clasifican en primarios o secundarios

_Discos duros:_ almacenan información en platos rígidos que rotan rápidamente y que tienen superficies magnéticas, tienen una unidad sellada que contiene cierta cantidad de platos acomodados como si fueran una pila con cabezas de escritura y lectura electromagnética y debajo de cada plato, los discos duros son de acceso directo, que quiere decir que tarda la misma cantidad de tiempo accediendo a cualquiera de los campos de almacenamiento.

_Platos:_ Están montados en un eje fijo y permite crear diferentes superficies de lectura y escritura, están hechos de aluminio o un sustrato de vidrio y cubierto de una capa de óxido férrico, cada plato tiene pistas y las más externa se llama cero, cada pista puede almacenar miles de bytes, las pistas estaban en los dos lados del plato, las pistas se dividen en sectores que son las unidades básicas de almacenamiento en los platos y puede almacenar mas de 512 bytes.

_Cluster:_ Grupo de sectores hacia abajo.

_Gaps:_ Espacios entre los sectores para mantener una estructura de control para encontrar errores, corregirlos y para delimitar los sectores.

_Cabezas de lectura y escritura:_ Son una interfaz entre superficies magnéticas donde se almacena la información, además convierte bits en pulsos magnéticos.

_Cilindro X:_ Pistas X de todos los platos.



