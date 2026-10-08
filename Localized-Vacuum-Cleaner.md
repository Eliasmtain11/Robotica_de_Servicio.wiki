# DETALLES DE LA PRÁCTICA
El objetivo de esta práctica es programar una aspiradora **con autolocalización**. El robot sabe en todo momento su posición y su orientación en la casa (`x`, `y` y `yaw`, con `HAL.getPose3d()`). Además, tenemos el mapa de la casa en una imagen PNG de 1012 x 1012 píxeles. Con esa información, tiene que limpiar la mayor superficie posible sin dejarse zonas.

He dividido la práctica en 4 fases:
1. Relacionar el mapa con el mundo de Gazebo.
2. Dividir el mapa en una rejilla de casillas.
3. Calcular la ruta completa con el algoritmo **BSA** (Backtracking Spiral Algorithm).
4. Recorrer esa ruta con un controlador **PD**.

En la versión final **no se usa el láser para navegar**: toda la información sale del mapa y de la posición del robot.

# DESARROLLO DE LA PRÁCTICA

## 1. Relación entre el mapa y el mundo
Cada píxel del mapa corresponde a un punto del mundo, así que lo primero es encontrar la transformación que pasa de metros a píxeles y al revés. Como el robot se mueve en el plano, basta con una **matriz de transformación homogénea** de 3x3, que hace a la vez el escalado, la rotación y la traslación:

```
[col ]       [x]
[fila] = T · [y]
[ 1  ]       [1]
```

Para pasar de píxeles a metros uso la inversa (`np.linalg.inv(T)`). Así, con una sola matriz tengo las dos funciones: `mundo_a_mapa` y `mapa_a_mundo`.

La primera versión de la matriz la saqué de los datos del propio ejercicio (≈ 101.2 px/m), pero al comprobarla vi que el mapa estaba algo desplazado respecto al mundo. Mi idea era mover el robot con las flechas del teclado a varios puntos de la casa y apuntar el píxel de cada uno, pero la consola del ejercicio no deja leer el teclado. Por eso hice un **programa de calibración automático** con el láser:

* El robot se para en 10 sitios de la casa.
* En cada uno gira 4 veces 90° y, **parado**, toma una lectura del láser, teniendo en cuenta que el láser está 13.9 cm por delante del centro del robot.
* Pasa esas lecturas al mapa y busca el desplazamiento con el que mejor encajan con las paredes, usando una transformada de distancias.

Así consigo parejas **punto del mundo ↔ píxel del mapa**, y con ellas calculo la matriz por **mínimos cuadrados**:

```python
T = np.array([[-99.9363, -0.3155, 577.67],
              [-0.4528, 100.7390, 417.86],
              [0.0, 0.0, 1.0]])
```

El error de cada punto es menor de 1.2 px (≈ 1 cm) y la escala es de ≈ 100.3 px/m.

Hay que tener cuidado con los ejes: la `x` del mundo crece hacia la **izquierda** del mapa y la `y` hacia **abajo**. Por eso los centros de las casillas siempre los calculo con la matriz inversa, nunca "a mano".

## 2. Tamaño del robot
Antes de hacer la rejilla necesitaba saber cuánto mide el robot. Buscando en el contenedor los ficheros del modelo, vi que el cuerpo viene de la malla `create_body.dae`. La malla está en pulgadas (escala `0.0254`) y su radio es de 6.495 pulgadas:

* Radio del cuerpo: 6.495 × 0.0254 = **0.165 m**
* Diámetro con el parachoques: **≈ 0.35 m** (≈ 35 px en el mapa)

## 3. Rejilla
Con la matriz y el tamaño del robot, dividir el mapa es sencillo. La función `dividir_rejilla` recorre el mapa con dos bucles `for` y, para cada casilla:

* Calcula su centro en metros con la matriz inversa. La función devuelve un diccionario `{casilla: centro}`, que luego usa la navegación.
* Si la casilla tiene **algún píxel negro** (pared u obstáculo), la marca como **ocupada**. Para el algoritmo, una casilla ocupada es lo mismo que una **ya limpia**: no hay que pasar por ella.
* Si no tiene ninguno, la guarda como **libre** (sucia).

