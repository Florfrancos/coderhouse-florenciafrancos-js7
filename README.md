# Tienda de remeras

Tienda de remeras interactiva, hecha con HTML, SCSS y JavaScript para Coderhouse. Los productos se dibujan en pantalla desde un array, se pueden comprar, se arma un carrito con el total, se busca por color y se pueden agregar remeras nuevas desde un formulario.

En esta entrega se pasó el simulador de `prompt` y `alert` a **DOM y eventos**: ahora todo se muestra y se maneja desde la página.

## Cómo usarlo

1. Descargá o cloná el repositorio.
2. Abrí `index.html` en el navegador.
3. Hacé clic en **Comprar** para agregar una remera al carrito.
4. Usá **Eliminar** para sacar una remera del carrito (el stock se devuelve).
5. Escribí en el buscador para filtrar las remeras por color.
6. Completá el formulario para agregar una remera nueva al catálogo.

## Funcionalidades

- **Catálogo:** se renderiza desde el array `productos` con una tarjeta por remera (imagen, precio y stock).
- **Compra:** el botón *Comprar* descuenta una unidad de stock y agrega la remera al carrito. Si no hay stock, muestra un mensaje de error.
- **Carrito:** se renderiza desde el array `carrito`, permite eliminar remeras y calcula el total con `reduce`.
- **Buscador:** filtra el catálogo en tiempo real mientras se escribe. Si el color no existe, avisa con un mensaje.
- **Formulario:** permite agregar una remera con color, stock y precio. Valida que el color no esté vacío, que el stock y el precio sean mayores a cero y que el color no exista.
- **Mensajes en pantalla:** los avisos de éxito, error y eliminación se muestran en la página con estilos distintos, sin `alert`.

## Clase Producto

Cada remera se crea con `new Producto(id, color, stock, precio, imagen)`:

| Propiedad | Descripción |
|-----------|-------------|
| `id` | Identificador único (por ejemplo `"remeraNegra"`) |
| `color` | Color de la remera |
| `stock` | Unidades disponibles |
| `precio` | Precio en pesos |
| `imagen` | Ruta de la imagen de la remera |

## Productos y stock inicial

| Color | Stock | Precio |
|-------|-------|--------|
| Negra | 10 | $10000 |
| Roja | 4 | $7000 |
| Blanca | 7 | $8000 |
| Verde | 8 | $9000 |
| Azul | 5 | $6000 |

## Conceptos aplicados

- **DOM:** selección de elementos con `getElementById` y renderizado dinámico con `innerHTML` y template literals.
- **Eventos:** `click` para comprar, eliminar y agregar remeras, e `input` para el buscador.
- **Delegación de eventos:** un solo listener en el catálogo y otro en el carrito, que detectan el botón con `event.target` y leen los datos con `dataset`.
- **Clases y objetos:** la clase `Producto` con su constructor y `this`.
- **Arrays y sus métodos:** `push`, `splice`, `find`, `filter`, `some`, `reduce` y `forEach`.
- **Validaciones** de los datos del formulario con condicionales.
- **Funciones** reutilizables para renderizar, comprar y eliminar.
- **SCSS:** variables y mixins organizados en carpetas, compilados a CSS.

## Tecnologías

- HTML
- SCSS / CSS
- JavaScript

## Estructura del proyecto

```
├── index.html
├── css
│   └── style.css
├── scss
│   ├── base
│   │   └── base.scss
│   └── Utilities
│       ├── variables.scss
│       └── mixins.scss
├── js
│   └── main.js
├── imagenes
└── README.md
```

## Estilos con SCSS

Los estilos están escritos en SCSS y divididos en carpetas:

- `scss/Utilities/variables.scss`: variables (colores, espaciados, etc.).
- `scss/Utilities/mixins.scss`: mixins reutilizables.
- `scss/base/base.scss`: estilos generales de la página.

Se compilan a `css/style.css`, que es el archivo que carga el `index.html`.

## Autora

Florencia Francos, Coderhouse (curso de Desarrollo Web).