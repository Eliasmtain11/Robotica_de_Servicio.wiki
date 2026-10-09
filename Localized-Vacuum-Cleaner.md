# DETALLES DE LA PRÁCTICA
En esta práctica tenemos que programar una aspiradora **autolocalizada**: el robot sabe en todo momento dónde está (`x`, `y` y `yaw`) y además tenemos el mapa de la casa en una imagen de 1012 x 1012 píxeles. Con eso, la idea es planificar una ruta que pase por toda la casa y recorrerla sin chocarse con nada.

La práctica la hemos dividido en 4 partes:
1. **Registro del sistema de referencia:** relacionar el mundo de Gazebo con el mapa.
2. **Rejilla:** dividir el mapa en casillas y decidir cuáles están libres.
3. **Ruta:** calcular el recorrido completo con el algoritmo *BSA* (*Backtracking Spiral Algorithm*).
4. **Navegación:** recorrer la ruta con dos controladores **PD**, uno para girar y otro para ir recto.

# DESARROLLO DE LA PRÁCTICA

## 1. Registro del sistema de referencia
El robot nos da su posición en metros, pero el mapa va en píxeles. Así que lo primero es saber qué píxel del mapa corresponde a cada punto del mundo.

Para eso hay que **relacionar puntos**: ponemos el robot en un sitio de la casa, apuntamos su posición en el mundo y buscamos en qué píxel del mapa está. Relacionar los dos sistemas de coordenadas es lo que se llama ***registro del sistema de referencia***.

Con esas parejas de puntos (*mundo ↔ mapa*) sacamos la **matriz de transformación**, que hace a la vez el escalado, la rotación y la traslación. Con su inversa hacemos el camino contrario, de píxeles a metros. En el código son las funciones `mundo_a_mapa` y `mapa_a_mundo`.

**Cuantos más puntos, mejor.** Con pocos puntos, un error al medir uno de ellos desplaza todo el mapa. Con muchos puntos repartidos por la casa, los errores se compensan entre sí. Por eso calculamos la matriz por **mínimos cuadrados**, que busca la matriz que mejor encaja con *todos* los puntos a la vez.

En nuestro caso cogimos **9 puntos** repartidos por la casa. Para no tener que buscar el píxel a ojo usamos el láser: en cada punto el robot se paraba, giraba 90° cuatro veces y miraba dónde estaban las paredes. Ese dibujo lo encajábamos con las paredes del mapa, y así sacábamos el píxel exacto. Al final, el error de cada punto es de más o menos **1 cm**.

