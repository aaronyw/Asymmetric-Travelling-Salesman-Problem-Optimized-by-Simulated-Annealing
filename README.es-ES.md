

# Problema del Viajante Asimétrico Optimizado por Recocido Simulado
**Una implementación en Python del algoritmo de recocido simulado para optimizar el ATSP (Problema del Viajante Asimétrico)**

El TSP asimétrico es un tipo de TSP que se define sobre un grafo dirigido, lo que significa que las rutas pueden no existir en ambas direcciones entre nodos o que las distancias pueden ser diferentes. Basado en el recocido simulado, este algoritmo utiliza una función específica de generación de candidatos vecinos diseñada para el ATSP y es capaz de producir un resultado muy bueno en un tiempo razonable.

---
### Preparación de datos
Existen 2 tipos de formatos de datos aceptados:

1. matriz de distancias completa como en TSPLIB - 
[consulte aquí para obtener más detalles sobre TSPLIB](http://elib.zib.de/pub/mp-testdata/tsp/tsplib/tsplib.html)

Tenga en cuenta que solo se aceptan archivos TSPLIB95 de tipo ATSP. Consulte el archivo de ejemplo: ft53.atsp

2. como un array que contiene toda la información de las aristas:

si hay n nodos y m aristas en el grafo ATSP, este array tendrá una longitud de 1 + m*3 comenzando con n, como se muestra aquí **_[n, U1, V1, W1, U2, V2, W2, ..., Um, Vm, Wm]_**, lo cual representa:

```
total nodes number n
edge 1 is from U1 to V1 weighted W1
edge 2 is from U2 to V2 weighted W2
...
edge m is from Um to Vm weighted Wm
```

Consulte el archivo de ejemplo: case_101.txt

---
### Ejemplos de pruebas

1. Ejemplo de entrada TSPLIB:

```
python tsplib_input.py ft53.atsp
```

Consulte ATSP_sol_ft53.txt para ver los mejores resultados obtenidos hasta ahora. Según [TSPLIB](http://elib.zib.de/pub/mp-testdata/tsp/tsplib/sop-sol.html), esta es la mejor solución conocida.

Curva de aprendizaje gráfica (un punto rojo representa una temperatura):
![ft53](http://i.imgur.com/nLlVhPX.png)

Tenga en cuenta que, dado que el recocido simulado es un algoritmo aleatorio, cada ejecución puede tener un resultado diferente y no se garantiza encontrar la mejor solución conocida. La versión multihilo normalmente puede encontrar una solución mejor:

```
python tsplib_multiprocess.py ft53.atsp
```

2. Ejemplo de entrada por array:

```
python array_input.py case_101.txt
```

La mejor solución (4546, actualizada el 12 de marzo de 2021, como se muestra en ATSP_sol_101.txt) que obtuve proviene de la versión multihilo: 0 4 6 92 93 5 38 70 2 1 42 43 3 79 94 14 82 75 76 37 7 35 49 95 88 54 50 32 13 31 8 40 39 15 57 17 55 77 78 62 59 65 22 48 29 100 9 74 44 28 23 47 63 96 87 89 98 51 86 97 36 12 33 21 20 34 90 46 10 27 11 81 16 41 24 18 80 56 25 61 19 67 73 72 85 60 58 30 71 64 68 69 52 26 99 91 84 83 45 53 66 0

Pruébalo tú mismo:

```
python array_multiprocess.py case_101.txt
```

---
## Ajuste de los parámetros

Consulte los comentarios en atsp.py para conocer los detalles de cada parámetro.

Tenga en cuenta que el parámetro regularization_bound (especialmente el límite inferior) tiene un impacto muy grande en el comportamiento del algoritmo. Cada conjunto de datos puede requerir una configuración diferente para este parámetro y se recomienda encarecidamente establecer learning_plot=True para ver el gráfico y ajustar el límite inferior.

Este es un ejemplo en el que el límite inferior está establecido demasiado bajo, por lo que cada temperatura parece aleatoria sin descender:
![Ramdom](http://i.imgur.com/VNP3V3T.png)
