# EN EDICION

## Yo como usuario quiero que el juego genere oleadas de zombies (estudiantes) con distintas clases y categorías para que haya variedad.

## Yo como usuario quiero poder colocar cursos en zonas específicas para que los estudiantes se enfrenten a estos cursos e impedir que lleguen a la zona de aprobación para que haya un factor de estrategia.

## Yo como usuario quiero que, después de cada oleada, los estudiantes evolucionen haciendo que estos tengan mejores condiciones para enfrentar los cursos con el fin de que el juego sea cada vez más desafiante.

## Yo como usuario quiero que haya una zona de validación de un tamaño de 10x10 para poder colocar los cursos de forma estratégica.

## Yo como usuario quiero que el juego valide que los zombies siempre tengan al menos un camino hasta la zona de aprobación para que el juego pueda terminar.

## Yo como usuario quiero que las oleadas ingresen por la parte de abajo de la zona de validación y que la zona de aprobación este arriba para poder ver de mejor manera las oleadas.

## Yo como usuario quiero que cada curso someta a los estudiantes a un nivel de exigencia diferente para que los estudiantes puedan mejorar.

## Yo como usuario quiero que las mejoras tengan un costo en créditos y que cada mejora sea más cara que el anterior para que sea más difícil avanzar en el juego.

## Yo como usuario quiero que cada curso tenga los atributos: cantidad de créditos, cantidad de horas reales que el estudiante debe dedicar al curso, nivel de exigencia, velocidad de evaluación, alcance de la evaluación, tiempo de regeneración de la evaluación especial, tiempo de recarga de la evaluación para poder diferenciarlos entre ellos.

## Yo como usuario quiero que las mejoras modifiquen los atributos de los cursos en un valor definido para que estos aumenten su dificultad mientras avanza el juego.

## Yo como usuario quiero que los cursos evalúen a los estudiantes cuando estén a su alcance para hacerles más difícil llegar a la zona de aprobación.

## Yo como usuario quiero que cada vez que un curso reprueba a un estudiante, considerando la categoría y el tipo de curso, devuelva cierta cantidad de créditos al jugador para poder mejorar los cursos.

## Yo como usuario quiero que cada evaluación que realizan los cursos se represente mediante signos de pregunta que van desde el curso hacia la posición del estudiante para ver por dónde va la evaluación.

## Yo como usuario quiero que los cursos sean representados, visualmente, mediante torres con el fin de poder colocarlos en el mapa.

## Yo como usuario quiero poder colocar los cursos en cada lugar disponible y poder escoger el tipo de curso que deseo crear para que el juego tenga un factor de estrategia.

## Yo como usuario quiero que cada curso tenga un costo en créditos para poder gastar los que consigo mientras juego.

## Yo como usuario quiero poder destruir cursos para recuperar el 50% de su valor y así, dejando el lugar disponible para un nuevo curso.

## Yo como usuario quiero que cada oleada sea una generación que evoluciona conforme pasa el juego para añadir dificultad al juego.

## Yo como usuario quiero que cada estudiante tenga como atributos: vida, velocidad, resistencia a los arqueros, resistencia a los magos, resistencia a los artilleros y resistencia a los lanzafuegos para que puedan ir mejorando conforme avance el juego.

## Yo como usuario quiero que cada generación seleccione a los estudiantes con mejores condiciones y los haga atravesar la zona de validación. Para esto quiero que se utilice un algoritmo genético con el objetivo de que cada generación brinde estudiantes con mejores condiciones para recorrer la zona de validación. Además, este algoritmo genético debe incorporar las técnicas de reproducción: cruce, mutación e inversión.

## Yo como usuario quiero que en cada oleada, los estudiantes seleccionados para atravesar la zona de validación deban utilizar Backtracking para encontrar la ruta más corta hacia la zona de aprobación.

## Yo como usuario quiero que en cada oleada se escoja el 10% de los estudiantes para que utilicen Pathfinding A* para encontrar la ruta más corta a la zona de aprobación.

## Yo como usuario quiero que existan dos maneras de jugar, aprobación individual y aprobación colectiva para que haya variedad a la hora de escoger el modo de juego.

## Yo como usuario quiero poder definir un porcentaje mínimo de cursos por los cuales tiene que ser evaluado un estudiante antes de llegar a la zona de aprobación.

## Yo como usuario quiero poder ver un panel con estadísticas como: generaciones transcurridas, estudiantes reprobados en cada oleada, fitness de cada estudiante de la oleada, nivel de cada curso, probabilidad de mutaciones y cantidad de mutaciones ocurridas, probabilidad de inversiones y cantidad de inversiones ocurridas para poder estar al tanto de lo que ocurre dentro del juego.

## (Puntos extra) Yo como usuario quiero que haya un evolucionador universal escrito en Java y que sea un REStful API que lo único que controle sea el algoritmo genético. Es decir que genere la población inicial, calcule el fitness, realice los cruces y mutaciones. Guarda la información de la población en un archivo XML. Todo esto utilizando Websphere Application Server Liberty o Glassfish utilizando el framework Jersey RS para que controle las generaciones de estudiantes que van apareciendo en el grid.