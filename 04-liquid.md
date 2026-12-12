---
titulo: "Liquid: objetos, etiquetas y filtros"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/jekyll/04-liquid.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Liquid: objetos, etiquetas y filtros

*Hasta ahora el menú, el año del pie y el título de cada página están escritos a mano. Liquid, el lenguaje de plantillas de Jekyll, los convierte en piezas que se calculan: objetos que traen datos, etiquetas que deciden y repiten, filtros que transforman y una forma de controlar los espacios que deja en el HTML. Aprendes cada parte con el portafolio de Rocío, pruebas un subconjunto de Liquid en el navegador y encadenas filtros sobre sus proyectos. También ves lo que Liquid no puede hacer, a propósito.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/04-liquid.html.

Cuando abriste `_layouts/base.html` en el capítulo 3 viste unas dobles llaves: `{{ page.title }}`, `{{ content }}`. Eso es **Liquid** (*lenguaje de plantillas*), creado por Shopify para que los usuarios de una tienda pudieran editar sus páginas sin poder romper el servidor. Es un lenguaje **pequeño y seguro a propósito**: no escribe archivos, no abre conexiones, no ejecuta código del sistema. Por eso GitHub Pages permite usarlo en los sitios de cualquiera.

Todo Liquid tiene tres tipos de pieza, y cada una tiene su marca:

| Pieza | Se escribe | Para qué |
|---|---|---|
| **Objeto** (*object*) | `{{ page.title }}` | Poner un dato en la página |
| **Etiqueta** (*tag*) | `{% if … %}` | Decidir, repetir, guardar: la lógica |
| **Filtro** (*filter*) | una barra vertical y su nombre, dentro de un objeto | Transformar un dato antes de ponerlo |

Por ejemplo, este objeto pone «HOLA» en la página: el filtro `upcase` pasa a mayúsculas el texto que recibe.

```
{{ "hola" | upcase }}
```

El código de este capítulo está en `cap04_liquid/`: el mismo sitio del capítulo 3, con Liquid en `base.html` y la lista de proyectos en `proyectos.html`. Para verlo, ejecuta `git diff --no-index ../cap03_estructura .` desde esa carpeta: muestra solo lo que cambió (funciona igual en Windows, macOS y Linux, porque usa Git; conviene correrlo **antes** de construir, para que la carpeta `_site` no aparezca en la comparación). Y recuerda la regla del capítulo anterior: Liquid solo se evalúa en archivos **con front matter** (*materia frontal*: la ficha de la página, escrita en YAML, el formato de texto de líneas `clave: valor`) y en los layouts.

## Objetos: `{{ page.title }}`, `site` y `content`

Un objeto, con dobles llaves, es un hueco que Jekyll llena con un dato. Jekyll te da tres grupos de objetos listos:

- **`site`**: lo del sitio entero. Salen de `_config.yml` (`site.title`, `site.description`, `site.lang`) y de Jekyll mismo (`site.time`, la hora de la construcción; `site.pages`; `site.posts`; `site.data`).
- **`page`**: lo de la página que se está construyendo. Salen de su front matter (`page.title`, `page.proyectos`) y de Jekyll (`page.url`, la dirección de la página, como `/proyectos.html`).
- **`content`**: solo existe dentro de un layout, y es el contenido ya convertido de la página que lo usa.

Se llega a una propiedad con punto (`page.title`), a un elemento de una lista con corchetes (`page.proyectos[0]`) y se pregunta por el largo con `.size`. Dentro de un bucle aparece otro objeto, `forloop` (más adelante).

Mira cómo `base.html` de Rocío ya no repite nada:

```
<html lang="{{ site.lang }}">
…
<title>{{ page.title | default: site.title }}</title>
<meta name="description" content="{{ page.description | default: site.description }}">
```