![Imagen_registro](https://github.com/Eliasmtain11/Robotica_de_Servicio/blob/main/Registro_vacuum_loc.png?raw=true)

## 2. Tamaño del robot y de las casillas
Mirando el modelo del robot (`create_body.dae`) vimos que mide unos **0.35 m** de diámetro contando el parachoques. Por eso las casillas miden **`L = 0.35 m`**, lo mismo que el robot. Así, cada vez que el robot pasa por el centro de una casilla, la limpia entera y no quedan franjas sin limpiar entre una pasada y otra.

La rejilla se centra en el punto de salida del robot, `(-1, 1.5)`, para que empiece justo en el centro de una casilla. Además, con `OFFSET_X` y `OFFSET_Y` podemos mover la rejilla unos píxeles para que las casillas encajen mejor con las paredes.

## 3. ¿Qué casillas están libres?
Esta parte la hacemos en tres pasos:

**1. Tapar las mesas.** En el mapa, las mesas y las sillas solo aparecen como puntitos negros: sus *patas*. Si no hacemos nada, el robot intenta pasar por debajo y se choca con ellas. La función `tapar_mesas` busca las manchas negras pequeñas, junta las que están a menos de `MESA_MAX` (1 m) y rellena de negro el rectángulo que ocupan. Así cada mesa, con sus sillas, se convierte en un bloque y el robot nunca pasa por debajo.

**2. Erosionar el espacio libre.** El mapa no coincide exactamente con Gazebo: en algunas paredes hay unos centímetros de diferencia. Como además el robot mide lo mismo que la casilla, cualquier error así es un choque seguro. Por eso, antes de decidir qué casillas están libres, **engordamos** las paredes y los obstáculos `MARGEN` = 4 cm (con `cv2.dilate`), que es lo mismo que *erosionar* la zona blanca. Así el robot siempre deja un pequeño hueco con las paredes.

**3. Contar el porcentaje.** Para cada casilla contamos cuántos píxeles son obstáculo y cuántos hay en total. Si el porcentaje es mayor o igual que `OCUPADO_MIN` (5 %), la casilla está **ocupada**; si no, está **libre**.

En el mapa, las paredes y las mesas salen en **negro**, las casillas ocupadas en **azul** y la rejilla en **gris**.

![Imagen_rejilla](https://github.com/Eliasmtain11/Robotica_de_Servicio/blob/main/Rejilla_vacuum_loc.png?raw=true)

## 4. Algoritmo BSA
La función `calcular_ruta` calcula **toda la ruta de una vez**, con el robot parado, antes de empezar a moverse. Lo único que hace es *simular* el recorrido sobre la rejilla. Usa una lista de direcciones en orden de prioridad:

```python
PRIORIDAD = [N, E, O, S]
```

Y sigue estas reglas:

1. **Seguir recto.** El robot va en la dirección actual mientras la casilla de delante esté libre.
2. **Girar por prioridad.** Cuando la casilla de delante está ocupada (una pared o una casilla ya limpia), prueba la **siguiente** dirección de la lista. Si esa también está ocupada, la siguiente, y así hasta encontrar una libre.
3. **Guardar vecinos.** En cada casilla por la que pasa, guarda las de **arriba, abajo, izquierda y derecha** que estén libres (sin diagonales). Es una lista que nunca se borra: son los posibles *puntos de retorno*.
4. **Punto crítico y salto.** Cuando no puede ir en ninguna dirección, ha llegado a un ***punto crítico***. Entonces busca en la lista de vecinos el **más cercano** (distancia euclídea) por el que todavía no haya pasado, y va hasta él por el camino más corto con una búsqueda en anchura (**BFS**). Ese camino solo pasa por casillas libres, así que **nunca atraviesa una pared**. Desde ahí sigue con las reglas 1 y 2.
5. **Fin.** Cuando no queda ningún vecino sin pasar, la ruta está completa.

Las casillas por las que ya ha pasado hacen de *obstáculos virtuales*: no vuelve a pasar por ellas, salvo cuando tiene que saltar a un punto de retorno.

La ruta se pinta en el mapa: en **rojo** los tramos rectos y en **amarillo** los saltos.

![Imagen_BSA](https://github.com/Eliasmtain11/Robotica_de_Servicio/blob/main/BSA_vacuum_loc.png?raw=true)

## 5. Navegación
Con la ruta calculada, la función `seguir_ruta` la recorre:

* **Tramos rectos.** Primero junta las casillas seguidas que están en línea recta, para que el robot no se pare en cada casilla.
* **Girar.** En cada casilla de giro el robot se para y gira sobre sí mismo hasta el ángulo del siguiente tramo (casi siempre 90°, -90° o 180°) con el **PD de giro**. La parte **P** lo lleva hacia el ángulo y la parte **D** lo frena al acercarse, para que no se pase. El giro termina cuando el error es menor de `0.5°`.
* **Avanzar recto.** Va a velocidad constante (`V_MAX` = 0.15 m/s) y el **PD de recta** le mantiene el rumbo exacto del tramo. Así va paralelo a las casillas y nunca en diagonal.
* **Llegar.** Mide cuánto ha avanzado *sobre la recta*, no la distancia al punto, así que sabe exactamente cuándo ha llegado al centro de la casilla de giro.
* **Pintar.** Cada casilla por la que pasa se pinta de **azul**.

Todas las constantes están en la parte de arriba del código, por si queremos cambiar el `tamaño de la casilla`, el `margen`, las `velocidades`, las `ganancias de los PD`, los `offsets`...

## Problemas que nos hemos encontrado
1. **Se chocaba con las mesas:** en el mapa las mesas son solo puntos (las patas) y el robot intentaba pasar por debajo. Lo arreglamos rellenando cada mesa con sus sillas como un bloque.
2. **Se chocaba aunque en el mapa parecía que no:** algunas paredes del mapa están unos centímetros desplazadas respecto a Gazebo. Lo arreglamos engordando los obstáculos 4 cm antes de decidir qué casillas están libres.
3. **Se pasaba de las casillas de giro:** `HAL.getPose3d()` nos daba la posición con retraso, porque el HAL atiende menos mensajes de los que le llegan. Lo arreglamos leyendo la odometría directamente y quedándonos siempre con la última.
4. **Acelerar la simulación:** probamos a poner Gazebo más rápido para que las pruebas durasen menos, pero el robot recibía la posición demasiado tarde y se chocaba. Al final hicimos las pruebas en tiempo real.

# RESULTADO FINAL
Al terminar, el programa muestra cuántas casillas ha limpiado:

```
Fin. Casillas limpias: XX de XX
```

Resultado: **XX %** de la casa limpia.

![Imagen_resultado](https://github.com/Eliasmtain11/Robotica_de_Servicio/blob/main/Screenshot%20from%202026-10-09%2021-10-07.png?raw=true)

### Vídeo de ejemplo
[![Ver video en YouTube](https://img.youtube.com/vi/ayuW5GiNug0/0.jpg)](https://www.youtube.com/watch?v=ayuW5GiNug0)