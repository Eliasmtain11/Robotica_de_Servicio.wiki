# DETALLES DE LA PRÁCTICA
Se nos pide programar un robot aspiradora **con localización**: el robot conoce en todo momento su posición en la casa (`HAL.getPose3d()`) y tenemos el mapa de la casa. El objetivo es limpiar la mayor superficie posible.  
Para ello usamos el algoritmo **BSA (Backtracking Spiral Algorithm)** sobre una rejilla de casillas y una máquina de estados para la navegación.

**Estados:**
* **Elegir:** Con el robot parado, decide el siguiente camino: seguir la espiral o, si no puede, volver a un punto de retorno.
* **Seguir:** El robot recorre el camino por tramos rectos con un controlador PD. Si el láser detecta un obstáculo o se atasca, vuelve a **Elegir**.
* **Fin:** No quedan casillas sucias a las que llegar y el robot se para.

# DESARROLLO DE LA PRACTICA

## 1. Relación entre el mapa y el mundo
Lo primero fue relacionar las coordenadas de Gazebo (metros) con los píxeles del mapa (1012 x 1012 px). Usamos una **matriz de transformación** en coordenadas homogéneas, que hace a la vez la escala, la rotación y la traslación:

```
[col ]       [x]
[fila] = T · [y]
[ 1  ]       [1]
```

La primera versión de la matriz la sacamos del propio código del ejercicio (≈ 101.2 px/m) y la comprobamos con el láser.  
Después vimos que el mapa estaba algo desplazado, así que hicimos un programa de calibración: el robot se para en 10 sitios, en cada uno gira 4 veces 90° tomando lecturas del láser y busca en qué posición del mapa encajan esas lecturas con las paredes. Así obtenemos parejas **punto del mundo ↔ píxel del mapa**, y con ellas calculamos la matriz por **mínimos cuadrados**:

```python
T = np.array([[-99.9363, -0.3155, 577.67],
              [-0.4528, 100.7390, 417.86],
              [0.0, 0.0, 1.0]])
```

Con 9 puntos medidos, el error de cada punto es menor de 1.2 px (≈ 1 cm). La inversa de esta matriz nos permite pasar de píxel a metros.

## 2. Tamaño del robot
Para saber cuánto mide el robot miramos su modelo 3D (`create_body.dae`). La malla está en pulgadas (escala `0.0254`) y su radio es de 6.495 pulgadas:

* Radio del cuerpo: 6.495 × 0.0254 = **0.165 m**
* Diámetro con los parachoques: **≈ 0.35 m** (≈ 35 px en el mapa)

## 3. Rejilla
Dividimos el mapa en casillas de **0.35 m** (el tamaño del robot), colocadas de forma que el robot empiece justo en el centro de una casilla.
* Si una casilla tiene algún píxel de pared, se marca como **ocupada**.
* Las casillas limpias se pintan de **azul**, pero solo su parte blanca: con una máscara, las paredes se quedan en negro.

![Imagen_rejilla](https://github.com/Eliasmtain11/Robotica_Movil/blob/main/Images/Rejilla_vacuum_loc.png)

## 4. Algoritmo BSA
* **Espiral:** En cada casilla el robot prueba **izquierda, recto y derecha** respecto a su dirección y va a la primera casilla sucia. Así va siempre pegado a lo ya limpio o a la pared, haciendo espirales.
* **Obstáculos virtuales:** Las casillas ya limpias se tratan como si fueran pared, para no repetirlas.
* **Puntos de retorno:** Las casillas sucias que deja al lado (arriba, abajo, izquierda y derecha) se guardan en una lista.
* **Punto crítico:** Cuando no puede ir ni a la izquierda, ni recto, ni a la derecha, la espiral ha terminado.
* **Backtracking:** Busca el punto de retorno más cercano, va hasta él por el camino más corto (**BFS**) y empieza otra espiral.

En el mapa se pinta el camino que va a seguir: en **rojo** la espiral y en **amarillo** la vuelta a un punto de retorno.

![Imagen_BSA](https://github.com/Eliasmtain11/Robotica_Movil/blob/main/Images/BSA_vacuum_loc.png)

## 5. Navegación
* Las casillas que están en línea recta se juntan en un único tramo, para que el robot no pare en cada casilla.
* Primero **gira parado** hasta mirar hacia el final del tramo y después **avanza** usando un **controlador PD** sobre el error de ángulo. La parte derivativa frena el giro y evita que oscile.
* Si se separa más de **0.10 m** de la recta que une los centros de las casillas, corrige el rumbo para volver a ella.
* Al acercarse al final del tramo, va frenando.
* **Láser:** si algún rayo del frente (del 85 al 95) ve algo a menos de **L/2**, el robot para y esa casilla se marca como obstáculo.

Todas las constantes están en la parte de arriba del código por si queremos modificar el `tamaño de la casilla`, las `velocidades`, las `ganancias del PD`, la `distancia del láser`...

## Fallos y errores en el desarrollo
Durante el desarrollo de la práctica se dieron varios fallos que fuimos solucionando.

1. **Teleoperar con el teclado:** Queríamos mover el robot con las flechas para sacar puntos de calibración, pero el código del ejercicio redirige la consola y no se puede leer el teclado. Lo solucionamos calibrando de forma automática con el láser.

2. **La imagen del mapa no salía en la web:** El publicador del topic era una variable local y se destruía al salir de la función. Al final usamos `WebGUI.showNumpy`.

3. **Calibración borrosa:** Las primeras medidas con el láser salían como arcos, porque el robot medía mientras giraba y el láser y la odometría no llegan a la vez. Lo arreglamos parando el robot antes de cada medida y teniendo en cuenta que el láser está 13.9 cm por delante del centro.

4. **El robot hacía eses:** El controlador era demasiado agresivo para el retardo de las ruedas. Lo sustituimos por un PD más suave que gira primero parado y luego avanza.

5. **Se pasaba del destino y no paraba:** Solo comprobábamos la distancia al punto, así que si se pasaba seguía avanzando. Lo cambiamos para medir cuánto ha avanzado sobre la recta.

6. **Se quedaba atascado contra la pared:** Al ser la casilla del mismo tamaño que el robot, a veces chocaba antes de llegar al centro y se quedaba empujando. Añadimos una detección de atasco: si lleva 2 segundos sin avanzar, da el tramo por terminado.

7. **Paraba en mitad de las rectas:** Partíamos los tramos rectos cada pocas casillas. Lo arreglamos juntando todas las casillas alineadas hasta el siguiente giro.

8. **Error al cargar el mapa:** `WebGUI.getMap` fallaba, así que pasamos a leer la imagen directamente con `cv2.imread`.

## Resultado
Porcentaje limpiado: **XX %**

### Video de ejemplo
[![Ver video en YouTube](https://img.youtube.com/vi/ID_DEL_VIDEO/0.jpg)](https://www.youtube.com/watch?v=ID_DEL_VIDEO)