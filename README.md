# Tributa — Landing page

Landing page de **Tributa**, un producto ficticio de pagos tributarios usado como
proyecto de demostración. Sitio estático de un solo archivo: HTML, CSS y
JavaScript en línea, sin dependencias ni paso de build.

## Contenido

| Sección | Descripción |
| --- | --- |
| Hero | Titular, llamados a la acción y mock del panel del producto |
| Métricas | Objetivos de diseño del producto (no son resultados medidos) |
| Cómo funciona | Los tres pasos del flujo: conectar, revisar, pagar |
| Soluciones | Seis tarjetas de funcionalidades |
| Antes y después | Comparativa en dos columnas |
| Simulador | Calculadora interactiva de ahorro anual |
| Ejemplos de uso | Perfiles a los que apunta el producto |
| Precios | Tres planes de ejemplo |
| Preguntas | FAQ con `<details>` nativo |
| CTA + footer | Formulario de registro (solo valida en el navegador) |

## Detalles técnicos

- **Sin dependencias.** No hay frameworks, fuentes externas ni peticiones de red.
- **Tema claro y oscuro** vía `prefers-color-scheme`, con todos los colores
  definidos como custom properties en `:root`.
- **Responsive** en tres puntos de quiebre (960 px, 760 px, 420 px), con menú
  hamburguesa en móvil.
- **Accesibilidad:** landmarks semánticos, `aria-label` en controles, foco
  visible y soporte de `prefers-reduced-motion`.
- Las animaciones de entrada usan `IntersectionObserver`.

## Ver en local

Al no tener build, basta con abrir el archivo:

```bash
open index.html          # macOS
xdg-open index.html      # Linux
```

O servirlo por HTTP:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Publicar en GitHub Pages

En **Settings → Pages**, elegir *Deploy from a branch*, la rama que contiene
este código y una de las dos carpetas:

- `/ (root)` — sirve el `index.html` de la raíz
- `/docs` — sirve `docs/index.html`

Ambas opciones funcionan: `docs/index.html` es una copia idéntica de
`index.html`, para que la publicación no dependa de cuál de las dos carpetas
permita elegir la interfaz de GitHub. Una vez elegida una, se puede borrar la
otra copia para no mantener el archivo duplicado.

El sitio queda publicado en `https://<usuario>.github.io/tributa-landing/`.

## Aviso

Tributa es una marca ficticia. Las cifras, precios y métricas de la página son
ilustrativos y no corresponden a un producto ni a una tarifa real. El formulario
de registro no envía datos a ningún servidor.
