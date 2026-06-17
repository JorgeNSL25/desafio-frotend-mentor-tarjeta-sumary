# Frontend Mentor - Results Summary Component

Esta es mi solución al desafío **Results Summary Component** de Frontend Mentor. El objetivo del proyecto es construir una tarjeta de resumen de resultados lo más parecida posible al diseño original, usando HTML y CSS.

## Tabla de contenidos

- [Descripción general](#descripción-general)
- [El desafío](#el-desafío)
- [Captura de pantalla](#captura-de-pantalla)
- [Links](#links)
- [Mi proceso](#mi-proceso)
- [Construido con](#construido-con)
- [Qué aprendí](#qué-aprendí)
- [Desarrollo futuro](#desarrollo-futuro)
- [Autor](#autor)

## Descripción general

El proyecto consiste en una tarjeta dividida en dos partes principales:

1. Una sección izquierda con el resultado principal del usuario.
2. Una sección derecha con el resumen de categorías: Reaction, Memory, Verbal y Visual.

El diseño usa una tarjeta centrada en pantalla, degradados, un círculo de puntuación, filas de resumen con colores suaves y un botón de acción.

## El desafío

Los usuarios deberían poder:

- Ver el diseño adaptado correctamente a distintos tamaños de pantalla.
- Ver estados visuales en elementos interactivos, como el botón `Continue`.
- Visualizar claramente el resultado general y el resumen por categorías.

## Captura de pantalla

Agrega aquí una imagen de tu solución cuando termines:

```md
![Captura del proyecto](./screenshot.jpg)
```

## Links

- Solución en Frontend Mentor: [Agregar link aquí](https://www.frontendmentor.io/solutions)
- Sitio en vivo: [Agregar link aquí](https://tu-sitio-en-vivo.com)
- Repositorio: [Agregar link aquí](https://github.com/tu-usuario/tu-repositorio)

## Mi proceso

Primero trabajé la estructura HTML separando el proyecto en dos secciones: `paleta-izq` para el resultado principal y `paleta-dcha` para el resumen. Después fui aplicando estilos con CSS, usando Grid para dividir la tarjeta principal en dos columnas y Flexbox para alinear los elementos internos.

También ajusté medidas importantes como el tamaño del contenedor, el círculo del resultado, los items del resumen y el botón `Continue`.

## Construido con

- HTML5 semántico
- CSS3
- CSS Grid
- Flexbox
- Variables de colores basadas en HSL
- Fuente Hanken Grotesk
- Flujo de trabajo desktop y responsive

## Qué aprendí

En este proyecto practiqué varios conceptos importantes de CSS:

### Uso de Grid para la estructura principal

Aprendí que Grid es útil cuando necesito dividir una tarjeta en columnas principales.

```css
.container {
  display: grid;
  grid-template-columns: 1fr 1fr;
}
```

### Uso de Flexbox para alinear contenido interno

Usé Flexbox para centrar el contenido del círculo, ordenar los items del resumen y alinear el botón.

```css
.item-name {
  display: flex;
  align-items: center;
  gap: 12px;
}
```

### Crear un círculo con CSS

Aprendí que para crear un círculo se necesita que el ancho y alto sean iguales, y luego aplicar `border-radius: 50%`.

```css
.circulo {
  width: 200px;
  height: 200px;
  border-radius: 50%;
}
```

### Usar degradados

También practiqué el uso de `linear-gradient` para lograr el fondo morado/azul del diseño.

```css
.paleta-izq {
  background: linear-gradient(
    to bottom,
    hsl(252, 100%, 67%),
    hsl(241, 81%, 54%)
  );
}
```

### Separar partes del texto para aplicar colores distintos

Aprendí que si quiero cambiar solo el color de una palabra o de un número, debo envolver esa parte en una etiqueta como `span` o `strong`.

```html
<span class="item-name">
  <img src="assets/images/icon-reaction.svg" alt="">
  <span>Reaction</span>
</span>

<span class="score">
  <strong>80</strong>
  <span>/ 100</span>
</span>
```

## Desarrollo futuro

Cosas que quiero seguir mejorando:

- Hacer el diseño completamente responsive para mobile.
- Usar el archivo `data.json` para cargar los items dinámicamente con JavaScript.
- Mejorar la organización de clases en CSS.
- Practicar más con `padding`, `margin`, `gap` y medidas exactas.
- Agregar estados `hover` y `focus` más completos.

## Autor

- Frontend Mentor: [@jorgesalgado199925](https://www.frontendmentor.io/profile/jorgesalgado199925)
- GitHub: [jorgebackend25](https://github.com/jorgebackend25)

## Agradecimientos

Gracias a Frontend Mentor por entregar desafíos reales para practicar HTML y CSS. Este proyecto me ayudó a mejorar mi comprensión de estructura, medidas, colores, alineación y componentes visuales.
