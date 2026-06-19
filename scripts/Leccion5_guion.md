# Guión de Narración — Lección 5: Estilo Simple

**Duración estimada**: 8 minutos  
**Editor a mostrar**: JSFiddle (https://jsfiddle.net/)

---

## Introducción [0:00 – 0:30]

*[Mostrar en pantalla: dos versiones de la misma página, una sin estilo y una con estilo]*

"En esta lección vamos a aprender tres técnicas de CSS que transforman una página simple en algo visualmente limpio y atractivo: centrar contenido, aplicar colores y añadir bordes con esquinas redondeadas."

---

## Centrar texto [0:30 – 2:00]

*[Escribir en JSFiddle]*

"La forma más fácil de centrar texto es con `text-align: center` en el body. Esto centra todo el texto de la página."

```css
body {
  text-align: center;
  background-color: #eef6fb;
  font-family: Arial, sans-serif;
  padding: 50px 20px;
}
```

"El `padding` de 50px arriba y abajo, y 20px a los lados, da espacio para que el contenido no quede pegado a los bordes."

---

## Centrar un bloque [2:00 – 3:30]

*[Agregar un div y mostrarlo centrado]*

"Centrar texto es fácil. ¿Pero cómo centramos un bloque, como una tarjeta o una caja?"

```css
.tarjeta {
  max-width: 400px;
  margin: 30px auto;
  background-color: #ffffff;
  padding: 24px;
}
```

"`max-width` limita el ancho de la caja. `margin: 30px auto` le dice al navegador: pon 30 píxeles arriba y abajo, y distribuye el espacio izquierdo y derecho automáticamente — lo que la centra."

---

## Bordes y esquinas redondeadas [3:30 – 5:30]

*[Agregar borde y border-radius en tiempo real]*

"La propiedad `border` dibuja un borde. Su valor tiene tres partes: grosor, tipo y color."

```css
.tarjeta {
  border: 2px solid #1a6e9a;
  border-radius: 12px;
}
```

"`border-radius` redondea las esquinas. A mayor valor, más redondeadas. Prueba con `50px` para ver un efecto exagerado."

*[Cambiar el valor en vivo: 0px → 12px → 50px]*

---

## Crear un botón con CSS [5:30 – 7:00]

*[Agregar la clase boton a un enlace]*

"Con CSS podemos hacer que un enlace se vea como un botón. Solo necesitamos `display: inline-block`, un fondo de color, padding y border-radius."

```css
.boton {
  display: inline-block;
  background-color: #1a6e9a;
  color: #ffffff;
  padding: 12px 28px;
  border-radius: 25px;
  text-decoration: none;
}
```

"El `text-decoration: none` quita el subrayado del enlace. ¡Y ahora parece un botón real!"

---

## Práctica guiada [7:00 – 7:40]

*[Abrir el starter file en JSFiddle]*

"Abre el enlace de práctica y sigue los TODO. Vas a crear tu propia tarjeta centrada con borde y un botón. Experimenta con los colores."

---

## Cierre [7:40 – 8:00]

"En la siguiente lección vamos a combinar todo lo aprendido para construir tu primera página web completa: una página de perfil personal. ¡Nos vemos!"
