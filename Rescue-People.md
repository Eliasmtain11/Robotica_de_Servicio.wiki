# DETALLES DE LA PRÁCTICA

En esta práctica, **Rescue People**, tenemos que programar un dron para buscar personas en el mar. Partimos de un barco y conocemos unas coordenadas GPS aproximadas de la zona donde perdimos la comunicacion con el avion. La idea es llegar hasta allí, recorrer la zona con una trayectoria en espiral y utilizar las cámaras para detectar caras.

Además, simulamos una batería: cuando hace falta recargar, el dron vuelve al barco y después retoma la búsqueda desde el punto donde la dejó. Al terminar, regresa a la base y muestra las posiciones estimadas de las personas encontradas.

La práctica la hemos dividido en 5 partes:

1. **Coordenadas:** pasar de GPS a metros tomando el barco como origen.
2. **Recorrido:** generar una espiral alrededor de la zona de búsqueda.
3. **Movimiento:** seguir la espiral con control de velocidad y aceleración limitada.
4. **Detección:** buscar caras girando las imágenes y estimar su posición.
5. **Batería:** volver a la base, recargar y continuar la búsqueda.

# DESARROLLO DE LA PRÁCTICA

## 1. De coordenadas GPS a metros

Las posiciones del barco y de los supervivientes están expresadas en grados, minutos y segundos. Primero, la función `dms` las convierte a grados decimales.

Después, `gps_to_xy` transforma esas coordenadas en distancias en metros usando una aproximación local de la superficie terrestre. Tomamos el **barco como origen `(0, 0)`**, con el eje **x hacia el Este** y el eje **y hacia el Norte**. El código supone que estos ejes coinciden con los del simulador.

Así obtenemos `CENTER`, el centro de la zona de búsqueda. La función inversa, `xy_to_gps`, permite convertir las posiciones estimadas de las víctimas a coordenadas GPS para mostrarlas al finalizar.

## 2. Trayectoria de búsqueda en espiral

Para recorrer la zona usamos una **espiral de Arquímedes**: el radio aumenta conforme avanzamos en el ángulo. La separación entre vueltas se mantiene constante.

```python
B = LANE / (2 * math.pi)
r = B * th
```

La función `spiral_point` calcula cada punto de la espiral alrededor de `CENTER`.

Las constantes principales son:

* **`ALT = 3.0 m`:** altura de vuelo.
* **`RADIUS = 20.0 m`:** radio máximo de búsqueda.
* **`LANE = 2.0 m`:** separación entre vueltas consecutivas.
* **`R_START = 1.5 m`:** radio inicial de la espiral.

La separación de 2 metros busca que las pasadas de la cámara se solapen. Empezamos la espiral a 1.5 metros del centro porque, muy cerca del origen, la trayectoria exige cambios de dirección más rápidos.

El dron primero se desplaza al centro con el detector apagado. Después activa la detección y empieza a seguir la espiral. Por tanto, la cobertura del pequeño disco central depende del campo de visión de la cámara durante las primeras vueltas.

## 3. Control del movimiento

Usamos dos formas de mover el dron, según la fase de la misión.

**Trayectos de ida y vuelta.** La función `fly_to` utiliza `HAL.set_cmd_pos` para ir a una posición concreta. Se usa para llegar a la zona de búsqueda, regresar al barco y volver al punto de reanudación. Considera alcanzado el destino cuando la distancia tridimensional es menor de `0.7 m`.

**Seguimiento de la espiral.** La función `spiral_search` utiliza `HAL.set_cmd_mix` para mandar velocidades horizontales, mantener la altura y dar una consigna nula de velocidad de giro. El control combina:

1. **Velocidad tangente:** lleva al dron en la dirección de avance de la espiral.
2. **Corrección proporcional:** lo acerca al punto de referencia si se separa de la trayectoria.

```python
v_des = speed * tangent / np.linalg.norm(tangent) + KP * err
```

La velocidad nominal es **`SPEED = 1.0 m/s`** y la velocidad comandada se limita a **`VMAX = 1.5 m/s`**. Además, limitamos el cambio de velocidad con **`ACCEL = 0.4 m/s²`**, para que el arranque y los cambios de dirección sean progresivos.

El punto de referencia también adapta su avance: si el dron se queda atrás, la variable `lag` reduce la velocidad con la que progresa el ángulo de la espiral. Si el error llega a 3 metros, la referencia deja de avanzar hasta que el dron se acerque.

## 4. Detección de caras girando la imagen

Para detectar personas usamos el clasificador Haar de caras frontales de OpenCV. Como las caras pueden aparecer orientadas de distintas maneras en la imagen, la función `detect` prueba varias rotaciones.

El proceso es el siguiente:

1. **Convertir a gris.** El detector trabaja sobre la imagen en escala de grises.
2. **Girar la imagen.** Se prueban hasta **`N_ROT = 8`** orientaciones, separadas 45°.
3. **Buscar caras.** Se utiliza `detectMultiScale`, con tamaños entre **20 y 80 píxeles**.
4. **Recuperar la posición original.** La transformación inversa lleva las esquinas de cada detección a la imagen sin girar.
5. **Filtrar por color.** La función `is_skin` comprueba que, alrededor de la detección, el canal rojo supere al azul en más de 10 unidades. Es una heurística sencilla para descartar algunas detecciones sobre el mar; no garantiza que cada resultado sea una cara.

Cuando una rotación produce detecciones válidas, se devuelven esas caras y se dejan de probar las demás. Además, el ángulo por el que empieza la búsqueda cambia entre iteraciones para no dar siempre prioridad a la misma orientación.

La **cámara ventral** se procesa en cada iteración de búsqueda y se utiliza para localizar personas. La **cámara frontal** se procesa una vez cada tres iteraciones y sus detecciones solo se dibujan: no se añaden a la lista de víctimas.

## 5. Posición de las víctimas y detecciones repetidas

Detectar una cara nos da una posición en píxeles, pero necesitamos una posición en metros. La función `pixel_to_world` hace esa conversión utilizando:

* La altura actual del dron.
* El campo de visión horizontal de la cámara, **`HFOV = 1.047 rad`**.
* El desplazamiento de la cara respecto al centro de la imagen.
* La posición y el ángulo `yaw` del dron.

Primero se calcula una escala aproximada de metros por píxel. Después se transforma el desplazamiento de la imagen al sistema de coordenadas del mundo. Este cálculo supone una cámara orientada hacia abajo y una superficie aproximadamente plana.

Como una persona aparece en varias imágenes consecutivas, `save_victim` compara cada detección con las posiciones ya guardadas. Si está a menos de **`SAME_VICTIM = 2.5 m`** de una posición conocida, la considera la misma víctima y actualiza su posición media. Si está más lejos de todas, añade una nueva.

Así reducimos los duplicados, aunque dos personas muy próximas podrían agruparse como una sola.
