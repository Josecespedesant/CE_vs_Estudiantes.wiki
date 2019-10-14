# EN EDICION

## Yo como usuario quiero que el juego genere oleadas de zombies (estudiantes) con distintas clases y categorías para que haya variedad.

* Definir el número de estudiantes por nueva oleada.
* Establecer las imágenes que representaran los distintos estudiantes.
* Concretar los atributos de las distintas categorías de estudiantes.

## Yo como usuario quiero poder colocar cursos en zonas específicas para que los estudiantes se enfrenten a estos cursos e impedir que lleguen a la zona de aprobación para que haya un factor de estrategia.

* Definir el mapa donde se podrán colocar los distintos cursos.
* Establecer la zona de aprobación.

## Yo como usuario quiero que, después de cada oleada, los estudiantes evolucionen haciendo que estos tengan mejores condiciones para enfrentar los cursos con el fin de que el juego sea cada vez más desafiante.

* Definir los atributos a mejorar por parte de los estudiantes al evolucionar.
* Establecer en cuanto mejorarán los atributos de los estudiantes al evolucionar.

## Yo como usuario quiero que haya una zona de validación de un tamaño de 10x10 para poder colocar los cursos de forma estratégica.

* Asignar los distintos espacios de la zona de validación para la colocación de los cursos.
* Definir los colores que distinguirán la zona de validación de la zona de aprobación y la zona de salida de los zombies.

## Yo como usuario quiero que el juego valide que los zombies siempre tengan al menos un camino hasta la zona de aprobación para que el juego pueda terminar.

* Verificar que en la zona de validación siempre haya al menos un camino hacia la zona de aprobación.
* Definir un mensaje por si el jugador trata de bloquear todas las rutas hacia la zona de aprobación.

## Yo como usuario quiero que las oleadas ingresen por la parte de abajo de la zona de validación y que la zona de aprobación este arriba para poder ver de mejor manera las oleadas.

* Definir la zona de ingreso y la zona de aprobación.
* Definir los colores que diferencien las distintas zonas las unas de las otras.

## Yo como usuario quiero que cada curso someta a los estudiantes a un nivel de exigencia diferente para que los estudiantes puedan mejorar.

* Definir los atributos del nivel de exigencia de cada curso.
* Distinguir los cursos con base a su nivel de exigencia.

## Yo como usuario quiero que las mejoras tengan un costo en créditos y que cada mejora sea más cara que el anterior para que sea más difícil avanzar en el juego.

* Definir el criterio con el que el costo de cada mejora aumenta.
* Hacer que cada mejora se represente visualmente en pantalla.

## Yo como usuario quiero que cada curso tenga los atributos: cantidad de créditos, cantidad de horas reales que el estudiante debe dedicar al curso, nivel de exigencia, velocidad de evaluación, alcance de la evaluación, tiempo de regeneración de la evaluación especial, tiempo de recarga de la evaluación para poder diferenciarlos entre ellos.

* Definir la cantidad de créditos de cada curso.
* Establecer la cantidad de horas reales que el estudiante dedicará al curso.
* Asignar el nivel de exigencia del curso.
* Especificar el tiemp ode recarga de la evaluación especial y el tiempo de recarga de la evaluación.

## Yo como usuario quiero que las mejoras modifiquen los atributos de los cursos en un valor definido para que estos aumenten su dificultad mientras avanza el juego.

* Definir los valores en los que los atributos de los cursos mejoran.
* Hacer que los cursos se distingan mediante cómo mejoran los atributos de los mismos.

## Yo como usuario quiero que los cursos evalúen a los estudiantes cuando estén a su alcance para hacerles más difícil llegar a la zona de aprobación.

* Asignar la zona de cada curso para poder evaluar a los estudiantes que pasen cerca de ella.
* Mostrar la evaluación mientras que el curso está evaluando al estudiante.

## Yo como usuario quiero que cada vez que un curso reprueba a un estudiante, considerando la categoría y el tipo de estudiante, devuelva cierta cantidad de créditos al jugador para poder mejorar los cursos.

* Definir la cantidad de créditos que devuelve el estudiante al ser reprobado.
* Mostrar los créditos cuando el estudiante sea reprobado.

## Yo como usuario quiero que cada evaluación que realizan los cursos se represente mediante signos de pregunta que van desde el curso hacia la posición del estudiante para ver por dónde va la evaluación.

* Definir la imagen que representará la evaluación.
* Definir el disparo de las torres hacia los estudiantes si se encuentran en su zona de validación.

## Yo como usuario quiero que los cursos sean representados, visualmente, mediante torres con el fin de poder colocarlos en el mapa.

