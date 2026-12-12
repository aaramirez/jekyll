---
titulo: "Qué hace mantenible un sitio Jekyll"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 12 de 16"
url: https://aaramirez.github.io/jekyll/12-sitio-mantenible.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué hace mantenible un sitio Jekyll

*Un sitio puede construirse sin errores, pasar todas las revisiones del capítulo anterior y aun así ser difícil de cambiar. Lo que lo hace difícil no es un fallo: es que una misma cosa está escrita en cinco lugares. Este capítulo reúne las reglas que permiten agregar la página cincuenta sin tocar las otras cuarenta y nueve: una fuente para cada cosa, includes pequeños con parámetros, nombres que se entienden, nada de presentación dentro del contenido y un puñado de señales que avisan cuando el sitio empieza a desordenarse. Termina con un detector que busca esas señales en un sitio de ejemplo hecho mal a propósito.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/12-sitio-mantenible.html.

Los capítulos anteriores construyeron el sitio de Rocío pieza por pieza y le pusieron una red de revisiones: `html-proofer`, Lighthouse CI, Dependabot. Esas revisiones cuentan cosas que **están rotas**. Este capítulo trata de algo que no se rompe pero se encarece: un sitio que funciona hoy y que cada cambio hace un poco más caro.

> **Imagínalo así.** Piensa en una cocina de restaurante con dos formas de guardar la receta del plato de la casa. En la primera, la receta está en un cuaderno que todos consultan: si el chef cambia la cantidad de sal, la cambia en un lugar y todos cocinan lo nuevo. En la segunda, cada cocinero tiene su propia copia en un papel pegado a su puesto. Mientras la cocina es pequeña, funciona. El día que el chef cambia la sal, hay que pasar por cada puesto, y alguien siempre se queda con el papel viejo. Nadie cocina mal a propósito; el problema está en la **cantidad de lugares donde vive la misma receta**.

La carpeta de este capítulo es `cap12_sitio_desordenado/`. Es especial: **no sigue la cadena de carpetas** (el capítulo 13 parte de `cap11_mantener/`, no de esta) y está hecha mal a propósito, para que el detector del final tenga qué encontrar. **Construye sin errores** y, con la `baseurl` vacía, `html-proofer` la da por buena: en esta máquina dio «HTML-Proofer finished successfully». Ahí está la lección: ninguna revisión de las anteriores ve estos problemas, porque no son errores sino decisiones que salen caras después.

## Una fuente para cada cosa: datos, estilos, menú y analítica

La regla central es una sola: **cada dato, cada color y cada fragmento de página se escribe en un único lugar**, y los demás lugares lo leen. En el sitio de Rocío ya hay cinco ejemplos:

| Qué | Dónde vive (la única fuente) | Quién lo lee |
|---|---|---|
| El menú | `_data/menu.yml` | `_includes/cabecera.html`, que recorre la lista |
| Los proyectos | `_data/proyectos.yml` | el inicio y el catálogo, por `tarjeta-proyecto.html` |
| Colores y tipografía | `_sass/_variables.scss` | todos los parciales de Sass |
| La analítica | `_includes/analitica-head.html` y `analitica-body.html` | el layout `base.html`, y por él todas las páginas |
| El pie y el año | `_includes/pie.html` | el layout `base.html` |

**Sass** (*Syntactically Awesome Style Sheets*) es el lenguaje de estilos que Jekyll convierte en **CSS** (*Cascading Style Sheets*, «hojas de estilo en cascada»: el lenguaje que dice cómo se ve una página). Un **parcial** (*partial*) es un archivo de Sass cuyo nombre empieza con guion bajo, como `_variables.scss`: no genera un CSS propio, sino que otro archivo lo importa.