El tamaño de la casilla es **0.35 m**, igual que el robot. Así, cada vez que el robot pasa por el centro de una casilla, la limpia entera. Si la casilla fuese más grande que el robot, quedarían franjas sin limpiar entre una pasada y otra.

Además, la rejilla se coloca de forma que el robot empiece justo en el **centro de una casilla**:

```python
OFFSET_COL = (col_robot - TAM / 2) % TAM
OFFSET_FILA = (fila_robot - TAM / 2) % TAM
```

Las casillas ocupadas se pintan de **azul**, pero solo en su parte blanca. Con una máscara (`mapa >= 128`), las paredes se quedan en negro y se siguen viendo. Encima se dibujan las líneas de la rejilla en gris.

![Imagen_rejilla](https://github.com/Eliasmtain11/Robotica_Movil/blob/main/Images/Rejilla_vacuum_loc.png)

## 4. Algoritmo BSA
Esta ha sido la parte más complicada. La función `calcular_ruta` calcula **toda la ruta de una vez, con el robot parado**, antes de empezar a moverse. Recibe la posición del robot, que se calcula en el `main`, y simula el recorrido sobre la rejilla:

1. **Dirección prioritaria:** tengo una lista de prioridad, `PRIORIDAD = [N, E, S, O]`. El robot empieza por la primera dirección de la lista que tenga una casilla sucia delante.
2. **Avanzar recto:** sigue en esa dirección mientras la casilla de delante esté sucia.
3. **Girar:** cuando delante hay una casilla ocupada o ya limpia, cambia a la **siguiente** dirección de la lista (después del norte el este, después del este el sur...). Si esa también está bloqueada, prueba la siguiente. Como N → E → S → O es siempre un giro a la derecha, la ruta se va cerrando en **espiral**.
4. **Vecinos (puntos de retorno):** en cada casilla por la que pasa, guarda en una lista las casillas libres de **arriba, abajo, izquierda y derecha** (sin diagonales). Las que se van limpiando dejan de contar.
5. **Punto crítico:** cuando no puede ir en ninguna dirección, la espiral ha terminado. Entonces elige de la lista el vecino sucio **más cercano** (distancia euclídea) y va hasta él por el camino más corto, con una búsqueda en anchura (**BFS**). Ese camino solo pasa por casillas libres, limpias o sucias, **nunca a través de las paredes**.
6. Desde ahí empieza otra espiral, y así hasta que no quedan vecinos sucios.

Las casillas ya limpias funcionan como **obstáculos virtuales**: el robot no vuelve a pasar por ellas, salvo cuando tiene que llegar a un punto de retorno.

Al terminar de planificar, la ruta se pinta en el mapa con este código de colores:
* **ROJO** → tramos rectos de la espiral
* **AMARILLO** → saltos a un punto de retorno
* **AZUL** → casillas ocupadas y casillas que ya ha limpiado el robot
* **VERDE** → el robot
* **GRIS** → la rejilla

![Imagen_BSA](https://github.com/Eliasmtain11/Robotica_Movil/blob/main/Images/BSA_vacuum_loc.png)

Lo que más me costó fue que la ruta saliese en espiral. En las primeras versiones recorría la lista de prioridad siempre desde el principio, en vez de empezar por la siguiente a la dirección actual, y el robot hacía zig-zag. También probé otras prioridades y otras formas de girar, pero al final me quedé con la versión más simple.

Un punto a mejorar es la elección del punto de retorno. Con la distancia euclídea, a veces elige uno que está al otro lado de una pared. El BFS encuentra igualmente un camino válido, pero más largo. Se podría elegir el vecino cuyo camino BFS sea el más corto.

## 5. Navegación
Una vez tengo la ruta, la función `seguir_ruta` la recorre:

* Junta las casillas que están en **línea recta** en un único tramo, para que el robot no se pare en cada casilla.
* **Girar:** la función `girar` hace que el robot gire sobre sí mismo hasta el ángulo del tramo (casi siempre 90°, -90° o 180°) con un **controlador PD** sobre el error de ángulo. La parte proporcional lo lleva hacia el ángulo y la derivativa frena el giro para que no se pase. Cuando el error es menor de 0.03 rad (≈ 2°), se para.
* **Avanzar:** la función `avanzar` va recto hasta el centro de la última casilla del tramo. Usa el mismo PD para mantener el rumbo y, si se separa de la recta que une los centros de las casillas, corrige un poco el ángulo para volver a ella. Al acercarse al final va frenando: `v = min(V_MAX, max(V_MIN, KV * falta))`.
* Después de cada giro y de cada tramo, el robot se queda **parado medio segundo** para no empezar el siguiente movimiento con inercia.
* Mientras se mueve, cada casilla por la que pasa se pinta de **azul** en el mapa.

Todas las constantes están en la parte de arriba del código, por si queremos modificar el `tamaño de la casilla`, las `velocidades`, las `ganancias del PD`, la `prioridad de las direcciones`...

## Fallos y errores en el desarrollo
Durante el desarrollo de la práctica aparecieron varios fallos que fui solucionando.

1. **Teleoperar con el teclado:** quería mover el robot con las flechas para sacar los puntos de la calibración, pero el código del ejercicio redirige la consola y no se puede leer el teclado. Lo solucioné calibrando de forma automática con el láser.

2. **La imagen del mapa no salía en la web:** el publicador del topic era una variable local y se destruía al salir de la función. Además, `WebGUI.getMap` no me devolvía el mapa. Al final cargo el PNG con `cv2.imread` y lo enseño con `WebGUI.showNumpy`.

3. **Calibración borrosa:** las primeras lecturas del láser salían como arcos, porque el robot medía mientras giraba. Lo arreglé parando el robot antes de cada medida y teniendo en cuenta que el láser está 13.9 cm por delante del centro.

4. **El icono del robot salía desplazado:** en el panel del ejercicio, el icono del robot aparece unos 20 px desplazado hacia arriba a la izquierda. Esto es cosa de la interfaz y no de la matriz: el círculo verde que pinto yo sí coincide con la posición real.

5. **El robot hacía eses:** el controlador era demasiado agresivo para el retardo de las ruedas. Lo sustituí por un PD más suave que primero gira parado y luego avanza.

6. **Se pasaba del destino y no paraba:** solo comprobaba la distancia al punto, así que, si se pasaba, seguía avanzando. Lo cambié para medir cuánto ha avanzado sobre la recta del tramo.

7. **Se quedaba atascado contra la pared:** al ser la casilla del mismo tamaño que el robot, a veces chocaba antes de llegar al centro y se quedaba empujando. Añadí una detección de atasco: si lleva 2 segundos sin avanzar, da el tramo por terminado y sigue con la ruta.

8. **Paraba en mitad de las rectas:** partía los tramos rectos cada pocas casillas. Lo arreglé juntando todas las casillas alineadas en un único tramo.

9. **Láser:** en una versión anterior usaba los rayos del frente del láser (del 85 al 95) para detectar obstáculos y marcar esa casilla como ocupada. Complicaba mucho el código, así que lo quité: con el mapa calibrado y la detección de atasco es suficiente.

# RESULTADO FINAL
Al terminar la ruta, el programa muestra cuántas casillas libres ha limpiado:

```
Fin. Casillas limpias: XX de XX
```

Resultado: **XX %** de la casa limpia.

![Imagen_resultado](https://github.com/Eliasmtain11/Robotica_Movil/blob/main/Images/Resultado_vacuum_loc.png)

### Video de ejemplo
[![Ver video en YouTube](https://img.youtube.com/vi/ID_DEL_VIDEO/0.jpg)](https://www.youtube.com/watch?v=ID_DEL_VIDEO)