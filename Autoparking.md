# DETALLES DE LA PRÁCTICA

En esta práctica, Autoparking, tenemos que programar un coche para que aparque solo en línea, entre los coches aparcados a su derecha. El coche lleva un LiDAR 3D en el techo y conocemos su posición (`x`, `y` y `yaw`) gracias a la odometría. La idea es avanzar por la calle, encontrar un hueco donde quepamos y meternos en él marcha atrás, quedando recto y centrado.

La práctica la hemos dividido en 5 partes:

1. LiDAR: leer la nube de puntos y quedarnos solo con lo que nos interesa.
2. Aproximación: acercarnos a la fila de coches aparcados.
3. Búsqueda del hueco: comprobar que a nuestra derecha hay sitio para el coche.
4. Maniobra: colocarnos, entrar marcha atrás y enderezar.
5. Ajuste final: meternos más si hace falta y centrarnos en el hueco.

# DESARROLLO DE LA PRÁCTICA

## 1. Lectura del LiDAR

El LiDAR devuelve una nube de miles de puntos `(x, y, z)` en cada lectura. Al principio usábamos `HAL.getLidarData()`, pero convierte cada punto a una lista de Python y era demasiado lento para ir a 20 Hz. Por eso leemos la nube sin convertir con `HAL.lidar_node.get_point_cloud()` y la pasamos a un array de `numpy`, que procesa todos los puntos de golpe.

El LiDAR va girado respecto al coche: su `x` apunta a la derecha y su `y` hacia delante. Además está 1.25 m por delante del centro del coche (`LIDAR_OFFSET`), así que restamos esa distancia para tener los puntos respecto al centro.

De todos los puntos nos quedamos solo con:

* Los que están a la altura de la carrocería de un coche (`Z_MIN` y `Z_MAX`). Así quitamos el suelo y las cosas muy altas.
* Los que no son de nuestro propio coche. El LiDAR también ve nuestro techo y nuestro capó, así que quitamos todo lo que cae dentro de un rectángulo del tamaño del coche, con un pequeño margen.

Como el coche no siempre va perfectamente recto, giramos los puntos a los ejes de la calle con la función `road_points`. Así cada punto tiene una distancia a lo largo de la calle (`along`) y otra hacia la derecha (`road_right`), y los rectángulos que usamos para buscar el hueco no se tuercen aunque el coche esté girado.

Los puntos que usamos se pintan en rojo en la interfaz con `WebGUI.showLidar`. Solo los pintamos una de cada 5 vueltas (`DRAW_EVERY`), porque pintar en todas ralentiza el programa.

## 2. Aproximación a la fila

Al arrancar, el coche no sabe a qué distancia están los coches aparcados. Al principio buscábamos el objeto más cercano a la derecha, pero en la acera hay farolas en fila, y el coche las confundía con un coche aparcado e intentaba arrimarse a ellas.

Por eso el coche empieza yendo recto y solo mira **delante**, no en el lateral. En cuanto el LiDAR ve los primeros puntos de un coche por delante, usamos el más cercano a la derecha, que es el lateral de ese coche, para calcular a qué distancia lateral ponernos. A la derecha solo miramos hasta `AHEAD_WIDTH` (6 m), porque más lejos ya están las farolas.

El objetivo es quedar con nuestro centro a `SIDE_DISTANCE` (1.6 m) del lateral de los aparcados. Para ir a esa distancia sin dar bandazos, el coche gira un ángulo proporcional al error lateral (`K_LATERAL`), limitado a `MAX_TURN` (20°), y un control proporcional de orientación (`K_YAW`) lo lleva a ese ángulo. Cuando el error baja, el coche queda paralelo a la fila.

## 3. Búsqueda del hueco

Para saber si hay hueco nos imaginamos un rectángulo a nuestra derecha, del tamaño de una plaza de aparcamiento:

* `SPOT_LENGTH = 5.5 m` de largo, centrado en nuestro coche.
* `SPOT_WIDTH = 2.0 m` de ancho, en la franja donde están los coches aparcados.

Si no cae ningún punto del LiDAR dentro del rectángulo, el hueco está libre (función `spot_free`). Lo bueno de hacerlo así es que solo cuenta lo que hay dentro del rectángulo, así que da igual que haya coche delante, detrás, los dos o una pared al fondo.

Cuando encontramos el hueco, la función `spot_limits` busca dónde empieza y dónde acaba:

* El final es el culo del coche de delante.
* El principio es el morro del coche de detrás.
* Si no hay coche detrás, no hace falta adelantar al coche de delante: la maniobra empieza con nuestro culo a la altura del suyo, porque detrás tenemos todo el sitio que queramos.

