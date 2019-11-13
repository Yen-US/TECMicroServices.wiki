# Descripción de los algoritmos desarrollados

**Algortimo de Huffman**

El algoritmo de Huffman se usa para la compresión o encriptación de datos mediante el estudio de la frecuencia de aparición de caracteres. Fue desarrollado por el norteamericano David Albert Huffman en 1952 mientras hacía el doctorado en el MIT.  El algoritmo funciona a partir de un conjunto dado de símbolos con sus respectivos pesos. Los pesos son la frecuencia de aparición en una cadena. La salida del algoritmo es el mismo conjunto de símbolos de entrada codificado mediante un código binario con un tamaño menor. 

**Implementación: **

**Conteo de caracteres:** Para el conteo de caracteres del texto a comprimir se crea un hash donde el key es el carácter y almacena (value) la frecuencia con la que aparece. Si el carácter se repite se le suma 1 a la frecuencia. Luego, se ordenan los caracteres de menor a meyor frecuencia.

FALTA IMAGEN

**Crear el árbol:** Primero se crea un nodo hoja para cada carácter y se añaden a una lista ordenada de menor a mayor frecuencia. Luego se entra a un while que trabajará siempre y cuando la lista tenga un tamaño mayor a uno, donde se toman los dos nodos con menor frecuencia (rigth y left), luego se crea un nuevo nodo que tiene por hijos los nodos tomados y la frecuencia será la suma de la frecuencia de los hijos. Por último, se ordena la lista y se repite el ciclo nuevamente.

**Creación de la tabla:** Primero, se pasa el nodo padre a la función recursiva encode(Node node,Str code,Map huffTable) que recorre el árbol para generar el código asociado a cada carácter. Donde para los nodos derechos se colocan 1's y para los izquierdos 0's. Cuando llegan a un nodo hoja, se agregan el caracter y el código al map.

**Codificación del texto:** Teniendo lista la tabla, se itera el texto a comprimir y se sustituye cada caracter por el código asociado en la tabla. Al final se guarda el texto comprimido en un archivo .txt junto con la tabla de equivalencias, que va al inicio del documento

**Decodificación del texto**: Para decodificar el archivo, se toma el archivo y se almacena la tabla en un diccionario, luego se recorre el texto comprimido buscando los códigos y sustituyéndolos por el caracter que representan

![huff](https://user-images.githubusercontent.com/18080793/68723925-b2626600-057f-11ea-80c4-4cb5926e1340.gif)
