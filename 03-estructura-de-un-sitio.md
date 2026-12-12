---
titulo: "La estructura de un sitio Jekyll"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 03 de 16"
url: https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La estructura de un sitio Jekyll

*El portafolio de Rocío ya es un sitio Jekyll, pero todavía se parece mucho a sus tres archivos HTML. Este capítulo abre la carpeta y explica qué hace cada pieza: el archivo de configuración, las carpetas con guion bajo, la ficha YAML que lleva cada página, lo que Jekyll procesa y lo que copia tal cual, la carpeta de resultado y el orden en que Jekyll lee, transforma y escribe. Al final recorres un archivo por sus etapas y desarmas por dentro un sitio real: el mismo donde lees este curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html.

El sitio de Rocío que usas en este capítulo está en `cap03_estructura/`. Es su página de «Páginas web» pasada a Jekyll con el mínimo de cambios: sus tres páginas (`index.md`, `proyectos.html` y `contacto.md`), la hoja de estilos y las imágenes en `assets/`, una sola plantilla `_layouts/base.html` que contiene el HTML común, y un `_config.yml` corto. El menú sigue escrito a mano en la plantilla y los textos de cada página, en su archivo: lo que cambia es **quién arma** las páginas.

Para construirla: `bundle install` y `bundle exec jekyll serve`, como en el capítulo anterior.

## `_config.yml`: la configuración y las variables del sitio

`_config.yml` es el archivo donde le dices a Jekyll cosas que valen para **todo** el sitio. El de Rocío, tal como está en la carpeta:

```
# Configuración del sitio de Rocío Andrade. Reinicia `jekyll serve` después de cambiarla.
title: Rocío Andrade
description: Ilustradora y diseñadora gráfica en Medellín. Libros infantiles, carteles e identidades de marca.
lang: es

exclude:
  - README.md
  - Gemfile
  - Gemfile.lock
  - vendor
```

