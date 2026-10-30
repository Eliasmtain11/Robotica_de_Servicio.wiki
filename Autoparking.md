# Autoparking: cómo enseñamos a un coche a aparcar solo

> En esta práctica hemos desarrollado un sistema de aparcamiento autónomo en línea. El coche es capaz de observar su entorno, encontrar un hueco libre y ejecutar la maniobra hasta quedar recto y centrado.

**Tecnologías utilizadas:** Python · NumPy · LiDAR 3D · Odometría · HAL · WebGUI

---

## El reto: aparcar sin intervención humana

Aparcar parece una única acción, pero para un vehículo autónomo es una sucesión de pequeñas decisiones. Primero tiene que comprender qué hay a su alrededor, después localizar un espacio suficientemente grande y, por último, controlar la velocidad y la dirección durante toda la maniobra.

El objetivo de esta práctica es programar un coche para que aparque solo en línea entre los vehículos situados a su derecha. Para orientarse utiliza dos fuentes de información:

- Un **LiDAR 3D**, que produce una nube con miles de puntos del entorno.
- La **odometría**, que indica la posición del coche (`x`, `y`) y su orientación (`yaw`).

Con estos datos, el programa divide el aparcamiento en cinco etapas:

1. Interpretar la información del LiDAR.
2. Acercarse a la fila de coches aparcados.
3. Buscar un hueco libre.
4. Entrar marcha atrás y enderezar el vehículo.
5. Ajustar la profundidad y centrarse en la plaza.

---

## 1. Cómo ve el coche su entorno

El proceso comienza con `HAL.getLidarData()`. Esta función devuelve una nube de puntos en tres dimensiones, donde cada punto contiene sus coordenadas `x`, `y` y `z`.

El programa transforma esos datos en una representación más fácil de utilizar. Primero selecciona los puntos que se encuentran a la altura de la carrocería y expresa sus coordenadas respecto al centro del vehículo. Después utiliza `road_points()` para alinear todas las mediciones con los ejes de la calle.

De esta manera, cada objeto puede describirse mediante dos valores muy sencillos:

- **`along`**: distancia a lo largo de la calle.
- **`road_right`**: distancia hacia la derecha del coche.

Esta transformación es importante porque los rectángulos usados para buscar una plaza permanecen alineados con la carretera incluso cuando el coche está girado.

Para procesar la nube de puntos se utiliza **NumPy**. En lugar de estudiar cada punto individualmente, el programa aplica las operaciones a todos los datos de una sola vez. Los puntos seleccionados también se muestran periódicamente en rojo mediante `WebGUI.showLidar()`, lo que permite observar qué parte del entorno está utilizando el sistema.

---

## 2. Aproximación a la fila de vehículos

Al comenzar, el coche avanza en línea recta hasta encontrar una referencia delante. Cuando detecta el primer vehículo aparcado, calcula la distancia lateral hasta su carrocería y comienza a aproximarse suavemente a la fila.

El objetivo es mantener el centro del coche a **1,6 metros** del lateral de los vehículos estacionados. Para lograrlo se combinan dos controles:

- Un control lateral, que corrige la distancia respecto a la fila.
- Un control de orientación, que hace que el coche vuelva a quedar paralelo a la calle.

El giro se limita a un máximo de **20 grados** para evitar movimientos demasiado bruscos. A medida que disminuye el error lateral, también disminuye la corrección del volante.

---

## 3. Cómo encuentra una plaza libre

Mientras avanza en paralelo a la fila, el coche imagina un rectángulo a su derecha con el tamaño mínimo de una plaza:

| Parámetro | Valor |
| --- | ---: |
| Longitud del hueco | 5,5 m |
| Anchura comprobada | 2,0 m |
| Distancia lateral a la fila | 1,6 m |

La función `spot_free()` comprueba si algún punto del entorno cae dentro de ese rectángulo. Si no hay puntos, la zona se considera libre.

Cuando aparece un hueco, `spot_limits()` busca sus límites:

- El final del hueco corresponde a la parte trasera del coche situado delante.
- El principio corresponde a la parte delantera del coche situado detrás.

Este planteamiento permite utilizar la misma lógica en tres situaciones diferentes: una plaza entre dos coches, un espacio con un único vehículo delante o un espacio con un único vehículo detrás.

---

## 4. La maniobra de aparcamiento

El aparcamiento se controla mediante una **máquina de estados**. Cada estado tiene una misión concreta y define la velocidad, el giro y la condición necesaria para pasar al siguiente.

### Colocación inicial

Después de detectar el hueco, el coche continúa avanzando hasta dejar detrás el espacio necesario para maniobrar. En el último tramo reduce la velocidad para no sobrepasar el punto de inicio.

### Entrada de la parte trasera

El coche comienza a retroceder con el volante girado hacia la derecha. La parte trasera entra en la plaza mientras aumenta el ángulo respecto a la calle.

La primera fase termina cuando el vehículo alcanza aproximadamente **30 grados** de orientación.

### Contravolante y alineación

Al alcanzar ese ángulo, el volante cambia hacia la izquierda. El morro entra progresivamente en el hueco y el coche comienza a quedar paralelo a la acera.

Si se reduce demasiado el espacio disponible durante esta fase, el vehículo puede avanzar con el giro adecuado y volver a retroceder. De esta manera completa la alineación mediante pequeños movimientos controlados.

### La trayectoria en forma de S

