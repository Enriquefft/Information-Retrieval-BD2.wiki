## Introduction

<div style="text-align: justify">
Multidimensional indexing is the process of indexing data of multiple dimensions. Different techniques can be used to extract information from the data and transform it into a form that can be indexed. Some high dimensional indexing structures are the R-Tree which can is used to index spatial data and the Inverted Index which is used to index text data.
</div>

## Curse of Dimensionality

<div style="text-align: justify">
The curse of dimensionality is a phenomenon that occurs when the data is of high dimensionality. The data becomes sparse and the distance between the data points increases up to a point where the data becomes uniformly distributed. Hence, the data becomes difficult to index and retrieve. The curse of dimensionality is a problem in high dimensional indexing techniques such as the R-Tree.

An effective way to mitigate this problem is to use dimensionality reduction techniques to reduce the dimensions of the data while trying to preserve the information. Some techniques are Principal Component Analysis (PCA), Singular Value Decomposition (SVD), etc.
</div>

## KNN Search


El algoritmo de `KNN` calcula los `k` objetos más cercanos a un `target`. Esto se consigue de la siguiente forma:

1. Calculamos la distancia entre el `target` y todos los puntos de la colección.

2. Ordenamos en base a la distancia, todos los puntos en orden no decreciente.

3. Recuperamos los `k` primeros objetos.

Con este primer algoritmo, conseguimos una complejidad de `O(n*d + n*logn + k)` donde `n` es el número de objetos de la colección, `d` es el costo del calculo de la distancia y `k` es número de vecinos más cercanos.

Luego, para este proyecto aplicamos una mejora a este algoritmo de la siguiente forma:

1. Creamos un max-heap de tamaño `k` que compare los objetos en base a la distancia.

2. Para cada objeto en la colección.
    
    2.1 Calculamos la distancia entre el `target` y el objeto

    2.2 Si nuestro el tamaño del `heap` es menor a k, insertar el objeto al heap. Caso contrario, insertar solo si el la distancia del `top` del `heap` es mayor a la del objeto a insertar.

3. Retornar los `k` elementos del `heap`.

Con este segundo algoritmo conseguimos una complejidad de `O(n*(d+logk) + k*logk)`

## Range Search

El algoritmo de `Range Search` calcula los objetos dentro de un radio `r` hacia un objeto `target`. Este funciona de la siguiente forma:

1. Para cada objeto de la colección, calcular la distancia desde el `target` hacia un objeto.

2. Verificar si la distancia es menor al radio `r` y guardarmos el objeto en un `array`.

3. Retornar el `array` de objetos.

Con este algoritmo conseguimos una complejidad de `O(n*d)`. Si se desea ordenar el resultado, la complejidad sería `O(n*d + k*logk)`.

## GiST

## Description

<div style="text-align: justify">
GiST, acronym for Generalized Search Tree, is a PostgreSQL Index that acts as a template for building indexing methods. The GiST index supports R-Tree indexing by storing data of multiple dimensions up to a 100 of these.
</div>

## Faiss

| N nearest neighbor |                 |        |
| ------------------- | ----------------------------- | ----------------         |
| 1000                |        ms                         |        ms           |
| 2000                |        ms                        |        ms           |
| 4000                |        ms                         |        ms           |
| 8000                |        ms                        |        ms           |
| 16000               |        ms                        |        ms           |