Ya hemos escrito expreciones como `print("Hola Mundo")`. Este tipo de declaración se denomina "llamada a función" o "llamada a la función 'print'".

Hay dos partes en una llamada de función:

* El *nombre* de la función. (Aquí, `print`)
* Los *parámetros* de la llamada, que es la parte en la que aparece el `()`. (Aquí,
hay un parámetro: la cadena `"Hola Mundo"`)

Si omite el parenteses, es decir, escribe
```python
print
```
entonces... ¡no pasa nada! Los `()` son necesarios cuando quieres ejecutar una función. Esto usualmente es un error, y puede ser dificil de darse cuenta. 

Cuando llamas a una función, como en `print( "Hola" )`, Python busca en su memoria el nombre de la función, y
hace lo que la función dice que haga. Esa función es solo otro montón de código de Python; que es exactamente
un misterio por el momento, es algo escrito por las personas que escribieron Python en primer lugar. Sin embargo, 
siempre es el mismo código. Cuando se hace ese trozo de código, Python devuelve
a la siguiente declaración en su programa y hace lo que dice.

Pronto aprenderemos a escribir nuestras propias funciones. Pero por ahora, solo usaremos algunas
de las funciones integradas de Python. Ya conocemos `print` (imprimir). Otra de esas funciones
es `input` (entrar). Esta función espera a que el usuario ingrese una línea de texto y
luego *devuelve* ese texto, para que pueda almacenarlo en una variable y trabajar con él.
```python
de_usuario = input("Que tal?" ) 
print( f"Tu has dicho {de_usuario}" )
```

Otra función integrada que conoces es `type(x)` que te ayuda a decir una `str`
de un `int` de un `float`. Hay muchas otras tambien.

## Uso de funciones de otros equipos

Aquí hay un pequeño programa:

```python
from turtle import*

forward(40)
right(45)
forward(40)
input("Click <Enter> para terminar")
```

Copie este programa en un archivo nuevo y ejecútelo. Debería dibujar un par de líneas 
en la pantalla y luego espere a que presione `<Enter>` en la consola.

Los programas de Python a menudo comenzarán con algunas líneas con `import` en ellas, como este programa.
El propósito de las líneas `import` ("importar") es usar otras funciones, las escritas por otras personas en
otros tiempos. En este ejemplo, `turtle` (tortuga) es el nombre de un grupo (o *paquete*)
de funciones que dibujan líneas en una ventana moviendo una tortuga imaginaria. Una de esas funciones
es `forward` (adelante) que toma un parámetro, que es una cierta distancia para moverse. Otro es
`right` (derecha) que dice girar un cierto número de grados a la derecha.

Personalmente, no tengo idea de cómo se escribieron estas funciones `forward` y `right`;
Solo sé sus nombres, qué parámetros toman y qué hacen. Y ahora, ya sabes
lo mismo y puede usarlos, también.


## Ing a Esp
* input = entrada
* from = de 
* turtle = tortuga. "Turtle graphics" = "Graficos de tortuga" 
* forward = adelante
* right = derecha, como "girar a al derecha."
* none = nada
* NoneType = no es ingles, pero es "el tipo de nada," mas o menos. 

## Ver los videos

Si quiere, puede ver: [Entrada de datos](https://www.youtube.com/watch?v=WXHiItkIjHU). Pero 
me parece no es importante.

## Haz los ejercicios

1. Escribir un programa (en el archivo "usafun2_1.py") que pregunte el nombre del usuario en la consola y después de que el
usuario lo introduzca muestre por pantalla la cadena `¡Hola <nombre>!`, donde `<nombre>` es
el nombre que el usuario haya introducido.

2. ¿Cuál es el valor de la variable `misterio` después de ejecutar 
`misterio = print("¿Qué devuelve esto?")` en un programa? Usa 
`print(f"El misterio es {misterio}")` para averiguarlo. Averigüe también el tipo de
valor de `misterio`, usando la función `type`. Pruébalo en un programa "usafun2_2.py". Si hay un error, 
trate de entender el mensaje.

3. Escriba un programa ("usafun2_3.py") que utilice gráficos de tortugas para dibujar un cuadrado de 80 unidades de 
largo por cada lado. Va a necesitar la primera linea `from turtle import*` y la unltima linea 
`input("Click <Enter> para terminar")` como arriba.

4. ¿Qué hace `print("Gracias", "Thank you", "Merci")`? ¿Qué pasa con `print()`? Pruébalo en un programa 
"usafun2_4.py". Si hay error, trate de entender el mensaje.

5. Con gráficos de tortugas, ¿qué hace `forward()` (es decir, con cero parametros)? ¿Qué pasa con `forward(40, 40)`? 
Como siempre, pruébalo en un programa! Si hay errores, trata de entender el mensaje.

6. Escribe un programa ("usafun2_6.py") de gráficos de tortugas que dibuje un hexágono, una figura con 6 lados. Va
a necesitar 6 movimientos adelante (con `forward`) y 5 giras con `right`.

7. Escriba un programa ("usafun2_7.py") de gráficos de tortugas que dibuje 4 cuadrados que se asienten uno contra el otro.

8. En "usafun2_8.py" descubre lo que hace la función de Python `len` imprimiendo los valores de: `len("Hola")`, 
`len("17")` y `len("dieciseite")`. Despues, probe `len(5)`, `len(15.23)`, y `len("")`.
