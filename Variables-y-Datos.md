# VARIABLES Y DATOS

En programación, una variable está formada por un espacio en el sistema de almacenaje (memoria principal del computador) y un identificador asociado a dicho espacio. Este espacio contendrá una cantidad conocida o desconocida de datos, que pueden ir variando en la medida que el programa se ejecuta (y esta es la razón del nombre). 

----

### Variables en Processing 

Si tu única experiencia en programación es [Processing](https://processing.org/), lo primero que debes saber es que esa es una experiencia de introducción a la programación basada en Java: un lenguaje de programación de propósito general, concurrente, orientado a objetos, cuya sintaxis deriva en gran medida de [C](https://es.wikipedia.org/wiki/C_(lenguaje_de_programaci%C3%B3n)) y [C++](https://es.wikipedia.org/wiki/C%2B%2B).

Cuando creas una variable en Processing, debes escribir el **tipo de dato, nombre de la variables, asignación, valor y fin de la instrucción**.

Veamos primero el **tipo de dato**: 

tipo | es | ocupa 
--- | --- | --- 
`boolean` | [*true or false*](https://processing.org/reference/boolean.html) | 1 byte
`byte` | [*byte*](https://processing.org/reference/byte.html) | 1 byte 
`int` | [entero](https://processing.org/reference/int.html) | 4 bytes 
`float` | [decimal simple](https://processing.org/reference/float.html) | 4 bytes
`long` | [entero](https://processing.org/reference/long.html) | 8 bytes 
`double` | [decimal doble](https://processing.org/reference/double.html) | 8 bytes
`char` | [carácter simple](https://processing.org/reference/char.html) | 2 bytes
`String` | [cadena de carácteres](https://processing.org/reference/String.html) | variable

Respecto del **nombre de la variable** habría que indicar que lo mejor es evitar iniciarlo con un número, y así también corresponde evitar los espacios y los caracteres m**á**s extra**ñ**os de nuestro idioma (no uses acentos ni tildes). 

Para la **asignación** de un valor se utiliza un signo igual **=**, lo que no debes confundir con un doble signo igual **==**, que es un operador utilizado para comprobar la igualdad, pero jamás para asignar un valor.

Y para el fin de la instrucción debes utilizar un punto y coma **;**

Apliquemos lo dicho usando el mismo nombre de variable `a`, con los tipos más usados y sus valores correspondientes:

```
boolean a = true;
int a = 25;
float a = 2.5;
char a = "A";
String a = "ALFABETO";
```

----

### Variables en JavaScript

En JavaScript no es necesario indicar el tipo de variable. Basta con escribir el nombre de la variable, antecedido de un `var ` y un espacio, para luego poner la asignación, valor y fin de la instrucción.  

Podemos tener una variable a la que se le asigna un número, entero o decimal, como contenido:

`var a = 1;`

Podemos tener una variable a la que se le asigna un *string* como contenido, en este caso la cadena de caracteres debe estar contenida por 'comillas simples' o "comillas dobles":

`var a = "uno";`

Podemos tener una variable a la que se le asigna un arreglo como contenido, en caso que los elementos del contenido sean un *string*, corresponde agregar comillas. En caso se usar números, no se usan las comillas:

`var a = ["uno", "dos", "tres","cuatro",5];`

Luego, dentro del arreglo, tenemos distintas posiciones partiendo del cero:

```
a[0] = "uno"
a[1] = "dos"
a[2] = "tres"
a[3] = "cuatro"
a[4] = 5
```
También podemos tener una variable a la que se le asigna un "object" como contenido:

`var a = {uno:"gato", dos:"perro", tres:"tortuga", cuatro:"iguana"}`

Y podemos pedir los contenidos del objeto *por su nombre*:

```
a.uno = "gato"
a.dos = "perro"
a.tres = "tortuga"
a.cuatro = "iguana"
```

----

### Variables en PHP

En PHP tampoco es necesario indicar el tipo de variable. Basta con escribir el nombre de la variable, antecedido de un símbolo monetario `$`, para luego poner la asignación, valor y fin de la instrucción.  

Una variable a la que se le asigna un único número como contenido:

`$a = 1;`

Una variable a la que se le asigna un "string" como contenido:

`$a = "uno";`

Una variable a la que se le asigna un "array" como contenido:

`$a = array("uno", "dos", "tres","cuatro");`

Por ahora, no revisaremos los objetos en PHP. Pero vamos a profundizar en los "arrays" y "arrays dentro de arrays dentro de arrays…"

Profundicemos con un ejemplo:

`$inception = array("el sueño en la van",array("el sueño en el hotel",array("el sueño en la nieve",array("el sueño en la ciudad abandonada"))))`

La información legible en `$inception` es:
```
Array
(
    [0] => el sueño en la van
    [1] => Array
        (
            [0] => el sueño en el hotel
            [1] => Array
                (
                    [0] => el sueño en la nieve
                    [1] => Array
                        (
                            [0] => el sueño en la ciudad abandonada
                        )

                )

        )

)
```
Si queremos que nos entregue, por ejemplo, el sueño más profundo (el sueño en la ciudad abandonada), le tenemos que ir a por `$inception[1][1][1][0]`.

Modifiquemos el ejemplo. Podemos escribir el arreglo de inception de otra manera:

`$inception = array("primero"=>"el sueño en la van","segundo"=>"el sueño en el hotel","tercero"=>"el sueño en la nieve","cuarto"=>"el sueño en la ciudad abandonada")`

Ahora la información legible dentro de la variable es:

```
Array
(
    [primero] => el sueño en la van
    [segundo] => el sueño en el hotel
    [tercero] => el sueño en la nieve
    [cuarto] => el sueño en la ciudad abandonada
)
```

En esta caso, si queremos que nos entregue el sueño más profundo (el sueño en la ciudad abandonada), le tenemos que solicitar un `$inception["cuarto"]`.

-----

En distintos lenguajes de programación es posible asignar datos externos a una variable, mediante la consulta de archivos CSV, TSV, JSON, XML. Agreguemos algunos apuntes respeto de estos formatos de intercambio de datos: 

**CSV** (Comma-Separated Values) es un tipo de documento en formato abierto sencillo para representar datos en forma de tabla, en las que las columnas se separan por comas y filas por saltos de línea.

**TSV** es muy parecidos al archivo recién descrito. La diferencia está en el cambio de las separaciones mediante comas (comma-separates) por separaciones metiante tabulación (Tab-Separated Values).

**JSON** (JavaScript Object Notation) es un formato de texto ligero para el intercambio de datos. JSON es un subconjunto de la notación literal de objetos de JavaScript aunque hoy, debido a su amplia adopción, se considera un formato de lenguaje independiente.

**XML** (eXtensible Markup Language) es un meta-lenguaje que permite definir lenguajes de marcas desarrollado por el World Wide Web Consortium (W3C) utilizado para almacenar datos en forma legible.