*Diagrama: Una fuente para cada cosa: lo que quieres cambiar, el único lugar donde se escribe y dónde aparece.* ([ver el diagrama](https://aaramirez.github.io/jekyll/12-sitio-mantenible.html#12-diagrama-1))

La prueba de si una cosa tiene **una sola fuente** es una pregunta: *si mañana cambia, ¿en cuántos archivos tengo que tocarla?* Si la respuesta es uno, está bien. Si es «los que la copiaron», hay un problema esperando su día.

Mira el menú. En `cap11_mantener/`, `_data/menu.yml` es este archivo, de cinco entradas:

```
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

Y la cabecera lo recorre con un bucle de Liquid (el capítulo 4) y marca la página actual con `aria-current` (un atributo de accesibilidad que le dice a un lector de pantalla cuál es la página en la que estás). Para agregar un enlace hay que escribir **dos líneas en un archivo**. En `cap12_sitio_desordenado/`, en cambio, el menú está escrito a mano dentro de `index.html`, `proyectos.html` y `contacto.html`: tres copias. Y ya se desincronizaron: el menú de `contacto.html` tiene cuatro enlaces y los de las otras dos páginas tienen cinco. A `contacto.html` le falta «Talleres». Nadie lo decidió; pasó porque alguien agregó el enlace en dos de los tres lugares.

Lo mismo vale para los **datos**. En `cap11_mantener/`, los tres proyectos viven en `_data/proyectos.yml` y se pintan con un include. En `cap12_sitio_desordenado/`, el inicio y el catálogo tienen cada uno su lista de tarjetas escrita en HTML: **seis tarjetas a mano para tres proyectos**. Si cambia el título de uno, hay que tocar dos archivos y acordarse.

Y vale para la **analítica**, que ya viste en el capítulo 10: el código de la etiqueta vive en dos includes que llama el layout `base`, y así llega a todas las páginas sin que ninguna lo escriba. Una página que no pasa por el layout (el caso de `contacto.html` en `cap12_sitio_desordenado/`) **queda sin medir**, y nada avisa. Medido: la construcción de producción de esa carpeta pone el script `gtm.js` en doce de sus trece archivos HTML; el que no lo tiene es `contacto/index.html`.

Una fuente por cosa tiene un costo pequeño: obliga a decidir dónde vive cada cosa antes de escribirla. A cambio, un cambio llega a todas partes.

## Includes pequeños con parámetros, layouts pocos

Cuando una pieza se repite, Jekyll da dos herramientas: el **layout** (la estructura de una página entera) y el **include** (un fragmento que se pega donde se llama). El capítulo 5 las presentó. Aquí van las reglas para que no se desborden.

**Pocos layouts.** `cap11_mantener/` tiene cuatro: `base` (el esqueleto de todas las páginas), `pagina` (que hereda de `base` y envuelve el contenido en un `<article>`), `articulo` (para el blog, con fecha y etiquetas) y `taller` (con los datos de un taller). Tres de los cuatro **heredan de `base`** con una línea (`layout: base`). Un layout nuevo se justifica cuando cambia la **estructura** de la página: no cuando cambia un color o el tamaño de algo, que se resuelve en los estilos. Si tienes ocho layouts que se diferencian en tres líneas, tienes uno solo con parámetros.

**Includes pequeños, con nombre de lo que son.** `cabecera.html`, `pie.html`, `aviso-cookies.html`, `tarjeta-proyecto.html`. Cada uno hace una cosa. Un include que hace tres cosas termina con condicionales para decidir cuál de las tres hacer, y esa es la señal para partirlo.

**Con parámetros.** Un include puede recibir valores al llamarlo. La tarjeta de un proyecto es el ejemplo del sitio:

```
{% include tarjeta-proyecto.html proyecto=p %}
```

Dentro del include, el parámetro se lee como `include.proyecto`:

```
{%- assign p = include.proyecto -%}
<li class="tarjeta">
  <article>
    <img src="{{ '/assets/img/' | append: p.imagen | relative_url }}" ... alt="{{ p.alt }}">
    <h2 id="{{ p.slug }}">{{ p.titulo }}</h2>
    ...
```

El include no sabe de dónde viene el proyecto (podría ser de `site.data.proyectos`, de una colección o de una lista filtrada), solo que recibe uno. Es la diferencia entre una pieza que se puede reutilizar y una pieza pegada a un solo sitio. Hoy lo llaman el catálogo y el inicio; mañana, una página de «proyectos relacionados» lo llamará igual.

*Diagrama: Pocos layouts que heredan de base, e includes pequeños; la tarjeta recibe un proyecto como parámetro.* ([ver el diagrama](https://aaramirez.github.io/jekyll/12-sitio-mantenible.html#12-diagrama-2))

Una advertencia sobre el otro extremo. Partir todo en includes también se paga: para entender una página hay que abrir seis archivos. Una buena medida es **repetición real**: parte una pieza en un include cuando la necesites por segunda vez, no antes.

## Convenciones de nombres de archivos y carpetas

Un sitio crece por quien lo toca. Si cada persona elige nombres a su modo, a los seis meses nadie sabe dónde mirar. Las convenciones son pocas y vale la pena escribirlas (el capítulo 13 explica cómo dejarlas por escrito en el repositorio). Estas son las del sitio de Rocío:

- **Minúsculas, guiones y sin espacios ni tildes.** `como-ilustre-cuentos-del-rio.md`, no `Cómo ilustré Cuentos del río.md`. Los nombres de archivo acaban en direcciones web, y las direcciones con espacios y tildes se vuelven `%20` y `%C3%B3`.
- **Las carpetas de Jekyll tienen nombre fijo** y empiezan con guion bajo: `_data`, `_includes`, `_layouts`, `_posts`, `_sass`, `_drafts`. Jekyll no las copia a `_site/`; son el material, no el resultado. Las colecciones propias siguen la misma regla: `_talleres/`.
- **Los artículos empiezan por la fecha**: `2025-03-14-como-ilustre-cuentos-del-rio.md`. Jekyll exige ese formato en `_posts/` y de él saca la fecha y la dirección.
- **Los parciales de Sass empiezan con guion bajo**: `_variables.scss`, `_tarjetas.scss`. Es la forma de decirle a Sass que son piezas y no archivos que generen un CSS propio.
- **Los includes se nombran por lo que son**: `cabecera.html`, `tarjeta-proyecto.html`; los pares con prefijo común (`analitica-head.html` y `analitica-body.html`) quedan juntos al ordenar por nombre.
- **Las imágenes llevan el ancho al final**: `cuentos-del-rio-600.webp` (**WebP**, un formato de imagen comprimido, más liviano que JPG), `rocio-400.jpg`. Así se sabe sin abrirlas cuál es cuál.
- **Las páginas sueltas viven en la raíz** (`index.md`, `proyectos.html`, `contacto.md`) y los grupos en su carpeta (`blog/index.html`).

*Diagrama: El árbol del sitio con una convención para cada carpeta y la regla general: minúsculas, guiones y nombres que dicen qué es.* ([ver el diagrama](https://aaramirez.github.io/jekyll/12-sitio-mantenible.html#12-diagrama-3))

Una convención no vale por ser la correcta, sino por ser **la misma en todas partes**. Si en tu sitio las imágenes llevan el ancho al principio, está bien, mientras todas lo lleven.

## Nada de HTML de presentación dentro del contenido

El contenido de una página es lo que dice: un título, un párrafo, una imagen. La **presentación** es cómo se ve: el color, el tamaño, el ancho. Mezclarlas es la forma más común de desordenar un sitio, y suele empezar con una buena intención: «solo este título, un poco más grande».

Mira la cabecera de `contacto.html` en `cap12_sitio_desordenado/`:

```
<header class="cabecera" style="padding-block: 1.5rem">
...
<h1 style="margin-bottom: 2rem">Contacto</h1>
```

Dos atributos `style`. Cada uno decide **cómo se ve** algo y lo hace en el lugar equivocado. Si mañana Rocío decide que todos los títulos tienen otro margen, ese `style` seguirá con el viejo, porque el archivo de estilos no lo alcanza. Medido con una búsqueda de `style="` en las tres páginas: 6 líneas en `index.html`, 5 en `proyectos.html` y 2 en `contacto.html`, 13 en total. En `cap11_mantener/` hay cero.

La regla es simple:

- **En las páginas, solo contenido** (Markdown, o HTML con significado: `<h1>`, `<p>`, `<ul>`, `<figure>`).
- **Cómo se ve, en los estilos.** Una clase (`class="boton"`) en el HTML, y su definición en `_sass/`. Los valores que se repiten (el color de acento, el espacio) viven en variables, para que un cambio de diseño sea **un cambio en un lugar**.
- **El HTML del contenido describe qué es**, no cómo se ve: `<h2>`, no `<div style="font-size:2rem">`; `<ul>`, no un párrafo con guiones. Eso también es accesibilidad (el capítulo de [«Páginas web» sobre accesibilidad del marcado](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html) lo explica).

*Diagrama: Contenido mezclado con presentación, y el mismo contenido separado, con el estilo en una clase de Sass.* ([ver el diagrama](https://aaramirez.github.io/jekyll/12-sitio-mantenible.html#12-diagrama-4))

Hay una segunda mezcla, menos visible: las **rutas escritas a mano**. En `cap12_sitio_desordenado/`, los enlaces y las imágenes se escriben como `href="/proyectos/"` y `src="/assets/img/rocio-400.jpg"`, sin pasar por `relative_url`. Funcionan mientras el sitio vive en la raíz del dominio. En el capítulo 9 viste lo que pasa cuando la `baseurl` deja de ser vacía (un sitio de proyecto): todas esas rutas dan 404. En `cap11_mantener/`, todas pasan por `relative_url` y un cambio de `baseurl` en `_config.yml` basta. Contadas con la búsqueda `(href|src)="/`: 12 líneas en `index.html`, 11 en `proyectos.html` y 8 en `contacto.html`, 31 en total, y **ninguna** llamada a `relative_url` en las tres.

## Señales de un sitio que se desordena: duplicados, estilos en línea y rutas fijas

Un sitio no se desordena de golpe. Se desordena una página a la vez, y cada atajo, por separado, es razonable. Por eso conviene tener una lista de **olores** (en programación, *code smells*): señales que no son errores pero avisan que algo va mal. Los del sitio de ejemplo son siete:

1. **Menú copiado.** La lista de enlaces escrita en varias páginas, y desincronizada (`contacto.html` no tiene «Talleres»).
2. **Tarjetas a mano.** Los proyectos escritos en HTML, repetidos en el inicio y el catálogo, en lugar de salir de `_data/proyectos.yml`.
3. **Estilos en línea.** Atributos `style="…"` en el HTML (13 en total).
4. **Rutas fijas.** `href="/…"` y `src="/…"` sin `relative_url` (31 en total).
5. **Páginas con su propio `<html>` y `<head>`.** Las tres repiten el esqueleto de `base.html` en lugar de heredar de él con `layout: pagina`: 76, 70 y 37 líneas, y cada una carga a mano su `<head>`.
6. **Una página sin la analítica.** Consecuencia directa del anterior: `contacto.html` no llama a `analitica-head.html`, y ese es el único archivo sin medir.
7. **El año escrito a mano.** Un «© 2026» en el pie de las tres páginas. Este no está entre los más graves, pero el próximo enero habrá que cambiarlo en cada una; en `cap11_mantener/`, `pie.html` lo calcula con `site.time`.

Los olores no son errores y, por eso mismo, **ningún detector es una autoridad**. Un `style` puede ser la solución correcta (un ancho que solo se usa una vez en una página de aterrizaje); un menú copiado puede ser deliberado. El detector avisa, y tú decides. Lo que sí es cierto es la pregunta que está debajo de todos: **cuánto cuesta cambiar esto cuando llegue el momento**. Medido sobre las dos carpetas:

| Cambio | `cap11_mantener` (ordenado) | `cap12_sitio_desordenado` |
|---|---|---|
| Agregar un proyecto | 1 archivo, 8 líneas | 2 archivos, 10 líneas en cada uno |
| Agregar un enlace al menú | 1 archivo, 2 líneas | 3 archivos, 1 línea en cada uno |
| Cambiar el color de acento | 1 archivo (`_variables.scss`) | 1 archivo, más los `style` que lo repitan |
| Medir una página nueva | nada: viene en el layout | acordarse de pegar el include |

*Diagrama: El costo de agregar un proyecto y un enlace de menú en el sitio ordenado y en el desordenado, medido.* ([ver el diagrama](https://aaramirez.github.io/jekyll/12-sitio-mantenible.html#12-diagrama-5))

Con tres páginas, la diferencia es pequeña. Con cincuenta, cada olor se paga cincuenta veces. Y lo más traicionero: **nada falla**. Un enlace de menú que falta no rompe la construcción ni da un 404; solo deja una página sin su acceso. Por eso estas señales hay que buscarlas, y por eso el detector de la práctica las muestra con colores.

> **Laboratorio interactivo: Detector de olores: carga un sitio de ejemplo y marca los duplicados, los estilos en línea y las rutas fijas**
>
> Elige el sitio, el desordenado (`cap12_sitio_desordenado`) o el ordenado (`cap11_mantener`), y un archivo. El detector marca con un color cada línea que cumple una señal: estilos en línea, rutas fijas, menú copiado, tarjetas a mano, HTML propio, analítica ausente y año fijo. Enciende y apaga cada detector, compara los conteos con los de este capítulo y mira cuánto cuesta cambiar cada sitio. Un detector así encuentra señales, no decide: revisa cada hallazgo antes de actuar.
>
> Hecho con expresiones regulares sobre los archivos reales de `cap12_sitio_desordenado` y, a modo de contraste, de `cap11_mantener` (de este último se muestran las primeras líneas de los archivos largos). Las cifras de «el costo de cambiar» se midieron con `git diff --stat` sobre esas carpetas.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/12-sitio-mantenible.html#12-lab-1

> **En la práctica.** El sitio principal de esta biblioteca de cursos aplica las mismas reglas. La lista de cursos que muestra la portada no está escrita a mano en la página: es un archivo de datos que recorre una plantilla de tarjeta, así que agregar un curso nuevo es agregar una entrada, no editar la portada. El código del gestor de etiquetas vive en dos includes (uno para el `<head>` y otro para el `<body>`) y no en cada página, de modo que ninguna se queda sin medir. Cada curso, además, es un repositorio aparte con su propio sitio: una forma de decir «una fuente por cosa» a escala de proyecto.

### Práctica (en la terminal): Cuenta los olores con una búsqueda y corrige uno

Vas a contar con comandos los mismos olores que marca el detector y a arreglar el de `contacto.html`. Trabaja en una copia.

```
# Windows (PowerShell)
Copy-Item -Recurse cap12_sitio_desordenado prueba-orden
cd prueba-orden
Select-String -Path index.html,proyectos.html,contacto.html -Pattern 'style="' | Group-Object Filename | Select-Object Name,Count
Select-String -Path index.html,proyectos.html,contacto.html -Pattern '(href|src)="/' | Group-Object Filename | Select-Object Name,Count

# macOS y Linux
cp -r cap12_sitio_desordenado prueba-orden
cd prueba-orden
grep -c 'style="' index.html proyectos.html contacto.html
grep -cE '(href|src)="/' index.html proyectos.html contacto.html
```

1. Anota cuántos estilos en línea hay en cada página (la primera búsqueda) y cuántas rutas fijas (la segunda, con el patrón `(href|src)="/`). Las dos salen por archivo, en las dos pestañas.
2. Abre `contacto.html` y reemplaza **todo su contenido** por el siguiente, que usa el layout `pagina` en lugar de su propio `<html>` (el `permalink` es la dirección que tendrá la página):

```
---
layout: pagina
title: Contacto
permalink: /contacto/
description: Cuéntame tu proyecto y te respondo en dos días hábiles.
---
<h1>Contacto</h1>
<p>Cuéntame tu proyecto y te respondo en dos días hábiles.</p>
<p><a class="boton" href="{{ '/proyectos/' | relative_url }}">Ver proyectos</a> o escríbeme a <a href="mailto:rocio@rocioandrade.example">rocio@rocioandrade.example</a>.</p>
```

3. Repite las dos búsquedas. Luego construye con `JEKYLL_ENV=production` y busca `Talleres` y `gtm.js` en `_site/contacto/index.html`. En PowerShell, la variable se pone con `$env:JEKYLL_ENV = "production"`; en macOS y Linux, con `JEKYLL_ENV=production` delante del comando `bundle exec jekyll build`.

**Qué observar:** en esta máquina, antes del cambio la primera búsqueda dio 6, 5 y 2 líneas (13 en total) y la segunda 12, 11 y 8 (31). Después, `contacto.html` quedó en 0 en las dos; en total, 11 estilos y 23 rutas fijas, todas en las otras dos páginas. En `_site/contacto/index.html` aparecieron «Talleres» (el menú ahora sale de `_data/menu.yml`) y el script `gtm.js` de la analítica (antes faltaba). Una sola página arreglada dejó de tener tres olores a la vez, porque tenían la misma causa: no usaba el layout. Borra `prueba-orden` al terminar.

### Práctica (en la terminal): Compara el costo de agregar un proyecto en las dos carpetas

Vas a agregar el mismo proyecto en el sitio ordenado y en el desordenado, y a contar los archivos y las líneas que tocas. Trabaja en copias.

```
# Windows (PowerShell)
Copy-Item -Recurse cap11_mantener prueba-11
Copy-Item -Recurse cap12_sitio_desordenado prueba-12

# macOS y Linux
cp -r cap11_mantener prueba-11
cp -r cap12_sitio_desordenado prueba-12
```

1. En `prueba-11/_data/proyectos.yml`, agrega al final una entrada nueva con los mismos campos que las demás (`titulo`, `slug`, `tipo`, `anio`, `estado`, `imagen`, `alt` y `resumen`). Para la imagen usa una que ya existe: `imagen: cuentos-del-rio-600.webp`. Construye y mira `/proyectos/` y la portada.
2. En `prueba-12`, agrega el mismo proyecto, con la misma imagen (`/assets/img/cuentos-del-rio-600.webp`). Tendrás que copiar una tarjeta completa de HTML en `index.html` **y** en `proyectos.html`, dentro de su `<ul>`.
3. Si usas Git, entra en cada carpeta, haz `git init`, un commit inicial y, después del cambio, `git diff --stat`. Si no, cuenta tú los archivos y las líneas.
4. Ahora agrega un enlace «Aves» al menú en cada carpeta, apuntando a una página que existe, para que no quede roto: en `prueba-11`, una entrada nueva en `_data/menu.yml` con `titulo: Aves` y `url: /proyectos/`; en `prueba-12`, en cada una de las tres páginas, una copia de la línea de un enlace del menú con el texto «Aves» y `href="/proyectos/"`.

**Qué observar:** en esta máquina, el proyecto nuevo costó un archivo y 8 líneas en `prueba-11` y dos archivos con 10 líneas en cada uno en `prueba-12`; el enlace de menú, un archivo y 2 líneas contra tres archivos y una línea en cada uno. En `prueba-11` el cambio llegó solo a la portada y al catálogo; en `prueba-12` tuviste que acordarte de dos lugares, y el tercero (el menú de `contacto.html`) ya estaba desincronizado. Borra las dos copias al terminar.

## Lo que te llevas

**Que agregar contenido no debería obligar a tocar plantillas.** Un sitio es mantenible cuando cada cosa vive en un solo lugar y los demás la leen: el menú en `_data/menu.yml`, los proyectos en `_data/proyectos.yml`, el diseño en `_sass/_variables.scss`, la analítica en el layout. Los layouts son pocos y heredan de `base`; los includes son pequeños, con nombre de lo que son y con parámetros (`tarjeta-proyecto.html` recibe un `proyecto`). Los nombres siguen una convención (minúsculas, guiones, fecha primero en los artículos, ancho al final en las imágenes) que es útil por ser la misma en todas partes. Y el contenido no lleva presentación: nada de `style="…"` ni de rutas fijas sin `relative_url`. Los olores no son errores, y por eso ni la construcción ni `html-proofer` los ven: en `cap12_sitio_desordenado` hay 13 estilos en línea, 31 rutas fijas, un menú copiado y desincronizado y una página sin medir, y todo se construye en verde. La diferencia se mide en lo que cuesta el próximo cambio: un archivo contra varios. En el capítulo siguiente, esas reglas se escriben en un archivo para que un asistente de IA las siga.

## Pruébate

### Pruébate

- **¿Qué significa que algo tenga «una sola fuente» y cómo se comprueba?**
  Respuesta: Que se escribe en un único lugar y los demás lo leen. Se comprueba preguntando: si cambia mañana, ¿en cuántos archivos tengo que tocarlo? La respuesta buena es uno.
- **¿Por qué `html-proofer` no detecta un menú desincronizado entre páginas?**
  Respuesta: Porque cada enlace que hay en el menú funciona; lo que falla es un enlace que **no está**, y un enlace ausente no es un enlace roto. El detector de enlaces solo revisa lo que existe.
- **¿Qué gana un include con parámetros frente a un fragmento copiado en cada página?**
  Respuesta: Una sola definición de la pieza (la tarjeta de proyecto), que se puede llamar desde cualquier página con un proyecto distinto, sin saber de dónde viene el dato.
- **¿Cuándo se justifica un layout nuevo?**
  Respuesta: Cuando cambia la estructura de la página (por ejemplo, un artículo con fecha y etiquetas), no cuando cambia un color o un tamaño, que se resuelven en los estilos.
- **Una página escribe `<img src="/assets/img/rocio.jpg">` en vez de usar `relative_url`. ¿Cuándo se rompe y por qué?**
  Respuesta: Cuando la `baseurl` del sitio deja de ser vacía (por ejemplo, en un sitio de proyecto en `/portafolio`): la ruta pide `/assets/…` en la raíz del dominio y ahí no está.
- **¿Por qué se llaman «olores» y no «errores»?**
  Respuesta: Porque no hacen fallar nada: son señales de que algo se va a encarecer. Un detector las encuentra, pero la decisión de si son un problema es de quien conoce el sitio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el principio **DRY** (*Don't Repeat Yourself*, «no te repitas») y cuándo repetir un poco es mejor que abstraer?
   Pista: busca «DRY principle» y «rule of three».
2. ¿Quién popularizó el término **«olor de código»** (*code smell*), en qué libro apareció y qué otros olores clásicos describe?
   Pista: busca «code smell Martin Fowler Refactoring».
3. ¿Qué es la **especificidad** de CSS y por qué un `style` en línea gana contra casi cualquier regla de un archivo de estilos?
   Pista: busca «CSS specificity MDN».
4. ¿Qué diferencia hay entre una **colección** de Jekyll y un archivo de datos, y cuándo conviene cada una?
   Pista: busca «Jekyll collections vs data files».
5. ¿Qué es la **deuda técnica** (*technical debt*) y cómo se parece a un sitio que se desordena?
   Pista: busca «technical debt Ward Cunningham».
6. ¿Qué hace un **linter** y qué reglas tendría uno para detectar estilos en línea en HTML?
   Pista: busca «HTMLHint rules» y «stylelint».

## Para saber más

### Para saber más

- [Jekyll: includes](https://jekyllrb.com/docs/includes/) · cómo se llaman, cómo reciben parámetros y qué hacen, en inglés
- [Jekyll: datos](https://jekyllrb.com/docs/datafiles/) · cómo funcionan los archivos de _data, en inglés
- [Jekyll: estructura de directorios](https://jekyllrb.com/docs/structure/) · el papel de cada carpeta con guion bajo, en inglés
- [Jekyll: Sass](https://jekyllrb.com/docs/assets/) · cómo Jekyll compila los parciales de _sass, en inglés
- [MDN: especificidad en CSS](https://developer.mozilla.org/es/docs/Web/CSS/Specificity) · por qué un estilo en línea gana, en español
- [Páginas web: accesibilidad del marcado](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html) · el HTML que describe qué es y no cómo se ve, en español
