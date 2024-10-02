# Versión 0.1.0

## Jugador
* Agregado Cámara TopDown (Centrada directamente arriba del jugador, Sigue el movimiento del jugador manteniéndolo siempre en el medio de la pantalla)
* Agregado Player Controller (Moverse en 8 direcciones WASD, Disparar 8 direcciones  ⬆ ⬇ ⮕ ⬅, Velocidad de movimiento, Colisiones, Sonidos, Modelo, Texturas)
* Agregado Habilidad Escudo (Toggle Barra espaciadora, Caja de Colisiones, Bloquea el daño recibido, Modelo, Texturas)
* Agregado Vida del jugador (Limite de vida 100, cuando llega a 0 termina la partida, Disminuye al recibir daño, cuando llega a 0 termina la partida)

## HUD
* Agregado Medidor de puntaje (Aumenta cuando el jugador mata enemigos, HUD)
* Agregado Medidor de Rondas (Indica la ronda actual en la que se encuentra el Spawner de enemigos, HUD)
* Agregado Medidor de Vida del jugador (Indica la cantidad de vida actual del jugador)

## Items
* Agregado Botiquín (Restaura la vida del jugador, Caja de Colisiones, Vida, Modelo, Texturas)

## Enemigos
* Agregado Enemigo Minas (La IA persigue al jugador, daña al jugador al colisionar con él, velocidad de movimiento, Barra de vida, Muerte, Drops, Puntaje, Caja de Colisiones, Modelo, Texturas)
* Agregado Enemigo Turret (Estático, Rota según la posición del jugador, Dispara Minas, Cadencia de disparo, Vida, Muerte, Modelo, Texturas)
* Agregado Enemigo Charger (La IA persigue al jugador, daña al jugador al colisionar con él, velocidad de movimiento, Barra de vida, Muerte, Drops, Puntaje, Colisiones, Modelo, Texturas)
* Agregado Spawner de enemigos (Spawnea enemigos por rondas, Spawnea Turrets y Chargers, Cantidad incremental de enemigos por ronda, Ronda actual)

## Nivel
* Agregado Nivel de Testing (Paredes, Fondo)

