## Formato de las ampliaciones
Cada `programador `realizará tendrá asignado un ticket con la **mejora** y el **test** que debe realizar. Una vez que termine, añadirá una breve explicación en esta misma página de la **wiki** y **pasará los tests**. Si no hay errores, realizará la **fusión con la rama develop** y **cerrará el ticket**.

La **rama** creada para realizar la mejora tendrá el siguiente formato: ClaseQueSeActualiza#NombreProgramador#NumeroIssue (Ej. Point#Sergio#16)

Los **commits** tendrán el siguiente formato: 
* Creado método XX en la clase XX
* Creado test XX en la clase XX

## Ampliaciones a realizar
#### DecimalCollection
`lower()`
Devuelve el valor más bajo de la colección


`average()`
Devuelve la media aritmética de la colección

#### Fraction
`isProper()`
Devuelve un valor booleano indicando si una fracción es propia. Una fracción es propia si el numerador es menor que el denominador.

`isEquivalent(Fraction fraction)`
Devuelve un valor booleano indicando si dos fracciones son equivalentes. Dos fracciones son equivalentes cuando el producto de extremos es igual al producto de medios.

`isGreater(Fraction fraction)`
Devuelve un booleano indicando si la primera fracción es mayor que la segunda.

#### Point
`setX(int x)` `setY(int y)` Modificar las coordenadas del punto (X,Y)


`sum(Point point)` Devuelve la suma del primer punto con el segundo. (x1,y1)+(x2,y2)=(x1+x2,y1+y2)=(z1,z2)


#### User
`setNumber(int number)``setName(String name)``setFamilyName(String familyName)` Modificar los datos de un usuario (número, nombre y apellido)


`toUppercase()` Devuelve el valor con el que se llama en mayúsculas

## Plazos de las ampliaciones
* El `arquitecto `deberá tener el proyecto preparado para el día **1 de Octubre**
* Los `programadores `deberán tener las mejoras acabadas para el día **6 de Octubre**
* Del **6 al 8 de Octubre** se comprobará el buen funcionamiento de la ampliación y en caso de que haya errores, deberán ser solucionados en esos días para poder liberar la `release-1.0`
