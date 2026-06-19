# Guión de Narración — Lección 3: Elementos HTML Comunes

**Duración estimada**: 10 minutos  
**Editor a mostrar**: JSFiddle (https://jsfiddle.net/)

---

## Introducción [0:00 – 0:30]

*[Mostrar en pantalla: título de la lección]*

"En esta lección vamos a enriquecer nuestras páginas con los elementos HTML que más se usan: listas, imágenes y enlaces. ¡Empecemos!"

---

## Listas [0:30 – 3:30]

*[Escribir en JSFiddle el HTML base y luego agregar las listas]*

"Hay dos tipos de listas en HTML."

"La primera es la lista sin orden, `ul`, que muestra puntos o viñetas. Cada elemento de la lista va dentro de `li`."

*[Escribir:]*
```html
<h2>Mis comidas favoritas</h2>
<ul>
  <li>Pizza</li>
  <li>Tacos</li>
  <li>Helado</li>
</ul>
```

"La segunda es la lista con orden, `ol`, que numera automáticamente los elementos. Es perfecta para pasos o instrucciones."

*[Escribir:]*
```html
<h2>Cómo hacer un sándwich</h2>
<ol>
  <li>Toma dos rebanadas de pan</li>
  <li>Agrega el relleno</li>
  <li>Cierra y ¡listo!</li>
</ol>
```

"Nota que el navegador pone los números solo. Tú no tienes que escribirlos."

---

## Imágenes [3:30 – 6:00]

*[Mostrar el panel de resultado con la imagen apareciendo]*

"Para agregar una imagen usamos la etiqueta `img`. Esta etiqueta es especial: no tiene etiqueta de cierre separada."

*[Escribir:]*
```html
<img src="https://picsum.photos/200/150" alt="Imagen de ejemplo">
```

"El atributo `src` es la dirección de la imagen, puede ser una URL de internet o un archivo local."

"El atributo `alt` es muy importante: describe la imagen en palabras. Lo usan las personas que no pueden ver la imagen, y también ayuda a los buscadores como Google."

"Nunca dejes el `alt` vacío en una imagen que tiene contenido importante."

---

## Enlaces [6:00 – 8:30]

*[Escribir en JSFiddle]*

"Los enlaces nos llevan de una página a otra. Se crean con la etiqueta `a` y el atributo `href`."

*[Escribir:]*
```html
<p>Aprende más en <a href="https://developer.mozilla.org/es/" target="_blank">MDN Web Docs</a></p>
```

"El texto entre las etiquetas `a` es lo que el usuario ve y puede hacer clic."

"El atributo `target='_blank'` hace que el enlace se abra en una pestaña nueva. Muy útil cuando quieres que el usuario no abandone tu página."

---

## Práctica guiada [8:30 – 9:30]

*[Abrir el starter file en JSFiddle]*

"Abre el enlace de práctica de la descripción. Vas a crear una página sobre tus cosas favoritas: una lista de comidas, los pasos de una actividad que te guste, una imagen y un enlace. Sigue los comentarios TODO."

---

## Cierre [9:30 – 10:00]

"¡Muy bien! Ahora tus páginas tienen estructura, listas, imágenes y enlaces. En la siguiente lección empezamos con CSS para darle estilo a todo esto. ¡Nos vemos!"
