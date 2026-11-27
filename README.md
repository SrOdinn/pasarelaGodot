# UT3.1 · La pasarela

Práctica de Motores de Videojuegos. Para jugar, importa `project.godot` en Godot 4.7 y pulsa F5. Me muevo con las flechas, salto con Espacio y reinicio con R.

## Intento inicial

Al principio la aceleración me resultó rara y el personaje seguía deslizándose al soltar la flecha en varios tramos de la pasarela. En mi primer intento no vi ninguna reacción al llegar a la meta. En una prueba posterior sí apareció el mensaje.

## Prueba de frenado

La IA me sugirió subir el frenado horizontal de `110.0` a `220.0` px/s². Esperaba que el personaje se detuviera antes al soltar la flecha. Cambié la variable `frenado` en `jugador.gd` y probé los dos valores en Godot.

| Frenado | Lo que observé |
| --- | --- |
| `110.0` | Al soltar la flecha, el personaje siguió avanzando y cayó de la pasarela. |
| `220.0` | Se detuvo antes y se quedó encima de la plataforma. Todavía se deslizaba un poco. |

Elegí `220.0` para esa prueba porque tenía más control y pude quedarme en la plataforma. Comparé el comportamiento a ojo durante la partida.

## Cambios posteriores

Después seguí probando ajustes para darle más ritmo al juego. La versión que he subido usa `1000.0` de aceleración, `500.0` de frenado y `1150.0` de gravedad. También cambié el código para que al soltar la flecha solo se aplique el frenado si el personaje está en el suelo. En el aire conserva el impulso, aunque puedo corregir la dirección con las flechas.

## Demostración en Godot

El ajuste está en **Jugador → Inspector → Frenado**, en la escena `laboratorio.tscn`. Para repetir la comparación inicial, uso el `jugador.gd` del proyecto original como base, con aceleración `190.0`, gravedad `950.0` y el frenado original del script. Pruebo `110.0` y `220.0` desde la misma salida, soltando la flecha en el mismo punto de la pasarela. La copia que he publicado lleva los ajustes posteriores.

## Uso de IA

Usé IA para revisar el script, sugerir la prueba de frenado y ayudarme a añadir fragmentos de código, como el que aplica el frenado solo en el suelo. También la usé para preparar la subida del proyecto y este README a GitHub. Los resultados de la comparación los comprobé jugando en Godot.
