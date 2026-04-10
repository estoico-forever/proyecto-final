# proyecto-final

# Row to Valhalla

Proyecto para Programación Orientada a Objetos - Abril 2026

Un juego de remo ambientado en la mitología nórdica. Sos Björn, un vikingo muerto que tiene que remar por los ríos de los Nueve Mundos para llegar al Valhalla antes de que una serpiente gigante te coma el alma.

## Cómo se juega

Controlás un drakkar (barco vikingo) en dos niveles bien diferentes:

**Nivel 1 - Río Ífing:** Vista de costado, tenés 90 segundos para llegar a un portal esquivando olas que suben y bajan, rocas que tiran gigantes desde la orilla, y troncos flotantes. 

**Nivel 2 - Pozo de Hel:** Vista de arriba hacia abajo, bajás por el río Gjöll mientras una serpiente (Níðhöggr) te persigue desde arriba. Hay remolinos que te succionan, almas que saltan del agua y estalactitas que caen en zigzag.

## Lo que hace especial al personaje

Björn tiene tres características que cambian cómo se siente el juego:

- **Es fortachón:** Remás más fuerte pero te cuesta más frenar (inercia)
- **Se enoja:** Si te pegan, entrás en modo berserker 5 segundos (más rápido y resistente)
- **Salta:** Podés saltar obstáculos con el barco, pero tiene cooldown

## Las físicas que implementamos

Son 6 modelos matemáticos distintos, 3 por nivel:

| Nivel | Física | Para qué sirve |
|-------|--------|----------------|
| 1 | Oscilación armónica simple | Olas que suben y bajan |
| 1 | Movimiento parabólico | Rocas que tiran los gigantes |
| 1 | Sistema masa-resorte | Cómo se mueve el barco (inercia) |
| 2 | Espiral en coordenadas polares | Remolinos que te succionan |
| 2 | Proyectil en plano XY | Almas que saltan del agua |
| 2 | Caída con oscilación | Estalactitas que caen en zigzag |

## El enemigo inteligente

Níðhöggr (la serpiente del nivel 2) no te sigue directamente. Calcula dónde vas a estar, acelera si te quedás quieto o te atrapó un remolino, y aprende si siempre girás para el mismo lado cuando te perseguida. Básicamente se pone más difícil cuanto más jugás.

## Tecnologías

- C++ 
- Qt para la interfaz gráfica
- Implementamos las físicas nosotros mismos, no usamos motor

## Equipo

- Diego Barrionuevo Garcés
- Eduar David Gutiérrez Monterrosa

## Estado actual

Estamos en el Momento I (diseño y documentación). El repo va a tener ramas para cada entrega.

## Compilar (cuando esté listo)

Todavía no hay código, esto es para cuando empecemos:

```bash
qmake RowToValhalla.pro
make
