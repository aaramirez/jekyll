---
titulo: "Contenido: páginas, artículos y Markdown"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 06 de 16"
url: https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Contenido: páginas, artículos y Markdown

*Los layouts ya envuelven el contenido; ahora hay que escribirlo. Este capítulo enseña a redactar páginas y artículos en Markdown, sin una sola etiqueta de presentación, y a dejar que Jekyll ponga la fecha, la dirección y la lista. Verás el nombre de archivo con fecha de un artículo, cómo se arma su dirección (y qué enlaces se rompen si la cambias), los borradores, las categorías y las etiquetas, los extractos, la paginación del blog y cómo poner imágenes dentro de un texto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html.

Rocío quiere un blog donde contar cómo hace cada proyecto. Con HTML a mano, cada artículo sería un archivo con todo el marco repetido y una lista de artículos que habría que actualizar a mano. Con lo que ya sabes, un artículo es un archivo corto: una ficha con el título, un texto y nada más. El menú, la fecha, las etiquetas y la lista los pone Jekyll.

> **Imagínalo así.** Piensa en un cuaderno de apuntes con un archivador. Tú solo escribes el texto de cada nota a mano, con la fecha en la esquina, y la guardas en el cajón. La secretaria (Jekyll) las pasa en limpio con el membrete de la casa, las ordena de la más nueva a la más vieja, arma el índice y pone el número de página. Tú no vuelves a pensar en el membrete.

La carpeta de este capítulo es `cap06_contenido/`. Respecto de `cap05_layouts_e_includes/`, agrega `_posts/` con tres artículos, `_drafts/` con un borrador, `blog/index.html` con la lista paginada, direcciones limpias (`/proyectos/`, `/contacto/`) y la gema (*gem*, paquete de Ruby) `jekyll-paginate`. También cambia `_includes/cabecera.html`: sus enlaces usan las rutas limpias y aparece un enlace nuevo, «Blog», que se marca como página actual con `page.url contains '/blog/'` (así queda marcado también en cada artículo).

## Markdown con kramdown: lo básico y sus extensiones

**Markdown** (*Markdown*, lenguaje de marcado ligero) es una forma de escribir texto con estructura usando signos que se leen bien aun sin convertir: `#` para un título, `*` para énfasis, `-` para una lista. Jekyll lo convierte a HTML con **kramdown** (*kramdown*, el conversor de Markdown de Jekyll, escrito en Ruby), y por defecto lo hace en modo **GFM** (*GitHub Flavored Markdown*, la variante que usa GitHub). Lo comprobé en el código de Jekyll 4.4.1: `input: GFM` es su valor por defecto.

Lo básico, con lo que sale en HTML:

| Escribes | Sale |
|---|---|
| `# Mi título` | `<h1 id="mi-título">Mi título</h1>` |
| `## Una sección` | `<h2 id="una-sección">Una sección</h2>` |
| `*énfasis*` y `**negrita**` | `<em>énfasis</em>` y `<strong>negrita</strong>` |
| una palabra entre acentos graves | `<code>palabra</code>` |
| `[texto](https://jekyllrb.com)` | `<a href="https://jekyllrb.com">texto</a>` |
| `![descripción](/ruta/imagen.webp)` | `<img src="/ruta/imagen.webp" alt="descripción" />` |
| `- uno` (una línea por elemento) | `<ul><li>uno</li>…</ul>` |
| `1. primero` | `<ol><li>primero</li>…</ol>` |
| `> una cita` | `<blockquote><p>una cita</p></blockquote>` |

Una **línea en blanco** separa los párrafos. Para que dos líneas queden juntas en el mismo párrafo, basta saltar de línea una sola vez: kramdown las une (`hard_wrap` está en `false`).

Cada título recibe un `id` automático, que sirve para enlazar a una sección: `## Cómo ilustré el río` queda como `<h2 id="cómo-ilustré-el-río">`. Con GFM, las tildes se conservan; la regla de los `id` es la de GitHub, y por eso en el sitio puedes enlazar a `#cómo-ilustré-el-río`.

Kramdown también convierte las comillas rectas en tipográficas y los guiones dobles en rayas: `"hola"` sale como “hola”, `--` como una raya corta (–) y `...` como un solo signo de puntos suspensivos (…). Es lo que se llama **comillas inteligentes** (*smart quotes*).

Además de lo básico, kramdown trae extensiones que usarás de vez en cuando. Esto es lo que comprobé en esta máquina al convertir un texto de prueba:

