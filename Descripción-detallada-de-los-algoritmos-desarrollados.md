**Backtracking**

Para implementar este algoritmo se utilizó una matriz que representa el grid de la interfaz gráfica, la cual es una matriz 12x10 y otra matriz auxiliar binaria de igual dimensión para brindar la solución, en la cual un 0 en x posición significa que hay un obstáculo y un 1 significa que la posición está disponible.Se creó una lista en la cual se agregaron las posiciones de la matriz como coordenadas (x,y) que fueron calculadas y que son válidas para que el estudiante las atraviese; este cálculo se realiza definiendo en primera instancia cuál es la posición de inicio del estudiante y cuál es la posición a la que quiere llegar, de esta forma se va sumando o restando una unidad en las coordenadas (x,y) hasta que se cumpla la condición de que el estudiante se encuentre en la posición matriz[x][y] final. Por lo tanto, esta lista es el camino que el estudiante va a seguir a la hora de atravesar la zona de validación.

**Evaluación**

Para lograr que los cursos evaluaran a los estudiantes, se trazó una línea desde la ubicación del curso hasta la ubicación del estudiante para que así la evaluación siguiera el trayecto de esta línea y pudiera impactar al estudiante.

**Algoritmo Genético**

En el algoritmo genético se utilizaron vectores de bits para definir los genes de los individuos y se definió el fitness en relación a la vida de cada tipo de estudiante. Al seleccionar a los mejores individuos se realiza el cruce obteniendo la mitad de la cadena de bits de un padre y madre y se genera el gen del nuevo individuo. Se establece una probabilidad de mutación de un 5% y una probabilidad de inversión del 1%.


**A Star**

El algoritmo A Star utiliza también la matriz del grid al igual que en el Backtracking. Aquí el estudiante tiene movimiento en forma diagonal; se hace el cálculo de F, G Y H utilizando la matriz del grid.

