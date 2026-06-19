# Guión de Narración — Lección 4: Introducción a CSS

**Duración estimada**: 12 minutos  
**Editor a mostrar**: JSFiddle (https://jsfiddle.net/)

---

## Introducción [0:00 – 0:30]

*[Mostrar en pantalla: la misma página, primero sin CSS y luego con CSS]*

"¿Recuerdas cómo se veía nuestra página sin CSS? Texto negro sobre fondo blanco, sin ningún estilo. En esta lección vamos a darle vida usando CSS. Aprenderemos cómo se escribe, qué son los selectores y las propiedades más importantes."

---

## Estructura del CSS [0:30 – 2:30]

*[Mostrar en pantalla: la regla CSS escrita despacio con anotaciones]*

"Una regla CSS siempre tiene tres partes."

*[Escribir en el panel CSS de JSFiddle:]*
```css
h1 {
  color: purple;
}
```

"Primero el **selector**: le dice a qué elemento se aplica el estilo. Aquí es `h1`."

"Luego van las llaves `{ }`. Todo lo que está adentro son las instrucciones de estilo."

"Dentro hay **propiedades** y **valores** separados por dos puntos, y terminados con punto y coma. `color` es la propiedad, `purple` es el valor."

"Si olvidas el punto y coma al final de una línea, el estilo siguiente puede fallar. ¡Es un error muy común!"

---

## Selectores [2:30 – 6:00]

*[Ir agregando cada tipo de selector mientras se explica]*

"Hay tres tipos de selectores que usaremos en este curso."

**Selector de etiqueta:**
```css
p {
  font-size: 1.1em;
  line-height: 1.8;
}
```
"Aplica a TODOS los elementos de ese tipo en la página. Si escribes `p { color: red; }`, todos los párrafos se vuelven rojos."

**Selector de clase:**
```css
.destacado {
  background-color: #ffffcc;
  border-left: 4px solid orange;
  padding: 10px;
}
```
"Una clase se define con un punto antes del nombre. En el HTML se usa así: `<p class='destacado'>`. Puedes aplicar la misma clase a muchos elementos diferentes."

**Selector de id:**
```css
#titulo-principal {
  font-size: 2.5em;
  color: darkblue;
}
```
"Un id se define con `#`. En el HTML: `<h1 id='titulo-principal'>`. A diferencia de la clase, un id debe usarse solo una vez en la página."

---

## Propiedades esenciales [6:00 – 9:30]

*[Mostrar cada propiedad con su efecto en tiempo real en JSFiddle]*

"Vamos a ver las propiedades más útiles para empezar."

```css
body {
  background-color: #f0f8ff;  /* color de fondo */
  font-family: Arial, sans-serif;  /* tipo de letra */
  color: #333;  /* color del texto */
  padding: 30px;  /* espacio interior */
}
```

"`background-color` cambia el color de fondo. Puedes usar nombres en inglés como `blue`, o códigos de color que empiezan con `#`."

"`font-family` cambia el tipo de letra. Siempre pon una alternativa al final: `Arial, sans-serif`."

"`padding` agrega espacio adentro del elemento, entre su contenido y su borde."

"`margin` agrega espacio afuera del elemento, entre él y los otros elementos."

---

## Práctica guiada [9:30 – 11:30]

*[Abrir el starter file en JSFiddle]*

"Tu turno. Abre el enlace de práctica. Vas a completar los estilos del body, el h1, una clase y un id. Sigue los comentarios TODO y experimenta con los valores."

---

## Cierre [11:30 – 12:00]

"Ahora sabes cómo funciona CSS y cuáles son sus selectores principales. En la próxima lección vamos a usar todo esto para hacer páginas visualmente atractivas: centrar contenido, añadir colores y bordes. ¡Nos vemos!"
