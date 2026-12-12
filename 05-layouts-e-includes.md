---
titulo: "Layouts e includes: no repetir HTML"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 05 de 16"
url: https://aaramirez.github.io/jekyll/05-layouts-e-includes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Layouts e includes: no repetir HTML

*En el capítulo 3 el menú, el encabezado y el pie de tu sitio vivían en un solo archivo, la plantilla base. Eso resuelve el primer problema, pero todavía hay cosas que se repiten: el marco de un artículo no es el de una página suelta, y la tarjeta de un proyecto se escribiría una vez por proyecto. Este capítulo parte la plantilla en capas que se envuelven (los layouts) y en piezas pequeñas que se reúsan con parámetros (los includes), y termina con una regla para decidir cuál usar en cada caso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/05-layouts-e-includes.html.

Hasta aquí, el sitio de Rocío tiene una sola plantilla, `base.html`, con todo el HTML adentro. Sirve para tres páginas. Pero Rocío va a escribir artículos, y un artículo necesita un título, una fecha y unas etiquetas que una página de contacto no tiene. Si pones todo eso en `base.html`, la plantilla se llena de condiciones. Si copias `base.html` a un segundo archivo, vuelves al problema de la copia.

Jekyll da dos herramientas para esto, y se parecen más de lo que parece:

- el **layout** (*layout*, plantilla de página) es un marco que **envuelve** el contenido de una página, y puede estar envuelto por otro marco;
- el **include** (*include*, pieza incluida) es un trozo de HTML que **se pega** en el lugar donde lo llamas, con valores que le pasas.

> **Imagínalo así.** Piensa en un regalo. La caja grande es el layout base: lleva el logo de la tienda y el papel de seda. Dentro va una caja mediana, el layout de artículo, con una tarjeta de felicitación. Dentro va el regalo, el contenido de tu página. Los includes son las piezas sueltas que usas para armar cada caja: el moño, el sello, la etiqueta con el nombre. El moño es el mismo en todas las cajas, pero cambias el nombre de la etiqueta en cada una.