| Extensión | Escribes | Sale |
|---|---|---|
| Tabla | una fila de títulos, una fila de guiones y las filas de datos, separadas por barras verticales | `<table>` con `<thead>` y `<tbody>` |
| Código con color | tres acentos graves y `ruby` | `<div class="language-ruby highlighter-rouge">…` |
| Tachado | `~~tachado~~` | `<del>tachado</del>` |
| Clase o `id` | `{: .destacado #mi-id}` en la línea de abajo | el párrafo recibe `class="destacado" id="mi-id"` |
| Nota al pie | `texto[^1]` y `[^1]: la nota` | un número que enlaza a la nota |
| Lista de definiciones | `Término` y debajo `: definición` | `<dl><dt>…</dt><dd>…</dd></dl>` |
| Markdown dentro de HTML | `<div markdown="1">` | el contenido del `div` se convierte |

Dos cosas que **no** hace, y que sorprenden:

- **No vuelve enlace una dirección suelta.** `https://example.com` queda como texto; hay que escribir `<https://example.com>` o `[texto](https://example.com)`.
- **No procesa Markdown dentro de un bloque HTML**, salvo que le agregues `markdown="1"`. Si escribes `<div class="aviso">**hola**</div>`, los asteriscos salen tal cual.

> **Laboratorio interactivo: Editor de Markdown con la vista de kramdown al lado**
>
> Escribe Markdown a la izquierda y mira, a la derecha, la vista y el HTML que sale. Hay textos de ejemplo con lo básico, las extensiones y lo que kramdown no hace. Recuerda que es un **subconjunto** escrito para este curso, no kramdown: lo que no esté en las tablas de arriba puede salir distinto.
>
> Un **subconjunto** de kramdown escrito en JavaScript para este curso: cubre los títulos con `id`, párrafos, énfasis, listas, citas, tablas, código, imágenes, enlaces, notas al pie, listas de definiciones, `{: .clase}`, `markdown="1"` y las comillas inteligentes. Lo que no esté aquí puede salir distinto en Jekyll. La vista corre en un marco sin scripts.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-lab-2

Una regla de estilo que sostiene todo el capítulo: **el Markdown no lleva presentación.** Un artículo con `<font color="red">` o `<div style="margin:20px">` adentro ata el contenido a un diseño. Si necesitas una clase, usa `{: .destacado}` y define la clase en tu hoja de estilos (capítulo 8). Si cambias el diseño, el contenido sigue igual.

*Diagrama: **Del texto al HTML.** De izquierda a derecha, cuatro pasos para un artículo. Uno: el archivo `.md` con su ficha (front matter) y su texto. Dos: Jekyll lee la ficha y deja el texto en `content`. Tres: Liquid resuelve las llaves del texto, por ejemplo `{{ "/assets/img/x.webp" | relative_url }}`. Cuatro: kramdown convierte el Markdown a HTML. Después el layout `articulo` envuelve ese HTML y el layout `base` hace lo mismo. Debajo de cada paso, un ejemplo de cómo se ve el texto en ese momento. Una nota marca el orden: Liquid va antes que Markdown.* ([ver el diagrama](https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-diagrama-1))

Una consecuencia de ese orden, que ya viste en el [capítulo 3](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html): primero se procesa Liquid y después Markdown. Por eso puedes escribir `{{ site.title }}` o `{% include nota.html %}` en medio de un artículo y funciona; y por eso el Liquid de un texto de este capítulo que quieras **mostrar** (no ejecutar) va dentro de un bloque de código, no en un párrafo.

### Práctica (en la terminal): Convierte un texto y mira el HTML que sale

Vas a escribir un artículo corto y ver, en la carpeta `_site`, el HTML en que lo convirtió Jekyll. Necesitas el proyecto `portafolio` del capítulo 2 y la carpeta `cap06_contenido/`.

```
# Windows (PowerShell)
Copy-Item -Recurse cap06_contenido mi-blog
cd mi-blog

# macOS y Linux
cp -r cap06_contenido mi-blog
cd mi-blog
```

1. Crea el archivo `_posts/2025-11-05-prueba-de-markdown.md` con este contenido (la fecha del nombre puede ser cualquiera pasada):

```
---
layout: articulo
title: "Prueba de Markdown"
categories: [procesos]
tags: [prueba]
---

## Una lista y una tabla

- primero
- segundo

| Proyecto | Año |
|---|---|
| Cuentos del río | 2024 |

Un párrafo con clase.
{: .destacado}
```

```
bundle install
bundle exec jekyll build
```

2. Abre `_site/blog/2025/prueba-de-markdown/index.html` con el editor y busca la etiqueta `<h2`, el `<ul>`, el `<table>` y el párrafo con la clase.

**Qué observar:** el título tiene un `id` («una-lista-y-una-tabla»), la lista y la tabla son HTML limpio, y el párrafo dice `class="destacado"`. Notarás también que el artículo ya tiene la fecha y las categorías, aunque no las escribiste en el texto: las puso el layout `articulo` con los datos del front matter y del nombre del archivo.

## Páginas y artículos (`_posts`): el nombre del archivo con fecha

En Jekyll hay dos clases de contenido, y se distinguen por dónde viven:

- Una **página** (*page*) es cualquier archivo con front matter fuera de las carpetas especiales: `index.md`, `proyectos.html`, `contacto.md`. Se publica en la dirección que dice su ruta. No tiene fecha.
- Un **artículo** (*post*) es un archivo dentro de `_posts/` cuyo **nombre empieza con la fecha**: `AAAA-MM-DD-titulo.md`. Jekyll lo trata como una entrada de blog: tiene fecha, vive en una lista ordenada (`site.posts`, del más nuevo al más viejo) y puede tener categorías y etiquetas.

Los tres artículos de Rocío:

```
_posts/
  2025-03-14-como-ilustre-cuentos-del-rio.md
  2025-06-02-bocetos-para-mercado-de-flores.md
  2025-10-20-una-identidad-para-el-cafe-de-la-esquina.md
```

Cada nombre se parte en tres: la fecha (`2025-03-14`), el título del archivo (`como-ilustre-cuentos-del-rio`) y la extensión (`.md`). Jekyll saca de ahí la fecha del artículo, y de ahí también sale una parte de su dirección. El título del archivo va en minúsculas, sin tildes ni espacios y con guiones, porque entra en una dirección web. El título que ve el lector, con mayúsculas y tildes, va en el front matter:

```
---
layout: articulo
title: "Cómo ilustré Cuentos del río"
categories: [procesos]
tags: [acuarela, libro-infantil]
---
```

La primera línea elige el layout `articulo` del capítulo anterior. Repetirla en cada artículo es un descuido en espera: el [capítulo 7](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html) la quita con `defaults`.

Tres detalles del nombre de archivo que ahorran tiempo:

- **Una fecha en otro orden** (por ejemplo `14-03-2025-…` o `2025_03_14-…`) hace que Jekyll no lo reconozca como artículo, y no sale en la lista. Lo probé: el orden es año, mes y día, separados por guiones. (Jekyll sí acepta el mes y el día con un solo dígito, `2025-3-4-…`, pero conviene escribir siempre dos para que los nombres se ordenen bien en la carpeta.)
- **Una fecha futura** no se publica. Jekyll usa por defecto `future: false`: un artículo con fecha de mañana no aparece hasta que llegue ese día, y mientras tanto lo verías con `bundle exec jekyll serve --future`. Ojo: en un sitio estático, «hasta que llegue» significa **hasta la próxima vez que se construya el sitio**; Jekyll no se despierta solo.
- **La zona horaria importa.** Con `timezone: America/Bogota` en `_config.yml`, la fecha de un artículo se interpreta en la hora de Bogotá. En la salida de esta máquina, el artículo del 20 de octubre de 2025 llevó `datetime="2025-10-20T00:00:00-05:00"`. Sin esa línea, se usa la zona del computador que construye, y la fecha de un artículo puede cambiar de un día según dónde se construya.

También puedes escribir la fecha en el front matter (`date: 2025-03-14 09:30:00 -0500`), con hora y todo. Si el front matter y el nombre dicen cosas distintas, gana el front matter.

*Diagrama: **El nombre del archivo, pieza por pieza.** Arriba, el nombre `2025-03-14-como-ilustre-cuentos-del-rio.md` partido en tres bloques de color: la fecha `2025-03-14`, el título del archivo `como-ilustre-cuentos-del-rio` y la extensión `.md`. De la fecha salen flechas hacia `page.date` («14/03/2025») y hacia las piezas `:year`, `:month` y `:day` de la dirección. Del título del archivo sale una flecha hacia `:title`. Abajo, la dirección que resulta con el permalink global `/blog/:year/:title/`: `/blog/2025/como-ilustre-cuentos-del-rio/`. Al lado, `title` del front matter («Cómo ilustré Cuentos del río») aparece en gris y dice «es lo que ve el lector, no entra en la dirección».* ([ver el diagrama](https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-diagrama-2))

## Enlaces permanentes (`permalink`) y direcciones limpias

El **enlace permanente** (*permalink*) es la dirección definitiva de una página. Jekyll tiene tres formas de decidirla, de la más amplia a la más específica:

1. **Un valor global** en `_config.yml`, que rige para los artículos: en el sitio de Rocío, `permalink: /blog/:year/:title/`.
2. **Un valor en el front matter** de una página o artículo, que gana sobre el global: `permalink: /contacto/`.
3. **Si no hay ninguno**, Jekyll usa el valor por defecto de los artículos, `date`, que da `/:categories/:year/:month/:day/:title.html` (para el artículo de Rocío, `/procesos/2025/03/14/como-ilustre-cuentos-del-rio.html`), y para las páginas, su ruta (`/contacto.html`).

Las piezas con dos puntos son marcadores (*placeholders*) que Jekyll rellena con datos del artículo:

| Marcador | Qué es | Para el artículo de Rocío del 14 de marzo de 2025 |
|---|---|---|
| `:year` | el año de la fecha | `2025` |
| `:month` y `:day` | el mes y el día, con dos dígitos | `03` y `14` |
| `:title` | el título **del nombre del archivo**, con su misma forma | `como-ilustre-cuentos-del-rio` |
| `:slug` | el **slug** (*slug*, la parte de la dirección que nombra la página): el título del archivo «limpio», con solo letras, números y guiones | `como-ilustre-cuentos-del-rio` |
| `:categories` | las categorías, una carpeta por categoría | `procesos` |
| `:output_ext` | la extensión de salida | `.html` |

Con `/blog/:year/:title/` sale `/blog/2025/como-ilustre-cuentos-del-rio/`. Jekyll crea para eso la carpeta `_site/blog/2025/como-ilustre-cuentos-del-rio/` con un `index.html` adentro. Así el servidor entrega esa página sin la extensión, y la dirección termina en `/`. A eso se le llama **dirección limpia** (*pretty URL*): sin `.html`, y legible. Si el título del archivo lleva mayúsculas, `:title` las conserva y `:slug` las pasa a minúsculas.

Para las **páginas**, el global no tiene nada que rellenar: no tienen año ni título de archivo. Pero algo sí les hace, y lo medí en esta máquina (Jekyll 4.4.1). Como `/blog/:year/:title/` **termina en barra**, Jekyll escribe también las páginas como carpeta con `index.html`. Quitando la línea `permalink:` de `contacto.md` y de `proyectos.html`, salieron `_site/contacto/index.html` y `_site/proyectos/index.html`, y un `otra.md` de prueba, sin ninguna línea, salió en `_site/otra/index.html`. Con un global que no termina en barra (probé `/blog/:year/:title` y `/:categories/:title.html`) o con `permalink: date`, esas mismas páginas salieron como `contacto.html` y `otra.html`. Es decir: la dirección limpia de una página depende, sin que se note, de cómo termina el permalink global de los artículos.

Por eso, aunque hoy funcionaría sin ella, el sitio de Rocío escribe en `proyectos.html` la línea `permalink: /proyectos/` y en `contacto.md`, `permalink: /contacto/`. Fijar la dirección en la propia página evita que cambie si alguien toca el `_config.yml` un día. Es una línea por página, y en un sitio con cien páginas es fácil olvidarla. Y hay páginas que **necesitan** su nombre exacto: la página de error `404.html` de la carpeta del capítulo 11 lleva `permalink: /404.html`, porque GitHub Pages busca un archivo con ese nombre, y sin la línea el global la dejaría en `/404/`.

Hay también estilos con nombre, solo para el valor **global** (no sirven en un front matter): `date`, `pretty` (`/:categories/:year/:month/:day/:title/`), `ordinal`, `weekdate` y `none`. Para este sitio, `/blog/:year/:title/` es más corto que `pretty`: sin mes ni día.

**Cambiar una dirección tiene un costo.** Quien guardó el enlace al artículo con la dirección vieja encuentra un **404** (el código de error que un servidor web devuelve cuando no encuentra la página); también se rompe el enlace de otra página tuya que lo escribiste a mano. Hay dos defensas:

- **No cambiarla.** Elige bien el permalink al principio y déjalo.
- **Enlazar con etiquetas de Jekyll**, no con rutas escritas a mano. `{% post_url 2025-03-14-como-ilustre-cuentos-del-rio %}` devuelve la dirección vigente del artículo, aunque después la cambies, y `{% link contacto.md %}` hace lo mismo con una página. En esta máquina, con el permalink del artículo cambiado a `/cuentos-del-rio/`, el enlace con `post_url` pasó a apuntar a `/cuentos-del-rio/`, y el enlace con la ruta vieja escrita a mano siguió apuntando a una dirección que ya no existe.

