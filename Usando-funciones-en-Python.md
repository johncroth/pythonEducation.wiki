You have already written statements like `print( "Hola Mundo" )`. This sort of statement
is called a "function call" or "calling the print function." 

There are two parts to a function all.
* The name of the function. (Here, `print`)
* The parameter(s) of the call, which is the part that appears the `()`. (Here,
there is one parameter the string `"Hola Mundo"`)

If you omit the parameter(s)--that is, you write
```python
print
```
then...nothing happens! For the moment, this is just a mistake and maybe
you will wonder why your program isn't working. The `()` are always needed
to actually call, the function. (But in a few lessons, it will not be necessarily 
a mistake. We'll see.)

We will learn to write our own functions soon. But for now, we will use some
of python's built-in functions. We know `print` (imprimir) already. Another one is `input`
(entrar).  This function waits for the user to enter a line of text, and then *returns* it
to store in a variable
```python
deUsario = input( "Que tal? " ) 
print( f"Tu has dicho {deUsario}" )
```

## Using function from others

Here is a little programm
```python
from turtle import*

forward( 40 )
right( 45 )
forward( 40 )
input( "Press <Enter> to quit" )
```
Copy this program into a new file and run it. It should draw a couple lines
on the screen and then wait for you to press <Enter> in the console. 

Python programs will often start with some lines like `from turtle import*`.
In this example, `turtle` (tortuga) here is the name of a group (or package)
of functions that draw lines in a window. One is `forward` (adelante) that takes one
parameter, a certain distance to move. Another is `right` (derecha) which
says to rotate a certain number of degrees to the right.

I personally have no idea how these functions `forward` and `right` are written;
I just know their names, what parameters they take, and what they do. And now, so do you,
and can use them, too.


## Ing a Esp
* input = entrada
* from = de, como "I am from Canada" = "Yo soy de Canada"
* turtle = tortuga. "Turtle graphcis" = "Grafics de tortuga" 
* none = nada
* NoneType = no es ingles, pero es "el tipo de nada." o algo.

## Haz los exercisios

1. Escribir un programa que pregunte el nombre del usuario en la consola y después de que el
usuario lo introduzca muestre por pantalla la cadena ¡Hola &lt;nombre&gt;!, donde &lt;nombre&gt; es
el nombre que el usuario haya introducido.

1. What is value of `misterio` after running `misterio = print( "¿Qué devuelve esto?" )`
in a program? Use `print( f"El mysterio es {mysterio}")` to find out. Also find out the type of the 
value of `misterio`, with `type.`

2. Write a program that uses turtle graphics to draw a square 80 units long on each side. Create
a copy of the turtle graphics program above to get started.

2. What does `print( "Gracias", "Thankyou", "Merci" )` do? What about `print()`? 

3. In turtle graphics, what does `forward()` do? What about `forward(40, 40)`? 

1. Write a turtle graphics program that draws a hexagon, a figure with 6 sides.

1. Write a turtle graphics program that draws 4 squares that sit right against each other.

