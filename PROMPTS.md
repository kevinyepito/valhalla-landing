# PROMPTS.md

Registro de prompts utilizados durante el desarrollo y la prueba técnica, documentando su intención, estructura, resultados y ajustes realizados.

---

## 1. Carrusel de testimonios sin JavaScript con indicadores circulares

* **Objetivo:** Implementar un carrusel horizontal en la sección `#testimonials` sin JavaScript, reemplazando las flechas por 3 indicadores circulares vinculados a `#testimonial-1`, `#testimonial-2` y `#testimonial-3`, reutilizando la estructura de tarjetas existente y una lógica similar a un carrusel de práctica basado en `translateX`.
* **Prompt exacto:**
  > acà te voy a dar como lo tengo, me ayudas a que el carrusel funcione con una estructura como la que te daré:
  > `[CSS de main #testimonials, .cards-container, .client-card y .client-card-head]`
  > `[HTML de section#testimonials con etiqueta, título, botones SVG y 3 .client-card con ids testimonial-1, testimonial-2 y testimonial-3]`
  > quiero que cumplas con esto: "Sin JavaScript, las flechas "anterior/siguiente" de la referencia se reemplazan por 3 indicadores (enlaces a #testimonial-1, #testimonial-2 y #testimonial-3) con el estilo circular de la referencia."
  > y que lo hagas con código similar a este siguiendo la misma lógica:
  > `[HTML de section#carrusel-prueba con inputs radio y .carousel-images]`
  > `[CSS de .simple-carousel, .carousel-images, .carousel-buttons y #slide1:checked~.carousel-images]`
* **Técnica aplicada:**
  * **Contexto:** código actual del HTML y CSS de `#testimonials` (variables CSS, estados `:hover` y `scale`) junto con el ejemplo de práctica del carrusel.
  * **Tarea:** adaptar el carrusel para que funcione sin JavaScript con 3 indicadores circulares y desplazamiento horizontal.
  * **Restricciones:** sin JavaScript, mantener la base estructural de las tarjetas, cumplir el requisito de los 3 indicadores con estilo circular y seguir una lógica similar al ejemplo dado.
  * **Ejemplos:** el código HTML y CSS del carrusel de práctica como referencia de patrón.
* **Resumen de lo que respondió la IA:** Propuso un contenedor visor con `overflow: hidden`, una fila flexible `.cards-container` con `transform: translateX(...)` y un selector de estado para mover las tarjetas y resaltar el indicador activo, señalando además el cuidado con el `scale` en `:hover` y el cálculo del `gap` al desplazar.
* **Qué conservaste o cambiaste y por qué:** Conservé la estructura visual de las tarjetas, las variables CSS (`--color-surface`, `--color-text`, `--color-accent`, `--color-bg`, `--radio-card`, `--radio-pill`) y el efecto `:hover`. Al intentar combinar los `<a>` con `<input type="radio">` y `:checked`, noté que los enlaces no marcaban el radio button y ajusté el enfoque usando `<label for="...">` con `cursor: pointer` para activar los radios y controlar el `translateX` y el estado activo de los indicadores.

---

## 2. Menú hamburguesa responsive sin JavaScript (`:checked`)

* **Objetivo:** Convertir la barra de navegación en un menú hamburguesa en vistas móviles sin usar JavaScript, mostrando y ocultando la lista de enlaces mediante un checkbox y el selector `:checked`.
* **Prompt exacto:**
  > excelente, por ultimo para la nav bar del menu quiero que se vuelva hamburguesa y que oculte y muestre el contenodp sin JS, con esta estructura:
  > `<input type="checkbox" id="menu-toggle" class="d-none">`
  > `<label for="menu-toggle" class="menu-btn d-md-none"><span class="hamburger-icon">☰</span> Menú</label>`
  > `<nav><ul class="d-flex gap-2 ">...</ul></nav>`
  > `[CSS de .menu-btn, .hamburger-icon y @media (max-width: 767.98px) con #menu-toggle:checked~nav]`
