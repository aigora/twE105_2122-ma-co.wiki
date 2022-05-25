# HeavyWork
![logo](https://user-images.githubusercontent.com/99480993/170072667-20c3939d-0a1b-4c1b-a7f4-a90feaed71a3.jpg)
## _INTRODUCCIÓN_
Cansado de una larga jornada laboral, buscas un respiro saliendo algo antes de la oficina. Sin embargo, esta tarea parece ser algo más complicada de lo que imaginas. En un alto edificio de negocios en el que diez de sus plantas están ocupadas por tu compañía, aunque afortunadamente tu lugar de trabajo se encuentra en la quinta, y que está repleto de compañeros que buscan un ascenso a toda costa y no dudarán en atraparte y delatarte, la tarea se asemeja bastante a escapar por los estrechos pasillos de un laberinto.
Con tu astucia, recogiendo objetos y con tu poder de mimetismo tendrás que escapar en el menor tiempo posible del mundo HeavyWork. Juégalo.
## _CONTROLES_
Se ha de manejar HeavyWork mediante el teclado del PC. Para el movimiento se admite tanto el combo W A S D, hacia arriba, izquierda, abajo, derecha, respectivamente, o con las flechas que se encuentran cerca de "enter". Los objetos que se hallan en el mapa son recogidos automáticamente al pasar sobre ellos, no necesitando tecla de "recoger". La barra espaciadora da el superpoder de la invisibilidad, que oculta al personaje de los bots pero que también le da un tiempo de lentitud (7 segundos de invisibilidad y 10 segundos de lentitud a simultáneo).

Cuando un bot alcanza al jugador, el protagonista pierde una vida. Para evitar situaciones en las que el jugador esté atrapado por varios enemigos y muera, justo al perder una se le dan 5 segundos de invencibilidad, no pudiendo ser detectado por las entidades.
En el mapa se encontrarán objetos que podrán ser cogidos o esquivados, tazas de café que aceleran al jugador, charcos que lo ralentizan o billetes que aumentan los puntos. Su efecto durará 5 segundos y, si recoges más del mismo tipo en un corto periodo, el tiempo de efecto se acumulará, al igual que si estás bajo la acción de la lentitud podrás anularla con una buena taza de café.

![Taza](https://user-images.githubusercontent.com/99480993/170290152-cafe69ce-218d-4b66-9688-55a5ca9b9a64.png)
![Pbillete](https://user-images.githubusercontent.com/99480993/170290258-5906fe88-6e4e-47f7-9da5-9da7792be99b.png)

## _JUEGO Y CÓDIGO_
Para el desarrollo de nuestro laberinto hemos empleado C además de la librería gráfica SDL. Junto a la última se han descargado, además, librerías auxiliares de SDL, SDL_image, SDL_mixer y SDL_ttf, que facilitan algunas de las funciones de la librería base y acorta sus limitaciones.
* Diagrama de flujo del juego y laberinto:

![Programa_Flowchart](https://user-images.githubusercontent.com/99480993/170083988-8f998f09-9248-45d8-9374-ea5cd2769882.png)

Al compilar el programa, tras el CMD, aparece el menú de inicio. Desde este se puede elegir salir del programa, tanto con la cruceta como con el botón "SALIR", acceder a los ajustes del juego con "AJUSTES", donde se puede activar o desactivar el sonido, acceder a una ayuda donde se explican los controles o a los créditos. Posteriormente, en "SCORES" se accede al listado de puntuaciones más altas y al pulsar "JUGAR" comienza el juego.
![menu](https://user-images.githubusercontent.com/99480993/170289479-764a189b-1756-460f-9cde-7654945ffeb3.JPG)
![juego](https://user-images.githubusercontent.com/99480993/170289523-fecf493f-d129-4481-b10b-1a866568e4e6.JPG)
![player-bot](https://user-images.githubusercontent.com/99480993/170289596-d276bd5c-73e8-432b-9a88-26c284583607.JPG)
![invisible](https://user-images.githubusercontent.com/99480993/170289855-7c8694a9-35aa-4a00-8cef-4e97985bcaa9.JPG)

El aspecto físico del jugador acompaña a las acciones que se le mandan hacer. Así, al moverse, su cuerpo se orienta en la dirección a la que se va. Su "skin" también se ve alterada al volverse invisible, teniendo mayor transparencia.

* Funciones:

Relativo a la estructura, hemos creado un fichero ".h" y un fichero ".c" para las distintas categorías principales del videojuego con el fin de tener las funciones organizadas en categorías. Entre estas, "menu", "laberinto", "enemies", "player", "game", "utilities" (fichero con las principales estructuras y funciones más usadas) "font" y "tokens".
![Captura](https://user-images.githubusercontent.com/99480993/170089397-af47dc93-4022-40c6-9aa5-f6c8f5a84838.JPG)
Como ejemplo, se presenta la función "game":

` int game(Window window, Textures tex, player_t* player, Mix_Chunk *recoger, Mix_Chunk *invisi)`

`{

    SDL_RenderClear(window.renderer);
    SDL_RenderCopy(window.renderer, tex.carga, NULL, NULL);
    SDL_RenderPresent(window.renderer);

    bool update,game=true, A_pres=false, boton=true, invisibilidad = false, invenc = false;
    bool pausa = false;
    SDL_Event event;
    M_Lab m_Lab;
    Entity *muros;
    Entity salida;
    Bot* bots;
    key_buttons KEYS;KEYS.W=false;KEYS.A=false;KEYS.S=false;KEYS.D=false;KEYS.SPACE=false;KEYS.ESC=false;KEYS.ESC_PREV=false;
    int nmuros=0, i, j, stage=1, last_time, nbots, velocidad = 1;
    int tiempo_fin_rap[1]= {0}, tiempo_fin_lent[1] = {0};
    long long int puntos=1000;
    float delta_time,game_time,tiempo_boton_in = 0,tiempo_boton_fin = 0,tiempo_fin_invisibilidad = 0,tiempo_fin_invencibilidad = 0;//Todos los contadores utilizados para finalizar los superpoderes
    bool same_press;
    Entity Tok[1];
    Vector2f v[1];v[0].x=100;v[0].y=100;//!Borrar esto cuando añadamos más tokens

    while(game)
    {
        switch(stage)
        {
        case 0:
            return 0;

        case 1: //Generación del laberinto

            m_Lab.w=10;
            m_Lab.h=10;
            m_Lab.esq = malloc((m_Lab.w*2+1)*(m_Lab.h*2+1)*sizeof(char));
            if(m_Lab.esq==NULL)
            {
                printf("Error reservando memoria");
                exit(-1);
            }
            generarLaberinto(m_Lab);
            //DebugLab(m_Lab);

            nmuros=0;
            for(j=1;j<m_Lab.h*2;j++)
            {
                for(i=1;i<m_Lab.w*2;i++)
                {
                    if((((i%2!=0)&&(j%2==0))||(j%2!=0))&&(m_Lab.esq[i+j*(2*m_Lab.w+1)]=='#'))
                        nmuros++;
                }
            }
            nmuros+=4;

            muros=malloc((nmuros+4)*sizeof(Entity));
            if(muros==NULL)
            {
                printf("Error creando muros");
                exit(-1);
            }

            drawLab(window,m_Lab,muros,&salida,tex);

            //Generación de los bots y coleccionables(Tokens)
            nbots=10;

            bots=malloc(nbots*sizeof(Bot));
            if(bots==NULL)
            {
                printf("Error creando bots");
                exit(-1);
            }

            generarBots(m_Lab,bots,nbots,tex);

            //Salida de la generación
            free(m_Lab.esq);
            stage=2;
            update=true;
            TokensCreator(Tok,tex, v, 0, 1); //Tal y como está, al recoger la taza aumenta la velocidad.Si donde pone 0 se pone 1, imprime
            //"¡100 ptos!" al recoger el billete, si se pone tipo 1 spawnea el charco y al pasar por él ralentiza durante los 5s

            break;

        case 2: //Bucle del juego

            last_time=SDL_GetTicks();


            while(update)
            {
                SDL_RenderClear(window.renderer);
                //Temporizador desde el comienzo del juego, se usa en la invisibilidad
                game_time += delta_time;

                if (!pausa)
                {
                    renderFondo(window,tex.fondo);
                    renderLab(window,muros,nmuros,salida);
                    renderToken(Tok,window,1);
                    renderBot(bots,window,nbots);
                    renderPlayer(player, window, invisibilidad);
                }
                else
                    renderPause(window, tex.pause);


                SDL_RenderPresent(window.renderer);

                while(SDL_PollEvent(&event))
                {
                    switch(event.type)
                    {
                    case SDL_QUIT:
                        update=false;
                        game=false;
                        break;

                    case SDL_KEYDOWN:
                    case SDL_KEYUP:
                        same_press = UpdateKeys(&KEYS,event,&game,&update);
                        break;
                    }
                }

                if (KEYS.ESC && !same_press) {
                    pausa = !pausa;
                    same_press = true;
                }

                // Si no esta el juego en pausa, podemos mover el jugador.
                if (!pausa)
                {
                    if (KEYS.W || KEYS.A || KEYS.S || KEYS.D)
                    {
                        player_direction_t direction;
                        if (KEYS.W) {
                            direction = MOVEMENT_UP;
                        } else if (KEYS.A) {
                            direction = MOVEMENT_LEFT;
                        } else if (KEYS.S) {
                            direction = MOVEMENT_DOWN;
                        } else if (KEYS.D) {
                            direction = MOVEMENT_RIGHT;
                        }

                        playerSetDirection(player, direction);
                        movLab(muros, &salida, nmuros, KEYS, *player, bots, Tok, 1, nbots, boton, delta_time, velocidad);
                        catchToken(Tok, 1, player, tex, recoger,game_time, tiempo_fin_rap, tiempo_fin_lent,&velocidad, &puntos);
                    }

                    if (KEYS.SPACE)
                        boton = boton_invisibilidad (boton, game_time, &tiempo_boton_in, &tiempo_boton_fin,&tiempo_fin_invisibilidad, &invisibilidad, invisi);

                    if (boton == false)
                        boton = boton_invisibilidad (boton, game_time, &tiempo_boton_in, &tiempo_boton_fin,&tiempo_fin_invisibilidad, &invisibilidad, invisi);

                    for(i=0;i<nbots;i++)
                    if((playerDist(player, bots[i], muros, nmuros)<=28)&&(invisibilidad == 0)&&(invenc == false))
                    {
                        // Reiniciar la posicion del jugador a la posicion inicial si ha chocado con el enemigo.
                        bool alive = playerKill(player);
                        invenc = invencibilidad (game_time, &tiempo_fin_invencibilidad, invenc);

                        if (!alive)
                        {
                            update = false;
                            game = false;
                        }
                    }

                    for(i=0;i<nbots;i++)
                    {
                    if((playerDist(player, bots[i], muros, nmuros)<=300)&&(invisibilidad == 0)&&(invenc==false))
                    {
                        perseguir(player, &bots[i], muros, nmuros, delta_time, invisibilidad);
                    }
                    else
                        mov_bot (num_al(), &bots[i], muros, nmuros, delta_time);
                    }

                    if (invenc == true) //Comprueba si ya ha pasado el tiempo de invencibilidad (5s)
                        invenc = invencibilidad (game_time, &tiempo_fin_invencibilidad, invenc);

                    if (velocidad != 1)//Comprueba si ya ha pasado el tiempo de rapidez/lentitud (5s)
                        velocidad =  finvelo (game_time, 1, tiempo_fin_rap, tiempo_fin_lent, velocidad);
                }

                while(SDL_GetTicks()-last_time<1000/60){}
                //printf("FPS: %.2f\n",1000.0/(SDL_GetTicks()-last_time));
                delta_time=(SDL_GetTicks()-last_time)/1000.0;
                last_time=SDL_GetTicks();
            }

            free(muros);
            free(player);
            free(bots);
            stage = 3;
            break;
        }
    }

    return stage;
}`
Esta es llamada en el código principal de HeavyWork y, como puede verse, es bastante amplia. La dinámica que se ha seguido en el proyecto es la de crear los ficheros, previamente mencionados, que alojan a este tipo de funciones a las que se le da un nombre representativo. Así pueden ser llamadas en el código principal, sin ensuciarlo (legibilidad), siempre pudiendo ser consultadas.
## _OBJETIVOS_
Finalmente creemos importante hacer un repaso por los principales puntos que se decidieron en el comienzo del programa y comentar lo conseguido.
1. Crear un juego de escape del laberinto.
Este primer objetivo está ilustrado por todo lo mencionado previamente. Se ha creado un videojuego que sigue unas dinámicas, y con una temática, escapar de la oficina sin perder las oportunidades o "vidas" que se tienen, recogiendo objetos de utilidad en la misión y acudiendo a la mecánica principal, el poder de mimetización en determinados intervalos de tiempo.
2. Elaborar distintas mecánicas que el jugador deberá superar (monstruos, objetos, temporizador, etc).


