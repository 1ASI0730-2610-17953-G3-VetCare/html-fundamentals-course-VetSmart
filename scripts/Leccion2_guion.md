# Guión de Narración — Lección 2: Estructura HTML Básica

**Duración estimada**: 10 minutos  
**Editor a mostrar**: JSFiddle (https://jsfiddle.net/)

---

## Introducción [0:00 – 0:30]

*[Mostrar en pantalla: título de la lección]*

"En la lección anterior aprendimos que HTML define el contenido de una página. Ahora vamos a escribir HTML desde cero y entender cómo se organiza un documento."

---

## Las cuatro etiquetas base [0:30 – 2:30]

*[Mostrar en pantalla: el código base escrito poco a poco]*

"Todo documento HTML empieza siempre con estas cuatro partes."

*[Escribir en JSFiddle:]*
```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Mi Página</title>
</head>
<body>

</body>
</html>
```

"La primera línea, `DOCTYPE html`, le avisa al navegador que esto es HTML moderno."

"La etiqueta `html` envuelve todo. El atributo `lang='es'` le dice al navegador que el idioma es español."

"Dentro de `head` va información que el usuario no ve directamente: el título que aparece en la pestaña del navegador, el idioma del texto, y más adelante los estilos CSS."

"En `body` va todo lo que sí ve el usuario: títulos, párrafos, imágenes."

---

## ¿Qué son las etiquetas? [2:30 – 5:00]

*[Mostrar en pantalla: etiqueta de apertura y cierre resaltadas]*

"Una etiqueta es una palabra entre estos símbolos: menor que y mayor que. La mayoría van en pares: una abre y la otra cierra, con una barra al inicio."

*[Escribir en el body:]*
```html
<h1>Mi primera página web</h1>
<p>Hola, esto es un párrafo.</p>
<h2>Un subtítulo</h2>
<p>Puedo tener varios párrafos.</p>
```

"Observa el resultado. `h1` crea un título grande. `p` crea un párrafo. `h2` crea un subtítulo más pequeño que `h1`."

---

## ¿Qué son los atributos? [5:00 – 7:30]

*[Mostrar en pantalla: etiqueta html con el atributo lang resaltado]*

"Los atributos añaden información extra a una etiqueta. Se escriben dentro de la etiqueta de apertura, con el formato `nombre='valor'`."

"Ya usamos uno: `lang='es'` en la etiqueta `html`. Esto ayuda a los lectores de pantalla y a los buscadores a saber en qué idioma está la página."

"Más adelante vamos a usar atributos muy importantes como `src` para imágenes y `href` para enlaces."

---

## Práctica guiada [7:30 – 9:30]

*[Abrir el starter file en JSFiddle]*

"Ahora es tu turno. Abre el enlace de práctica en la descripción. Vas a ver un documento con comentarios marcados como TODO. Sigue las instrucciones y completa cada uno."

"Recuerda: si cometes un error y la página no se ve bien, revisa que cada etiqueta que abres también la cierres."

---

## Cierre [9:30 – 10:00]

"¡Muy bien! Ya sabes cómo se estructura un documento HTML. En la siguiente lección agregaremos listas, imágenes y enlaces. ¡Nos vemos!"
