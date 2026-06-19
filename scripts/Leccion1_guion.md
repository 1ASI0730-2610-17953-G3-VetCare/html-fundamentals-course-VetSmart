# Guión de Narración — Lección 1: ¿Qué es un sitio web?

**Duración estimada**: 5 minutos  
**Editor a mostrar**: JSFiddle (https://jsfiddle.net/)

---

## Introducción [0:00 – 0:40]

*[Mostrar en pantalla: título del curso y un navegador web abierto]*

"Hola, bienvenidos al curso Fundamentos de Desarrollo Web. En este primer video vamos a entender qué hay detrás de cada página que visitas en internet. Lo mejor: no necesitas instalar nada. Solo tu navegador."

---

## ¿Qué es un sitio web? [0:40 – 2:00]

*[Mostrar en pantalla: un sitio web conocido, por ejemplo Wikipedia]*

"Cuando abres una página web, lo que ves es el resultado de dos lenguajes trabajando juntos."

"El primero es HTML. HTML define el **contenido**: qué textos aparecen, qué imágenes hay, qué botones puedes pulsar. Es como el esqueleto de la página."

"El segundo es CSS. CSS define el **estilo**: los colores, el tamaño de las letras, cómo están acomodadas las cosas. Es como la ropa y la decoración del esqueleto."

*[Mostrar en pantalla: diagrama simple — HTML a la izquierda, CSS a la derecha, sitio web al centro]*

"Sin HTML no hay contenido. Sin CSS todo se ve aburrido y sin orden. ¡Los dos juntos crean todo lo que ves en internet!"

---

## Demo en JSFiddle [2:00 – 4:15]

*[Abrir JSFiddle en pantalla. Mostrar los paneles HTML y CSS.]*

"Vamos a ver esto en acción. Abre el enlace que está en la descripción del video. Verás tres paneles: HTML, CSS y el resultado."

*[Escribir en el panel HTML:]*
```html
<h1>¡Bienvenido al Desarrollo Web!</h1>
<p>HTML define el contenido de la página.</p>
<p>CSS define cómo se ve la página.</p>
```

"Mira el panel de resultado: ya aparece el texto. Ahora vamos al panel CSS."

*[Escribir en el panel CSS:]*
```css
body {
  background-color: #f0f8ff;
  font-family: Arial, sans-serif;
  text-align: center;
}

h1 {
  color: #0055aa;
}
```

"¿Ves cómo cambia? El fondo ahora es celeste y el título es azul. Solo cambiamos el CSS; el HTML no se tocó."

*[Cambiar `#0055aa` por `#cc0000` en vivo]*

"Prueba cambiar el color del título. Escribe cualquier color en inglés, como `red`, `green`, o usa un código como este. ¡Experimenta!"

---

## Cierre [4:15 – 5:00]

"Recuerda: HTML es el contenido, CSS es el estilo. En la próxima lección vamos a aprender la estructura básica de un documento HTML desde cero. ¡Nos vemos ahí!"
