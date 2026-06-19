# Guión de Narración — Lección 6: Proyecto Final — Mi Página de Perfil

**Duración estimada**: 15 minutos  
**Editor a mostrar**: JSFiddle (https://jsfiddle.net/)

---

## Introducción [0:00 – 0:45]

*[Mostrar en pantalla: el resultado final de la página de perfil]*

"¡Llegamos a la lección más importante del curso! Vamos a construir juntos una página de perfil personal usando todo lo que aprendimos: HTML para el contenido y CSS para el estilo. Al final, tendrás una página real que podrás personalizar con tus datos."

---

## Estructura HTML del perfil [0:45 – 4:00]

*[Abrir JSFiddle y escribir el HTML desde cero, despacio]*

"Empecemos con el HTML. Vamos a crear un `div` con clase `perfil` que va a contener todo."

```html
<div class="perfil">

  <img src="https://i.pravatar.cc/150?img=47" alt="Mi foto de perfil">

  <h1>Alex García</h1>
  <p>Estudiante de Secundaria · Futuro desarrollador web</p>

  <p>Hola, soy Alex. Me encanta la tecnología y estoy aprendiendo
     a crear sitios web desde cero.</p>

  <ul>
    <li>🌐 HTML</li>
    <li>🎨 CSS</li>
    <li>🔗 Enlaces e imágenes</li>
  </ul>

  <a class="contacto" href="mailto:alex@ejemplo.com">✉ Contáctame</a>

</div>
```

"Nota: usamos una URL de `pravatar.cc` para la imagen. Es un servicio gratuito que genera fotos de perfil de ejemplo. Puedes cambiar el número al final de la URL para ver diferentes fotos."

---

## Estilos del body y la tarjeta [4:00 – 7:30]

*[Pasar al panel CSS y escribir los estilos poco a poco]*

```css
body {
  background-color: #f4f4f4;
  font-family: Arial, sans-serif;
  padding: 40px 20px;
}

.perfil {
  background-color: #ffffff;
  border-radius: 16px;
  max-width: 480px;
  margin: 0 auto;
  padding: 40px 30px;
  text-align: center;
  border-top: 6px solid #2e86c1;
}
```

"El `border-top` de 6px crea una franja de color en la parte superior de la tarjeta. Es un detalle pequeño que le da un aspecto muy profesional."

---

## Imagen redonda [7:30 – 9:30]

```css
.perfil img {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  border: 4px solid #2e86c1;
}
```

"`border-radius: 50%` convierte cualquier imagen cuadrada en un círculo. Es el truco más usado para fotos de perfil en toda la web."

*[Cambiar el valor en vivo: 0% → 25% → 50%]*

---

## Botón de contacto [9:30 – 11:30]

```css
.contacto {
  display: inline-block;
  background-color: #2e86c1;
  color: #ffffff;
  padding: 10px 26px;
  border-radius: 20px;
  text-decoration: none;
  margin-top: 24px;
}
```

"Igual que en la lección anterior: un enlace que parece botón. `text-decoration: none` quita el subrayado, y `color: white` hace el texto legible sobre el fondo azul."

---

## Tu turno: personaliza el perfil [11:30 – 14:00]

*[Abrir el starter file en JSFiddle]*

"Ahora abre el enlace de práctica. El starter file ya tiene la estructura HTML base. Tu trabajo es completar los TODO del CSS y reemplazar los datos con los tuyos: tu nombre, tu foto, tus hobbies y lo que estás aprendiendo."

"Recuerda: no hay un resultado incorrecto. Experimenta con los colores y el tamaño de la tarjeta."

---

## Cierre [14:00 – 15:00]

"¡Felicitaciones! Acabas de construir tu primera página web completa. En la última lección vamos a repasar los errores más comunes y te daremos recursos para seguir aprendiendo. ¡Nos vemos!"