Si la dirección vieja ya circuló, queda la tercera defensa: dejar un aviso en la dirección vieja que lleve a la nueva. Un **complemento** (*plugin*, pieza que le agrega funciones a Jekyll) llamado `jekyll-redirect-from` lo hace, y es de los que GitHub Pages permite en su construcción clásica; el [capítulo 9](https://aaramirez.github.io/jekyll/09-github-pages.html) explica qué complementos admite.

> **Laboratorio interactivo: Cambia el `permalink` de un artículo y mira la dirección final y qué enlaces se rompen**
>
> Elige un artículo y escribe un permalink (o elige uno de los estilos). Verás la dirección que resulta y la carpeta que Jekyll escribe en `_site`. Después elige cómo están escritos los enlaces al artículo en otras páginas del sitio: a mano o con `post_url`, y mira cuáles se rompen.
>
> Simulado: el laboratorio calcula la dirección con las reglas de la documentación de Jekyll (los marcadores `:year`, `:month`, `:day`, `:title`, `:slug`, `:categories`, `:output_ext` y los estilos `date`, `pretty`, `none` y `ordinal`). El permalink original del sitio es `/blog/:year/:title/`.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-lab-1

*Diagrama: **Tres maneras de decidir una dirección.** Una tabla de tres columnas. En «Global (`_config.yml`)», `permalink: /blog/:year/:title/`, vale para todos los artículos y da `/blog/2025/como-ilustre-cuentos-del-rio/`; a las páginas no les rellena marcadores, pero, como termina en barra, las escribe como carpeta con `index.html`. En «Front matter», `permalink: /contacto/`, vale para esa página y gana sobre el global. En «Por defecto», no se escribe nada y los artículos salen como `/procesos/2025/03/14/como-ilustre-cuentos-del-rio.html`; las páginas, como su ruta. Debajo de cada columna, la carpeta que se escribe en `_site`.* ([ver el diagrama](https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-diagrama-3))

### Práctica (en la terminal): Cambia el `permalink` de un artículo y mira qué enlaces se rompen

Vas a cambiar la dirección de un artículo y a ver, en `_site`, que la vieja desaparece. En la carpeta `mi-blog` de la primera práctica: el artículo de prueba que creaste allí no estorba.

1. En `_posts/2025-06-02-bocetos-para-mercado-de-flores.md`, al final del texto, agrega dos enlaces al primer artículo: uno con la ruta escrita a mano y otro con `post_url`:

```
Antes pasé por [el libro](/blog/2025/como-ilustre-cuentos-del-rio/), y por [el mismo libro con post_url]({% post_url 2025-03-14-como-ilustre-cuentos-del-rio %}).
```

2. En el front matter de `_posts/2025-03-14-como-ilustre-cuentos-del-rio.md`, agrega la línea `permalink: /cuentos-del-rio/`.

```
bundle exec jekyll build
```

3. Mira dónde quedó el artículo y a dónde apuntan los dos enlaces:

```
# Windows (PowerShell)
Get-ChildItem -Recurse -Filter index.html _site | ForEach-Object { $_.FullName }
Select-String -Path "_site\blog\2025\bocetos-para-mercado-de-flores\index.html" -Pattern "el libro"

# macOS y Linux
find _site -name index.html
grep "el libro" _site/blog/2025/bocetos-para-mercado-de-flores/index.html
```

**Qué observar:** el artículo ahora está en `_site/cuentos-del-rio/index.html` y ya no existe `_site/blog/2025/como-ilustre-cuentos-del-rio/`. De los dos enlaces, el de `post_url` apunta a `/cuentos-del-rio/` (siguió al artículo) y el escrito a mano sigue en la dirección vieja, que ahora da 404. Quita el `permalink` para volver al estado inicial.

## Borradores, categorías y etiquetas

Un **borrador** (*draft*) es un artículo que todavía no quieres publicar. Va en la carpeta `_drafts/`, y su nombre **no lleva fecha**: `_drafts/mi-mesa-de-trabajo.md`. Mientras sea un borrador, Jekyll lo ignora al construir el sitio. Para verlo en tu computador, agrega `--drafts`:

```
bundle exec jekyll serve --drafts
```

Con ese interruptor, Jekyll lo trata como un artículo y le pone **la fecha de modificación del archivo**: en la medición de esta máquina, el borrador de Rocío apareció en `/blog/2026/mi-mesa-de-trabajo/`, con el año en que se modificó el archivo (2026 en la medición), y como el artículo más nuevo de la lista. Para publicarlo, lo mueves a `_posts/` y le pones la fecha al nombre: `_posts/2025-11-12-mi-mesa-de-trabajo.md`. En la construcción de GitHub Pages **no** se usa `--drafts`: un borrador nunca se publica por accidente.

Una **categoría** (*category*) agrupa artículos por tema amplio: `procesos`, `marca`. Una **etiqueta** (*tag*) los marca por detalles: `acuarela`, `cartel`, `tipografia`. Las dos van en el front matter, como lista:

```
categories: [procesos]
tags: [acuarela, libro-infantil]
```

Las diferencias que importan:

|  | Categorías | Etiquetas |
|---|---|---|
| Cuántas por artículo | pocas (una o dos) | las que haga falta |
| ¿Entran en la dirección? | solo si el permalink lleva `:categories` | nunca |
| Dónde se recogen en Liquid | `site.categories` | `site.tags` |
| Un ejemplo | `procesos` | `acuarela` |

Con los tres artículos de Rocío, `site.categories` tiene dos categorías: `procesos` con 2 artículos y `marca` con 1. Así las muestra `blog/index.html`:

```
<ul class="etiquetas" aria-label="Categorías">
  {%- for categoria in site.categories %}
  <li>{{ categoria[0] }} ({{ categoria[1].size }})</li>
  {%- endfor %}
</ul>
```

`site.categories` es una lista de pares: `categoria[0]` es el nombre y `categoria[1]`, la lista de artículos. Por eso `categoria[1].size` es cuántos hay.

Hay un límite que conviene saber: Jekyll **no crea una página por cada categoría o etiqueta**. Si quieres `/blog/categoria/procesos/`, tienes dos caminos. Uno es escribir esa página a mano, con un filtro (`site.posts | where_exp: "p", "p.categories contains 'procesos'"`). El otro es un complemento como `jekyll-archives`, que GitHub Pages no admite en la construcción clásica. En la práctica, para un blog de tres o diez artículos, no hace falta.

*Diagrama: **Qué se publica y qué no.** Una tabla con tres carpetas a la izquierda y tres modos de construir arriba. Filas: `_posts/2025-03-14-como-ilustre-cuentos-del-rio.md` (publicado siempre), `_posts/2027-01-10-un-articulo-del-futuro.md` (solo con `--future`, o cuando llegue la fecha y se construya otra vez) y `_drafts/mi-mesa-de-trabajo.md` (solo con `--drafts`). Columnas: `jekyll build`, `jekyll serve --drafts`, `jekyll serve --future`. Casillas marcadas muestran qué aparece en cada modo. Al pie, una nota: «la construcción de GitHub Pages usa el modo de la primera columna».* ([ver el diagrama](https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-diagrama-4))

*Diagrama: **Categorías y etiquetas.** Tres artículos en una columna: «Cómo ilustré Cuentos del río», «Bocetos para Mercado de flores» y «Una identidad para El café de la esquina». A la izquierda, dos categorías (`procesos` con dos flechas, `marca` con una). A la derecha, seis etiquetas (`acuarela`, `libro-infantil`, `cartel`, `boceto`, `identidad`, `tipografia`), cada una unida con su artículo. Una nota sobre cada lado: «categorías: pocas, amplias; pueden entrar en la dirección» y «etiquetas: muchas, específicas; nunca entran en la dirección».* ([ver el diagrama](https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-diagrama-5))

## Extractos, paginación y lista de artículos

La página `blog/index.html` muestra los artículos más recientes con un **extracto** (*excerpt*): el principio de cada uno. Jekyll lo calcula solo: por defecto, **el primer párrafo** del artículo, y está en `post.excerpt`. Es lo que sale en la lista de Rocío bajo cada título:

```
<ul class="lista-articulos">
  {%- for post in paginator.posts %}
  <li>
    <article>
      <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
      <p class="fechas"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%d/%m/%Y" }}</time></p>
      {{ post.excerpt }}
    </article>
  </li>
  {%- endfor %}
</ul>
```

Si el primer párrafo no es buen resumen, defines tú dónde corta, con un marcador. Pones en `_config.yml` la línea `excerpt_separator: ` y, en el artículo, escribes `` justo después de lo que quieres mostrar: el extracto llega hasta ahí. El marcador es un comentario HTML, así que no se ve en el artículo.

Y la **paginación** (*pagination*) parte la lista en tramos. Con la gema `jekyll-paginate`, que está en el `Gemfile` y en la lista de `plugins` del `_config.yml`, bastan dos líneas:

```
paginate: 2
paginate_path: "/blog/pagina:num/"
```

`paginate: 2` pone dos artículos por página. Con tres artículos salen dos páginas: `/blog/` con dos y `/blog/pagina2/` con uno. En `blog/index.html`, `paginator.posts` trae los artículos de la página actual, y `paginator.page`, `paginator.total_pages`, `paginator.previous_page_path` y `paginator.next_page_path` arman la navegación («Más recientes», «Página 1 de 2», «Anteriores»).

Tres reglas del complemento, de la documentación de Jekyll, que causan casi todos los errores:

- **Solo funciona desde un `index.html`**, no desde un `index.md`. Por eso `blog/index.html` es HTML con Liquid, no Markdown.
- **La página de la lista no lleva `permalink`** en su front matter: si lo pones, la paginación se rompe.
- **Solo pagina artículos**, no categorías ni colecciones. Para eso existe `jekyll-paginate-v2`, que GitHub Pages no admite en la construcción clásica.

*Diagrama: **La paginación con dos artículos por página.** A la izquierda, los tres artículos ordenados del más nuevo al más viejo: identidad del café (octubre de 2025), bocetos del mercado (junio) y cuentos del río (marzo). En el medio, `paginate: 2` los reparte. A la derecha, dos páginas: `/blog/` con los dos más nuevos y el enlace «Anteriores», y `/blog/pagina2/` con el más viejo y el enlace «Más recientes». Debajo de cada página, los valores de `paginator`: `page` 1 y 2, `total_pages` 2, `next_page_path` y `previous_page_path`.* ([ver el diagrama](https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-diagrama-6))

### Práctica (en la terminal): Cambia cuántos artículos van por página y cuenta las páginas

Vas a ver cómo `paginate` reparte los artículos y cómo aparece un borrador con `--drafts`. Hazla en una copia limpia de `cap06_contenido`, no en `mi-blog`: allí ya está el artículo de la primera práctica y cambiaría las cuentas.

```
# Windows (PowerShell)
Copy-Item -Recurse cap06_contenido mi-paginas
cd mi-paginas

# macOS y Linux
cp -r cap06_contenido mi-paginas
cd mi-paginas
```

1. Construye con borradores y mira qué páginas salen:

```
# Windows (PowerShell)
bundle install
bundle exec jekyll build --drafts
Get-ChildItem -Recurse -Filter index.html _site\blog | ForEach-Object { $_.FullName }

# macOS y Linux
bundle install
bundle exec jekyll build --drafts
find _site/blog -name index.html
```

2. Abre `_config.yml` y cambia `paginate: 2` por `paginate: 1`. Borra la carpeta `_site` y construye otra vez, ahora sin `--drafts`.

```
bundle exec jekyll build
```

3. Vuelve a listar los `index.html` de `_site/blog`. Luego cambia `paginate` a `5`, borra `_site`, vuelve a construir y lista de nuevo.

**Qué observar:** con `--drafts` hay cuatro artículos y dos páginas de lista: el borrador de Rocío aparece con el año en que se modificó el archivo en su dirección (`/blog/2026/…` en la medición de esta máquina). Sin `--drafts` y con `paginate: 1`, salen tres páginas (`/blog/`, `/blog/pagina2/` y `/blog/pagina3/`), y cada una dice «Página N de 3». Con `paginate: 5`, todo cabe en `/blog/` y no se escribe ninguna página `pagina2`. Si usas `jekyll serve` en vez de `build`, recuerda que `_config.yml` no se recarga solo: hay que detenerlo y volver a iniciarlo.

## Imágenes y archivos dentro del contenido

Una imagen dentro de un artículo se escribe en Markdown, con su texto alternativo entre corchetes, y la ruta **con el filtro `relative_url`**, que viste en el capítulo 4 y que es la defensa contra el error de las rutas (el [capítulo 9](https://aaramirez.github.io/jekyll/09-github-pages.html) lo explica a fondo con `baseurl`). Así lo hace el artículo de Rocío:

```
![Portada de «Cuentos del río»: formas azules y verdes que sugieren agua y piedras]({{ "/assets/img/cuentos-del-rio-600.webp" | relative_url }})
```

Observa que Liquid trabaja **dentro** del Markdown: primero resuelve las llaves, después kramdown convierte la imagen. Una imagen escrita como `![…](/assets/img/x.webp)` funciona en un sitio de usuario, y se rompe en cuanto el sitio vive bajo una subcarpeta.

Para dar medidas, cargar perezosa o una clase a la imagen, kramdown deja agregar atributos con llaves, sin escribir el HTML a mano:

```
![Cartel del mercado de flores]({{ "/assets/img/mercado-de-flores-600.webp" | relative_url }}){: width="600" height="400" loading="lazy"}
```

En el HTML sale `<img src="…" alt="…" width="600" height="400" loading="lazy" />`. Verificado en esta máquina. Cómo achicar las imágenes y por qué conviene escribir `width` y `height` está en el capítulo [Texto, color e imágenes de «Páginas web»](https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html).

¿Dónde guardar los archivos? Tres reglas que se sostienen en sitios grandes:

- **Todo lo que no es texto va en `assets/`**: `assets/img/` para imágenes y `assets/files/` para documentos descargables (un PDF de portafolio, por ejemplo). Jekyll copia tal cual, a `_site/assets/…`, los archivos que **no** tienen front matter.
- **Los nombres, en minúsculas, sin espacios y sin tildes**: `cuentos-del-rio-600.webp`. En tu computador `Foto.jpg` y `foto.jpg` pueden ser el mismo archivo; en el servidor, no.
- **Enlaza a un documento con `relative_url`** o con la etiqueta `link`: `[descargar el portafolio]({{ "/assets/files/portafolio.pdf" | relative_url }})`. Con `{% link assets/files/portafolio.pdf %}`, Jekyll además comprueba que el archivo existe: si lo escribes mal, la construcción falla en vez de dejar un enlace roto.

Y un cuidado con las imágenes de un blog: cada una pesa, y todas se descargan. Con `loading="lazy"` el navegador baja solo las que ve.

> **En la práctica.** Este mismo sitio, aaramirez.github.io, se construye con Jekyll desde 2015 y usa justo esta mecánica con una variante: `permalink: none` en su configuración, que deja los artículos con direcciones del estilo `/categoría/título.html`, y `future: true`, que publica los artículos aunque su fecha sea posterior. Es una decisión de ese sitio, y su propia configuración la explica en un comentario: las direcciones de los artículos no cambian. Es la regla del capítulo, aplicada: la dirección de una página se elige una vez y se deja.

## Lo que te llevas

**El contenido en Markdown, sin HTML de presentación adentro.** Jekyll convierte con kramdown (modo GFM por defecto) el texto de una página o artículo y lo escribe en el layout. Los artículos viven en `_posts/` con el nombre `AAAA-MM-DD-titulo.md`; los borradores, en `_drafts/` sin fecha y con `--drafts`; las categorías son pocas y amplias; las etiquetas, muchas y específicas. El permalink se decide en un solo lugar (el global para los artículos; para las páginas, conviene fijarlo en su front matter) y cambiarlo rompe los enlaces escritos a mano, así que se enlaza con `post_url` o `link`. El extracto es el primer párrafo, y la paginación, de `jekyll-paginate`, solo funciona desde un `index.html`. Las imágenes van en `assets/` y se enlazan con `relative_url`. En el capítulo siguiente, los datos que no son un artículo: el catálogo de proyectos, el menú y los talleres.

## Pruébate

### Pruébate

- **¿Qué tiene que cumplir el nombre de un archivo para que Jekyll lo trate como artículo?**
  Respuesta: Estar dentro de `_posts/` y empezar con la fecha `AAAA-MM-DD-` seguida del título del archivo y la extensión, por ejemplo `2025-03-14-como-ilustre-cuentos-del-rio.md`.
- **¿De dónde sale el `2025` y el `como-ilustre-cuentos-del-rio` en la dirección `/blog/2025/como-ilustre-cuentos-del-rio/`?**
  Respuesta: De los marcadores `:year` (la fecha del nombre del archivo) y `:title` (el título del nombre del archivo) del permalink global `/blog/:year/:title/`.
- **Pones `permalink: /contacto/` en `contacto.md`. ¿En qué carpeta de `_site` queda y por qué no lleva `.html`?**
  Respuesta: En `_site/contacto/index.html`. El servidor entrega `index.html` cuando la dirección termina en `/`, así que la dirección se ve sin extensión.
- **Cambiaste la dirección de un artículo y un enlace tuyo a él, escrito a mano, da 404. ¿Cómo se evita en adelante?**
  Respuesta: Enlazando con `{% post_url … %}` o `{% link … %}`, que devuelven la dirección vigente, o no cambiando nunca la dirección (y, si hace falta, dejando un aviso con `jekyll-redirect-from`).
- **¿Qué fecha tiene un borrador de `_drafts/` cuando lo ves con `--drafts`?**
  Respuesta: La fecha de modificación del archivo, porque su nombre no lleva fecha.
- **Pusiste `permalink` en el front matter de `blog/index.html` y la paginación dejó de funcionar. ¿Por qué?**
  Respuesta: Porque `jekyll-paginate` necesita que la página de la lista no tenga permalink propio: la dirección de las páginas siguientes la calcula con `paginate_path`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es YAML y por qué las listas del front matter se pueden escribir como `[a, b]` o una por línea con guion?
   Pista: busca «YAML flow sequence» y «YAML block sequence».
2. ¿Qué es CommonMark y en qué se diferencia de GFM y de kramdown?
   Pista: busca «CommonMark spec» y «GitHub Flavored Markdown spec».
3. ¿Qué es una dirección canónica (`rel="canonical"`) y por qué importa si una misma página se puede abrir con dos direcciones?
   Pista: busca «canonical URL» en la documentación de Google Search Central.
4. ¿Qué es WebP y por qué los navegadores lo aceptan hoy?
   Pista: busca «WebP image format» y «Can I use WebP».
5. ¿Qué es un **código de estado HTTP** como el 404 o el 301, y qué diferencia hay entre una redirección permanente y una temporal?
   Pista: busca «HTTP status codes MDN» y «301 vs 302».
6. ¿Qué es una fecha en formato ISO 8601, como `2025-10-20T00:00:00-05:00`, y qué es el `-05:00` del final?
   Pista: busca «ISO 8601 offset».

## Para saber más

### Para saber más

- [Posts](https://jekyllrb.com/docs/posts/) · artículos, borradores, extractos y categorías en la documentación de Jekyll, en inglés
- [Permalinks](https://jekyllrb.com/docs/permalinks/) · todos los marcadores y los estilos con nombre, en inglés
- [Pagination](https://jekyllrb.com/docs/pagination/) · cómo se configura jekyll-paginate y sus límites, en inglés
- [Syntax de kramdown](https://kramdown.gettalong.org/syntax.html) · la referencia completa de la sintaxis, en inglés
- [Guía de Markdown de GitHub](https://docs.github.com/es/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) · la sintaxis básica de GFM, en español