Por pantalla se muestra la longitud del hueco encontrado.

## 4. Maniobra

La maniobra la hacemos con una máquina de estados. Cada estado decide la velocidad, el volante y cuándo pasar al siguiente:

1. Colocarse (`position`). Seguimos paralelos a la fila hasta dejar detrás el espacio que necesita la maniobra (`MANEUVER_SPACE`). En el último tramo bajamos a velocidad de maniobra para no pasarnos.
2. Marcha atrás con el volante a la derecha (`back_right`). La trasera empieza a entrar en el hueco. Seguimos hasta que el coche está girado `ENTRY_ANGLE` (30°) respecto a la calle, o hasta que detrás no queda sitio.
3. Marcha atrás con el volante a la izquierda (`back_left`). El morro entra y el coche se va enderezando hasta quedar recto.
4. Adelante con el volante a la derecha (`forward_right`). Si detrás no queda sitio antes de estar recto, avanzamos para seguir enderezando, y si delante tampoco queda sitio, volvemos a la marcha atrás.

Para saber cuándo parar usamos la distancia de cada parachoques a lo que tiene delante o detrás (`bumper_distances`), con una distancia mínima de `SAFETY` (0.6 m). También calculamos dónde están las esquinas derechas del coche (`right_corners`), para que nunca se metan demasiado hacia la acera (`MAX_DEPTH`).

Las decisiones las tomamos con el ángulo del coche y no con la distancia recorrida. Así, aunque el coche gire más o menos de lo esperado, cada fase acaba cuando de verdad tiene que acabar.

### Control de la velocidad

El plugin del coche cambia la velocidad de golpe, y eso hace que las ruedas patinen. Por eso la función `drive` cambia la velocidad poco a poco, como mucho `ACCEL` (1.5 m/s²) en cada segundo de simulación. Usamos el tiempo de la simulación y no el del reloj, porque en la web la simulación va más lenta que el tiempo real.

Además, nunca mandamos una velocidad de 0: con `v = 0` el plugin pone el volante a la izquierda. Por eso, aunque el coche esté casi parado, mandamos siempre una velocidad mínima (`V_CREEP`).

## 5. Ajuste final y centrado

Cuando el coche ya está recto, comprobamos si ha quedado suficientemente dentro del hueco (`PARK_DEPTH`). Si se ha quedado algo fuera, hace una S hacia delante para meterse más:

1. Retrocede recto hasta el fondo del hueco, para tener sitio delante. Si detrás no hay ningún coche cerca, este paso se salta.
2. Avanza con el volante a la derecha, con el morro hacia la acera.
3. Avanza con el volante a la izquierda hasta quedar recto otra vez.

Como mucho hace `MAX_SHUFFLES` (3) ajustes. Por último, el coche se mueve recto hasta tener el mismo hueco delante que detrás. Si no hay coche detrás, se queda a 1 m del coche de delante.

Todas las constantes están en la parte de arriba del código, por si queremos cambiar las `velocidades`, las `distancias de seguridad`, el `tamaño del hueco` o los `ángulos de la maniobra`.

# Problemas que nos hemos encontrado

1. El LiDAR iba muy lento: `HAL.getLidarData()` convierte cada punto a Python. Lo arreglamos leyendo la nube directamente y procesándola con `numpy`.
2. El coche giraba menos de lo que debería: con el volante a tope describía curvas más abiertas de lo que esperábamos, así que las maniobras calculadas por distancia no salían y el coche se quedaba torcido o fuera del hueco. Lo arreglamos decidiendo cada fase por el ángulo real del coche y añadiendo las S de ajuste al final.
3. Las ruedas patinaban al cambiar de velocidad de golpe. Lo arreglamos cambiando la velocidad poco a poco.
4. Con velocidad 0 el volante se iba a la izquierda, así que nunca mandamos una velocidad nula.
5. Las farolas nos confundían: al buscar los coches aparcados en el lateral, el coche se arrimaba a las farolas. Lo arreglamos haciendo la aproximación solo con los puntos que ve delante.
6. Con solo un coche delante y ninguno detrás, el coche intentaba adelantarlo entero para empezar la maniobra y chocaba con el bordillo del final de la calle. Lo arreglamos empezando la marcha atrás antes cuando no hay coche detrás.

# Vídeo de ejemplo

Aparcamiento entre dos coches:

[PEGAR AQUÍ EL VÍDEO 1]

Aparcamiento con solo un coche delante:

[PEGAR AQUÍ EL VÍDEO 2]