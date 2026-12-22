# Sitio de Maximiliano Osorio-Requena

Sitio académico estático y bilingüe, publicado con GitHub Pages en https://maxosorio-research.github.io/. No necesita compilación: los archivos se publican tal cual.

## Estructura

El inglés está en la raíz y el español en `/es/`. Cada página enlaza a su par en el otro idioma con el selector EN / ES y con `hreflang`.

| Página | Inglés | Español |
|---|---|---|
| Inicio | `index.html` | `es/index.html` |
| Investigación | `research/index.html` | `es/investigacion/index.html` |
| Experiencia | `experience/index.html` | `es/experiencia/index.html` |
| CV | `cv/index.html` | `es/cv/index.html` |

Otros archivos:

- `assets/css/site.css`: todos los estilos (paleta y tipografías en `:root`).
- `assets/img/`: retrato, escudos de la UAI y de la Autónoma, favicon e imágenes de Jano (hoy fuera del sitio).
- `assets/docs/`: CV en PDF, y resumen ejecutivo e informe de la prueba piloto del CDIR, en español e inglés.
- `Publicaciones/index.html`: dirección antigua, que redirige a `/es/investigacion/`.
- `404.html`, `robots.txt`, `sitemap.xml`, `site.webmanifest`, `.nojekyll`.

Las rutas de recursos y enlaces internos empiezan con `/`. Por eso, para verlo en el computador hay que servirlo desde la raíz del repositorio (por ejemplo, `python -m http.server`) y no abriendo los archivos con doble clic.

## Sistema visual

- Colores: marfil `#f8f7f3` (fondo), verde Oxford `#123b32` (títulos), tinta `#202321` (texto), burdeos `#762d3d` (enlaces), piedra `#696a64` (texto secundario) y línea `#deddd6`.
- Tipografías: EB Garamond (nombre y títulos), Source Serif 4 (texto), Inter (navegación y datos) e IBM Plex Mono (años), cargadas desde Google Fonts.

## Agregar o cambiar contenido

- Cada cambio va en las dos versiones, la inglesa y la española.
- Una página nueva necesita su enlace en el menú de todas las páginas, su par en el otro idioma con `hreflang` y su entrada en `sitemap.xml`.
