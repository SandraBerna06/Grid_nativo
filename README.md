
## 🍱 Bento Grid · MacBook Pro

Maqueta web tipo **Bento** inspirada en la página de características del MacBook Pro de Apple. Está construida con **CSS Grid anidado**, **CSS nesting**, **variables CSS** en un fichero aparte y **modo claro/oscuro** automático.

### Estructura del proyecto

```
├── index.html       # Estructura semántica y contenido (SVG inline)
├── styles.css       # Layout, componentes y animaciones
└── variables.css    # Tokens de diseño (colores, radios, sombras, tiempos)
```

### Cómo verlo

1. Clona o descarga el repositorio.
2. Abre `index.html` en el navegador (no necesita servidor ni dependencias).
3. La tipografía **Inter** se carga desde Google Fonts, por lo que hace falta conexión a internet.

### Diseño responsive

| Ancho de pantalla | Comportamiento |
|---|---|
| `≥ 700px` | Grid principal de **3 columnas** (`1fr 1.5fr 1fr`) |
| `< 700px` | Las 3 columnas se apilan una debajo de otra |

Cada columna contiene un **segundo nivel de grid** (`.sub-grid`) con celdas de distintos tamaños:

- **Una unidad**: tarjetas de datos como `2x`, `11x`, `8TB` o `64GB`.
- **Toda la fila** (`grid-column: 1 / -1`): batería, teclado, macOS, puertos.
- **Varias filas** (`grid-row: span 2`): XDR, ilustración del portátil, ProMotion.
- **Columnas mixtas**: la columna central usa 6 columnas para combinar anchos de 2, 3, 4 y 6 unidades.

### Técnicas de CSS utilizadas

- **Grid anidado** en dos niveles.
- **Variables CSS** en `variables.css`, importadas con `@import "./variables.css"`.
- **CSS nesting** nativo: `&:hover`, selectores hijos y `@media` dentro de la regla.
- **Modo claro y oscuro** con `@media (prefers-color-scheme: dark)`, redefiniendo las variables, y `color-scheme: light dark`.
- **Tipografía fluida** con `clamp()` para que los números se adapten al ancho disponible.
- **Degradados, `mask` y `conic-gradient`** para los elementos gráficos (anillo ProMotion, matriz de píxeles).
- **SVG inline** reutilizable con `<symbol>` y `<use>` para los iconos de ondas y puertos.

### Animaciones

- Todas las tarjetas se elevan ligeramente al pasar el ratón (`transform` + `box-shadow` con `transition`).
- Detalles propios por tarjeta: brillo desplazándose en **XDR**, giro del anillo **ProMotion**, inclinación de los chips **M1** y teclas resaltadas en el **Magic Keyboard**.
- Se respeta `prefers-reduced-motion`: si el usuario lo tiene activo, las animaciones se desactivan.

### Accesibilidad

- HTML semántico (`main`, `section`, `article`) con `h1` oculto visualmente.
- Iconos decorativos con `aria-hidden` y la ilustración principal con `role="img"` y `aria-label`.
- Texto secundario con contraste suficiente en ambos temas.

### Cumplimiento del enunciado

- [x] Grid de primer nivel con 3 columnas por encima de 700px y apiladas por debajo
- [x] Segundo nivel de grid con celdas de una unidad, de fila completa y de varias filas
- [x] Contenido trabajado: fuentes, ilustraciones e iconos
- [x] Variables CSS en fichero aparte, importadas y utilizadas
- [x] CSS anidado
- [x] Media query de modo claro y oscuro
- [x] Animación sutil al pasar el ratón por las celdas
