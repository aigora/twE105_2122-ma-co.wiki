# HeavyWork
![logo](https://user-images.githubusercontent.com/99480993/170072667-20c3939d-0a1b-4c1b-a7f4-a90feaed71a3.jpg)
## _Introducción_
Cansado de una larga jornada laboral, buscas un respiro saliendo algo antes de la oficina. Sin embargo, esta tarea parece ser algo más complicada de lo que imaginas. En un alto edificio de negocios en el que diez de sus plantas están ocupadas por tu compañía, aunque afortunadamente tu lugar de trabajo se encuentra en la quinta, y que está repleto de compañeros que buscan un ascenso a toda costa y no dudarán en atraparte y delatarte, la tarea se asemeja bastante a escapar por los estrechos pasillos de un laberinto.
Con tu astucia, recogiendo objetos y con tu poder de mimetismo tendrás que escapar en el menor tiempo posible del mundo HeavyWork. Juégalo.
## _Controles_
Se ha de manejar HeavyWork mediante el teclado del PC. Para el movimiento se admite tanto el combo **W A S D**, hacia arriba, izquierda, abajo, derecha, respectivamente, o con las **flechas** que se encuentran cerca de "enter". Los objetos que se hallan en el mapa son recogidos automáticamente al pasar sobre ellos, no necesitando tecla de "recoger". La **barra espaciadora** da el superpoder de la invisibilidad, que oculta al personaje de los bots pero que también le da un tiempo de lentitud (7 segundos de invisibilidad y 10 segundos de lentitud a simultáneo).

Cuando un bot alcanza al jugador, el protagonista pierde una vida. Para evitar situaciones en las que el jugador esté atrapado por varios enemigos y muera, justo al perder una se le dan 5 segundos de **invencibilidad**, no pudiendo ser detectado por las entidades.
En el mapa se encontrarán **objetos **que podrán ser cogidos o esquivados, **tazas de café** que aceleran al jugador, **charcos **que lo ralentizan o **p_billetes **que aumentan los puntos. Su efecto durará 5 segundos y, si recoges más del mismo tipo en un corto periodo, el tiempo de efecto se acumulará, al igual que si estás bajo la acción de la lentitud podrás anularla con una buena taza de café.

![Taza](https://user-images.githubusercontent.com/99480993/170290152-cafe69ce-218d-4b66-9688-55a5ca9b9a64.png)
![Pbillete](https://user-images.githubusercontent.com/99480993/170290258-5906fe88-6e4e-47f7-9da5-9da7792be99b.png)

## _Objetivos_
Finalmente creemos importante hacer un repaso de los principales puntos que se decidieron en el comienzo del programa y comentar lo conseguido.

**1.- Crear un juego de escape del laberinto.**
Este primer objetivo está ilustrado por todo lo mencionado en las siguientes páginas. Se ha creado un videojuego que sigue unas dinámicas, y con una temática, escapar de la oficina sin perder las oportunidades o "vidas" que se tienen, recogiendo objetos de utilidad en la misión y acudiendo a la mecánica principal, la invisibilidad.

**2.- Elaborar distintas mecánicas que el jugador deberá superar (monstruos, objetos, temporizador, etc).**
Dado que en un comienzo no teníamos pensada la idea de una temática como la actual, una oficina, hicimos el enfoque general. Aplicado al videojuego, los monstruos se corresponden con los compañeros de planta, los objetos son la taza de café, el suelo mojado y la puntuación en forma de billetes y la idea que más tarde pensamos como central, el poder de ser invisible.

**3.- Aprender a usar la librería SDL.**
Desde un comienzo decidimos que queríamos experimentar con esta librería para conseguir un proyecto que se asemejase a los juegos de hace unos años. Para el desarrollo de nuestro laberinto hemos empleado C además de la librería gráfica SDL. Junto a la última se han descargado, además, librerías auxiliares de SDL, SDL_image, SDL_mixer y SDL_ttf, que facilitan algunas de las funciones de la librería base y acorta sus limitaciones.
Con estas hemos creado nuestras propias interfaces, texturas de objetos, personajes, etc.

**4.-Investigar diferentes formas de generar un laberinto.**
Como se puede ver, si se inicia el juego varias veces, el laberinto generado es distinto en cada ocasión, al igual que ocurre en el cambio de planta. Finalmente nos decantamos por la idea de crear laberintos aleatorios en vez de introducir ficheros con unos predeterminados, para hacer un juego menos limitado. En el apartado de laberinto se desarrollará la idea.
Para el desarrollo de nuestro laberinto hemos empleado C además de la librería gráfica SDL. Junto a la última se han descargado, además, librerías auxiliares de SDL, SDL_image, SDL_mixer y SDL_ttf, que facilitan algunas de las funciones de la librería base y acorta sus limitaciones.

* Diagrama de flujo del juego:

![Programa_Flowchart](https://user-images.githubusercontent.com/99480993/170083988-8f998f09-9248-45d8-9374-ea5cd2769882.png)


