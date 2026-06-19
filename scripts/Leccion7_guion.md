# Guión de Narración — Lección 7: Consejos para Principiantes y Próximos Pasos

**Duración estimada**: 10 minutos  
**Editor a mostrar**: JSFiddle (https://jsfiddle.net/)

---

## Introducción [0:00 – 0:30]

*[Mostrar en pantalla: título de la lección]*

"¡Llegamos a la última lección! En este video vamos a repasar los errores más comunes que cometen todos los principiantes, algunas buenas prácticas y cómo puedes seguir aprendiendo por tu cuenta después de este curso."

---

## Error 1: Etiquetas sin cerrar [0:30 – 2:00]

*[Mostrar en JSFiddle el efecto visual del error]*

"El error más común: abrir una etiqueta y olvidar cerrarla."

*[Escribir en JSFiddle:]*
```html
<p>Este párrafo no tiene cierre
<p>Y este absorbe todo el contenido del anterior.</p>
```

"Observa cómo el navegador intenta adivinar qué quisiste hacer, y a veces lo adivina mal. La solución siempre es asegurarte de que cada etiqueta que abres también la cierras."

*[Corregir en vivo:]*
```html
<p>Este párrafo sí tiene cierre.</p>
<p>Y este es independiente.</p>
```

---

## Error 2: Atributos sin comillas [2:00 – 3:30]

*[Mostrar el error en JSFiddle]*

"Otro error muy frecuente: olvidar las comillas alrededor del valor de un atributo."

```html
<!-- ❌ Incorrecto -->
<img src=foto.jpg alt=mi foto de perfil>

<!-- ✅ Correcto -->
<img src="foto.jpg" alt="mi foto de perfil">
```

"Sin las comillas, el navegador puede confundirse, especialmente si el valor tiene espacios. Siempre usa comillas dobles."

---

## Error 3: CSS sin punto y coma [3:30 – 5:00]

*[Mostrar el efecto en el panel CSS de JSFiddle]*

"En CSS, cada declaración debe terminar con punto y coma `;`. Si olvidas uno, el estilo siguiente también puede fallar."

```css
/* ❌ Incorrecto */
h1 {
  color: red
  font-size: 2em;
}

/* ✅ Correcto */
h1 {
  color: red;
  font-size: 2em;
}
```

"Tip: si un estilo no funciona, lo primero que debes revisar es si le falta el punto y coma a la línea anterior."

---

## Mejores prácticas [5:00 – 7:00]

*[Mostrar puntos clave en pantalla]*

"Algunas prácticas que te harán la vida más fácil desde el principio."

"Uno: siempre incluye el atributo `alt` en las imágenes. Describe lo que hay en la imagen con una frase corta."

"Dos: usa nombres descriptivos para tus clases. `class='tarjeta-perfil'` es mucho más claro que `class='cosa1'`."

"Tres: valida tu HTML. Entra a `validator.w3.org`, pega tu código y te dirá exactamente qué errores tiene."

"Cuatro: usa el inspector del navegador. Presiona F12 en Chrome o Firefox, haz clic en cualquier elemento y puedes editar su CSS en tiempo real para experimentar."

---

## ¿Dónde seguir aprendiendo? [7:00 – 9:00]

*[Mostrar los recursos con sus logos o capturas de pantalla]*

"Este curso es solo el comienzo. Aquí hay recursos gratuitos para seguir."

"**MDN Web Docs** en `developer.mozilla.org/es` es la referencia oficial de HTML y CSS, y tiene versión en español."

"**freeCodeCamp** en `freecodecamp.org` tiene un curso completo de desarrollo web, también gratis, con ejercicios interactivos."

"**CodePen** en `codepen.io` te permite explorar miles de páginas hechas por otros desarrolladores, ver su código y aprender observando."

---

## Cierre del curso [9:00 – 10:00]

*[Mostrar en pantalla: resumen de las 7 lecciones]*

"¡Lo lograste! En este curso aprendiste qué es un sitio web, cómo estructurar HTML, qué elementos usar, cómo aplicar estilos con CSS, cómo centrar y decorar contenido, y construiste tu propia página de perfil."

"El desarrollo web es una habilidad que se mejora haciendo. La próxima vez que visites una página que te guste, presiona F12 y explora cómo está hecha."

"¡Gracias por completar el curso y mucho éxito en tu camino como desarrollador web!"
