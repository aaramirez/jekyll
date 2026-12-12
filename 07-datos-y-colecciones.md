---
titulo: "Datos y colecciones"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 07 de 16"
url: https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Datos y colecciones

*Un portafolio tiene listas: los proyectos, el menú, los enlaces a redes, los talleres. Si cada lista está escrita dentro de una página, cambiar un dato es buscarlo en varios archivos. Este capítulo mueve esas listas a archivos de datos que Jekyll lee y recorre, y a colecciones para lo que necesita su propia página, como un taller. Termina con una regla para elegir y con un caso real: el índice de cursos de este mismo sitio sale de un solo archivo que escribe un programa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html.

En el capítulo 4, la lista de proyectos de Rocío vivía en el front matter de `proyectos.html`. Funcionaba, pero esa lista era un secreto de una sola página. El inicio quiere mostrar un proyecto destacado y repite su título a mano. La introducción de `proyectos.html` quiere decir cuántos proyectos hay. Si mañana Rocío agrega uno, tendría que acordarse de tres lugares.

La solución es sacar la lista a un archivo propio, que todas las páginas leen. Es lo que hace una base de datos en una aplicación: un solo lugar donde vive cada dato. Y para lo que **no es un dato sino un texto con su propia página** (un taller, con su descripción, su fecha y sus cupos), Jekyll ofrece las colecciones.

> **Imagínalo así.** Piensa en la recepción de un hotel. Hay una lista de habitaciones con su número, su piso y su precio: una tabla que se consulta desde el mostrador, desde la web y desde el cartel del ascensor, y que se actualiza en un solo lugar. Eso es un archivo de datos. Y hay también una carpeta con la ficha completa de cada salón de eventos, con fotos, planos y condiciones: cada ficha es un documento con su propia página. Eso es una colección.

La carpeta de este capítulo es `cap07_datos_y_colecciones/`. Respecto de `cap06_contenido/`, agrega `_data/` con `proyectos.yml`, `menu.yml` y `redes.yml`; la colección `talleres` con su layout `taller` y dos talleres; y `defaults` en `_config.yml`.

## `_data`: YAML, JSON y CSV como fuente única

