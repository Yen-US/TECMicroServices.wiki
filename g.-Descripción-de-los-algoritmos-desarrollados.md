# Descripción de los algoritmos desarrollados

## Algortimo de Huffman
![huff](https://user-images.githubusercontent.com/18080793/68723925-b2626600-057f-11ea-80c4-4cb5926e1340.gif)

El algoritmo de Huffman se usa para la compresión o encriptación de datos mediante el estudio de la frecuencia de aparición de caracteres. Fue desarrollado por el norteamericano David Albert Huffman en 1952 mientras hacía el doctorado en el MIT.  El algoritmo funciona a partir de un conjunto dado de símbolos con sus respectivos pesos. Los pesos son la frecuencia de aparición en una cadena. La salida del algoritmo es el mismo conjunto de símbolos de entrada codificado mediante un código binario con un tamaño menor. 

**Implementación**

**Conteo de caracteres:** Para el conteo de caracteres del texto a comprimir se crea un hash donde el key es el carácter y almacena (value) la frecuencia con la que aparece. Si el carácter se repite se le suma 1 a la frecuencia. Luego, se ordenan los caracteres de menor a meyor frecuencia.

**Crear el árbol:** Primero se crea un nodo hoja para cada carácter y se añaden a una lista ordenada de menor a mayor frecuencia. Luego se entra a un while que trabajará siempre y cuando la lista tenga un tamaño mayor a uno, donde se toman los dos nodos con menor frecuencia (rigth y left), luego se crea un nuevo nodo que tiene por hijos los nodos tomados y la frecuencia será la suma de la frecuencia de los hijos. Por último, se ordena la lista y se repite el ciclo nuevamente.

![h_1](https://user-images.githubusercontent.com/18080793/69392151-b175b680-0c9a-11ea-92ff-e6b684df7530.jpg)

**Creación de la tabla:** Primero, se pasa el nodo padre a la función recursiva encode(Node node,Str code,Map huffTable) que recorre el árbol para generar el código asociado a cada carácter. Donde para los nodos derechos se colocan 1's y para los izquierdos 0's. Cuando llegan a un nodo hoja, se agregan el caracter y el código al map.

![h_2](https://user-images.githubusercontent.com/18080793/69392153-b33f7a00-0c9a-11ea-8395-2d40ae76d18a.jpg)

**Codificación del texto:** Teniendo lista la tabla, se itera el texto a comprimir y se sustituye cada caracter por el código asociado en la tabla. Al final se guarda el texto comprimido en un archivo .txt junto con la tabla de equivalencias, que va al inicio del documento

![h_4](https://user-images.githubusercontent.com/18080793/69392159-b76b9780-0c9a-11ea-89b2-898507998773.jpg)

**Decodificación del texto**: Para decodificar el archivo, se toma el archivo y se almacena la tabla en un diccionario, luego se recorre el texto comprimido buscando los códigos y sustituyéndolos por el caracter que representan

![h_3](https://user-images.githubusercontent.com/18080793/69392157-b5093d80-0c9a-11ea-94d2-7a0cf68f04aa.jpg)


