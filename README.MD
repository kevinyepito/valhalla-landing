# Valhalla landing

## Información del autor y cohorte

* **Autor:** Kevin Yepes Quiceno
* **Clan:** Van Rossum
* **Cohorte:** Cohorte 8

---

## Enlaces

* **Repositorio:** `https://github.com/kevinyepito/valhalla-landing`
* **Sitio publicado:** `https://kevinyepito.github.io/valhalla-landing/`

---

## Capturas de pantalla y validación

* **Vista móvil:** `!(./assets/screenshots/mobile.png)`
* **Vista escritorio:** `![Vista escritorio 1440px](./assets/screenshots/pc.png)`

---

## Decisiones técnicas

1. **Uso de `<label for="...">` y `input[type="radio"]` / `input[type="checkbox"]` sin JavaScript:** Para resolver el menú hamburguesa en móvil y el cambio de estado en el carrusel sin scripts, elegí controles nativos (`checkbox` y `radio`) asociados a etiquetas `<label for="...">` y selectores CSS como `:checked` y `~` (hermano general). Así el navegador gestiona el estado y la accesibilidad básica del control de forma nativa sin depender de código JavaScript.
2. **Flexbox frente a Grid en secciones y listas de tarjetas:** Utilicé **Flexbox** (`display: flex`) para organizar filas/columnas flexibles, alinear cabeceras, centrar botones circulares y desplazar horizontalmente el carrusel con `transform: translateX(...)`, reservando la rejilla responsiva de columnas cuando tocó distribuir bloques en varias resoluciones. En contenedores flex en columna añadí `align-self: flex-start` y `flex-shrink: 0` en iconos/botones para evitar estiramientos o aplastamientos no deseados.
3. **Encapsulación de estilos y variables CSS:** Centralicé los colores y radios en variables CSS (`--color-bg`, `--color-surface`, `--color-text`, `--color-accent`, `--radio-card`, `--radio-pill`) y acoté las reglas de secciones específicas para evitar colisiones visuales entre componentes o con estilos base del proyecto.

---

## Plus realizados

* **Plus A (Framework CSS):** `[Sí / No]` — Si elegiste **Bootstrap**, indícalo aquí y explica que lo usaste para la estructura de rejilla/tarjetas en la sección de planes manteniendo los estilos personalizados encapsulados para no alterar el resto de la página (o explica qué otro framework elegiste y por qué).
* **Plus B (IA / Prompting básico):** **Sí** — Documentado en `PROMPTS.md`, incluyendo objetivos, prompts exactos, técnicas aplicadas, resúmenes de respuestas, ajustes realizados y una reflexión sobre errores detectados al probar el código.

---

## Declaración de uso de IA

* **¿Se utilizó IA?** Sí.
* **¿En qué se utilizó?** Apoyo para resolver estilos CSS (inputs tipo *pill*, tamaño fijo de `<svg>`, inversión de colores en `:hover`, animación con `@keyframes`), estructurar el carrusel sin JavaScript y el menú hamburguesa, adaptar las tarjetas de planes y redactar la documentación.
* **¿Dónde está documentado?** En el archivo `PROMPTS.md` del repositorio.

---

## Retos encontrados y cómo los resolviste

* **El carrusel no avanzaba al hacer clic en los indicadores:** Al combinar enlaces `<a href="#testimonial-X">` con selectores `#testimonial-X:checked`, los enlaces cambiaban el hash de la URL pero no marcaban los `input[type="radio"]`. Lo resolví vinculando cada indicador con `<label for="testimonial-X">` y actualizando los selectores CSS correspondientes.
* **Elementos estirados dentro de contenedores `flex-direction: column`:** Al aplicar `display: flex; flex-direction: column;` a un contenedor padre, las etiquetas tomaban todo el ancho por defecto. Lo solucioné aplicando `align-self: flex-start` para que se ajustaran al contenido.
* **Mantener el aspecto del resto de la página al integrar estilos de framework/componentes:** Evité reglas globales invasivas y acoté los estilos de las tarjetas y botones para conservar la estética oscura y las variables del proyecto.