Todo archivo que pongas en la carpeta `_data/` queda disponible en Liquid dentro de `site.data`, con el nombre del archivo (sin la extensión). Jekyll lee cuatro formatos: **YAML** (*YAML Ain't Markup Language*, formato de datos legible para personas; `.yml` o `.yaml`), **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript: llaves, comillas y comas), **CSV** (*Comma-Separated Values*, valores separados por comas: una tabla en texto) y **TSV** (*Tab-Separated Values*, lo mismo, separado por tabuladores). Los CSV y TSV deben tener una primera fila con los nombres de las columnas.

Dos de los archivos de Rocío:

```
# _data/menu.yml: el menú del sitio. Es la única fuente: la cabecera lo recorre y nadie más lo escribe.
- titulo: Inicio
  url: /
- titulo: Proyectos
  url: /proyectos/
- titulo: Blog
  url: /blog/
- titulo: Talleres
  url: /talleres/
- titulo: Contacto
  url: /contacto/
```

```
# _data/redes.yml: enlaces a redes. El pie los recorre.
- nombre: GitHub
  url: https://github.com/rocio-andrade-ejemplo
- nombre: Instagram
  url: https://www.instagram.com/rocio.andrade.ejemplo/
```

Un archivo así se lee como `site.data.menu` y `site.data.redes`. Y si pones los archivos en una subcarpeta, cada nivel entra en el nombre: `_data/rocio/redes.yml` se lee como `site.data.rocio.redes`.

El formato **YAML**, el que usa Rocío, tiene tres piezas:

- **Una lista**: cada elemento empieza con un guion y un espacio (`- `).
- **Un registro**, con claves y valores: `titulo: Cuentos del río`. Una clave, dos puntos y un espacio.
- **La indentación**: los campos de un mismo elemento se alinean con dos espacios; es lo que dice qué pertenece a qué. **Nunca con tabuladores**: YAML no los acepta.

Un texto que lleve dos puntos, comillas, un guion al inicio o caracteres como `#` o `:`, va entre comillas dobles: `resumen: "Doce ilustraciones: un libro sobre un río"`. Y los años o cifras no llevan comillas, porque así son números. Un cuidado: en YAML 1.1, que es el que lee Ruby, las palabras `yes`, `no`, `on` y `off` sin comillas se leen como verdadero y falso, y `no` como código de país en un archivo se convierte en `false`. Si un dato puede ser una de esas palabras, va entre comillas.

Una convención útil para los archivos que escribes tú: un comentario en la primera línea que diga para qué sirve y quién lo lee. Dentro de seis meses lo agradecerás.

*Diagrama: **Una fuente, varios lectores.** Al centro, el archivo `_data/proyectos.yml` con sus tres proyectos. A la derecha, tres lugares que lo leen: `proyectos.html` (el catálogo, con las tarjetas), `index.md` (el proyecto destacado, filtrado por `slug`) y el texto «N proyectos» de la introducción (`site.data.proyectos.size`). A la izquierda, las flechas hacia el archivo desde una sola mano: «aquí se edita». Una nota dice: «agregar o cambiar un proyecto es tocar una línea de un archivo; las tres páginas se actualizan solas».* ([ver el diagrama](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html#07-diagrama-1))

### Práctica (en la terminal): Agrega un proyecto al archivo de datos y rómpelo a propósito

Vas a ver que una línea en `_data/proyectos.yml` cambia el catálogo y la cuenta, y a leer el mensaje que da Jekyll cuando el YAML está mal. Necesitas la carpeta `cap07_datos_y_colecciones/` del proyecto `portafolio`.

```
# Windows (PowerShell)
Copy-Item -Recurse cap07_datos_y_colecciones mi-catalogo
cd mi-catalogo

# macOS y Linux
cp -r cap07_datos_y_colecciones mi-catalogo
cd mi-catalogo
```

1. Abre `_data/proyectos.yml` y agrega al final este proyecto de prueba (mantén la indentación: dos espacios, sin tabuladores):

```
- titulo: "Taller de prueba"
  slug: taller-de-prueba
  tipo: "Prueba"
  anio: 2026
  estado: publicado
  imagen: cuentos-del-rio-600.webp
  alt: "Imagen de prueba"
  resumen: "Una entrada nueva solo para ver crecer el catálogo."
```

```
bundle install
bundle exec jekyll build
```

2. Cuenta las tarjetas y busca la cuenta de la introducción:

```
# Windows (PowerShell)
(Select-String -Path _site\proyectos\index.html -Pattern 'class="tarjeta"').Count
Select-String -Path _site\proyectos\index.html -Pattern "proyectos, con"

# macOS y Linux
grep -c 'class="tarjeta"' _site/proyectos/index.html
grep "proyectos, con" _site/proyectos/index.html
```

3. Ahora rompe el YAML: en el proyecto que agregaste, borra las comillas de cierre de la línea `tipo: "Prueba"` (déjala como `tipo: "Prueba`) y vuelve a construir. Después arréglala.

**Qué observar:** con el cuarto proyecto, hay cuatro tarjetas y la introducción dice «4 proyectos»: no tocaste `proyectos.html`. Con las comillas rotas, Jekyll se detiene y escribe un error de YAML del estilo `did not find expected key while parsing a block mapping at line 26 column 3 (Psych::SyntaxError)` (así salió en esta máquina). Fíjate en que la línea que señala no es la del error: es donde empieza el elemento que no pudo leer. La pista está **arriba** de la línea que dice. Los errores de YAML son los más comunes al editar datos: comillas sin cerrar, una indentación de más o un tabulador.

## Generar una sección completa desde un archivo de datos: el catálogo de proyectos

Con el archivo en su lugar, la página del catálogo se reduce a un recorrido. Esto es `proyectos.html` en esta carpeta, después de sacar los datos:

```
---
layout: pagina
title: Proyectos · Rocío Andrade
permalink: /proyectos/
---

<h1>Proyectos</h1>
<p>{{ site.data.proyectos.size }} proyectos, con lo que pedía el cliente y lo que entregué.</p>

<ul class="proyectos">
  {%- assign ordenados = site.data.proyectos | sort: "anio" | reverse %}
  {%- for p in ordenados %}
    {% include tarjeta-proyecto.html proyecto=p %}
  {%- endfor %}
</ul>
```

Es el mismo código del capítulo 5: cambió una sola línea, el origen de la lista (`site.data.proyectos` en vez de `page.proyectos`). Y todo el trabajo de diseño sigue en `tarjeta-proyecto.html`. La separación es total:

| Pieza | Se edita para… |
|---|---|
| `_data/proyectos.yml` | agregar, quitar o corregir un proyecto |
| `_includes/tarjeta-proyecto.html` | cambiar cómo se ve una tarjeta |
| `proyectos.html` | cambiar el orden o el texto de la página |

Los filtros de Liquid que viste en el [capítulo 4](https://aaramirez.github.io/jekyll/04-liquid.html) sirven aquí para todo lo demás. Por ejemplo, el proyecto destacado del inicio sale de `index.md` con una sola línea:

```
{%- assign destacado = site.data.proyectos | where: "slug", "cuentos-del-rio" | first %}
```

Y de ahí el pie de foto toma `{{ destacado.titulo }}` y `{{ destacado.anio }}`. Otra variante, que usarás el día que haya proyectos en curso: `where: "estado", "publicado"` deja solo los terminados.

Una advertencia de la medición de esta máquina: `sort: "anio"` ordena por año, pero **entre dos proyectos del mismo año, el orden no está garantizado**. Con los tres proyectos de Rocío, los dos de 2025 salieron como «Mercado de flores» y después «El café de la esquina». Si el orden entre iguales te importa, agrega un campo (`orden: 1`) y ordena por él.

*Diagrama: **De una fila del archivo a una tarjeta.** A la izquierda, una entrada de `_data/proyectos.yml` con sus ocho campos: `titulo`, `slug`, `tipo`, `anio`, `estado`, `imagen`, `alt` y `resumen`. A la derecha, la tarjeta con cada parte señalada por su campo: la imagen (`imagen` y `alt`), la insignia «En curso» (`estado`), el `h2` con su `id` (`titulo` y `slug`), «2025 · Cartel» (`anio` y `tipo`) y el párrafo (`resumen`). Las flechas van del campo a la parte de la tarjeta.* ([ver el diagrama](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html#07-diagrama-2))

> **Laboratorio interactivo: Edita el archivo de datos y mira cómo el catálogo se redibuja: agrega, cambia el estado y ordena**
>
> Edita el YAML de la izquierda, o usa los botones para agregar un proyecto o cambiar el estado del último. A la derecha, el catálogo se redibuja con el mismo include del capítulo 5. Cambia cómo se ordena y si muestras solo los publicados, y mira la línea de Liquid que corresponde. Prueba también romper el YAML.
>
> Simulado: un lector de YAML mínimo, escrito para este laboratorio, lee una lista de proyectos con campos de una línea (el formato de `_data/proyectos.yml`) y las tarjetas repiten el include `tarjeta-proyecto.html`. El mensaje de error real de Jekyll es otro (viene de Ruby); aquí solo se marca la línea.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html#07-lab-1

## Colecciones: proyectos, cursos o recetas con su propia carpeta

Un archivo de datos sirve para filas cortas. ¿Y un taller, con una descripción de varios párrafos, una fecha, un lugar y una página propia donde la gente lo lea? Escribirlo dentro de un YAML sería incómodo, y Markdown es justo para eso. Para esto existe una **colección** (*collection*): un grupo de documentos del mismo tipo, cada uno en su archivo, en una carpeta con guion bajo y el nombre de la colección.

Los pasos para la colección `talleres` son tres.

**1. Declararla en `_config.yml`:**

```
collections:
  talleres:
    output: true
    permalink: /talleres/:name/
```

`output: true` le dice a Jekyll que escriba una página por cada documento (sin eso, los documentos solo existen como datos y no tienen dirección). `permalink` define la dirección, con los marcadores de las colecciones: `:name` es el nombre del archivo en minúsculas y con guiones, y `:path` incluye subcarpetas.

**2. Un archivo por documento**, en `_talleres/`, con su ficha. Este es `_talleres/acuarela-para-principiantes.md`:

```
---
title: "Acuarela para principiantes"
fecha: 2027-02-06
duracion_horas: 8
cupos: 12
lugar: "Medellín"
---

Un taller de un día para perderle el miedo al agua y al papel. Aprenderás a mezclar colores…
```

**3. Un layout** para mostrar cada taller, `_layouts/taller.html`, que hereda de `base` como los demás y muestra la ficha: título, fecha, duración, cupos y lugar, y después el texto (`{{ content }}`). La lista de todos vive en `talleres.html`, que recorre `site.talleres`:

```
<ul class="lista-articulos">
  {%- assign talleres = site.talleres | sort: "fecha" %}
  {%- for taller in talleres %}
  <li>
    <h2><a href="{{ taller.url | relative_url }}">{{ taller.title }}</a></h2>
    <p class="fechas">{{ taller.fecha | date: "%d/%m/%Y" }} · {{ taller.duracion_horas }} horas · {{ taller.lugar }}</p>
    {{ taller.excerpt }}
  </li>
  {%- endfor %}
</ul>
```

Dos nombres de campos conviene entender. Los campos de la ficha (`fecha`, `cupos`) llegan al layout como `page.fecha` y `page.cupos`, y a la lista como `taller.fecha`. Y el campo se llama **`fecha`, no `date`, a propósito**: `date` en un documento de una colección es un campo que Jekyll entiende, y si está en el futuro, el documento **no se publica** (la documentación de colecciones tiene la opción `future` para cambiarlo). Lo comprobé en esta máquina: con `date: 2027-02-06` en el taller de acuarela, la construcción solo escribió el otro taller; con `--future` aparecieron los dos. Los talleres son del futuro por definición, así que Rocío usa un nombre propio.

¿En qué se diferencian las colecciones de los artículos? Los artículos son la colección `posts`, que Jekyll trae lista, con fecha en el nombre del archivo, ordenados del más nuevo al más viejo y con categorías y etiquetas. Tus colecciones son lo mismo en general: una carpeta, un layout, una lista; pero sin la fecha obligatoria en el nombre ni el orden por fecha.

Una regla para elegir entre las tres formas de guardar contenido:

| Si lo que tienes es… | Úsalo como | Ejemplo en el sitio de Rocío |
|---|---|---|
| Filas cortas que se muestran en varios lugares | **Datos** (`_data/`) | el menú, las redes, los proyectos |
| Textos con su propia página, sin fecha de publicación | **Colección** | los talleres |
| Textos con fecha, que se ordenan en el tiempo | **Artículos** (`_posts/`) | el blog |
| Un texto único con su dirección | **Página** | el contacto, la privacidad |

*Diagrama: **Datos, colección o artículos.** Tres columnas con la carpeta y un ejemplo del sitio de Rocío. Datos: carpeta `_data/`, un archivo YAML, filas cortas, sin página propia, ejemplo `proyectos.yml` leído como `site.data.proyectos`. Colección: carpeta `_talleres/`, un archivo Markdown por documento con su página en `/talleres/:name/`, ejemplo `site.talleres`. Artículos: carpeta `_posts/`, nombre con fecha, ordenados por fecha, con categorías y etiquetas, ejemplo `site.posts`. Debajo de cada columna, la pregunta que lo decide: «¿es una fila?», «¿tiene su propia página?» y «¿tiene fecha?».* ([ver el diagrama](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html#07-diagrama-3))

> **Laboratorio interactivo: Datos o colección: clasifica diez contenidos y mira la estructura de carpetas que resulta**
>
> Para cada contenido del sitio de Rocío, elige dónde vive: datos, colección, artículos o página. A la derecha crece el árbol de carpetas con tus decisiones, y cada elección se comenta con la regla que la sostiene.
>
> Cada contenido tiene una respuesta recomendada, la del sitio de Rocío. Hay casos donde dos respuestas son razonables: la nota de cada fila lo dice.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html#07-lab-2

### Práctica (en la terminal): Agrega un taller a la colección y mira por qué desaparece

Vas a agregar un documento a la colección, verlo en la lista y descubrir qué pasa con una fecha futura. En la carpeta `mi-catalogo` de la práctica anterior.

1. Crea `_talleres/mi-taller.md` con este contenido:

```
---
title: "Taller de prueba"
fecha: 2027-04-10
duracion_horas: 4
cupos: 8
lugar: "Medellín"
---

Un taller de prueba para ver cómo crece la colección.
```

```
bundle exec jekyll build
```

2. Mira qué páginas de taller se escribieron:

```
# Windows (PowerShell)
Get-ChildItem _site\talleres -Name

# macOS y Linux
ls _site/talleres
```

3. En `_talleres/mi-taller.md`, cambia `fecha:` por `date:` (con la misma fecha futura), vuelve a construir y lista otra vez. Después construye con `bundle exec jekyll build --future` y lista una última vez. Vuelve a poner `fecha:`.

**Qué observar:** con `fecha:` hay tres carpetas de talleres (más el `index.html` de la lista), y el taller nuevo aparece en `/talleres/`. Con `date:` en el futuro, la construcción normal no escribe `mi-taller`: Jekyll lo trata como un documento que todavía no toca publicar. Con `--future`, vuelve. Es la misma regla de los artículos con fecha futura del capítulo 6, y por eso el campo del sitio de Rocío no se llama `date`.

## `defaults` en `_config.yml`: el front matter que no hay que repetir

Mira el front matter de un artículo en el capítulo anterior: tenía `layout: articulo`. Y el de los talleres, ahora, no lo tiene. ¿Quién les dice qué layout usar? Esto, en `_config.yml`:

```
defaults:
  - scope:
      path: ""
      type: posts
    values:
      layout: articulo
  - scope:
      path: ""
      type: talleres
    values:
      layout: taller
```

La clave **`defaults`** (*front matter defaults*, valores por defecto del front matter) es una lista de reglas, cada una con dos partes:

- **`scope`** (*alcance*): a qué archivos se aplica. `path: ""` significa «en todo el proyecto», y `type` lo reduce a un tipo: `posts`, `pages`, `drafts` o el nombre de una colección (`talleres`). La documentación pide `path`, aunque esté vacío.
- **`values`** (*valores*): las variables que se agregan al front matter de esos archivos, como si estuvieran escritas ahí.

Con eso, los tres artículos y los dos talleres dejaron de decir `layout:`. Es lo que dice el comentario de la carpeta: «los posts y los talleres ya no repiten `layout:`». Agregar un artículo número cuarenta es crear un archivo con título y texto, nada más.

Tres reglas de precedencia, de la documentación de Jekyll:

1. **El front matter del archivo gana** sobre los valores por defecto. Si un artículo dice `layout: pagina`, usa `pagina` aunque el default diga `articulo`.
2. **Una regla con un `path` más específico gana** sobre una más general. Si una regla dice `path: ""` y otra `path: "blog"`, los archivos de `blog/` usan los valores de la segunda donde coincidan.
3. **Los cambios de `defaults` pide reiniciar** `jekyll serve`, porque `_config.yml` se lee una sola vez al arrancar. Los archivos de `_data/`, en cambio, se recargan solos.

También sirve para cualquier variable, no solo `layout`: un autor por defecto, una imagen para compartir, una categoría. Dos cuidados:

- `defaults` solo funciona para archivos que **Jekyll procesa**, es decir, que tienen front matter (aunque sea vacío, `---` y `---`).
- **No pongas un `permalink` en `defaults` para las páginas.** La documentación de permalinks dice que se ignora, pero lo probé en Jekyll 4.4.1 y no es así: con `type: pages` y `permalink: /x/:basename/`, y sin permalink propio en las páginas, todas las del alcance se movieron (`_site/x/proyectos/`, `_site/x/contacto/`), incluso el inicio, que salió en `_site/x/index/` y dejó un aviso de error al construir. Por eso cada página lleva el suyo en su propio front matter, y `proyectos.html` y `contacto.md` lo conservan.

*Diagrama: **Antes y después de `defaults`.** Dos columnas. Antes: tres artículos y dos talleres, cada uno con su front matter que repite `layout: articulo` o `layout: taller`: cinco líneas repetidas. Después: los mismos cinco archivos sin la línea, y en `_config.yml` una regla por tipo que la pone: `type: posts` → `layout: articulo`, `type: talleres` → `layout: taller`. Una flecha desde cada regla hacia sus archivos. Una nota debajo: «si un archivo dice su propio layout, gana el del archivo».* ([ver el diagrama](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html#07-diagrama-4))

## Datos que vienen de otro repositorio o de un script

Hasta ahora, un humano escribió los datos. Pero a veces el dato **ya existe en otra parte**: una hoja de cálculo, una lista de lanzamientos, el resultado de un programa que revisa algo cada noche. Copiarlo a mano es el error de siempre. Hay tres maneras de que llegue a `_data/`:

1. **Un script** (*script*, un archivo de texto con instrucciones que un programa ejecuta) **que escribe el archivo.** Un programa (en Python, en lo que quieras) lee la fuente y escribe `_data/algo.yml` en el repositorio del sitio. Después, un **commit** (*commit*, guardar un cambio en el historial de Git) y un **push** (*push*, enviarlo al repositorio en GitHub), y Pages lo publica. Es la más simple y la más usada.
2. **Un paso de GitHub Actions** (*GitHub Actions*, el servicio de GitHub que ejecuta pasos automáticos cuando llega un cambio) **que lo baja antes de construir.** El flujo del [capítulo 9](https://aaramirez.github.io/jekyll/09-github-pages.html) puede descargar un archivo con `curl` y dejarlo en `_data/` justo antes de `jekyll build`. Esto solo funciona con la construcción por Actions: la clásica no deja ejecutar pasos propios.
3. **Un submódulo de Git** (*submodule*, un repositorio que se incrusta dentro de otro) que trae el contenido de otro repositorio. Funciona, pero es más pesado de mantener.

Lo que **no** puedes hacer es que Jekyll pida datos a un servicio por internet mientras construye: no trae una etiqueta para eso, y en la construcción clásica de GitHub Pages los complementos (*plugins*) propios están prohibidos. Los datos tienen que estar en el repositorio cuando comienza la construcción.

Tres hábitos que protegen cuando un programa escribe tus datos:

- **Un aviso en la primera línea** del archivo generado: «Generado por tal script. No editar a mano». Si alguien lo edita, el siguiente script se lleva el cambio por delante.
- **Un contrato de campos.** Si el script cambia el nombre de un campo (`titulo` a `nombre`), las plantillas dejan de mostrarlo **sin dar error**: Liquid muestra un hueco. Quien escribe el script y quien escribe la plantilla acuerdan los nombres, y se revisan cuando uno cambia.
- **Una revisión automática** que avise del hueco, que es el tema del [capítulo 11](https://aaramirez.github.io/jekyll/11-mantener-y-verificar.html).

## El caso de este sitio: el índice de cursos sale de un solo archivo

El sitio donde lees este curso, `aaramirez.github.io`, es un ejemplo real de todo lo anterior. Su [repositorio es público](https://github.com/aaramirez/aaramirez.github.io), y puedes leer todo lo que sigue allí. La página de inicio muestra un índice con **más de cien tarjetas de cursos agrupadas por área**, y ninguna está escrita a mano. Todo sale de **un archivo de datos**: `_data/catalogo.yml`.

Así está armado (lo describo con la estructura, no con el contenido):

- **El archivo** tiene dos listas: `categorias` (las áreas: un nombre, una descripción y dos contadores) y `cursos` (uno por curso: un identificador, su nombre, el área, el grupo, el estado, una descripción y la dirección).
- **El estado** de cada curso es `disponible`, `en-preparacion` o `proximamente`. Con eso, el mismo archivo dice qué se puede abrir hoy y qué viene después.
- **La primera línea** del archivo dice «Generado por … No editar a mano». Lo escribe **un script de Python que vive en otro repositorio, privado**: ahí está el plan de todos los cursos, y el script lo traduce al archivo y lo copia al repositorio del sitio. El sitio no sabe nada del plan; solo lee el resultado.
- **La página de inicio** recorre `site.data.catalogo` con los filtros que ya conoces: `where` para quedarse con los disponibles, `where_exp` para los destacados, `sort` para ordenarlos y `group_by` para agruparlos por área y por grupo.
- **Una tarjeta, un include.** `_includes/tarjeta-curso.html` pinta cada curso y decide, según su estado, entre tres formas: una tarjeta que lleva al curso, una que lleva a su tabla de contenido y una sin enlace.

Esta es la forma de ese include, simplificada (el original es más largo y tiene más campos):

```
{%- assign c = include.c -%}
{%- if c.estado == "disponible" -%}
  <a class="mod" href="{{ c.url | relative_url }}">…{{ c.nombre }}…</a>
{%- elsif c.url -%}
  <a class="mod pronto" href="{{ c.url | relative_url }}">…{{ c.nombre }}…</a>
{%- else -%}
  <div class="mod pronto">…{{ c.nombre }}…</div>
{%- endif -%}
```

Es el mismo patrón de las tarjetas de Rocío, con un `if` más. Y el resultado es el que defiende el capítulo: **agregar un curso más es agregar una entrada al archivo**, y la portada, los contadores y los grupos se arman solos. Hoy el archivo tiene más de un centenar de cursos, entre disponibles, en preparación y próximos, y esa cifra cambia cada semana. Ningún número está escrito en una plantilla: salen de contar. Tú los cuentas en la práctica de abajo.

*Diagrama: **De un programa a la portada.** De izquierda a derecha. Uno: un repositorio privado, que no se nombra, con el plan de todos los cursos. Dos: un script de Python, de otro repositorio y sin nombre, lo lee y escribe `_data/catalogo.yml` en el repositorio del sitio, con la primera línea «Generado… No editar a mano». Tres: un commit y un push, y GitHub Pages construye. Cuatro: la portada recorre `site.data.catalogo` con `where`, `sort` y `group_by` y llama a `_includes/tarjeta-curso.html` una vez por curso. Cinco: la tarjeta toma una de tres formas según el `estado` (`disponible`, `en-preparacion`, `proximamente`). Debajo, los contadores («N cursos en total · A disponibles · B en preparación · C próximamente») salen de contar el archivo, sin cifras escritas en la figura.* ([ver el diagrama](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html#07-diagrama-5))

### Práctica (en el navegador): Abre el archivo de datos del sitio y compáralo con la portada

Vas a leer el archivo de datos real, sin instalar nada, y a comprobar que la portada sale de él.

1. Abre `https://raw.githubusercontent.com/aaramirez/aaramirez.github.io/master/_data/catalogo.yml`. Lee el aviso «No editar a mano» de la primera línea (sin copiarlo) y las primeras entradas de `categorias` y de `cursos`.
2. Con `Ctrl+F` (o `Cmd+F`), busca `estado: disponible` y anota cuántas coincidencias da el navegador. Busca después `estado: en-preparacion` y `estado: proximamente`.
3. Abre `https://aaramirez.github.io/` y lee, bajo el título «Cursos y libros», la frase «N disponibles y M en preparación o próximamente».
4. Abre `https://github.com/aaramirez/aaramirez.github.io/blob/master/_includes/tarjeta-curso.html` y busca las tres ramas de `if`.

**Qué observar:** el número de coincidencias de `estado: disponible` es el «N disponibles» de la portada, y la suma de las otras dos es el «M»: la portada cuenta el archivo, no tiene un número escrito. (Si se publican cursos entre una lectura y otra, los números cambian, pero siguen coincidiendo entre sí.) También verás que el archivo trae la advertencia de no editarlo a mano, y que la tarjeta tiene tres formas según el `estado`.

> **Un caso real.** Un sitio con más de cien tarjetas de cursos se mantiene editando un archivo que escribe un programa: ni el include de la tarjeta ni la portada que recorre la lista tienen un solo curso escrito a mano. Lo que crece es el archivo de datos, y lo que protege al sitio es lo que protege a cualquier dato generado: un aviso de «no editar a mano» y nombres de campos que el programa y las plantillas respetan.

## Lo que te llevas

**Una fuente de datos única; las páginas se generan de ella.** Lo que se repite en varios lugares (el menú, los enlaces a redes, la lista de proyectos) vive en `_data/` como YAML, JSON o CSV y se lee como `site.data.nombre`. Un recorrido con un include convierte las filas en tarjetas, y agregar un proyecto es una entrada nueva en el archivo. Lo que necesita su propia página, sin fecha de publicación (un taller), es una colección: se declara en `_config.yml` con `output: true`, vive en una carpeta con guion bajo y se muestra con un layout. `defaults` pone el layout por tipo para no repetirlo en cada archivo. Y cuando los datos los escribe un programa, el archivo lleva el aviso «no editar a mano» y un contrato de campos que se vigila. En el capítulo siguiente, la apariencia: Sass, recursos estáticos y temas.

## Pruébate

### Pruébate

- **Tienes un archivo `_data/redes.yml`. ¿Cómo lo lees en Liquid?**
  Respuesta: Como `site.data.redes`: el nombre del archivo sin la extensión. Si estuviera en `_data/rocio/redes.yml`, sería `site.data.rocio.redes`.
- **Un archivo YAML da un error en una línea que parece correcta. ¿Dónde mirar?**
  Respuesta: En las líneas de arriba: comillas sin cerrar, una indentación de más o un tabulador. YAML marca dónde dejó de poder leer, no siempre dónde está el error.
- **¿Qué diferencia hay entre un archivo de datos y una colección?**
  Respuesta: Un archivo de datos tiene filas cortas, no genera páginas y se lee como `site.data.nombre`. Una colección tiene un documento por archivo, con su ficha y su texto, y con `output: true` genera una página por cada uno.
- **El taller de Rocío usa `fecha:` y no `date:`. ¿Por qué?**
  Respuesta: Porque `date` es un campo que Jekyll entiende, y un documento con `date` futuro no se publica; los talleres son del futuro, así que usan un nombre propio.
- **¿Qué hace `defaults` con `type: posts` y `values: layout: articulo`?**
  Respuesta: Agrega `layout: articulo` al front matter de todos los artículos que no digan otra cosa. El front matter del archivo gana sobre el default.
- **Un programa escribe `_data/catalogo.yml` cada noche. ¿Qué dos protecciones ayudan?**
  Respuesta: Un aviso en la primera línea («no editar a mano») para que nadie cambie lo que el programa va a pisar, y un contrato de campos con una revisión automática, porque un campo renombrado deja huecos sin dar error.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **normalización** de datos y qué diferencia hay entre repetir el nombre de un autor en cada artículo y guardarlo una vez en un archivo?
   Pista: busca «normalización de bases de datos» y «DRY don't repeat yourself».
2. ¿Qué diferencias hay entre YAML, JSON y CSV, y cuándo conviene cada uno?
   Pista: busca «YAML vs JSON vs CSV».
3. ¿Por qué una fecha escrita sin comillas en YAML, como `2027-02-06`, se lee como fecha y no como texto, y cuándo importa esa diferencia?
   Pista: busca «YAML timestamp» y «YAML quoted string».
4. ¿Qué es un **CMS sin cabeza** (*headless CMS*) y cómo se parece a mantener datos en un archivo del repositorio?
   Pista: busca «headless CMS static site».
5. ¿Qué es una **API web** (*Application Programming Interface*, interfaz de programación) y cómo podría una página estática, ya abierta en el navegador, pedirle datos con JavaScript?
   Pista: busca «fetch API MDN».
6. ¿Qué es un **contrato** entre un productor de datos y quien los consume, y cómo se comprueba automáticamente?
   Pista: busca «schema validation JSON Schema».

## Para saber más

### Para saber más

- [Data files](https://jekyllrb.com/docs/datafiles/) · la carpeta _data, los formatos y las subcarpetas, en inglés
- [Collections](https://jekyllrb.com/docs/collections/) · cómo declarar y usar colecciones, con output, permalink y sort_by, en inglés
- [Front matter defaults](https://jekyllrb.com/docs/configuration/front-matter-defaults/) · la clave defaults y su precedencia, en inglés
- [Liquid: filtros de Jekyll](https://jekyllrb.com/docs/liquid/filters/) · where, where_exp, sort, group_by y demás, en inglés
- [Sitio de este curso, catalogo.yml](https://github.com/aaramirez/aaramirez.github.io/blob/master/_data/catalogo.yml) · el archivo de datos del caso real
