# Versión 0.1.0

## **Jugador**
* Agregado **Cámara TopDown** (Centrada directamente arriba del jugador, Sigue el movimiento del jugador manteniéndolo siempre en el medio de la pantalla)
* Agregado **Player Controller** (Moverse en 8 direcciones WASD, Disparar en 8 direcciones  ⬆ ⬇ ⮕ ⬅, Velocidad de movimiento: 1000, Caja de Colisiones, Vida: 100, Sonido: TwinStickFire, Modelo: SM_PlayerShip, Texturas: M_Black, M_MineBase, M_MineSpike, M_Wings)
* Agregado **Habilidad Escudo** (Toggle Barra espaciadora, Caja de Colisiones, Bloquea el daño recibido, Textura: M_ForceField)
* Agregado **Vida del jugador** (Limite de vida 100, cuando llega a 0 termina la partida, Disminuye al recibir daño, cuando llega a 0 termina la partida)
* Agregado **Puntaje** (Aumenta cada vez que el jugador elimina a un enemigo)

## HUD
* Agregado **Medidor de puntaje** (Indica la cantidad de puntos actual del jugador)
* Agregado **Medidor de Rondas** (Indica la ronda actual en la que se encuentra el Spawner de enemigos)
* Agregado **Medidor de Vida del jugador** (Indica la cantidad de vida actual del jugador)

## Items
* Agregado **Botiquín** (Restaura la vida del jugador al colisionar con él, Caja de Colisiones, Vida: 100, Modelo: SM_HealthPickUp, Texturas: M_MineBase, BlueMaterial)

## Enemigos

* Agregado **Spawner de enemigos** (Spawnea enemigos por rondas, Spawnea Turrets y Chargers, Cantidad incremental de enemigos por ronda, Ronda actual)

### Mina
* Agregado **Comportamiento** (persigue al jugador, daña al jugador al colisionar con él)
* Agregado **Velocidad de movimiento**  
* Agregado **Vida** (3)
* Agregado **Muerte**
* Agregado **Drops**
* Agregado **Caja de Colisiones**
* Agregado **Modelo** (SM_Mine)
* Agregado **Textura** (M_MineBase, M_MineSpikes)

### Turret
* Agregado **Comportamiento** (Estático, Rota según la posición del jugador, Dispara Minas)
* Agregado **Cadencia de disparo**
* Agregado **Vida** (5)
* Agregado **Drops** (Botiquin)
* Agregado **Muerte**
* Agregado **Puntaje** (15)
* Agregado **Caja de Colisiones**
* Agregado **Modelos** (SM_Turret, SM_TurretBase)
* Agregado **Texturas** (CubeMaterial, M_MineBase)

### Charger
* Agregado **Comportamiento** (La IA persigue al jugador, daña al jugador al colisionar con él)
* Agregado **Velocidad de movimiento**  
* Agregado **Vida** (5)
* Agregado **Drops** (Botiquín)
* Agregado **Muerte**
* Agregado **Puntaje** (10)
* Agregado **Caja de Colisiones**
* Agregado **Modelo** (SM_Bandit)
* Agregado **Texturas** (M_Black, M_MineBase, M_Wings, M_MineSpikes)

## Nivel
* Agregado **Nivel de Testing** (Paredes, Fondo)