La siguiente animación permite entender visualmente la trayectoria que sigue el vehículo:

[![Animación de una maniobra de aparcamiento en línea](https://commons.wikimedia.org/wiki/Special:Redirect/file/ParallelParkingAnimation2.gif)](https://commons.wikimedia.org/wiki/File:ParallelParkingAnimation2.gif)

*Animación de Itzuvit y Chris 73, disponible en [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:ParallelParkingAnimation2.gif) con licencia CC BY-SA 3.0.*

---

## 5. Seguridad durante el movimiento

La función `bumper_distances()` calcula continuamente el espacio disponible delante y detrás de los parachoques. El sistema mantiene una distancia mínima de seguridad de **0,6 metros**.

También se calcula la posición de las dos esquinas derechas del vehículo. Esto permite controlar hasta dónde entra el coche en la plaza y mantener una profundidad adecuada respecto al lateral de la fila.

La velocidad de búsqueda es de **1,2 m/s**, mientras que durante la maniobra se reduce a **0,45 m/s**. Además, `drive()` modifica la velocidad de forma progresiva, con una aceleración máxima de **1,5 m/s²**, para conseguir movimientos más suaves.

---

## 6. Ajuste final y centrado

Una vez que el coche vuelve a estar recto, el programa comprueba si ha entrado lo suficiente en la plaza. Si todavía está algo desplazado hacia el exterior, realiza un pequeño ajuste en forma de S:

1. Retrocede en línea recta para ganar espacio delante.
2. Avanza girando el morro hacia la plaza.
3. Cambia el sentido del volante hasta quedar recto otra vez.

El sistema puede repetir este ajuste hasta tres veces. Finalmente, compara el espacio libre delante y detrás y se mueve en línea recta hasta quedar centrado.

Cuando no existe un coche detrás, utiliza el vehículo delantero como referencia y termina aproximadamente a un metro de él.

---

## El principal reto: el giro real del coche

La mayor dificultad de la práctica fue que el vehículo describía curvas más abiertas de lo esperado. Por este motivo, una maniobra calculada únicamente a partir de la distancia recorrida podía terminar con el coche torcido o demasiado fuera del hueco.

La solución fue utilizar el **ángulo real del vehículo** para decidir cuándo debe terminar cada fase. El coche no cambia de estado porque haya recorrido una distancia fija, sino porque ha alcanzado la orientación necesaria.

También se incorporaron pequeños ajustes en S al final del aparcamiento. Así, el sistema puede corregir la posición basándose en lo que el vehículo está haciendo realmente y no solamente en una trayectoria teórica.

---

## Parámetros principales

Las constantes situadas al principio del código permiten modificar fácilmente el comportamiento del vehículo:

| Constante | Valor | Función |
| --- | ---: | --- |
| `SIDE_DISTANCE` | 1,6 m | Separación respecto a la fila |
| `SPOT_LENGTH` | 5,5 m | Longitud mínima de la plaza |
| `SPOT_WIDTH` | 2,0 m | Anchura de la zona comprobada |
| `ENTRY_ANGLE` | 30° | Ángulo para iniciar el contravolante |
| `SAFETY` | 0,6 m | Distancia mínima de seguridad |
| `V_SEARCH` | 1,2 m/s | Velocidad durante la búsqueda |
| `V_MANEUVER` | 0,45 m/s | Velocidad durante el aparcamiento |
| `MAX_SHUFFLES` | 3 | Número máximo de ajustes finales |

---

## Demostraciones

### Aparcamiento entre dos coches

En esta prueba se observa el proceso completo: detección del hueco, colocación, entrada marcha atrás, alineación y centrado final.

[![Vídeo: aparcamiento entre dos coches](https://img.youtube.com/vi/5eju94qMdoM/hqdefault.jpg)](https://youtu.be/5eju94qMdoM)

[Ver el vídeo en YouTube](https://youtu.be/5eju94qMdoM)

### Aparcamiento con un único coche delante

El vehículo delantero sirve como referencia para localizar el final de la plaza. Como la parte trasera está libre, el sistema puede comenzar la maniobra sin necesitar un segundo vehículo que delimite el hueco.

[![Vídeo: aparcamiento con un coche delante](https://img.youtube.com/vi/qY7PlPv-31k/hqdefault.jpg)](https://youtu.be/qY7PlPv-31k)

[Ver el vídeo en YouTube](https://youtu.be/qY7PlPv-31k)

### Aparcamiento con un único coche detrás

En este caso, el coche situado detrás marca el inicio del hueco. El sistema utiliza esa referencia para colocarse, ejecutar la entrada y ajustar después su posición final.

[![Vídeo: aparcamiento con un coche detrás](https://img.youtube.com/vi/30KMLosdF1s/hqdefault.jpg)](https://youtu.be/30KMLosdF1s)

[Ver el vídeo en YouTube](https://youtu.be/30KMLosdF1s)

---

## Conclusión

El resultado de la práctica no depende de memorizar una trayectoria rígida. El coche observa el entorno, toma una decisión y comprueba el resultado antes de continuar.

El LiDAR aporta la información espacial, la odometría mantiene una referencia estable y la máquina de estados transforma una maniobra compleja en una secuencia de objetivos pequeños. Gracias a esta combinación, el mismo programa puede resolver diferentes configuraciones del hueco y terminar con el vehículo recto, dentro de la plaza y correctamente centrado.

