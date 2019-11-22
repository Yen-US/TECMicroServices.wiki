# Descripción de las estructuras de datos desarrolladas



## Heap Tree

![rotacion](https://user-images.githubusercontent.com/18080793/68724455-27826b00-0581-11ea-8459-48170ec88e7d.jpg)

**Descripción:** Es una estructura de datos del tipo árbol con información perteneciente a un conjunto ordenado. Los montículos máximos tienen la característica de que cada nodo padre tiene un valor mayor que el de cualquiera de sus nodos hijos, mientras que en los montículos mínimos, el valor del nodo padre es siempre menor al de sus nodos hijos.Puede considerarse como un árbol binario con ciertas restricciones, aunque con muchas ventajas. Un heap es un árbol binario casi completo. Se considera casi completo ya que está lleno en todos sus niveles excepto quizá el último que se va completando de izquierda a derecha. Otra diferencia es que un heap cada nodo tiene un valor menor igual (o mayor igual)que el valor asociado a cada uno de sus hijos, lo que se conoce como condición heap.

**Implementación:** Para implementar la compresión de la Metadata mediante el algoritmo de huffman, fue necesario implementar un árbol binario con los nodos explicados anteriormente. Este no se comporta como los árboles binarios en los que los hijos izquierdos son menores que los derechos, sino que busca comportarse como un árbol Heap.


![tree](https://user-images.githubusercontent.com/18080793/69392162-b9cdf180-0c9a-11ea-8893-7234e5c90555.jpg)
