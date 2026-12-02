# Juego de la Vida en FPGA - Los 5 Magnificos

Integrantes:
Bruno Sebastián Esguerra Corona, Karol Joseph Gutiérrez Velázquez, Juan Manuel Hernández Soto, Alan Abi Rico Medina y Luis Diego Hernández López

Este es nuestro proyecto final, nosotros pusimos a correr el Juego de la Vida en la tarjeta ALINX AX7Z020B y lo mostramos por HDMI a 640x480. Todo lo tenemos en la carpeta game_of_life, partimos del proyecto base del profe y le hicimos los cuatro cambios que nos pidieron, cada cambio lo subimos en su propio commit.

El archivo game_of_life_top.bit no lo subimos al repo porque el .gitignore no lo deja, lo mandamos aparte en la entrega.

---

## Cambio 1: glider nuevo

Que se pidio: nos pidieron poner un glider nuevo en el patron que se carga con KEY1.

Donde: en life_core.vhd, declaramos la constante GLIDER y la agregamos en la funcion init_grid.

Antes y despues:

```vhdl
-- nuevo, abajo de ACORN
constant GLIDER : points_t := (
    (1,0),(2,1),(0,2),(1,2),(2,2));

-- en init_grid, despues del ACORN
g := place(g, GLIDER, 5, 20);
```

Por que funciona: usamos la funcion place, que recorre las coordenadas del patron y pone en 1 cada celda sumandole la posicion que nosotros le pasamos (x0, y0). Lo pusimos en (5, 20), arriba a la izquierda pero abajo del glider gun, porque vimos que ahi no se encima con el gun ni con el acorn que esta abajo a la derecha. Ese tablero es el que se carga cuando presionamos KEY1.

Como lo comprobamos: presionamos KEY1 y nos aparece el glider arriba a la izquierda y lo vemos ir bajando en diagonal, esto lo mostramos en vivo en la presentacion.

Que coordenadas tiene y donde lo pusimos: las cinco celdas son (1,0), (2,1), (0,2), (1,2) y (2,2). Lo pusimos en x = 5, y = 20.

Hacia donde avanza y que pasa en el borde: nosotros vimos que avanza en diagonal de arriba a la izquierda hacia abajo a la derecha, una celda cada 4 generaciones. Como el tablero tiene los bordes conectados cuando sale por abajo vuelve a entrar por arriba, y si sale por la derecha entra por la izquierda, y sigue su camino.

---

## Cambio 2: tablero de 160x120

Que se pidio: nos pidieron tener 4 veces mas celdas haciendolas de 4x4 pixeles en lugar de 8x8.

Donde: en game_of_life_top.vhd, cambiamos las constantes COLS y ROWS, la linea donde se asigna rd_row y el proceso que decide el color de cada pixel.

Antes y despues:

```vhdl
-- antes
constant COLS : positive := 80;
constant ROWS : positive := 60;
rd_row <= vcount / 8 when vcount < V_VISIBLE else 0;
if x1(2 downto 0) = "111" or y1(2 downto 0) = "111" then
elsif row_data(to_integer(x1(9 downto 3)) mod COLS) = '1' then
-- despues
constant COLS : positive := 160;
constant ROWS : positive := 120;
rd_row <= vcount / 4 when vcount < V_VISIBLE else 0;
if x1(1 downto 0) = "11" or y1(1 downto 0) = "11" then
elsif row_data(to_integer(x1(9 downto 2)) mod COLS) = '1' then
```

Por que funciona: la resolucion no cambia, siguen siendo 640x480 pixeles, entonces con celdas de 4 pixeles caben 640/4 = 160 columnas y 480/4 = 120 filas. COLS y ROWS se le pasan como generic al life_core asi que el tablero crece solo, lo demas que hicimos fue cambiar las partes del top donde se convertia el pixel en celda dividiendo entre 8, ahora nosotros dividimos entre 4.

Como lo comprobamos: en el monitor vimos que las celdas quedaron a la mitad de su tamaño y nos caben 4 veces mas, esto lo mostramos en vivo en la presentacion.

Por que es necesario cada cambio:

COLS = 160, lo pusimos asi porque con celdas de 4 pixeles de ancho nos caben 160 en los 640 pixeles.

ROWS = 120, lo pusimos asi porque con celdas de 4 lineas de alto nos caben 120 en las 480 lineas.

vcount / 4, porque ahora cada fila del tablero se dibuja en 4 lineas de la pantalla, asi que para saber que fila leer dividimos la linea entre 4.

x1(9 downto 2), porque cuando le quitamos los 2 bits de abajo al numero del pixel es como dividirlo entre 4 y nos da la columna de 0 a 159, antes se quitaban 3 bits (dividir entre 8).

x1(1 downto 0) = "11" y lo mismo con y1, porque nosotros dibujamos la rejilla en el ultimo pixel de cada celda, que ahora es el 3 (11 en binario) y ya no el 7 (111).

Cuantos ciclos tarda una generacion y el llenado aleatorio: nosotros contamos que la generacion calcula una fila por ciclo, asi que son 120 ciclos (antes 60). El llenado aleatorio mete un bit por ciclo, son 160 x 120 = 19,200 ciclos (antes 4,800).