Está escrito en **YAML** (*YAML Ain't Markup Language*), un formato de texto para datos que Jekyll usa en casi todas partes. Se lee fácil con cuatro reglas:

- Una línea `clave: valor` es un dato. Los dos puntos van pegados a la clave y seguidos de un espacio.
- Una lista se escribe con un guion por elemento, uno por línea, con sangría (espacios al inicio) bajo su clave: es el caso de `exclude`.
- La sangría **son espacios**, nunca tabuladores, y significa pertenencia.
- Todo lo que sigue a `#` es un comentario.

Un valor con dos puntos o con comillas adentro conviene ponerlo entre comillas (`title: "Roto: sin cerrar"`); sin ellas, Jekyll se queja: si el error está en `_config.yml`, no construye nada; si está en el front matter de una página, avisa con un `YAML Exception` y sigue con las demás (el capítulo 2 muestra los dos mensajes).

Lo importante es lo que Jekyll hace con el archivo: convierte cada clave en una **variable del sitio** (*site variable*) que puedes usar en cualquier plantilla con la forma `{{ site.clave }}`. En `base.html` de Rocío hay dos: `{{ site.title }}` escribe «Rocío Andrade» en el enlace de la marca, y `{{ site.description }}` llena la `meta description`. Cambias el título en un solo lugar y cambia en todas las páginas. (La sintaxis de las dobles llaves es **Liquid**, que ves a fondo en el capítulo 4.)

Además de lo que tú escribes, Jekyll agrega variables propias: `site.time` (la hora de la construcción), `site.pages` (la lista de páginas), `site.posts` (los artículos) y otras. Y puedes inventar las que quieras: `lang: es` está ahí para que, a partir del capítulo 4, la plantilla escriba `<html lang="{{ site.lang }}">` sin repetir «es».

Algunas claves que verás en el curso, con el capítulo donde aparecen: `url` y `baseurl` (capítulo 9), `plugins` (el 10), `collections` (*colecciones*, grupos de archivos del mismo tipo) y `defaults` (*valores por omisión*: claves de front matter que se aplican a todas las páginas de un tipo), ambas en el 7; `permalink` (la dirección final de una página, el 6) y `exclude` (esta sección y la cuarta). La regla que no se olvida: **`_config.yml` solo se lee al arrancar**. Si lo cambias con `jekyll serve` encendido, detén el servidor y arráncalo de nuevo.

> **Imagínalo así.** `_config.yml` es la hoja de datos de la casa que pegas junto al tablero de llaves: el nombre de la familia, la dirección, el idioma, qué habitaciones no se alquilan. Todo el que entra a la casa (cada página) consulta la misma hoja, y cuando algo cambia, se corrige en un solo papel.

*Diagrama: **De una clave del `_config.yml` a una página.** Tres columnas de izquierda a derecha. A la izquierda, el `_config.yml` de Rocío con sus claves `title`, `description`, `lang` y la lista `exclude`. En el centro, el `_layouts/base.html` con los dos puntos donde se usan: `{{ site.title }}` en el enlace de la marca, y `{{ site.description }}` en la `meta description`. A la derecha, el HTML de `_site/index.html`: `<a class="marca" href="/">Rocío Andrade</a>` y `<meta name="description" content="Ilustradora y diseñadora gráfica en Medellín…">`. Flechas unen cada clave con su hueco y su resultado; `lang` y `exclude` tienen una nota: «`lang` se usa desde el capítulo 4» y «`exclude` le dice a Jekyll qué no procesar».* ([ver el diagrama](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-diagrama-1))

## `_layouts`, `_includes`, `_data`, `_posts` y `_sass`

Jekyll reconoce un puñado de carpetas por su nombre. Empiezan con un guion bajo, y eso las marca como **especiales**: Jekyll las **lee**, pero no las copia al sitio. La tabla de abajo es el mapa de todo el curso; en este capítulo solo hay `_layouts`, y cada una de las demás se estrena en un capítulo:

| Carpeta | Qué guarda | Se estrena en |
|---|---|---|
| `_layouts/` | Las **plantillas de página** (*layouts*): el esqueleto HTML en el que se envuelve cada página | Aquí (`base.html`) y en el capítulo 5 |
| `_includes/` | Las **piezas reutilizables** (*includes*): el menú, el pie, una tarjeta | Capítulo 5 |
| `_posts/` | Los **artículos** (*posts*) del blog, con la fecha en el nombre del archivo | Capítulo 6 |
| `_drafts/` | Borradores de artículos, sin fecha, que no se publican | Capítulo 6 |
| `_data/` | **Datos** en YAML, JSON o CSV (formatos de texto para listas y tablas) que las plantillas leen: el menú, los proyectos | Capítulo 7 |
| `_sass/` | Los **parciales de Sass**, hojas de estilo en pedazos que se compilan a CSS | Capítulo 8 |
| `_site/` | El **resultado** de la construcción | Sección 5 de este capítulo |

(Hay carpetas con otro papel que no empiezan con guion bajo: `assets/`, donde Rocío guarda CSS e imágenes, es una carpeta común y corriente que Jekyll copia, y de la que se habla en la sección 4.) Detalles de la documentación de Jekyll que vale la pena guardar:

- **`_layouts/` y `_includes/`** son las dos carpetas de plantillas. El layout es el **molde grande** (el cuerpo completo de una página) y el include, la **pieza pequeña** que se pega dentro. Rocío solo tiene el primero, `base.html`, con todo el HTML.
- **`_posts/`** exige un nombre con forma `AÑO-MES-DÍA-título.md`: la fecha del artículo sale del nombre.
- **`_data/`** carga sola todos los archivos `.yml`, `.yaml`, `.json`, `.csv` y `.tsv`: un archivo `menu.yml` queda disponible como `site.data.menu`.
- **`_sass/`**, a diferencia de las otras, no se lee sola: un archivo de `assets/` la importa (capítulo 8).

Fíjate en el `base.html` de Rocío, que es el único archivo de plantilla de esta carpeta. Completo, porque es corto:

```
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{{ page.title }}</title>
  <meta name="description" content="{{ site.description }}">
  <link rel="icon" href="/assets/img/favicon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="/assets/css/estilos.css">
</head>
<body>
  <a class="saltar" href="#contenido">Saltar al contenido</a>

  <header class="cabecera">
    <a class="marca" href="{{ '/' | relative_url }}">{{ site.title }}</a>
    <nav aria-label="Principal">
      <ul class="menu">
        <li><a href="/">Inicio</a></li>
        <li><a href="/proyectos.html">Proyectos</a></li>
        <li><a href="/contacto.html">Contacto</a></li>
      </ul>
    </nav>
  </header>

  <main id="contenido">
    {{ content }}
  </main>

  <footer class="pie">
    <p>© 2026 Rocío Andrade. Sitio hecho con Jekyll.</p>
  </footer>
</body>
</html>
```

Es el HTML de «Páginas web» con tres objetos de Liquid: `{{ page.title }}` (el título de **cada** página), `{{ site.description }}` y `{{ site.title }}` (los de `_config.yml`); un filtro, `relative_url`, que escribe bien la ruta de la marca (capítulo 4); y uno más, el más importante, `{{ content }}`: el lugar donde Jekyll pega el contenido de la página que está construyendo. Rocío tiene tres páginas y un solo molde: lo que se repetía (el `head`, el menú, el pie) ya vive una sola vez. Cómo hacer que el menú y el año dejen de estar escritos a mano es el tema del capítulo 4.

*Diagrama: **El mapa de carpetas.** El árbol de `cap03_estructura/` a la izquierda y, a la derecha, lo que cada parte hace. Las carpetas con guion bajo en un color («Jekyll las lee, no las copia»), con `_layouts/base.html` resaltado porque es la única que tiene contenido en este capítulo; `_includes/`, `_posts/`, `_drafts/`, `_data/` y `_sass/` dibujadas con trazo punteado y su capítulo («aparece en el capítulo 5», «en el 6», «en el 7», «en el 8»). `assets/` en otro color («se copia tal cual»), y `index.md`, `proyectos.html` y `contacto.md` en un tercero («se procesan»). Aparte, `_site/` en gris con la etiqueta «sale de aquí, nunca se edita».* ([ver el diagrama](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-diagrama-2))

### Un sitio real por dentro: el que estás leyendo

El sitio donde lees este curso, `aaramirez.github.io`, es un Jekyll de verdad, publicado con la construcción clásica de GitHub Pages desde 2015 (su primer *commit*, un punto guardado en el historial de Git, es del 17 de octubre de ese año). Tiene el mismo esquema que el de Rocío, más grande. Esto es lo que se ve al mirar su repositorio, que es público:

- **No hay `Gemfile` ni carpeta `.github/workflows`**: no los necesita. Con la construcción clásica, GitHub construye el sitio solo, con sus versiones de Jekyll.
- **`_config.yml`** fija el título, la descripción, el idioma (`es`), el convertidor de Markdown (kramdown, con *syntax highlighting*, resaltado de sintaxis: colorea el código) y una regla de direcciones para los artículos: `permalink: none`, que arma la ruta con las categorías y el nombre del artículo. Pide `include: _pages` (para que Jekyll lea esa carpeta con guion bajo) y excluye algunos directorios con demos viejas. También define los `defaults`: todo artículo y toda página usan el layout `inner`.
- **`_layouts/`** tiene cuatro: `base.html` (el esqueleto, con el menú, el pie y la analítica), y tres que **heredan** de él (*inherit*: se construyen sobre él, como una plantilla que se mete dentro de otra): `default`, `inner` (el de los artículos) y `cv` (el de la página del CV).
- **`_includes/`** tiene cuatro piezas: la etiqueta de analítica en dos partes (`gtm-head.html` y `gtm-body.html`), la tarjeta de cada curso (`tarjeta-curso.html`) y una pequeña que escribe fechas en español (`fecha.html`).
- **`_data/`** tiene ocho archivos: el menú (`nav.yml`), el catálogo de cursos (`catalogo.yml`), el CV (`cv.yml`) y algunos más. **El catálogo se genera con un script de otro repositorio, privado**: su primera línea dice «Generado por … No editar a mano». Es el caso del capítulo 7.
- **`_posts/`** tiene 100 archivos, en subcarpetas por tema: 99 son artículos en Markdown y uno es un PDF. Al construir una copia del repositorio en esta máquina, 71 se publicaron; 28 tienen `published: false`.

> **Imagínalo así.** Piensa en una imprenta pequeña. La plancha del encabezado (el layout), las viñetas que se repiten (los includes) y la libreta de direcciones (los datos) están guardadas en un cuarto de trabajo, y no salen a la calle. Lo que sale a la calle son las páginas ya impresas, y las imágenes y los PDF que simplemente se fotocopian. Abrir el cuarto de trabajo de un sitio real es lo que hace el laboratorio.

Los cursos que cuelgan de este sitio, en cambio, **no son Jekyll**: cada uno es un repositorio aparte con HTML ya generado por un programa en Python y un archivo `.nojekyll`, y GitHub Pages los sirve bajo `aaramirez.github.io/<curso>/` como sitios de proyecto (el capítulo 9 explica el archivo). Es un ejemplo de cuándo Jekyll no hace falta: como el HTML llega ya generado, no hay nada que procesar, y el `.nojekyll` le avisa a GitHub Pages que lo deje así.

> **Laboratorio interactivo: Explorador de un sitio real: abre cada carpeta de este mismo sitio y mira qué página genera**
>
> Recorre la estructura de `aaramirez.github.io`: toca cada carpeta o archivo y mira qué es, qué hace Jekyll con él y qué produce en `_site`. Usa el filtro para ver solo lo que se publica, lo que no, o las plantillas y los datos. Los números salen de construir una copia del repositorio en esta máquina.
>
> Esta es la estructura del repositorio de `aaramirez.github.io` (el sitio donde lees el curso). Toca un elemento para ver qué es y qué produce. Los números salen de construir una copia en esta máquina: 77 páginas HTML y 97 archivos en `_site`.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-lab-2

## El front matter: la ficha YAML de cada página

Cada página que Jekyll debe procesar empieza con una **ficha** entre dos líneas de tres guiones. Se llama **front matter** (*materia frontal*) y es YAML, igual que `_config.yml`. Así empieza `index.md`:

```
---
layout: base
title: Rocío Andrade · Ilustradora y diseñadora gráfica en Medellín
---
```

Después de la segunda línea de guiones viene el contenido de la página. Esa es toda la receta: una ficha arriba, el contenido abajo. Las dos claves de la ficha de Rocío hacen cosas distintas:

- `layout: base` le dice a Jekyll que envuelva esta página en `_layouts/base.html`. Sin la clave, la página sale sin plantilla; y si el nombre no existe, Jekyll avisa con `Layout 'x' requested in … does not exist`.
- `title` es un dato de la página. Dentro de la plantilla se lee como `{{ page.title }}`: la `page` es la página que se está construyendo, y cada clave de su ficha es una de sus propiedades. Por eso `<title>` cambia de una página a otra: la de contacto dice «Contacto · Rocío Andrade», la de proyectos, «Proyectos · Rocío Andrade».

Puedes inventar las claves que quieras (`autor`, `resumen`, `destacado: true`) y usarlas como `{{ page.autor }}`. Algunas claves tienen significado especial para Jekyll y las irás conociendo: `permalink` (la dirección final, capítulo 6), `date` y `categories` (los artículos), `published: false` (no publicar), `description` y otras de los complementos.

Dos reglas que ahorran confusiones. Primero: **sin front matter, Jekyll no procesa el archivo**; aunque tenga `{{ }}` adentro, lo copia tal cual (más abajo, en la cuarta sección, lo comprobarás). Segundo: la ficha puede ir **vacía**: dos líneas `---` seguidas bastan para pedirle a Jekyll que procese el archivo.

Los tres puntos donde falla la ficha, todos de YAML: olvidar los `---` de cierre, poner dos puntos dentro de un valor sin comillas y usar tabuladores. Cuando falla, el error nombra el archivo y la línea.

*Diagrama: **Anatomía de una página de Jekyll.** El archivo `index.md` de Rocío dividido en tres zonas, de arriba abajo. Zona 1, dos líneas `---` como una cerca. Zona 2, entre ellas, la ficha YAML: `layout: base` y `title: Rocío Andrade · Ilustradora…`. Zona 3, debajo de la segunda cerca, el contenido: `<section class="presentacion">…`. A la derecha, flechas: `layout` lleva a «elige la plantilla `_layouts/base.html`»; `title` lleva a «queda como `page.title`»; el contenido lleva a «se pega donde dice `{{ content }}`».* ([ver el diagrama](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-diagrama-3))

## Lo que se procesa y lo que se copia tal cual

Jekyll decide archivo por archivo qué hacer, con una regla simple:

1. **Con front matter**: se **procesa**. Se evalúa su Liquid (`{{ }}` y `{% %}`), si es Markdown (`.md`, `.markdown`) se convierte a HTML, y se envuelve en su layout.
2. **Sin front matter**: se **copia tal cual**, sin tocar un byte. Así viajan el CSS, las imágenes, los PDF, los `.txt`.
3. **Con guion bajo, punto, `#` o `~` al inicio del nombre**: se **ignora** (no se copia). Eso protege `_layouts`, `.git`, `.gitignore` y las carpetas especiales. Se puede forzar con `include:` en `_config.yml`: el sitio de este curso lo hace con una carpeta (`_pages`).
4. **En la lista `exclude:`** de `_config.yml`: se **ignora** también. Jekyll además excluye por su cuenta `Gemfile`, `Gemfile.lock`, `node_modules` y las carpetas de gemas de `vendor`; las que Rocío agrega (`README.md`) son para que su documentación no se publique.

En el sitio de Rocío, el reparto es este:

| En el código fuente | Qué hace Jekyll | Resultado en `_site/` |
|---|---|---|
| `index.md`, `contacto.md` | Procesa y convierte Markdown a HTML, en `base.html` | `index.html`, `contacto.html` |
| `proyectos.html` | Procesa (no convierte: ya es HTML), en `base.html` | `proyectos.html` |
| `assets/css/estilos.css` y `assets/img/` (13 archivos) | Copia | los mismos archivos, en las mismas rutas |
| `_config.yml`, `_layouts/base.html` | Los lee (no los copia) | nada |
| `README.md` | Ignora (está en `exclude`) | nada |
| `Gemfile`, `Gemfile.lock`, `.gitignore` | Ignora (de fábrica) | nada |

Fíjate en que `index.md` pasa a ser `index.html`: la extensión del resultado la decide la conversión, no el nombre del archivo fuente.

*Diagrama: **Qué pasa con cada archivo del sitio de Rocío.** A la izquierda, la lista de archivos de `cap03_estructura/`, cada uno con una etiqueta de color: «se procesa» (`index.md`, `contacto.md`, `proyectos.html`), «se copia» (`assets/css/estilos.css`, `assets/img/*`), «se lee» (`_config.yml`, `_layouts/base.html`) y «se ignora» (`README.md`, `Gemfile`, `Gemfile.lock`, `.gitignore`). A la derecha, la carpeta `_site/` con lo que llega: `index.html`, `contacto.html`, `proyectos.html` y `assets/` completo. Las flechas de «se procesa» pasan por un recuadro «Jekyll» y las de «se copia» lo evitan por un carril de abajo; las de «se lee» entran a Jekyll y no salen; las de «se ignora» terminan en una cruz.* ([ver el diagrama](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-diagrama-4))

### Práctica (en la terminal): Compara el código fuente con `_site`

Vas a construir el sitio de Rocío del capítulo 3 y a comparar, archivo por archivo, lo que escribiste con lo que Jekyll produjo. No cambia nada en tus archivos. Necesitas haber instalado Jekyll (capítulo 2) y tener la carpeta `cap03_estructura/` del código de ejemplo, que se descarga en `https://aaramirez.github.io/jekyll/portafolio.zip` (descomprímelo en tu carpeta de trabajo).

```
# Windows (PowerShell)
cd portafolio\cap03_estructura
bundle install
bundle exec jekyll build
tree _site /F

# macOS y Linux
cd portafolio/cap03_estructura
bundle install
bundle exec jekyll build
find _site -type f | sort
```

1. Cuenta las páginas HTML de `_site` y compáralas con los archivos de la raíz del código fuente.
2. Busca en la lista los archivos que **no** están: `README.md`, `Gemfile`, `_config.yml`, `_layouts`. Y los que sí están pero no escribiste con ese nombre: `index.html` (tu fuente es `index.md`).
3. Abre `_site/index.html` y `index.md` y compáralos: el `head` y el menú del resultado no están en `index.md`; vienen de `base.html`.
4. Busca el título de cada página en el resultado:

```
# Windows (PowerShell)
Select-String -Path _site\*.html -Pattern '<title>'

# macOS y Linux
grep -n '<title>' _site/*.html
```

**Qué observar:** `_site` tiene tres páginas (`contacto.html`, `index.html`, `proyectos.html`) más `assets/`, con el CSS y las 13 imágenes copiados tal cual. Son 17 archivos en total, medidos en esta máquina. `index.md` tiene 81 líneas y `index.html`, 107: las 26 de más son, sobre todo, el `head`, el menú y el pie de `base.html`. Cada página trae su propio `<title>` (el de `index.html` dice «Rocío Andrade · Ilustradora y diseñadora gráfica en Medellín»), aunque el `head` está escrito una sola vez. El `bundle install` crea además `Gemfile.lock` y la construcción, la carpeta oculta `.jekyll-cache`: no entran en `_site`.

### Práctica (en la terminal): Qué se procesa y qué se copia: dos archivos casi iguales

Vas a crear dos archivos de texto con el mismo contenido, uno sin front matter y otro con la ficha vacía, y a ver qué hace Jekyll con cada uno. Hazlo sobre una **copia** de `cap03_estructura/`, no sobre el original. Necesitas un editor de texto.

1. En la carpeta del sitio crea `copiado.txt` con una sola línea: `Sitio: {{ site.title }}`.
2. Crea `procesado.txt` con tres líneas: `---`, `---` y `Sitio: {{ site.title }}`.
3. Construye y mira los dos resultados:

```
# Windows (PowerShell)
bundle exec jekyll build
Get-Content _site\copiado.txt
Get-Content _site\procesado.txt

# macOS y Linux
bundle exec jekyll build
cat _site/copiado.txt
cat _site/procesado.txt
```

4. Ahora crea a mano `_site/mio.txt` con cualquier texto y vuelve a ejecutar `bundle exec jekyll build`. Mira si sigue ahí.

**Qué observar:** en esta máquina, `copiado.txt` salió idéntico, con las llaves incluidas: `Sitio: {{ site.title }}`, porque no tiene front matter y Jekyll no lo procesa. `procesado.txt`, con la ficha vacía, salió como `Sitio: Rocío Andrade`: Jekyll evaluó el Liquid. Y `_site/mio.txt` desapareció en la siguiente construcción, que es lo que explica la próxima sección. El mismo experimento con un `.md`: sin ficha, `nota.md` se copió como `nota.md`; con la ficha vacía, `nota2.md` salió como `nota2.html`, ya convertida de Markdown.

## `_site`: el resultado, que nunca se edita a mano

`_site/` es la carpeta donde Jekyll escribe el resultado: el sitio terminado, listo para servir. Es **lo único que un visitante ve**. Tiene la misma forma que el sitio publicado: la ruta de cada archivo en `_site` es la ruta de su dirección (`_site/proyectos.html` es `…/proyectos.html`).

La regla de oro: **nunca se edita a mano**. Hay dos razones:

1. **Cada construcción la reescribe.** Jekyll no solo regenera los archivos: borra de `_site` lo que no vino de la construcción. Lo viste en la práctica: el `mio.txt` que pusiste a mano desapareció. Cualquier arreglo que hagas ahí se pierde en el siguiente cambio.
2. **No es la fuente.** El texto de una página vive en `index.md`, no en `index.html`. Si arreglas el resultado y no la fuente, el error vuelve a aparecer la próxima vez.

Por eso `_site/` va en el `.gitignore` (el de la carpeta lo trae: `_site`, `.jekyll-cache`, `vendor`…): no se guarda en Git, porque se puede reconstruir en cualquier momento. Y en la construcción clásica de GitHub Pages, ni siquiera la subes: GitHub construye la suya en sus servidores y publica esa.

Este es el patrón del capítulo, y de todo el curso: **fuente y resultado separados**. Se edita la fuente, se regenera y se mira el resultado. Es lo mismo que haces con cualquier programa: no editas el archivo ejecutable, editas el código y lo compilas.

*Diagrama: **Fuente y resultado: de qué lado se edita.** Dos cajas grandes unidas por una flecha gruesa que dice «`bundle exec jekyll build`». A la izquierda, «La fuente»: `index.md`, `_layouts/`, `assets/`, con un lápiz y la nota «aquí se edita, aquí va Git». A la derecha, «El resultado»: `_site/`, con una cruz sobre el lápiz y la nota «aquí no se edita». Debajo, un ciclo: «edito la fuente → construyo → miro `_site`», y una línea punteada roja desde «edito `_site` a mano» hacia «la próxima construcción lo borra». Una nota: «`_site` va en el `.gitignore`».* ([ver el diagrama](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-diagrama-5))

## El orden de la construcción: leer, renderizar Liquid, convertir Markdown y escribir

Cuando ejecutas `bundle exec jekyll build` (o cuando `serve` regenera un cambio), Jekyll hace siempre las mismas etapas, en el mismo orden. La documentación oficial las nombra así: preparar los complementos, **leer** los archivos, correr los **generadores**, **renderizar** (con tres pasos propios) y **escribir**. Para tu primer sitio, es más útil verlas como cinco:

1. **Leer** (*read*): Jekyll lee `_config.yml`, recorre la carpeta y separa cada archivo en front matter y contenido. Decide, por la regla de la sección anterior, qué se procesa y qué se copia. Aquí cargan también `_data/` y se arma la lista de páginas.
2. **Liquid**: en cada archivo procesado, Jekyll evalúa el Liquid del **contenido** (`{{ }}` y `{% %}`). Es una sola pasada: el resultado no se vuelve a evaluar, y el Liquid de la ficha YAML queda sin tocar.
3. **Convertir** (*convert*): según la **extensión**, el contenido pasa por un convertidor. Un `.md` pasa por **kramdown** (el convertidor de Markdown de Jekyll) y se vuelve HTML; un `.scss`, por Sass, y queda CSS. Un `.html` no se convierte. Esa es la razón de que `index.md` y `proyectos.html` den el mismo tipo de resultado por caminos distintos. Y Markdown dentro de un `.html` queda sin convertir: lo decide la extensión.
4. **Layout**: el contenido ya convertido se mete en su layout, en el lugar de `{{ content }}`; si el layout tiene un `layout:` propio, se mete en el siguiente, como muñecas rusas (capítulo 5). El layout también pasa por Liquid: ahí se llenan `{{ page.title }}` y `{{ site.title }}`.
5. **Escribir** (*write*): Jekyll escribe el resultado en `_site/`, copia los archivos estáticos y borra lo sobrante.

Un detalle de kramdown se ve en el resultado: en `index.md`, las etiquetas `<source ...>` de las imágenes están escritas con `>` y, en `_site/index.html`, salen cerradas con ` />`. Es el convertidor, que reescribe el HTML que le pasaste en un `.md`. En `proyectos.html`, que es `.html`, no pasa.

*Diagrama: **Las etapas de la construcción, con `index.md` como ejemplo.** Una línea de cinco cajas de izquierda a derecha, cada una con su producto debajo. 1. Leer: «`index.md` se parte en ficha (`layout: base`, `title: …`) y contenido». 2. Liquid: «se evalúan las `{{ }}` y `{% %}` del contenido (aquí no hay)». 3. Convertir: «kramdown pasa de Markdown a HTML; el HTML que ya había se conserva». 4. Layout: «el resultado entra en `base.html` donde dice `{{ content }}`, y se llenan `page.title` y `site.title`». 5. Escribir: «`_site/index.html`». Debajo, un segundo carril para el archivo estático: `estilos.css` salta de «Leer» directamente a «Escribir».* ([ver el diagrama](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-diagrama-6))

> **Laboratorio interactivo: El recorrido de un archivo: elige uno del proyecto y mira por qué etapas pasa**
>
> Elige un archivo del sitio de Rocío (una página, el CSS, una imagen, `README.md`, `_config.yml`…) y avanza por las cinco etapas. En cada una ves qué le hace Jekyll, en qué estado queda y por qué. Prueba las dos casillas: quitar el front matter de una página, o quitar `README.md` de `exclude`, y mira dónde cambia el recorrido.
>
> Los archivos son los de `cap03_estructura/`. Las líneas y los tamaños son los medidos al construir ese sitio en esta máquina; el recorrido sigue el orden de la documentación de Jekyll.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-lab-1

> **En la práctica.** Cuando un equipo hereda un sitio Jekyll que no escribió, lo primero que hace es abrir esta misma lista: `_config.yml` (qué opciones tiene), `_layouts/` (cuántas plantillas hay y cuál es la base), `_includes/` y `_data/` (qué se reutiliza y de dónde salen los datos). Con esos cuatro lugares se entiende el sitio en minutos, y se sabe dónde tocar: el texto en la página, el aspecto en la plantilla, la lista en el dato. Es también lo primero que le muestras a un asistente de IA para que no desordene el sitio (la cuarta parte del curso).

## Lo que te llevas

**Fuente y resultado separados: se edita la fuente y se regenera.** Un sitio Jekyll tiene un `_config.yml` cuyas claves son variables (`site.title`), carpetas con guion bajo que Jekyll lee y no copia (`_layouts`, `_includes`, `_data`, `_posts`, `_sass`) y páginas con una ficha YAML, el front matter, que dice qué layout usar y trae sus propios datos (`page.title`). Jekyll procesa lo que tiene front matter, copia tal cual lo que no lo tiene, e ignora lo que empieza con guion bajo, punto o está en `exclude`. El resultado vive en `_site/`, que cada construcción reescribe: nunca se edita a mano y no va en Git. El orden es siempre el mismo: leer, evaluar Liquid, convertir Markdown, meter en el layout y escribir.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre `{{ site.title }}` y `{{ page.title }}`?**
  Respuesta: `site.title` sale de `_config.yml` y es igual en todo el sitio. `page.title` sale del front matter de cada página y cambia de una a otra.
- **¿Qué pasa con un archivo `.txt` que tiene `{{ site.title }}` y no tiene front matter?**
  Respuesta: Jekyll lo copia tal cual a `_site`, con las llaves, porque sin front matter no lo procesa.
- **Cambias el `title` del `_config.yml` con el servidor encendido y la página sigue igual. ¿Por qué y qué haces?**
  Respuesta: Porque `_config.yml` solo se lee al arrancar; detienes el servidor y lo vuelves a arrancar.
- **¿Por qué no conviene arreglar un error directamente en `_site/index.html`?**
  Respuesta: Porque la siguiente construcción reescribe `_site` y borra el arreglo, y porque el texto verdadero vive en la fuente (`index.md`): el error volvería a aparecer.
- **¿En qué se diferencia un layout de un include?**
  Respuesta: Un layout es la plantilla de una página completa, el molde grande donde se pega `{{ content }}`; un include es una pieza pequeña (un menú, una tarjeta) que se inserta dentro de otra plantilla.
- **¿En qué orden hace Jekyll sus etapas con un archivo `.md` que tiene front matter?**
  Respuesta: Lee y separa la ficha; evalúa el Liquid del contenido; convierte el Markdown a HTML; lo mete en su layout; y escribe el resultado en `_site`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es YAML y qué diferencia hay entre YAML y JSON? ¿Por qué Jekyll acepta los dos en `_data`?
   Pista: busca «YAML vs JSON».
2. ¿Qué es Sass y qué ventajas tiene sobre escribir CSS directamente?
   Pista: busca «sass-lang.com guide».
3. ¿Qué es kramdown y en qué se diferencia de otros convertidores de Markdown, como CommonMark?
   Pista: busca «kramdown vs commonmark».
4. ¿Qué es la carpeta `.jekyll-cache` y para qué la usa Jekyll?
   Pista: busca «jekyll .jekyll-cache».
5. ¿Qué otros estilos de `permalink` trae Jekyll (`date`, `pretty`, `ordinal`) y en qué se diferencian?
   Pista: busca «jekyll permalinks built-in styles».

## Para saber más

### Para saber más

- [Estructura de directorios](https://jekyllrb.com/docs/structure/) · qué es cada carpeta y archivo, en la documentación de Jekyll, en inglés
- [Front matter](https://jekyllrb.com/docs/front-matter/) · la ficha de cada página y las variables especiales, en inglés
- [Proceso de renderizado](https://jekyllrb.com/docs/rendering-process/) · las etapas de la construcción: Liquid, convertidores y layouts, en inglés
- [Configuración](https://jekyllrb.com/docs/configuration/) · todas las opciones de _config.yml, en inglés
- [Archivos estáticos](https://jekyllrb.com/docs/static-files/) · cómo trata Jekyll lo que no procesa, en inglés
- [Repositorio de aaramirez.github.io](https://github.com/aaramirez/aaramirez.github.io) · el sitio real del caso, público en GitHub