El idioma sale del `_config.yml`. El título sale de la página y, si la página no trae uno, cae al del sitio (el `default` es un filtro; llega en la tercera sección). La página de inicio de este capítulo, `index.md`, no tiene `title` en su ficha, y por eso su `<title>` dice simplemente «Rocío Andrade».

Dos reglas que sorprenden al principio. Primera: **un nombre mal escrito no da error**. Si escribes `{{ page.titulo }}` y la página tiene `title`, Liquid pone texto vacío y sigue: no avisa. Segunda: **Liquid distingue mayúsculas**: `page.Title` no es `page.title`. Para que Jekyll te avise cuando un nombre no existe, `_config.yml` acepta:

```
liquid:
  strict_variables: true
  strict_filters: true
```

Con eso, la construcción falla en vez de callar (por ejemplo, `Liquid error (line 1): undefined variable titulo in prueba.html`). Se comprobó en esta máquina. Es útil cuando el sitio ya funciona; en uno nuevo, puede estorbar: con `strict_variables`, un nombre que la página no define es un error aunque lleve `default`, así que el `base.html` de este capítulo ya no construye (lo ves en la segunda práctica).

> **Imagínalo así.** Una plantilla de Liquid es una carta con campos de combinar correspondencia: «Estimado {{ nombre }}». Cada vez que se imprime, el programa llena los campos con los datos de cada destinatario. La carta no sabe quién la va a recibir: solo sabe dónde van los datos.