Caben en el blanking vertical: si, nos caben. El blanking es de 45 lineas de 800 ciclos, o sea 36,000 ciclos, y la generacion ocupa 120 y el llenado 19,200, asi que los dos caben.

Recursos y tiempos que nos dio Vivado, los sacamos de los reportes de utilizacion y de timing:

| Version | LUTs | Registros | WNS (ns) |
|---|---|---|---|
| 80x60 (base) | 4,876 | 5,374 | 17.771 |
| 160x120 | 17,223 | 20,103 | 17.617 |

Nosotros vimos que los registros suben mucho porque cada celda del tablero es un flip-flop, antes eran 80 x 60 = 4,800 celdas y ahora 160 x 120 = 19,200, cuatro veces mas. Tambien crecen las filas que se guardan aparte (prev_row, first_row y rand_row) porque ahora cada una tiene 160 bits. Como el WNS nos sigue saliendo positivo nuestro diseño cumple con el reloj de 25 MHz.

---

## Cambio 3: colores

Que se pidio: nos pidieron escoger nuestros propios colores para la celda viva, la muerta y la rejilla.

Donde: en game_of_life_top.vhd, cambiamos las constantes COLOR_ALIVE, COLOR_DEAD y COLOR_GRID.

Antes y despues:

```vhdl
-- antes
constant COLOR_ALIVE : std_logic_vector(23 downto 0) := x"30E060";
constant COLOR_DEAD  : std_logic_vector(23 downto 0) := x"101418";
constant COLOR_GRID  : std_logic_vector(23 downto 0) := x"000000";
-- despues
constant COLOR_ALIVE : std_logic_vector(23 downto 0) := x"FF5A5F";
constant COLOR_DEAD  : std_logic_vector(23 downto 0) := x"14110F";
constant COLOR_GRID  : std_logic_vector(23 downto 0) := x"3A2F2B";
```

Por que funciona: cada constante es un color de 24 bits en formato RRGGBB, 8 bits por color. En el proceso de los pixeles se elige una de las tres que nosotros pusimos segun si el pixel cae en la rejilla, en una celda viva o en una muerta, y ese valor es el que se manda a los codificadores del HDMI.

Como lo comprobamos: en el monitor vimos las celdas vivas color coral sobre un fondo casi negro y la rejilla cafe oscuro, esto lo mostramos en vivo en la presentacion.

Que valores escogimos: nosotros escogimos para la celda viva FF5A5F (coral), para la celda muerta 14110F (casi negro) y para la rejilla 3A2F2B (cafe oscuro).

Que bits van a cada canal TMDS: revisamos el top y los bits 23 a 16 son el rojo y entran al codificador enc_r que es el canal 2, los bits 15 a 8 son el verde y van a enc_g en el canal 1, y los bits 7 a 0 son el azul y van a enc_b en el canal 0, que tambien manda las señales de sincronia.

---

## Cambio 4: regla HighLife

Que se pidio: nos pidieron cambiar la regla para que una celda muerta tambien nazca con 6 vecinas (HighLife).

Donde: en life_core.vhd, modificamos el if de la funcion next_row.

Antes y despues:

```vhdl
-- antes
if n = 3 or (n = 2 and cur(c) = '1') then
-- despues
if (cur(c) = '0' and (n = 3 or n = 6)) or (cur(c) = '1' and (n = 2 or n = 3)) then
```

Por que funciona: n es el numero de vecinas vivas y cur(c) dice si la celda esta viva. Nosotros escribimos la condicion separando los dos casos para que se lea igual que la regla: si la celda esta muerta nace con 3 o 6 vecinas y si esta viva sobrevive con 2 o 3. Asi la celda viva con 6 vecinas no entra en ninguno de los dos casos y se muere, como debe ser en HighLife.

Como lo comprobamos: presionamos KEY2 para llenar el tablero al azar y vimos que evoluciona distinto que con Conway, esto lo mostramos en vivo en la presentacion. Tambien lo simulamos con el testbench tb_life_core y comparamos contra la regla HighLife en 240 generaciones y no salio ningun error.

Como quedo la condicion y que significa B36/S23: nos quedo como esta arriba. B36 significa que una celda nace (born) con 3 o 6 vecinas y S23 que sobrevive (survive) con 2 o 3, en cualquier otro caso queda muerta.

Que diferencia vimos con Conway en el llenado aleatorio: al principio con HighLife quedan mas celdas vivas porque en las partes llenas hay celdas muertas con 6 vecinas que con Conway no nacian. Despues de muchas generaciones vimos que se va calmando y llega a quedar menos que con Conway. Tambien nos dimos cuenta de que el glider gun se descompone con HighLife y deja de disparar, pero nuestro glider sigue avanzando porque solo tiene 5 celdas y nunca junta 6 vecinas alrededor de una celda muerta.

---

## Cierre

Lo mas dificil para nosotros fue entender el cambio del tablero grande, sobre todo por que x1(9 downto 3) se cambia por x1(9 downto 2). Lo pudimos resolver cuando vimos que quitar bits de abajo es lo mismo que dividir entre 2, 4 u 8, y como ahora las celdas son de 4 pixeles teniamos que dividir entre 4 en todos lados.
