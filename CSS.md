**CSS (Cascading Style Sheets en inglés)** es un lenguaje descriptivo, con la que se define la presentación de un documento escrito en HTML u otros lenguajes del tipo markup como SVG. Esta definición se hace a través de reglas, que se estructuran en el par **selector** y **declaración** 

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