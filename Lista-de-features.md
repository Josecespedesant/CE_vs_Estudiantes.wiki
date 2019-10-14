* El juego está basado en un subgénero llamado "Tower Defense"
* El juego está ambientado en la aventura universitaria de los estudiantes de la carrera Ingeniería en Computadores.
* El juego genera oleadas de zombies, que representan estudiantes de distintas clases y categorias.
* El jugador puede colocar curssos en lugares predeterminados de la zona de validación.
* Los estudiantes se enfrentan a los cursos y deben atravesar la zona de validación para poder llegar a la zona de aprobación.
* Los estudiantes evolucionan haciendo que estos tengan mejores mejores condiciones para enfrentar los cursos.
* La zona de validación es una cudarícula de tamaño 10x10. 
* El jugador puede colorcar cursos en cualquiera de los cuadros de la zona de validación.
* El juego valida que las torres no bloqueen todos los posibles caminos hacia la zona de aprobación.
* Las oleadas de estudiantes ingresan desde la parte inferior de la zona de validación.
* La zona de aprobación corresponde a la parte alta de la zona de validación.
* Todos los cursos tienen 3 upgrades.
* Cada upgrade aumenta el nivel del curso.
* Cada curso somete a los estudiantes a un nivel de exigencia diferente.
* Los upgrades tienen un costo en créditos y cada upgrade es más caro que el anterior.
* Cada curso tiene distintos atributos asociados a él.
* Cada upgrade modifica los atributos en un valor definido por cada pareja de trabajo del proyecto.
* Los cursos evalúan a los estudiantes cuando estos se encuentran a su alcance. 
* Cada vez que un curso reprueba a un estudiante, se considera la categoría y el tipo del curso para devolver cierta cantidad de créditos al jugador.
* Cada evaluación que realizan los cursos se representan mediante signos de pregunta que van desde el curso hacia la posición donde se encuentran los estudiantes.
* Los cursos deben ser representados, visualmente, mediante torres.
* Hay distintos tipos de torres.
* El jugador puede colocar cursos en cada lugar disponible.
* Al seleccionar un lugar disponible, se puede escoger el tipo de curso que se desea crear.
* Cada curso tiene un costo en créditos.
* Se pueden destruir cursos recuperando el 50% de su valor y dejando así un lugar disponible para un nuevo curso.
* Los estudiantes aparecen por oleadas.
* Cada oleada es una generación que evoluciona.
* Los diferentes tipos de estudiantes se representan visualmente como ogros, elfos oscuros, harpías y mercenarios.
* Cada estudiante tiene atributos como: vida, velocidad, resistencia a los arqueros, magos, artilleros y lanza fuego.
* Cada generación selecciona a los estudiantes con mejores condiciones y los hace atravesar la zona de validación.
* Se utiliza un algoritmo genético con el objetivo que cada generación brinde estudiantes con mejores condiciones para recorrer la zona de validación.
* El algoritmo genético incorpora las técnicas de reproducción: cruce, mutación e inversión.
* En cada oleada los estudiantes seleccionados para atravesar la zona de validación utilizan Backtracking para encontrar la ruta más corta hacia la zona de aprobación.
* En cada oleada se escoge el 10% de los estudiantes escogidos y estos deben utilizar Pathfinding A* para encontrar la ruta más corta a la zona de aprobación.
* Existen dos maneras de jugar: Aprobación individual y aprobación colectiva.
* Para que un estudiante sea catalogado que llegó a la zona de aprobación debe haber sido evaluado por lo menos por un porcentaje de los cursos que hayan en la zona de validación.
* Hay un visualizador de estadísticas como generaciones transcurridas, estudiantes reprobados en cada oleada, fitness de cada estudiante de la oleada, nivel de curso, probabilidad de mutaciones y cantidad de mutaciones ocurridas, probabilidad de inversiones y cantidad de inversiones ocurridas.
* Hay un evolucionador universal que está escrito en Java y un RESTful API que lo unico que controla es el algorítmo genético.