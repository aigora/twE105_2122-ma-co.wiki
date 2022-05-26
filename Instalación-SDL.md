# Librerías SDL

En nuestro proyecto hemos usado varias librerías de SDL. En esta página indicaré como instalarlo para Windows en el entorno de CodeBlocks, aunque dejaré link a una página en el que indica como instalarlo en distintos entornos de programación y sistemas operativos.


## Librería base

Para instalar la librería base, nos tenemos que dirigir a la pagina web de [SDL](https://www.libsdl.org/download-2.0.php) he instalar alguna de las dos carpetas de MinGW. 

![](https://github.com/aigora/twE105_2122-ma-co/blob/master/Images_Wiki/SDL_descarga.png)

Una vez instalada y extraída la carpeta, copiamos las carpetas de lib e include dentro de nuestro proyecto, y en la carpeta bin, que se ha creado una vez compilado por primera vez el programa, en la carpeta Debug, se debe de copiar los archivos dentro de bin de la carpeta SDL (Dependiendo del entorno, se debe de usar la de 32bits que es la carpeta de i686 o la de 64bits que es la x86_64 que es la que hemos usado en nuestro caso).

Lo último que nos queda es, dentro de CodeBlocks en nuestro proyecto ir a Build options y hacer lo siguiente:

![](https://github.com/aigora/twE105_2122-ma-co/blob/master/Images_Wiki/Build_options.png)

1. Incluir en Search Directories, en el apartado Compiler, la carpeta include que está en nuestro proyecto con el boton add(recomiendo que dejen la ruta de la carpeta sin ser específica del sistema).

![](https://github.com/aigora/twE105_2122-ma-co/blob/master/Images_Wiki/Compiler.png)

2. Ahora en el apartado Linker, se inclute la carpeta lib, de forma similar que hemos hecho en Compiler.

![](https://github.com/aigora/twE105_2122-ma-co/blob/master/Images_Wiki/Linker.png)

3. Por último, en linker seting, en el recuadro other linker option, deben de copiar el siguiente texto:

`-lmingw32 -lSDL2main -lSDL2`

![](https://github.com/aigora/twE105_2122-ma-co/blob/master/Images_Wiki/Linker_options.png)

Con eso debería de funcionar la librería base SDL.


## Librerias de extensión

En este apartado vamos a ver como instalar las librerías de extensión de SDL, par poder manejar imágenes y sonido con otros formatos y texto en pantalla.
Para instalar estas librerías, todas siguen un procedimiento similar.

1. Primero se instala la librería de extensión que se quiera:

En el caso de SDL_image (imagenes) se descarga en esta [página](https://www.libsdl.org/projects/SDL_image/) (acuerdesé de que se debe instalar para CodeBlocks la versión MinGW).

![](https://github.com/aigora/twE105_2122-ma-co/blob/master/Images_Wiki/SDL_img_descarga.png)

Para SDL_mixer (música) se debe ir a esta otra [página](https://www.libsdl.org/projects/SDL_mixer/) la librería.

![](https://github.com/aigora/twE105_2122-ma-co/blob/master/Images_Wiki/SDL_mixer_descarga.png)

Por último SDL_ttf (texto) se debe ir a esta otra [página](https://www.libsdl.org/projects/SDL_ttf/release/) la librería.

![](https://github.com/aigora/twE105_2122-ma-co/blob/master/Images_Wiki/SDL_ttf_descarga.png)

(Si hay nuevas versiones, es recomendable instalar esa últimas)

Para nuestro proyecto usamos estás que son las más modernas hasta la fecha.

2.Despues de extraer los archivos, en las carpetas include correspondientes, dentro de SDL2, se copian los archivos correspondientes, y en nuestro proyecto, se pegan en la carpeta include, dentro de SDL2. Luego en la carpeta bin, se copian los archivos y se pegan en la carpeta bin, dentro de debug de nuestro proyecto. Por último dentro de lib, se copian los archivos dentro de esa carpeta (excepto la carpeta pkgconfig) y se pega los archivos dentro de la carpeta lib de nuestro proyecto, ahora se copian también los archivos dentro de la carpeta pkgconfig y se pegan en la carpeta de nuestro proyecto lib, dentro de pkconfig.

3.Por último, dentro de CodeBlocks, en build options, en linker settings, en el recuadro de other linker otions, copiamos este texto:

Para SDL_image `-lSDL2_image`

Para SDL_mixer `-lSDL2_mixer`

Para SDL_ttf `-lSDL2_ttf`

En sus respectivos casos. En nuestra situación, metimos las tres.
Y de está forma, ya debería de funcionar todas las librerías de extensión de SDL.


## Para otros entornos o sistemas operativos.

Si tienes otro sistema operativo, u entorno, recomiendo esta [página](http://www.lazyfoo.net/SDL_tutorials/index.php) para la instalación de SDL en tu caso. El tutorial 1 es para la instalación de SDL base y el tutorial 3 es para las librerías de extensión. (Está en inglés)