# Bots
Los enemigos tienen un movimiento aleatorio que se da durante todo el tiempo de juego. Sin embargo, cuando estos detectan al personaje en un rango determinado, existen dos posibilidades. Para evitar la detección a través de muros, se hace una comprobación de si un vector que une al enemigo con el jugador comparte coordenadas con un muro. En caso afirmativo, no se producirá la detección y el bot continuará con su movimiento previo, en caso afirmativo, lo perseguirá.

En esa persecución, puede darse el caso de que el jugador ya haya usado la invisibilidad y esté en el tiempo de recarga, en el que todavía se sigue yendo a menor velocidad. De esta manera, el bot lo capturará y le quitará una de las cinco vidas que aparecen al iniciar cada nivel. Tras ello, para evitar situaciones en las que el personaje principal se vea rodeado de enemigos y estos lo eliminen, se le ha dado un tiempo de invencibilidad, 5 segundos, en los que no podrá ser detectado por nadie.

El funcionamiento de la invencibilidad es el mismo que se ha empleado para la velocidad de los tokens y la invisibilidad. Al ser llamada cuando se pierde una vida, se hace verdadero el bool asociado a esta y se le asigna un valor a la variable tiempo_fin_invencibilidad. Este es la suma del tiempo en el que se cambia el booleano y el tiempo que queremos que dure, 5 segundos. Se comprueba si el tiempo de juego en cada instante es igual a tiempo_fin_invencibilidad para entonces hacer el booleano falso.

## Funciones
### 1. Creación y renderización de bots:
```
void bot_creator(Bot bot[], Vector2i p_initial[], SDL_Texture* tex, int nbots)
{
    int i;
    const int w=40;
    const int h=70;
    for(i=0;i<nbots;i++)
    {
        bot[i].entity.tex=tex;
        SDL_QueryTexture(tex,NULL,NULL,&bot[i].entity.src.w,&bot[i].entity.src.h);
        bot[i].entity.src.x=0;
        bot[i].entity.src.y=0;
        bot[i].entity.dst.x=p_initial[i].x;
        bot[i].entity.dst.y=p_initial[i].y;
        bot[i].entity.dst.w=w;
        bot[i].entity.dst.h=h;
        bot[i].ran=rand()%5;
    }
}

void renderBot(Bot bots[], Window window, int nbots)
{
    int i;
    for(i=0;i<nbots;i++)
            SDL_RenderCopy(window.renderer, bots[i].entity.tex, &bots[i].entity.src, &bots[i].entity.dst);
}
```
### 2. Movimientos de bots:
```
void mov_bot (Bot* bot, const Entity* muros, int num_muros, float delta_time)
{
    int new_x;
    int new_y;
    Vector2f v;

    const float velocity=150;

    const int position=(int)(velocity*delta_time);

    new_x=bot->entity.dst.x;
    new_y=bot->entity.dst.y;
    v.x=bot->entity.dst.w;
    v.y=bot->entity.dst.h;

    switch(bot->ran)
    {
        case 1://Derecha
            new_x += position;
            break;
        case 2://Izquierda
            new_x -= position;
            break;
        case 3://Arriba
            new_y += position;
            break;
        case 4://Abajo
            new_y -= position;
            break;
    }
    if(ComprobarMuros(new_x, new_y, v, muros, num_muros)==1)
        return;

    bot->entity.dst.x=new_x;
    bot->entity.dst.y=new_y;
}

```
### 3. Persecución al personaje:
```
void perseguir(player_t* v1, Bot* bot, const Entity* muros, int num_muros,float delta_time, int invisibilidad)
{
    Vector2f v;
    v.x = bot->entity.dst.w;
    v.y = bot->entity.dst.h;
    const float velocity=150;
    const int position=(int)(velocity*delta_time);

    if(invisibilidad == 0)
    {
        Vector2f vect;
        int new_x = bot->entity.dst.x;
        int new_y = bot->entity.dst.y;

        vect.x=new_x - (v1->texture.x);
        vect.y=new_y - (v1->texture.y);

        if(vect.x>10)
        {
            new_x-= position;
            if(ComprobarMuros(new_x, new_y, v, muros, num_muros)==1)
                new_x+=position;
        }
        if(vect.x<10)
        {
            new_x+= position;
            if(ComprobarMuros(new_x, new_y, v, muros, num_muros)==1)
                new_x-=position;
        }
        if(vect.y>10)
        {
            new_y-= position;
            if(ComprobarMuros(new_x, new_y, v, muros, num_muros)==1)
                new_y+=position;
        }
        if(vect.y<10)
        {
            new_y+= position;
            if(ComprobarMuros(new_x, new_y, v, muros, num_muros)==1)
                new_y-=position;
        }

        bot->entity.dst.x = new_x;
        bot->entity.dst.y = new_y;
}
}
```
### 4. Invencibilidad:
```
bool invencibilidad (float time, int *tiempo_fin_invencibilidad, bool invenc)
{
    int t_ent,i;
    t_ent = (int) time;

    if (invenc == false)
    {
        *tiempo_fin_invencibilidad = t_ent+5;
        return true;
    }

    else if (t_ent == *tiempo_fin_invencibilidad)
        return false;

    else return true;
}
```
### 5. Invisibilidad:
```
bool invisibility(float time, int tiempo_fin_invisibilidad, bool boton, Mix_Chunk *invisi)
{
    int t_ent;
    t_ent = (int) time;

    if(boton == 1)
    {
        Mix_PlayChannel( -1, invisi, 0 );
        return true;
    }
    else if (t_ent<tiempo_fin_invisibilidad)
        {
            return true;
        }
        else return false;
}
```