#  Laberinto
## Funcionamiento
Antes de generarse el juego, se crea el laberinto con una matriz de celdas. ¿Cuál es su fundamento? En resumidas cuentas, se comienza en una celda y se va comprobando qué otras, de sus contiguas, son a las que se puede ir. Si la celda se puede visitar, esta es marcada. 
Una vez marcadas todas las celdas que se pueden visitar, se escoge una al azar y esta va a ser la siguiente a analizar. De nuevo se vuelve a comprobar qué celdas aledañas pueden ser visitadas siempre que no lo hayan sido previamente y se vuelve a elegir una al azar. Si no se puede visitar ninguna de las celdas vecinas, se vuelve una casilla hacia atrás de manera repetida hasta encontrar una celda desde la que se puedan visitar otras.
Finalmente, tras haberse guardado el recorrido, se van colocando los muros según la información de cada celda, de manera que, por ejemplo, si una celda ha visitado a su contigua a la derecha pero no a la que se encuentra debajo, se pone un muro en la última, pero no en la de la derecha. Este es el paso final que se repite hasta crearse el laberinto.
## Funciones
//Pegar código definitivo

## 1. Generador de laberinto.

## 2. Dibujar laberinto.