La carpeta de este capítulo es `cap05_layouts_e_includes/`, del proyecto `portafolio` que bajas de `https://aaramirez.github.io/jekyll/portafolio.zip`. Respecto de `cap04_liquid/`, agrega los layouts `pagina` y `articulo` y los includes `cabecera`, `pie` y `tarjeta-proyecto`. Las instrucciones para correr cada carpeta están en el [capítulo 2](https://aaramirez.github.io/jekyll/02-instalar-y-primer-sitio.html), y el lenguaje de las llaves, `{{ }}` y `{% %}`, en el [capítulo 4](https://aaramirez.github.io/jekyll/04-liquid.html): aquí solo lo usamos.

## El layout base: `head`, encabezado, `{{ content }}` y pie

Abre `_layouts/base.html`. Es el documento HTML completo, con un hueco:

```
<!doctype html>
<html lang="{{ site.lang }}">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{{ page.title | default: site.title }}</title>
  <meta name="description" content="{{ page.description | default: site.description }}">
  <link rel="icon" href="{{ '/assets/img/favicon.svg' | relative_url }}" type="image/svg+xml">
  <link rel="stylesheet" href="{{ '/assets/css/estilos.css' | relative_url }}">
</head>
<body>
  <a class="saltar" href="#contenido">Saltar al contenido</a>

  {% include cabecera.html %}

  <main id="contenido">
    {{ content }}
  </main>

  {% include pie.html %}
</body>
</html>
```

Hay tres cosas. Lo que se repite en todas las páginas (`head`, enlace para saltar al contenido, `main`) está escrito una sola vez. Lo que cambia según la página sale de variables, como `page.title`. Y el hueco es `{{ content }}`: Jekyll lo reemplaza por **el contenido de la página que está usando el layout**, ya convertido a HTML.

Una página elige su layout en el **front matter** (*front matter*, la ficha YAML entre las líneas `---` al principio del archivo; la viste en el [capítulo 3](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html)):

```
---
layout: base
title: Contacto · Rocío Andrade
---
```

Al construir, Jekyll toma el cuerpo de la página (lo que va debajo de la ficha), lo convierte a HTML, abre `_layouts/base.html` (el nombre del archivo sin la extensión) y escribe ese HTML donde dice `{{ content }}`. Las variables del front matter de la página quedan disponibles como `page.…` dentro del layout: por eso `{{ page.title }}` muestra «Contacto · Rocío Andrade».

La convención de la documentación de Jekyll es llamar `default.html` al layout base. En este curso lo llamamos `base.html`, que dice mejor lo que es. El nombre da igual: lo que importa es que el archivo y el `layout:` coincidan.

Dos detalles que ahorran tiempo:

- **Un layout que no existe** hace que la página se escriba sin marco, solo el contenido, y Jekyll avisa en la terminal con `Build Warning: Layout 'noexiste' requested in malo.md does not exist.` (lo comprobé en esta máquina). Si tu página sale «pelada», lee la terminal y revisa el nombre del `layout:`.
- **`layout: none`** en una página le dice a Jekyll que no use ninguno. Sirve para archivos que no son HTML, como un `feed.xml`.

*Diagrama: **Lo que hay dentro de `base.html`.** A la izquierda, el archivo `_layouts/base.html` con sus partes en orden: `head` con título, descripción, icono y hoja de estilos; enlace «Saltar al contenido»; el include `cabecera.html`; `main` con `{{ content }}`; el include `pie.html`. Flechas punteadas llevan los dos includes a sus archivos en `_includes/`, y una flecha lleva `{{ content }}` al cuerpo de la página, a la derecha. Debajo, una nota: lo que sale de variables (`page.title`, `page.description`, `site.lang`) lo lee el layout de la página y del `_config.yml`.* ([ver el diagrama](https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-diagrama-1))

## Layouts que heredan de otro: página, artículo y proyecto

El layout base envuelve todo, pero no sabe qué es lo que envuelve. Una página como «Proyectos» puede ir con su `<h1>` dentro de un `<article>`; un artículo del blog necesita además la fecha y las etiquetas. Cada una de esas diferencias es un layout pequeño que **hereda** (*inherit*, toma el marco de otro y le agrega solo lo suyo) del base: en su propio front matter dice `layout: base`. A esa relación se le llama **herencia** (*inheritance*).

Mira `_layouts/pagina.html`, completo:

```
---
layout: base
---
<article class="pagina">
  {{ content }}
</article>
```

Son tres líneas de HTML. No repite `head`, ni menú, ni pie: todo eso lo pone `base`. Y `_layouts/articulo.html` agrega lo suyo:

```
---
layout: base
---
<article class="articulo">
  <header>
    <h1>{{ page.title }}</h1>
    <p class="fechas"><time datetime="{{ page.date | date_to_xmlschema }}">{{ page.date | date: "%d/%m/%Y" }}</time>
      {%- for categoria in page.categories %} · {{ categoria }}{% endfor %}</p>
  </header>

  {{ content }}

  {%- if page.tags.size > 0 %}
  <footer>
    <ul class="etiquetas">
      {%- for etiqueta in page.tags %}
      <li>{{ etiqueta }}</li>
      {%- endfor %}
    </ul>
  </footer>
  {%- endif %}
</article>
```

(Aún no hay artículos en esta carpeta: llegan en el [capítulo 6](https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html), y este layout ya está listo para recibirlos.)

Así, una página que dice `layout: pagina` pasa por **dos** layouts. La cadena es un pequeño flujo, y se lee de adentro hacia afuera (el esquema de más abajo, «Muñecas rusas», la dibuja con estos mismos tres pasos):

1. Jekyll convierte el cuerpo de `index.md` a HTML. Eso es su `content`.
2. Lo escribe dentro de `pagina.html`, en `{{ content }}`. Ahora el resultado es `<article class="pagina">…</article>`.
3. Como `pagina.html` dice `layout: base`, ese resultado pasa a ser el `content` de `base.html`, y se escribe dentro de `<main>`.

Se pueden apilar tantos como haga falta, pero conviene no pasar de tres. Mira lo que pasa en el laboratorio.

> **Laboratorio interactivo: Muñecas rusas: cambia el layout de una página y mira cómo se envuelven las capas**
>
> Elige una página del sitio y cambia su `layout:` en el front matter. Las cajas de la izquierda muestran las capas que la envuelven, y a la derecha ves el HTML que sale, con cada línea pintada del color de la capa que la puso. Prueba también quitar el `layout: base` del layout `articulo` y escribir un nombre que no existe.
>
> Simulado: el laboratorio arma la cadena de layouts como lo hace Jekyll, con una versión abreviada de cada archivo del proyecto (`cap05_layouts_e_includes/`). El HTML real es más largo.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-lab-1

Hay otro detalle útil: un layout tiene sus propias variables. Si escribes en el front matter de `articulo.html` una línea como `clase: articulo`, dentro de ese layout la lees como `{{ layout.clase }}`, no como `page.clase`. `page` siempre es la página que se está construyendo, la de más afuera.

*Diagrama: **Muñecas rusas, o el flujo de la cadena de layouts.** Tres rectángulos encajados. El más grande es `base.html` (rotulado «head, cabecera, main, pie»). Dentro, `pagina.html` (rotulado `<article class="pagina">`). Dentro, el contenido de `index.md` en gris. Debajo, una segunda muñeca: `base.html` envuelve a `articulo.html` (con título, fecha y etiquetas) que envuelve al texto de un artículo. A la derecha, una flecha con la lista numerada de los tres pasos de la cadena (el contenido se convierte a HTML, entra en `pagina.html`, ese resultado entra en `base.html`) y el texto «el `content` de cada capa es el resultado de la capa de adentro».* ([ver el diagrama](https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-diagrama-2))

¿Y el layout «proyecto» que anuncia el temario? En el sitio de Rocío no hace falta: cada proyecto es una entrada de un archivo de datos y se pinta con una tarjeta (un include), no con una página propia. El tercer layout del sitio, `taller`, llega en el [capítulo 7](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html), cuando haya talleres con su propia página. Si un día cada proyecto tuviera una página con su historia, ahí sí sería un layout `proyecto`, hijo de `base`, igual que `articulo`.

*Diagrama: **Quién hereda de quién.** Árbol de tres niveles. Abajo, las páginas: `index.md`, `proyectos.html` y `contacto.md` (con `layout: pagina`), y el artículo «Cómo ilustré Cuentos del río» (con `layout: articulo`). En el medio, los layouts `pagina` y `articulo`. Arriba, `base`. Cada flecha dice «layout:». Un recuadro punteado, «taller (capítulo 7)», cuelga también de `base`.* ([ver el diagrama](https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-diagrama-3))

### Práctica (en la terminal): Cambia una pieza y mira cuántas páginas cambian

Vas a copiar la carpeta del capítulo, cambiar un layout y un include, y ver que cada cambio llega a todas las páginas que lo usan. Necesitas Ruby, Bundler y el proyecto `portafolio` del capítulo 2.

```
# Windows (PowerShell)
Copy-Item -Recurse cap05_layouts_e_includes mi-portafolio
cd mi-portafolio

# macOS y Linux
cp -r cap05_layouts_e_includes mi-portafolio
cd mi-portafolio
```

```
bundle install
bundle exec jekyll serve
```

1. Abre `http://localhost:4000/` y `http://localhost:4000/proyectos.html`. Deja el servidor corriendo.
2. Abre `_layouts/base.html` en tu editor y, justo antes de `{% include pie.html %}`, agrega la línea `<p class="aviso">Hecho en Medellín.</p>`. Guarda, espera un segundo y recarga las tres páginas (`/`, `/proyectos.html` y `/contacto.html`).
3. Ahora abre `_includes/pie.html` y cambia «Sitio hecho con Jekyll» por «Hecho con Jekyll y paciencia». Guarda y recarga.
4. Detén el servidor con `Ctrl+C`.

**Qué observar:** el aviso aparece en las tres páginas, aunque editaste un solo archivo, y el pie también. Fíjate que no tocaste `index.md`, `proyectos.html` ni `contacto.md`: ninguna de las tres sabe que existe un pie. Si la edición no aparece, mira la terminal: Jekyll reconstruye solo cuando guardas, y un error de Liquid sale ahí, no en el navegador.

## Includes: el menú, la tarjeta y el pie como piezas sueltas

Un layout envuelve. Un **include** se pega. Es un archivo dentro de `_includes/` que llamas desde cualquier plantilla (o desde una página) con una etiqueta:

```
{% include cabecera.html %}
```

Jekyll busca `cabecera.html` en `_includes/`, lee su contenido, lo procesa como cualquier plantilla (con Liquid adentro) y lo escribe en el lugar de la etiqueta. Las tres piezas de este capítulo:

| Archivo | Qué es | Quién lo llama |
|---|---|---|
| `_includes/cabecera.html` | El nombre del sitio y el menú, con `aria-current` (*aria-current*, marca de accesibilidad que dice «aquí estás») en la página actual | `base.html` |
| `_includes/pie.html` | El año y el aviso del pie | `base.html` |
| `_includes/tarjeta-proyecto.html` | La tarjeta de un proyecto | `proyectos.html` |

Mira `cabecera.html`: es el menú del capítulo 4 sacado de `base.html` a su propio archivo. Hoy sigue escrito a mano, tres `<li>`, y en el [capítulo 7](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html) lo reemplazará una lista que sale de un archivo de datos. Pero la razón de sacarlo ya se ve: `base.html` quedó corto y se lee de un vistazo, y el menú tiene su propio lugar. Si mañana el menú crece, no abres el archivo del `head`.

Hay una diferencia con los layouts que explica casi todo. Un layout es **uno por página** (con herencia, una cadena); un include se puede usar **cuantas veces quieras** en una misma página, y también dentro de otro include. Por eso la tarjeta es un include: en `proyectos.html` se usa tres veces.

Una advertencia sobre la **ruta**: el nombre que escribes en `{% include %}` es relativo a `_includes/`, sin barra inicial. `{% include componentes/tarjeta.html %}` busca `_includes/componentes/tarjeta.html`. Para incluir un archivo que está junto a la página, no en `_includes/`, existe `include_relative`, que casi nunca necesitarás.

*Diagrama: **Las piezas de una página.** A la izquierda, `proyectos.html` (con `layout: pagina`). Arriba, la cadena de layouts `pagina` → `base`. `base` llama a `cabecera.html` y `pie.html`; `proyectos.html` llama tres veces a `tarjeta-proyecto.html`. A la derecha, la página resultante, una columna con cabecera, tres tarjetas y pie, con cada bloque del color de la pieza que lo puso: layouts en azul, includes en verde, contenido de la página en gris.* ([ver el diagrama](https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-diagrama-4))

## Includes con parámetros: una tarjeta para cualquier proyecto

Un include que siempre dice lo mismo, como el pie, es útil. Uno que **recibe valores** lo es mucho más. Mira cómo `proyectos.html` pide una tarjeta:

```
<ul class="proyectos">
  {%- assign ordenados = page.proyectos | sort: "anio" | reverse %}
  {%- for p in ordenados %}
    {% include tarjeta-proyecto.html proyecto=p %}
  {%- endfor %}
</ul>
```

Después del nombre del archivo viene `proyecto=p`: un **parámetro** (*parameter*), con un nombre (`proyecto`) y un valor (la variable `p`, un proyecto de la lista). Dentro del include, los parámetros viven bajo la palabra `include`: lo ves en `_includes/tarjeta-proyecto.html`.

```
{%- assign p = include.proyecto -%}
<li class="tarjeta">
  <article>
    <img src="{{ '/assets/img/' | append: p.imagen | relative_url }}" width="600" height="400" loading="lazy"
         alt="{{ p.alt }}">
    <div class="tarjeta-texto">
      {%- if p.estado == "en-curso" %}
      <p class="insignia">En curso</p>
      {%- endif %}
      <h2 id="{{ p.slug }}">{{ p.titulo }}</h2>
      <p class="fechas"><time datetime="{{ p.anio }}">{{ p.anio }}</time> · {{ p.tipo }}</p>
      <p>{{ p.resumen }}</p>
    </div>
  </article>
</li>
```

La primera línea copia `include.proyecto` a una variable más corta, `p`, para no escribir `include.proyecto.titulo` seis veces. Todo lo demás es HTML con huecos: título, año, tipo, resumen, imagen y su texto alternativo. La insignia «En curso» solo existe si el proyecto tiene `estado: en-curso`; con los tres proyectos de hoy no se ve, y en el [capítulo 16](https://aaramirez.github.io/jekyll/16-proyecto-final.html) aparecerá con «Aves del páramo».

*Diagrama: **Una llamada, una tarjeta.** De izquierda a derecha. Primero, la llamada `{% include tarjeta-proyecto.html proyecto=p %}` con la variable `p` apuntando a «Mercado de flores» (los seis campos escritos debajo). Segundo, el include `tarjeta-proyecto.html` con sus huecos `{{ p.titulo }}`, `{{ p.anio }}`, `{{ p.tipo }}` y `{{ p.resumen }}` rellenos con esas flechas. Tercero, la tarjeta resultante: imagen, título, «2025 · Cartel» y el resumen. Abajo, la misma llamada con otro proyecto produce otra tarjeta con la misma forma.* ([ver el diagrama](https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-diagrama-5))

Cuando pasas un parámetro, puede ser:

- **un texto**, entre comillas: `{% include nota.html texto="Hola" %}`;
- **una variable**, sin comillas: `proyecto=p`. Si lo que quieres pasar es un elemento de una lista, primero lo guardas en una variable: `{% assign primero = page.proyectos | first %}` y después `proyecto=primero`. Escribir `proyecto=page.proyectos[0]` directamente en la llamada da error en Jekyll 4.4.1 (`Invalid syntax for include tag`, lo comprobé);
- **un número**: `columnas=3`.

Y varios a la vez, separados por espacios: `{% include tarjeta-proyecto.html proyecto=p mostrar_resumen=false %}`. Dentro del include, `include.mostrar_resumen` valdría `false`.

El texto de un parámetro **no puede llevar llaves**. Si quieres pasar «Versión {{ site.title }}», primero lo guardas en una variable con `capture` y pasas la variable:

```
{% capture saludo %}Hola desde {{ site.title }}{% endcapture %}
{% include nota.html texto=saludo %}
```

Tres trampas comunes, con lo que ocurre de verdad:

- **Un parámetro que olvidas pasar no da error.** `include.proyecto` queda vacío, y la tarjeta sale con huecos: sin título, sin imagen. Jekyll no avisa. Por eso conviene un valor por defecto cuando el parámetro es opcional: `{{ include.titulo | default: "Sin título" }}`.
- **Un `assign` dentro del include sigue vivo fuera de él.** En esta carpeta, probé una página que llamaba al include y después mostraba `{{ p.titulo }}`: antes de la llamada salía vacío y, después, mostraba el título del proyecto. Las variables que creas en un include no desaparecen al terminar. Elige nombres claros y no reuses uno que te importe.
- **Jekyll no tiene `{% render %}`.** Esa etiqueta existe en el Liquid de Shopify, y en tutoriales de otros sistemas la verás. En Jekyll se usa `{% include %}`.

> **Laboratorio interactivo: La tarjeta con parámetros: pasa otros datos al include y mira la tarjeta cambiar**
>
> Escribe los valores de un proyecto (título, año, tipo, estado y resumen) y mira cómo el mismo include `tarjeta-proyecto.html` produce una tarjeta distinta. Debajo ves la llamada que lo pidió y el HTML que salió. Prueba dejar un campo vacío o marcar el estado «en curso».
>
> Simulado: JavaScript hace lo que hace el include `tarjeta-proyecto.html` del proyecto. Las imágenes son bloques de color con su nombre de archivo.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-lab-2

### Práctica (en la terminal): Cuenta cuántas veces se usa cada pieza

Jekyll puede decirte qué archivos de plantilla usó al construir y cuántas veces. Es la forma más rápida de ver la diferencia entre un layout y un include.

```
bundle exec jekyll build --profile
```

1. Corre el comando dentro de `mi-portafolio` (o de `cap05_layouts_e_includes`). Al final aparece la tabla «Site Render Stats».
2. Busca las filas `_layouts/base.html`, `_layouts/pagina.html`, `_includes/cabecera.html`, `_includes/pie.html` y `_includes/tarjeta-proyecto.html`, y mira la columna `Count`.
3. Agrega un cuarto proyecto a la lista del front matter de `proyectos.html` (copia uno de los tres y cambia su título y su `slug`). Vuelve a correr el comando.

**Qué observar:** en la medición de esta máquina (Jekyll 4.4.1), `base.html`, `cabecera.html` y `pie.html` se usaron 3 veces cada uno, una por página (inicio, proyectos y contacto), y `tarjeta-proyecto.html` se usó 3 veces porque `proyectos.html` la llama una vez por proyecto. Con el cuarto proyecto, la tarjeta sube a 4 y los demás siguen en 3: un include se cuenta por llamada; un layout, por página. Los tiempos cambian en cada máquina y en cada corrida.

## Cuándo un include y cuándo un layout

Los dos evitan repetir, y a veces cuesta elegir. Estas preguntas sirven casi siempre:

| Pregunta | Si la respuesta es sí… |
|---|---|
| ¿Envuelve **toda** la página (o todo el cuerpo de un tipo de página)? | Layout |
| ¿Hay un solo hueco, el contenido, y lo demás es marco? | Layout |
| ¿Aparece **varias veces** en la misma página, o en páginas de layouts distintos? | Include |
| ¿Necesita recibir datos distintos en cada uso? | Include con parámetros |
| ¿Es una pieza pequeña con nombre propio (el menú, el pie, una tarjeta, un aviso)? | Include |

Reglas de dedo para que el sitio siga siendo fácil de leer:

- **Pocos layouts.** Tres o cuatro bastan para casi cualquier sitio personal: `base`, `pagina`, `articulo`. Cada layout nuevo es otro lugar donde buscar.
- **Includes pequeños, con una sola tarea.** Una pieza que pinta una tarjeta; otra que pinta el menú. Si un include tiene más de unas treinta líneas, probablemente son dos includes.
- **Un nombre que diga qué es**, en minúsculas y con guiones: `tarjeta-proyecto.html`, no `inc2.html`.
- **No exageres.** Jekyll lee y procesa cada include cada vez que lo llamas: la documentación avisa que usar demasiados alarga la construcción. Para un sitio personal no se nota; no conviertas cada etiqueta `<img>` en un include.

*Diagrama: **¿Layout o include?** Un árbol de decisión con cuatro preguntas. «¿Envuelve toda la página?» sí lleva a «layout» (ejemplo: `articulo`); no lleva a «¿se repite o recibe datos distintos?», cuyo sí lleva a «include con parámetros» (ejemplo: `tarjeta-proyecto`) y cuyo no lleva a «¿es una pieza con nombre propio?», cuyo sí lleva a «include simple» (ejemplo: `pie`) y cuyo no lleva a «déjalo en la página».* ([ver el diagrama](https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-diagrama-6))

> **En la práctica.** Minima, el tema con que nace todo sitio de Jekyll, usa exactamente esta estructura. Su carpeta `_layouts/` tiene cuatro archivos: `default.html` (el base, con `head`, encabezado, `{{ content }}` y pie) y `home.html`, `page.html` y `post.html`, que dicen `layout: default` en su front matter y agregan solo lo suyo. Su carpeta `_includes/` tiene piezas como `head.html`, `header.html` y `footer.html`, que `default.html` llama una vez cada una. Lo puedes comprobar abriendo la carpeta del tema con `bundle info --path minima`, dentro de `cap02_primer_sitio/`, que es la carpeta que usa `minima`, como se explica en el capítulo 8. Un sitio de documentación con cien páginas se arma igual que el de Rocío: tres capas de layouts y una docena de includes.

## Lo que te llevas

**Componentes pequeños con parámetros, ensamblados por layouts.** Un layout es un marco que envuelve el contenido de una página, el hueco es `{{ content }}`, y puede heredar de otro con `layout:` en su propio front matter: `pagina` y `articulo` heredan de `base`. Un include es una pieza que se pega con `{% include archivo.html %}`, se puede usar muchas veces y recibe parámetros (`proyecto=p`) que dentro se leen como `include.proyecto`. Un parámetro olvidado no da error, solo sale vacío, y un `assign` dentro del include no se borra al salir. Para decidir: marco de toda la página, layout; pieza que se repite o recibe datos, include. Cambia una vez, en el layout o en el include, y cambian todas las páginas. En el capítulo siguiente, el contenido que va dentro de esos marcos: Markdown, artículos y direcciones limpias.

## Pruébate

### Pruébate

- **¿Qué pasa con el contenido de `index.md` si su front matter dice `layout: pagina`, y `pagina.html` dice `layout: base`?**
  Respuesta: Jekyll lo convierte a HTML y lo escribe en el `{{ content }}` de `pagina.html`; ese resultado se escribe en el `{{ content }}` de `base.html`. Se leen de adentro hacia afuera.
- **¿Cómo lees dentro de un include un parámetro que pasaste como `proyecto=p`?**
  Respuesta: Como `include.proyecto`, con la palabra `include` delante. Muchos include lo copian a una variable corta con `assign`.
- **Una página sale sin cabecera, sin pie y sin estilos. ¿Cuál es la primera sospecha?**
  Respuesta: Que el nombre del `layout:` no coincide con ningún archivo de `_layouts/`, o que la página no lo declara. Jekyll escribe solo el contenido y, si el nombre no existe, deja un `Build Warning` en la terminal.
- **Quieres un recuadro de aviso que usarás cuatro veces en un artículo, con un texto distinto cada vez. ¿Layout o include?**
  Respuesta: Include con parámetros (`texto=…`): se repite en la misma página y recibe datos distintos.
- **¿Por qué `{% include tarjeta-proyecto.html proyecto=p %}` aparece tres veces en el perfil de `--profile` y `base.html` también tres, si son cosas distintas?**
  Respuesta: Porque un include se cuenta cada vez que se llama (tres proyectos en una página) y un layout, cada vez que se usa para una página (tres páginas). Coinciden por casualidad.
- **¿Se puede pasar `texto="Hola {{ site.title }}"` a un include?**
  Respuesta: No: el texto de un parámetro no puede llevar llaves. Se guarda antes en una variable con `capture` y se pasa la variable, sin comillas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace el complemento `jekyll-include-cache` con su etiqueta `{% include_cached %}` y cuándo no conviene usarla?
   Pista: busca «jekyll-include-cache» en GitHub.
2. ¿Qué es el **ámbito** de una variable (en inglés, *scope*) y por qué el `{% render %}` de Shopify no deja ver afuera lo que se crea adentro, al contrario de `{% include %}`?
   Pista: busca «liquid render variable scope» y «shopify liquid include deprecated».
3. ¿Qué es la herencia de plantillas en otros sistemas (por ejemplo, `extends` y `block` en Jinja2 o en Django) y en qué se parece a `layout:` dentro de un layout?
   Pista: busca «Jinja2 template inheritance».
4. ¿Qué es una **pieza de interfaz reutilizable** en el desarrollo de aplicaciones (en inglés, *component*) y por qué es un nombre común para algo parecido a un include?
   Pista: busca «componente web» o «UI component».
5. ¿Qué significa `date_to_xmlschema` y por qué el atributo `datetime` de la etiqueta `time` pide ese formato?
   Pista: busca «ISO 8601» y «datetime attribute».

## Para saber más

### Para saber más

- [Layouts](https://jekyllrb.com/docs/layouts/) · la guía oficial de layouts y herencia de Jekyll, en inglés
- [Includes](https://jekyllrb.com/docs/includes/) · la etiqueta include, los parámetros y include_relative, en inglés
- [Minima](https://github.com/jekyll/minima) · el código del tema por defecto de Jekyll, un ejemplo real de layouts e includes
- [Estructura de directorios](https://jekyllrb.com/docs/structure/) · qué es cada carpeta con guion bajo