*Diagrama: **De dónde sale cada objeto.** Tres columnas. A la izquierda, las fuentes: `_config.yml` (title, description, lang), el front matter de la página (title, proyectos) y Jekyll (time, url, content). En el centro, los objetos que las plantillas ven: `site.title`, `site.lang`, `site.time`, `page.title`, `page.proyectos`, `page.url` y `content`. A la derecha, el hueco de `base.html` y su resultado: `{{ site.lang }}` → `es`; `{{ page.title }}` → «Contacto · Rocío Andrade»; `{{ content }}` → la página convertida. Flechas conectan cada fuente con su objeto y con su hueco.* ([ver el diagrama](https://aaramirez.github.io/jekyll/04-liquid.html#04-diagrama-1))

## Etiquetas: `if`, `for`, `assign` y `capture`

Una etiqueta se escribe con `{% %}`, **no pone nada en la página por sí sola**: da una orden. Las cuatro de esta sección alcanzan para casi todo.

**`if`** (*si*) pone un trozo de HTML solo si se cumple una condición. Tiene `elsif` («si no, y si») y `else` («si no»), y se cierra con `endif`. El menú de Rocío marca la página actual así:

```
<li><a href="{{ '/proyectos.html' | relative_url }}"{% if page.url == '/proyectos.html' %} aria-current="page"{% endif %}>Proyectos</a></li>
```

Si la página que se construye es la de proyectos, el enlace lleva `aria-current="page"` (una marca de accesibilidad que dice «aquí estás») y los estilos lo resaltan. Las condiciones usan `==`, `!=`, `>`, `<`, `>=`, `<=`, `contains` (contiene), `and` (y) y `or` (o). Un valor es «falso» solo si es `false` o `nil` (*nada*: el valor de un dato que no existe): ni el cero ni el texto vacío son falsos. Existe también `unless` (*a menos que*), que es un `if` al revés, y `case`, para comparar un valor con varias opciones.

**`for`** (*para cada*) repite un bloque por cada elemento de una lista: es un **bucle** (*loop*). Es el corazón de las páginas hechas con datos. Este es el bucle de `proyectos.html` (abreviado):

```
<ul class="proyectos">
  {%- assign ordenados = page.proyectos | sort: "anio" | reverse %}
  {%- for p in ordenados %}
    <li class="tarjeta">
      <h2 id="{{ p.slug }}">{{ p.titulo }}</h2>
      {%- if p.estado == "en-curso" %}
      <p class="insignia">En curso</p>
      {%- endif %}
    </li>
  {%- endfor %}
</ul>
```

Lee `for p in ordenados` como «para cada `p` en `ordenados`»: `p` es el proyecto de turno. Dentro del bucle existe `forloop`, con `forloop.index` (1, 2, 3…), `forloop.first` y `forloop.last` (verdadero en el primero y en el último) y `forloop.length`. El `for` acepta `limit:` (cuántos), `offset:` (desde cuál) y `reversed` (al revés), y un `{% else %}` que se muestra si la lista está vacía.

**`assign`** (*asignar*) guarda un valor con un nombre, para usarlo después. En el ejemplo, `ordenados` guarda la lista de proyectos ya ordenada. **`capture`** (*capturar*) guarda **un trozo de texto** hecho con varias piezas:

```
{% capture clase %}tarjeta{% if p.estado == "en-curso" %} tarjeta--nueva{% endif %}{% endcapture %}
<li class="{{ clase }}">
```

Regla práctica: `assign` para un valor que sale de una expresión o un filtro; `capture` cuando el valor se arma con etiquetas dentro.

Un último detalle: la lista de proyectos de Rocío **vive en el front matter** de `proyectos.html` (la clave `proyectos:`) en este capítulo. Para YAML es una lista de fichas, cada una con su `titulo`, `anio`, `estado`… Es una solución temporal: en el capítulo 7 pasa a un archivo de `_data/`, y la plantilla casi no cambia.

*Diagrama: **Un bucle `for`, paso a paso.** A la izquierda, la lista `page.proyectos` con tres tarjetas: «Cuentos del río» (2024), «Mercado de flores» (2025) y «El café de la esquina» (2025). Primero una flecha pasa por `assign … | sort: "anio" | reverse` y sale la lista ordenada del más reciente al más antiguo. Después, una flecha entra al `for p in ordenados`, que se dibuja como un bucle: en cada vuelta toma un proyecto (`p`), pregunta si `p.estado == "en-curso"` y escribe una tarjeta. A la derecha, las tres tarjetas HTML resultantes, en orden.* ([ver el diagrama](https://aaramirez.github.io/jekyll/04-liquid.html#04-diagrama-2))

*Diagrama: **Qué hace cada etiqueta.** Cuatro recuadros iguales en fila. `if`: una condición con dos salidas, «sí → pone el trozo», «no → lo salta». `for`: una lista que entra y un recuadro que se repite una vez por cada elemento. `assign`: una caja con una etiqueta `ordenados` y un valor adentro. `capture`: la misma caja, pero el valor es un trozo de texto armado con piezas. Debajo de cada uno, un ejemplo de una línea.* ([ver el diagrama](https://aaramirez.github.io/jekyll/04-liquid.html#04-diagrama-3))

## Filtros: fechas, texto, listas y `relative_url`

Un **filtro** transforma un valor. Se escribe después de una barra vertical, `|`, y se pueden **encadenar**: cada uno recibe el resultado del anterior, como una línea de ensamblaje. Algunos llevan **argumentos** después de dos puntos.

```
{{ page.title | default: site.title }}
{{ "Hola mundo" | upcase }}
{{ page.proyectos | sort: "anio" | reverse }}
```

Los que más usarás, agrupados:

| Para… | Filtros | Qué hacen |
|---|---|---|
| **Texto** | `upcase`, `downcase`, `capitalize`, `strip`, `replace`, `append`, `prepend`, `truncate`, `truncatewords`, `slugify` | Cambian mayúsculas, quitan espacios, reemplazan, unen o recortan texto. `slugify` convierte un título en un nombre apto para una dirección: minúsculas y guiones en lugar de espacios |
| **Fechas** | `date` | Da formato a una fecha (más abajo) |
| **Listas** | `size`, `first`, `last`, `join`, `sort`, `reverse`, `where`, `where_exp`, `map`, `group_by`, `uniq`, `slice` | Cuentan, ordenan y recortan listas. `where` filtra por el valor de un campo; `where_exp`, con una condición escrita; `uniq` quita los repetidos; `slice` toma un trozo; `map` saca un campo; `group_by` agrupa; `join` une en un texto |
| **Números** | `plus`, `minus`, `times`, `divided_by` | Suman, restan, multiplican y dividen (con enteros, el resultado también es entero) |
| **Valores que faltan** | `default` | Pone un valor de reemplazo si el dato no existe o está vacío |
| **Direcciones** | `relative_url`, `absolute_url` | `relative_url` antepone el `baseurl`; `absolute_url` antepone la `url` completa del sitio, con el dominio |
| **Seguridad** | `escape` | Cambia los signos `<` y `>` por texto inofensivo, para que el navegador no los tome por HTML |

Estos son algunos, con lo que dio Jekyll al construir una página de prueba en esta máquina (la flecha separa la plantilla del resultado):

```
{{ "abcdefghij" | truncate: 6 }}   →  abc...
{{ site.time | date: "%Y" }}   →  2026
{{ 7 | divided_by: 2 }}   →  3
{{ page.title | default: "sin título" }}   →  el título, o «sin título»
{{ "Cuentos del río 2024" | slugify }}   →  cuentos-del-río-2024
{{ page.proyectos | map: "titulo" | join: ", " }}   →  los títulos con comas
{{ "/assets/x.css" | relative_url }}   →  la ruta, con el baseurl
```

Hay tres que merecen explicación.

**`date`** da formato a una fecha con códigos de `%`: `%Y` es el año con cuatro cifras, `%m` el mes en número, `%d` el día, `%B` el nombre del mes, `%-d` el día sin cero a la izquierda. La trampa: **los nombres de mes salen en inglés**. `{{ "2025-03-09" | date: "%-d de %B de %Y" }}` da «9 de March de 2025». Para tener meses en español hay que armar una lista de nombres a mano (el sitio de este curso lo hace con un archivo de datos y una pequeña pieza reutilizable), o evitar los nombres y usar `%d/%m/%Y`.

**`relative_url`** (*URL relativa*) pega al inicio de una ruta el `baseurl` del sitio. En un sitio de usuario (`https://usuario.github.io/`) el `baseurl` es vacío y no cambia nada; en un sitio de proyecto (`https://usuario.github.io/portafolio/`) es `/portafolio` y la ruta correcta se vuelve `/portafolio/assets/…`. Si escribes la ruta sin el filtro, la página funciona en tu computador y se rompe al publicar. Por eso el `base.html` de este capítulo lo usa en cada enlace y cada imagen. Más sobre esto en el capítulo 9.

**`sort`, `where`, `map` y `group_by`** son los de las listas, los que más se encadenan: `where` filtra por una condición, `sort` ordena por una clave, `map` saca un solo campo de cada elemento, `group_by` agrupa. En la lista de Rocío, `sort: "anio" | reverse` pone primero el proyecto más reciente. Una trampa, esta vez medida en la máquina: con **empates** (dos proyectos de 2025), `sort` **no garantiza el orden entre ellos**. En una prueba con cuatro elementos, el que estaba antes en el archivo salió después. Si el orden entre empates importa, ordena por una segunda clave.

Dos reglas más de los filtros. Un filtro que **no existe** se ignora sin avisar (el valor pasa sin transformarse), salvo con `strict_filters`. Y un filtro de listas aplicado a un **texto** a veces falla de verdad: `sort` sobre un texto detuvo la construcción con un error de Ruby (`undefined method 'sort'`), mientras que `map` sobre un texto devolvió vacío sin quejarse. Lo importante: encadena filtros en el orden en que los pensarías, y revisa cada paso.

*Diagrama: **Una cadena de filtros, paso a paso.** Una línea de cinco cajas, cada una con su resultado debajo. 1. `page.proyectos`: cuatro proyectos (los tres de este capítulo y «Aves del páramo», en curso, que se agrega en el capítulo 16). 2. `| where: "estado", "publicado"`: tres (sale «Aves del páramo»). 3. `| sort: "anio"`: ordenados del más antiguo al más reciente. 4. `| map: "titulo"`: solo los títulos. 5. `| join: ", "`: un solo texto: «Cuentos del río, …». Debajo, una nota: «cada filtro recibe lo que dejó el anterior; en la lista el resultado es una lista de proyectos, y después de `map` es una lista de textos, y después de `join`, un texto».* ([ver el diagrama](https://aaramirez.github.io/jekyll/04-liquid.html#04-diagrama-4))

### Práctica (en la terminal): Construye el sitio con Liquid y compáralo con el del capítulo anterior

Vas a construir `cap04_liquid` y a comparar su `_site` con el de `cap03_estructura`. Necesitas Jekyll instalado (capítulo 2) y el código de ejemplo, que se descarga en `https://aaramirez.github.io/jekyll/portafolio.zip`. No modificas nada.

```
# Windows (PowerShell)
cd portafolio\cap04_liquid
bundle install
bundle exec jekyll build
Select-String -Path _site\proyectos.html -Pattern 'aria-current|<h2'
Select-String -Path _site\index.html -Pattern '<title>'

# macOS y Linux
cd portafolio/cap04_liquid
bundle install
bundle exec jekyll build
grep -n 'aria-current\|<h2' _site/proyectos.html
grep -n '<title>' _site/index.html
```

1. Mira el orden de los `<h2>` en `proyectos.html` y compáralo con el orden en que están los proyectos en el archivo fuente.
2. Mira en qué línea aparece `aria-current="page"` en `proyectos.html` y en `contacto.html`.
3. Mira el `<title>` de `index.html`, que no tiene `title` en su ficha.
4. Abre `_layouts/base.html` y busca el año del pie; ahora mira el pie de `_site/index.html`.

**Qué observar:** en `proyectos.html` los títulos salen del más reciente al más antiguo, no en el orden del archivo: es el efecto de `sort: "anio" | reverse`. Con los datos del ejemplo, el resultado fue «Mercado de flores», «El café de la esquina» y «Cuentos del río». Los dos de 2025 tienen el mismo año, así que su orden relativo lo decide Liquid, no tú. `aria-current="page"` aparece en el enlace de la página que abriste, en cada archivo uno distinto. El `<title>` de `index.html` dice «Rocío Andrade», que es `site.title`: el `default` entró en acción. Y el pie muestra el año de **la construcción** (`site.time`), no uno escrito a mano.

### Práctica (en la terminal): Rompe Liquid a propósito y lee los errores

Vas a provocar errores de Liquid en una **copia** del sitio, para aprender a reconocerlos. Copia `cap04_liquid` a una carpeta nueva y trabaja ahí.

1. Crea `prueba.html` con este contenido (la primera y la última línea son los `---`):

```
---
---
Hola {{ page.titulo }}
```

2. Ejecuta `bundle exec jekyll build` y abre `_site/prueba.html`. Luego cambia la línea por `{% si page.title %}x{% endsi %}` y construye otra vez. Luego por `{% if page.title %}x` (sin cerrar) y construye. Luego por `Hola {{ page.title` (sin cerrar las llaves).
3. Ahora, en una **carpeta nueva y vacía**, crea un `_config.yml` con las dos líneas `liquid:` (con `strict_variables: true` y `strict_filters: true`, sangradas como en la sección de objetos) y un `prueba.html` con la primera versión (la ficha vacía y `Hola {{ page.titulo }}`). Construye con `jekyll build`, sin `bundle exec`: esa carpeta no tiene `Gemfile`.
4. Por último, copia esas dos líneas `liquid:` al `_config.yml` de tu copia de `cap04_liquid` y construye con `bundle exec jekyll build`.

**Qué observar:** con el nombre mal escrito (`page.titulo`) no hay error: `_site/prueba.html` queda con «Hola » y nada más. Con la etiqueta inventada, Jekyll se detiene con `Liquid Exception: Liquid syntax error (line 1): Unknown tag 'si' in prueba.html`. Con el `if` sin cerrar, `'if' tag was never closed`. Con las llaves abiertas, `Variable '{{' was not properly terminated`. Todos nombran el archivo y la línea. Con `strict_variables`, el primer caso deja de ser silencioso: en la carpeta nueva falla con `undefined variable titulo in prueba.html` y no se escribe `_site`. En la copia de Rocío, en cambio, falla antes por otra razón: `undefined variable description in …/_layouts/base.html (line 7)`, porque `base.html` lee `page.description | default: …` y, con `strict_variables`, un nombre que la página no define es un error aunque lleve `default`. Un error de sintaxis detiene la construcción; un nombre mal escrito, no: por eso el segundo es el más peligroso.

## Espacios en blanco y el control con `{%-` y `-%}`

Las etiquetas no escriben nada, pero **dejan sus saltos de línea y sus sangrías**. Un `{% assign x = 1 %}` solo en su línea deja, en el HTML, una línea en blanco. Para el navegador no cambia nada (el HTML ignora los espacios de sobra), pero el código fuente de la página sale con huecos, y en unos pocos casos (texto dentro de `<pre>`, o dos enlaces seguidos) el espacio sí se nota.

La solución es el **guion**: poner `-` junto a la llave de una etiqueta o un objeto borra el espacio en blanco (espacios, tabulaciones y saltos de línea) de ese lado:

- `{%-` (guion al abrir) borra lo que hay **antes**.
- `-%}` (guion al cerrar) borra lo que hay **después**.
- `{{-` y `-}}` hacen lo mismo con los objetos.

Un caso medido en esta máquina, con la entrada a la izquierda y lo que salió a la derecha:

| Fuente | Salida |
|---|---|
| `a`, salto, `{% assign x = 1 %}`, salto, `b` | `a`, línea vacía, `b` |
| `a`, salto, `{%- assign x = 1 -%}`, salto, `b` | `ab` |

Fíjate en que el segundo junta `a` y `b`: el guion se comió **todo** el espacio de los dos lados, incluido el salto de línea. Por eso suele usarse un solo lado: en el bucle de proyectos, el `{%-` de la línea `{%- for p in ordenados %}` borra la sangría y el salto de antes de la etiqueta, y deja intacto lo de después, y así cada tarjeta empieza en su línea.

Lo habitual es usar `{%-` en las etiquetas de lógica (`for`, `if`, `assign`) que van solas en su línea, y dejar los objetos como están.

*Diagrama: **El mismo bucle con y sin guion.** Dos columnas. A la izquierda, la plantilla con `{% for p in ordenados %}` y `{% if … %}`, y debajo el HTML que produce: tarjetas separadas por líneas en blanco, con sangría irregular, que se marcan con rayas grises. A la derecha, la plantilla con `{%- for … %}` y `{%- if … %}` y el HTML que produce: tarjetas una tras otra, sin líneas de más. Una nota debajo: «el navegador muestra lo mismo; cambia el código fuente de la página».* ([ver el diagrama](https://aaramirez.github.io/jekyll/04-liquid.html#04-diagrama-5))

## Lo que Liquid no puede hacer, a propósito

Liquid es un lenguaje **limitado a propósito**. No tiene variables que cambien dentro de funciones, ni definiciones de funciones, ni acceso a archivos, a la red o a una base de datos. Es una plantilla: recibe datos, decide qué mostrar y escribe texto. Tres consecuencias prácticas:

1. **No puede leer datos de afuera.** Todo lo que usas viene de `_config.yml`, del front matter, de `_data/`, de los artículos y de lo que Jekyll sabe. Si un dato vive en una API (*Application Programming Interface*: la puerta por la que un servicio entrega datos a otros programas) o en otra carpeta del computador, hay que traerlo antes (con un script, o un complemento) y dejarlo en `_data/`.
2. **No es un lenguaje de programación completo.** Sirve para decidir y repetir, pero no para cálculos complejos, expresiones regulares, ni para comparar más de una cosa con precedencia clara (los `and` y `or` se evalúan sin paréntesis). Lo que se complica en una plantilla se hace mejor **antes**: en los datos o en un complemento propio en `_plugins/` (solo funciona si publicas con GitHub Actions, capítulo 9).
3. **No ejecuta lo que le llega.** Si en un campo de datos hay un texto con `{{ … }}` adentro, Liquid lo imprime tal cual, no lo evalúa. En la documentación de Liquid se describe como un lenguaje «no evaluador» y seguro: una plantilla escrita por un usuario no puede ejecutar código en el servidor. Esa es la razón de ser del diseño.

Una señal de que algo está mal: cuando una plantilla empieza a tener bucles dentro de bucles, muchos `assign` y condiciones de cuatro `and`, es hora de pasar la lógica a los datos. La plantilla debe ser aburrida.

> **En la práctica.** Un equipo de comunicaciones mantiene un sitio de noticias con Jekyll. La parte nueva que le piden cada mes es «los tres artículos más recientes de cada tema en la portada». Lo resuelven con Liquid: un `for` sobre los temas, un `where` y un `limit: 3` sobre los artículos de cada uno, y una tarjeta. No hay base de datos ni servidor: cada vez que se publica un artículo, se reconstruye el sitio y la portada cambia sola. Cuando alguien propone mostrar «los más leídos», el equipo se detiene: eso es un dato que solo existe en un servidor de analítica, y Liquid no puede ir a buscarlo. La solución es un script que lo trae cada noche a un archivo de `_data/`, y la plantilla lo lee como cualquier otro dato.

> **Laboratorio interactivo: Patio de Liquid: escribe una plantilla y mira qué sale**
>
> Escribe o edita una plantilla de Liquid y mira el resultado al instante, con los datos del sitio de Rocío (`site`, `page` y sus proyectos: los tres de este capítulo y el cuarto, «Aves del páramo», que se agrega en el capítulo 16). El patio implementa un **subconjunto** de Liquid en JavaScript: objetos, `if`, `for`, `assign`, `capture` y los filtros más usados. No es Jekyll y no es completo: lo que aquí funciona, funciona en Jekyll; lo que no está aquí, puede funcionar en Jekyll.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/04-liquid.html#04-lab-1

> **Laboratorio interactivo: Encadena filtros: arma una consulta sobre los proyectos y mira el resultado de cada paso**
>
> Parte de los cuatro proyectos de Rocío (los tres de este capítulo y el cuarto, «Aves del páramo», del capítulo 16, que se suma para que `where` y `estado` tengan efecto) y agrega filtros uno a uno: `where`, `sort`, `reverse`, `map`, `group_by`, `join`, `size`. Después de cada paso ves en qué se convirtió la lista (proyectos, textos, un número) y el código Liquid que escribirías.
>
> Los datos son los cuatro proyectos de Rocío, como los tendría `page.proyectos` en `proyectos.html`. El sitio de este capítulo trae tres: el cuarto, «Aves del páramo» (en curso), es el que se agrega en el capítulo 16, y está aquí para que `where` y `estado` tengan efecto. Agrega filtros con el formulario; cada tarjeta muestra lo que queda después de ese paso. Es un subconjunto de Liquid hecho en JavaScript: `where`, `sort`, `reverse`, `map`, `group_by`, `uniq`, `first`, `last`, `join`, `size` y `slice`.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/04-liquid.html#04-lab-2

## Lo que te llevas

**La plantilla decide cómo se ve; los datos, qué se muestra.** Liquid tiene tres piezas: **objetos** (`{{ page.title }}`) que ponen datos, **etiquetas** (`{% if %}`, `{% for %}`, `{% assign %}`, `{% capture %}`) que deciden y repiten, y **filtros** (`| sort: "anio" | reverse`) que transforman y se encadenan. Los objetos vienen de `site`, `page` y `content`. Un nombre mal escrito no da error, sino un hueco, salvo con `strict_variables`. Los filtros más útiles son `default`, `date`, `relative_url` y los de listas, y hay trampas: los meses salen en inglés y `sort` no garantiza el orden entre empates. El guion de `{%-` y `-%}` limpia los espacios. Y Liquid es limitado a propósito: lo que necesita datos de afuera o cálculos se resuelve antes de la plantilla, no dentro.

## Pruébate

### Pruébate

- **¿Cuál es la diferencia entre `{{ }}` y `{% %}`?**
  Respuesta: Las dobles llaves ponen un valor en la página (un objeto, con filtros opcionales). Las llaves con porcentaje dan una orden (decidir, repetir, guardar) y no escriben nada por sí solas.
- **Escribes `{{ page.titulo }}` pero la ficha de la página dice `title`. ¿Qué pasa?**
  Respuesta: No hay error: Liquid pone texto vacío y sigue. Con `strict_variables: true` en `_config.yml` fallaría y te avisaría.
- **¿Qué hace `{{ page.title | default: site.title }}`?**
  Respuesta: Pone el título de la página y, si la página no tiene, el título del sitio.
- **¿Por qué un sitio de proyecto necesita `relative_url` en cada enlace y cada imagen?**
  Respuesta: Porque un sitio de proyecto vive bajo una subcarpeta (`/nombre/`), y sin el `baseurl` las rutas que empiezan con `/` apuntan a la raíz del usuario y se rompen al publicar, aunque funcionen en tu computador.
- **¿Qué hace el guion en `{%- for p in ordenados %}`?**
  Respuesta: Borra el espacio en blanco (la sangría y el salto de línea) que hay antes de la etiqueta, para que el HTML resultante no tenga líneas de más.
- **Quieres mostrar «las visitas de cada proyecto» desde un servicio externo. ¿Lo puede hacer Liquid?**
  Respuesta: No: Liquid no accede a la red ni a archivos. Hay que traer el dato antes, con un script, y dejarlo en `_data/` para que la plantilla lo lea.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué otros filtros trae Jekyll además de los de Liquid (por ejemplo `markdownify`, `jsonify` o `where_exp`) y para qué sirven?
   Pista: busca «jekyll liquid filters».
2. ¿Qué hace el filtro `group_by_exp` y en qué se diferencia de `group_by`?
   Pista: busca «jekyll group_by_exp».
3. ¿Cómo se arma, con un archivo de datos en `_data/` y un `include`, una fecha larga en español como «9 de marzo de 2025»?
   Pista: busca «jekyll fecha en español _data include».
4. ¿Qué diferencia hay entre `include` e `include_relative`, y cuándo se usa cada uno?
   Pista: busca «jekyll include_relative».
5. ¿Cómo funciona la etiqueta `case` con `when` y cuándo conviene sobre varios `elsif`?
   Pista: busca «liquid case when».

## Para saber más

### Para saber más

- [Liquid en Jekyll](https://jekyllrb.com/docs/liquid/) · los objetos, etiquetas y filtros que agrega Jekyll, en inglés
- [Variables de Jekyll](https://jekyllrb.com/docs/variables/) · todo lo que contienen site, page y los demás objetos, en inglés
- [Filtros de Jekyll](https://jekyllrb.com/docs/liquid/filters/) · relative_url, where_exp, group_by_exp y otros, en inglés
- [Documentación de Liquid](https://shopify.github.io/liquid/) · el lenguaje completo, de Shopify, en inglés
- [Liquid, el repositorio](https://github.com/Shopify/liquid) · el código y la descripción de un lenguaje «seguro», en inglés