* **Técnica aplicada:**
  * **Contexto:** marcado HTML con `<input type="checkbox">`, `<label for="menu-toggle">` y `<nav>`, apoyado en utilidades de visibilidad (`d-none`, `d-md-none`, `d-flex`) y reglas CSS con media query y `#menu-toggle:checked ~ nav`.
  * **Tarea:** hacer que el menú colapse en modo hamburguesa y alterne su visibilidad al hacer clic sin JavaScript.
  * **Restricciones:** sin JavaScript, respetando la estructura HTML y clases indicadas.
* **Resumen de lo que respondió la IA:** Validó/estructuró el patrón de *checkbox hack* enlazando el `<label for="menu-toggle">` con `#menu-toggle:checked ~ nav` para alternar entre `display: none` y `display: block` en pantallas menores a `768px` (`max-width: 767.98px`), manteniendo el botón oculto en escritorio con `d-md-none`.
* **Qué conservaste o cambiaste y por qué:** Conservé el `<input type="checkbox" class="d-none">`, el `<label for="menu-toggle">` y la regla `#menu-toggle:checked ~ nav`, ajustando únicamente propiedades de espaciado, alineación y `!important` donde las clases de Bootstrap (`d-flex`, `gap-2`) competían con la disposición vertical del menú desplegado en móvil.

---

## 3. Tarjetas de planes con Bootstrap sin alterar el resto de la página

* **Objetivo:** Maquetar 3 planes (**Básico** a 40 USD/repositorio al mes, **Pro** a 70 USD destacado y **Empresa** a 110 USD), cada uno con 3 beneficios y un enlace a `#faq`, usando la estructura de `.card` de Bootstrap sin modificar el aspecto del resto del sitio.
* **Prompt exacto:**
  > puedes acomodar esta información en la estructura de cards basica que ya tengo y para darle estilo también:
  > Contenido común: 3 planes, Básico (40 USD por repositorio al mes), Pro (70 USD, plan destacado) y Empresa (110 USD). Cada uno con 3 beneficios y un botón que lleva a #faq. En las dos opciones, el resto de la página debe verse igual que antes de agregar el framework.
  > `[HTML con .container, .row.gap-5, columnas col-12 col-md-6 col-lg-4 y .card con style="width: 18rem;"]`
* **Técnica aplicada:**
  * **Contexto:** plantilla HTML con sistema de rejilla y `.card` de Bootstrap, además del requerimiento de precios, plan destacado, 3 beneficios y enlace `#faq`.
  * **Tarea:** rellenar las tarjetas con los datos de los planes y aplicar estilos coherentes con el diseño.
  * **Restricciones:** no alterar el aspecto del resto de la página al introducir el framework.
* **Resumen de lo que respondió la IA:** Distribuyó los 3 planes en columnas responsivas con los precios, la distinción del plan **Pro**, listas de 3 beneficios y enlaces a `#faq`, encapsulando los estilos en clases propias para no pisar otros componentes ni el resto de la página, y reemplazando el ancho fijo `18rem` y `gap-5` sobre `.row` por clases y espaciados compatibles con el grid.
* **Qué conservaste o cambiaste y por qué:** Conservé la rejilla responsiva (`col-12 col-md-6 col-lg-4`) y el contenido exacto de los planes y el destino `#faq`; cambié el `style="width: 18rem;"` por anchos flexibles dentro de cada columna y encapsulé los estilos de la sección para evitar efectos secundarios en otras tarjetas o secciones del proyecto.

---

## Reflexión: ¿en qué momento la IA dio algo incorrecto y cómo lo detectaste?

Lo que más problemas me dió fue el carrusel, aunque no fueron problemas complicados porque yo ya tenía una estructura hecha con un carrusel que funcionaba y lo habñia hecho de la manera más sencilla posible, pero la IA a pesar de que especifiqué que era solo adecuarlo al ejercicio hizo unos cambios en los botones haciendolos invisibles y el carrusel no funcionaba, entonces tuve que hacerlo a mano hasta cierto punto donde ya estaba organizado con botones, id asociados a cada elemento y mostrando una sola imagen y lo unico que la IA tuvo que hacer fue que cambiar entre imagenes.

