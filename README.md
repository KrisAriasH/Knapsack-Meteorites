#  Buscador de Meteoritos y Optimizador de Carga de Nave

Proyecto en Java que procesa una imagen para detectar meteoritos, calcula su peso y valor, y selecciona de forma óptima cuáles cargar en una nave espacial sin superar su capacidad, maximizando el valor total transportado mediante un enfoque tipo problema de la mochila (Knapsack 0/1).
##  ¿De qué trata?

El programa recibe una imagen (representada como una matriz de píxeles) en la que los meteoritos aparecen como manchas de color sobre un fondo:

1. **`Telescopio`** recorre la imagen píxel por píxel usando un algoritmo de *flood fill* (relleno por inundación) para:
   - Identificar el **borde** de cada meteorito.
   - Calcular su **peso** (cantidad de píxeles que ocupa).
   - Calcular su **valor/precio** contando las "manchas" (grupos de píxeles de un color distinto al fondo y al borde) dentro de cada meteorito.
2. **`Nave`** recibe la lista de pesos y valores, y resuelve el clásico **problema de la mochila (knapsack) mediante programación dinámica** para escoger el subconjunto de meteoritos que maximiza el valor total sin superar la carga máxima indicada por el usuario.
3. **`Main`** coordina todo el flujo: pide el archivo de imagen, pide la carga máxima de la nave, muestra el inventario final (en pantalla o en un archivo `Resultado.txt`) y dibuja una imagen resaltando los meteoritos seleccionados.

Las clases de apoyo son:
- **`Meteorito`**: modela cada meteorito (borde, peso, valor, coordenadas).
- **`Vector`**: lista dinámica de objetos `Meteorito` (implementación propia, similar a un `ArrayList`).
- **`Imagen`** (incluida en `Imagen.jar`): librería del curso para leer, representar como matriz de enteros y dibujar imágenes. No se modifica; solo se usa.

##  Requisitos

- **JDK 8 o superior** instalado (`javac` y `java` disponibles en la terminal).
- El archivo `Imagen.jar` (ya incluido en este repositorio) debe mantenerse en la misma carpeta que las clases.
- Un entorno gráfico (el programa abre una ventana para dibujar la imagen final), o BlueJ si prefieres trabajar con IDE gráfico — el proyecto incluye `package.bluej` para abrirlo directamente en **BlueJ**.

##  Cómo compilar desde la terminal

```bash
# 1. Compilar incluyendo Imagen.jar en el classpath
javac -cp Imagen.jar *.java

# 2. Ejecutar (Linux/Mac)
java -cp .:Imagen.jar Main

# 2. Ejecutar (Windows)
java -cp .;Imagen.jar Main
```


##  Uso del programa

Al ejecutarlo, el programa pedirá en consola:

1. **Nombre del archivo de imagen** a analizar (por ejemplo, uno de los incluidos: `meteoritos.png`, `meteoritos20.png`, `mini.png`).
   > También puedes pasar el nombre del archivo como argumento: `java -cp .:Imagen.jar Main meteoritos.png`
2. **Carga máxima de la nave** (número entero).
3. Si deseas ver el resultado **en pantalla** o **guardarlo en un archivo de texto** (`Resultado.txt`).

El programa mostrará una tabla con: ID del meteorito, valor, peso y la posición (fila, columna) de su centro en la imagen, junto con la capacidad usada y el valor total de la carga. Finalmente se abrirá una ventana gráfica mostrando la imagen con los meteoritos elegidos resaltados.

##  Estructura del proyecto

```
    Knapsack-Meteorites/
├── Main.java           # Punto de entrada, flujo del programa
├── Telescopio.java     # Detección de bordes y manchas (flood fill)
├── Meteorito.java      # Modelo de un meteorito
├── Nave.java            # Algoritmo de la mochila (knapsack) para elegir carga
├── Vector.java           # Lista dinámica propia de Meteoritos
├── Imagen.jar             # Librería del curso para leer/dibujar imágenes
├── meteoritos.png          # Imagen de ejemplo
├── meteoritos20.png         # Imagen de ejemplo
├── mini.png                  # Imagen de ejemplo
├── package.bluej               # Proyecto de BlueJ
└── doc/                          # Documentación JavaDoc generada
```

##  Documentación adicional

Este repositorio incluye documentación **JavaDoc** generada en la carpeta `doc/`. Ábrela con tu navegador desde `doc/index.html` para ver el detalle de cada clase y método.

##  Autores

Ariel Solis, Ximena Méndez, Krisly Arias