* Definir las imagenes que representarán los distintos cursos.
* Definir las imagenes de las mejoras de cada curso correspondiente.

## Yo como usuario quiero poder colocar los cursos en cada lugar disponible y poder escoger el tipo de curso que deseo crear para que el juego tenga un factor de estrategia.

* Definir la opción de escoger el lugar para poder colocar el curso mientras este no bloquee todas las rutas hacia la zona de aprobación.
* Definir la opción de poder escoger el tipo de curso a colocar.

## Yo como usuario quiero que cada curso tenga un costo en créditos para poder gastar los que consigo mientras juego.

* Definir el costo en cŕeditos de cada curso.
* Definir la mecánica de poder gastar los créditos que se van consiguiendo.

## Yo como usuario quiero poder destruir cursos para recuperar el 50% de su valor y así, dejando el lugar disponible para un nuevo curso.

* Definir la opción de poder destruir un curso.
* Hacer que al ser destruido un curso se devuelva la mitad de los créditos de su valor.
* Dejar disponible el lugar donde se encontraba el curso destruido.

## Yo como usuario quiero que cada oleada sea una generación que evoluciona conforme pasa el juego para añadir dificultad al juego.

* Definir el algorítmo genético para la mejora de cada generación.
* Mostrar el número de la oleada en pantalla.

## Yo como usuario quiero que cada estudiante tenga como atributos: vida, velocidad, resistencia a los arqueros, resistencia a los magos, resistencia a los artilleros y resistencia a los lanzafuegos para que puedan ir mejorando conforme avance el juego.

* Definir la vida del estudiante.
* Definir la velocidad del estudiante.
* Definir la resistencia a los arqueros.
* Definir la resistencia a los magos.
* Definir la resistencia a los artilleros.
* Definir la resistencia a los lanza fuegos.

## Yo como usuario quiero que cada generación seleccione a los estudiantes con mejores condiciones y los haga atravesar la zona de validación. Para esto quiero que se utilice un algoritmo genético con el objetivo de que cada generación brinde estudiantes con mejores condiciones para recorrer la zona de validación. Además, este algoritmo genético debe incorporar las técnicas de reproducción: cruce, mutación e inversión.

* Definir el algorítmo genético.
* Mostrar la probabilidad de mutación en pantalla.
* Mostrar la probabilidad de inversión en pantalla.

## Yo como usuario quiero que en cada oleada, los estudiantes seleccionados para atravesar la zona de validación deban utilizar Backtracking para encontrar la ruta más corta hacia la zona de aprobación.

* Definir el algorítmo de Backtracking.
* Seleccionar mediante el algorítmo genético los estudiantes para realizar el Backtracking.

## Yo como usuario quiero que en cada oleada se escoja el 10% de los estudiantes para que utilicen Pathfinding A* para encontrar la ruta más corta a la zona de aprobación.

* Escoger el 10% de los estudiantes.
* Al 10% escogido, hacer que utilicen Pathfinding A*.

## Yo como usuario quiero que existan dos maneras de jugar, aprobación individual y aprobación colectiva para que haya variedad a la hora de escoger el modo de juego.

* Definir el modo de juego de aprobación individual.
* Definir el modo de juego de aprobación colectia.
* Permitr que el jugador pueda escoger entre las dos opciones.

## Yo como usuario quiero poder definir un porcentaje mínimo de cursos por los cuales tiene que ser evaluado un estudiante antes de llegar a la zona de aprobación.

* Definir el porcentaje por el cual deben ser evaluados los estudiantes.
* Verificar que el estudiante que llega sea evaluado por al menos esa cantidad de cursos.

## Yo como usuario quiero poder ver un panel con estadísticas como: generaciones transcurridas, estudiantes reprobados en cada oleada, fitness de cada estudiante de la oleada, nivel de cada curso, probabilidad de mutaciones y cantidad de mutaciones ocurridas, probabilidad de inversiones y cantidad de inversiones ocurridas para poder estar al tanto de lo que ocurre dentro del juego.

* Definir el panel con estadísticas.
* Mostrar dinámicamente el cambio en cada aspecto del panel de características.

## (Puntos extra) Yo como usuario quiero que haya un evolucionador universal escrito en Java y que sea un REStful API que lo único que controle sea el algoritmo genético. Es decir que genere la población inicial, calcule el fitness, realice los cruces y mutaciones. Guarda la información de la población en un archivo XML. Todo esto utilizando Websphere Application Server Liberty o Glassfish utilizando el framework Jersey RS para que controle las generaciones de estudiantes que van apareciendo en el grid.

* Manejar el algorítmo genético mediante el evolucionador universal.
* Parsear el XML que devuelve el evolucionador universal.