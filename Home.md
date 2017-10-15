### HTML

HTML (HyperText Markup Language en inglés) es un lenguaje usado para indicar el significado semántico de los contenidos de una página web. Esta indicación se hace a través de elementos, que se estructuran entre una serie de etiquetas.

Así, por ejemplo, puedo indicar que el contenido `Hola mundo!` sea un elemento de encabezado de primer nivel:

```
<h1>Hola mundo!</h1>
```

En la primera etiqueta también puedo agregar uno o varios **atributos**, con un par **nombre** y **"valor"**. 

```
<h1 nombre="valor">Hola mundo!</h1>
```

Hay algunos elementos HTML que no tienen contenido, son pura etiqueta con atributo, así, por ejemplo:

```
<img src="selfie.jpg" alt="descripción de imagen"/>
```

Más información:

- [Introducción al HTML](https://developer.mozilla.org/es/docs/Web/Guide/HTML/Introduction_alhtml)
- [Curso básico de HTML desde 0](https://youtu.be/cqMfPS8jPys)



### CSS

CSS (Cascading Style Sheets en inglés) es un lenguaje usado para definir la presentación de un documento escrito en HTML u otros lenguajes del tipo markup como SVG. Esta definición se hace a través de reglas, que se estructuran sobre el par **selector** y **declaración** 

Así, por ejemplo, puedo definir que el `<h1>hola mundo</h1>` se presente con [Helvetica](https://www.w3schools.com/cssref/css_websafe_fonts.asp), [cuerpo de 2 **em**](https://es.wikipedia.org/wiki/Em_(tipograf%C3%ADa)), y en [rojo](https://en.wikipedia.org/wiki/Web_colors):
```
h1{
font-family: Helvetica, sans-serif; 
font-size: 2em;
color: rgb(255,0,0);
}
```
En este caso, el selector es `h1` y la declaración es todo lo contenido entre paréntesis de llave `{…}`

Como pueden ver, la declaración contiene dentro suyo otros pares (**propiedad** y **valor**), separados unos de otros mediante punto y coma `;`.

Más información:

- [Guía Breve de CSS](https://www.w3c.es/Divulgacion/GuiasBreves/HojasEstilo)
- [Guía de desarrollo en CSS](https://developer.mozilla.org/es/docs/Web/Guide/CSS)


### JavaScript

JavaScript es un lenguaje de programación que, origintalmente, se ejecuta del [lado del cliente](https://es.wikipedia.org/wiki/Lado_del_cliente). Cuando lo hace, no modifica directamente la página web sino que el [DOM](https://es.wikipedia.org/wiki/Document_Object_Model) de la misma. 

Podemos seguirle la pista a la ejecución de Javascript mediante la [Consola](https://transferwise.com/es/help/article/2247654/tecnico-navegador/como-abrir-la-consola-de-tu-navegador) que incluyen los navegadores.

El código JavaScript se puede incluir o vincular al documento HTML entre etiquetas `<script></script>` y en cualquier parte del documento, aunque se suele ubicar según la prioridad de carga (si ejecuta algo clave, va arriba; si su ejecución es secundaria respecto del texto, va abajo).

Más información:

- [Guía de JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide)
- [Introducción a JavaScript](http://librosweb.es/libro/javascript/)