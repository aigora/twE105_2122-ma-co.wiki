# Colisiones
En nuestro juego existen varias entidades que han de tenerse en cuenta en materia de colisiones. El jugador, los bots y tokens no deben atravesar o aparecer en el interior de un muro. ¿Cómo se consigue esto?
Los tres están fundamentados en la misma idea. En su generación se establece lo que se conoce como una "hitbox" asociada a cada entidad. Se comprueba continuamente si existe intersección entre dos entidades, evitando el movimiento que la genera. 
Así, si con las teclas se da la orden de movimiento, se asocian las nuevas coordenadas a un auxiliar y se comprueba si la acción genera una intersección de hitboxes. En caso afirmativo, no se permite el movimiento y las coordenadas siguen siendo las previas, contrario a lo que pasa si no la hay.
## Las funciones empleadas para ello son:
//Insertar funciones