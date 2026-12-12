---
titulo: "Prompts para crear: el sitio, una página, una sección"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 14 de 16"
url: https://aaramirez.github.io/jekyll/14-prompts-para-crear.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Prompts para crear: el sitio, una página, una sección

*«Hazme una página» produce una página, y casi nunca la que cabe en tu sitio. Este capítulo da cinco pedidos listos para usar (el esqueleto de un sitio nuevo, una página, una sección que sale de un archivo de datos, un componente con parámetros y una colección), todos con la misma forma: contexto, qué crear, dónde va, restricciones y cómo se comprueba. Están en la carpeta prompts del proyecto de ejemplo. Dos laboratorios simulados dejan armar un pedido pieza por pieza y comparar un pedido vago con uno completo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/14-prompts-para-crear.html.

## La anatomía de un buen pedido: contexto, resultado, restricciones y verificación

En el capítulo 13 dejaste escritas las reglas del sitio en `AGENTS.md`. Esas reglas valen para todos los pedidos. Falta lo que cambia en cada uno: qué quieres ahora, dónde y cómo vas a saber que quedó bien. Un **prompt** (*prompt*, el texto con que le pides algo a un asistente) para un sitio Jekyll tiene cinco partes, y cada una responde una pregunta distinta. El método general de pedir bien (contexto, objetivo, restricciones y criterio de terminado) está en [«Ingeniería de software», capítulo 11](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html); aquí se aplica a un sitio, con una parte más.

> **Imagínalo así.** Es como encargar una mudanza. «Muévanme las cosas» deja a los cargadores decidir todo: qué va primero, en qué cuarto, qué no se toca. Una buena orden dice: esta es la casa nueva y su plano (contexto), estas cajas van al segundo piso (qué), la cama al cuarto del fondo (dónde), la vitrina no se levanta sola y no se pinta nada (restricciones), y al final recorremos juntos cada cuarto con la lista (verificación). En un sitio Jekyll, el «plano» es `AGENTS.md`, y «dónde» pesa tanto que tiene su propio apartado.

Estas son las cinco partes, con el texto real de `prompts/pagina-nueva.md`, el pedido de una página «Sobre mí»:

*Diagrama: **La anatomía de un pedido para el sitio.** Una tarjeta con cinco franjas, con el texto del prompt `pagina-nueva.md`. Contexto: portafolio de Rocío Andrade, Jekyll 4.4, «lee `AGENTS.md`». Qué crear: una página «Sobre mí» con dos párrafos y tres herramientas. Dónde va: `sobre-mi.md` en la raíz (layout `pagina`) y `_data/menu.yml`. Restricciones: usa el layout y los includes, sin estilos en línea, `relative_url`. Cómo se verifica: `jekyll build` limpio, `htmlproofer` y un `git diff` con dos archivos. A la derecha, la pregunta que responde cada franja.* ([ver el diagrama](https://aaramirez.github.io/jekyll/14-prompts-para-crear.html#14-diagrama-1))

- **Contexto** (*context*): qué sitio es, con qué versión de Jekyll y qué debe leer primero. Responde «¿dónde trabaja el asistente?». En un sitio con `AGENTS.md`, casi todo el contexto está en una línea: «lee `AGENTS.md`».
- **Qué crear o cambiar** (*what*): el resultado, con su contenido. No «una página sobre mí» sino «una página con un título, dos párrafos y una lista de tres herramientas». Responde «¿qué tiene que existir al final?».
- **Dónde va** (*where*): los archivos y las rutas. Es la parte que más se olvida en un sitio y la que más rinde, porque en Jekyll un archivo en una carpeta u otra cambia lo que es: `sobre-mi.md` en la raíz es una página, en `_posts/` sería un artículo y en `_data/` no se publicaría.
- **Restricciones** (*constraints*): lo que no puede hacer o cómo debe hacerlo. Aquí se repiten, solo las que importan para este pedido, las reglas del archivo de instrucciones.
- **Cómo se verifica** (*verification*): los comandos y lo que debe verse. Es lo que convierte «creo que está listo» en un resultado que se comprueba, y se lee mejor si dice qué archivos deben aparecer en el `git diff` (el comando de Git que muestra qué líneas cambiaron respecto de la última versión guardada).

*Diagrama: **El pedido en cinco tiempos.** Dos participantes, tú y el asistente, con el repositorio de por medio. ① Pegas el prompt, que empieza con «lee `AGENTS.md`». ② El asistente responde con un plan corto: la lista de archivos que va a tocar. ③ Tú lo comparas con la sección «Dónde va» del prompt y das el visto bueno o lo corriges. ④ El asistente hace los cambios y corre `jekyll build` y `htmlproofer`. ⑤ Tú miras `git diff` y `git status` (el estado de los archivos: cuáles cambiaron o son nuevos): solo deben estar los archivos del plan. A la derecha, una nota: pedir el plan antes del código es una práctica general del capítulo 11 de «Ingeniería de software».* ([ver el diagrama](https://aaramirez.github.io/jekyll/14-prompts-para-crear.html#14-diagrama-4))

Los cinco prompts de este capítulo están en `cap14_prompts_para_crear/prompts/`, cada uno en su archivo Markdown, con estos cinco apartados (`## Contexto`, `## Qué crear o cambiar`, `## Dónde va`, `## Restricciones`, `## Cómo se verifica`). Un archivo por pedido tiene una ventaja: se versiona, se revisa y se mejora como cualquier archivo del sitio, algo que se ve en el capítulo 15.

Antes de ver cada uno, un laboratorio para sentir qué aporta cada parte.

> **Laboratorio interactivo: Arma tu prompt: elige las piezas del pedido y mira cómo cambia lo que genera el asistente**
>
> Elige un pedido (una página, una sección desde datos o una colección) y enciende o apaga las piezas: contexto, qué crear, dónde va, cuatro restricciones y tres verificaciones. El laboratorio escribe el prompt, muestra los archivos que cambiarían y marca cuáles garantías tienes y cuáles quedaron a cargo del asistente. Simulado: las respuestas están precalculadas a partir de las piezas que eliges, no hay ningún modelo detrás.
>
> Simulado: no se llama a ningún modelo. El prompt se arma con las piezas que elijas (el texto sale de los prompts de la carpeta `cap14_prompts_para_crear/prompts/`) y el resultado es una respuesta precalculada: qué archivos cambiarían y qué garantías tienes según lo que pediste. Un asistente real puede fallar de otra manera.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/14-prompts-para-crear.html#14-lab-1

## Prompt para el esqueleto de un sitio nuevo con una estructura mantenible

El primer pedido sirve para empezar otro sitio desde cero con la organización de este: layouts que heredan, includes, menú en datos, estilos en parciales. Su gran idea es que el esqueleto trae las **reglas desde el primer día**, incluido un `AGENTS.md` propio.

### Prompt para la IA: Prompt para el esqueleto de un sitio nuevo

```
## Contexto

Este sitio es el portafolio de Rocío Andrade, hecho con Jekyll 4.4 y publicado en GitHub Pages. Lee primero `AGENTS.md`: tiene la estructura y las reglas. Voy a empezar otro sitio parecido (un portafolio con blog y catálogo) y quiero la misma organización desde el primer día.

## Qué crear o cambiar

Crea el esqueleto de un sitio Jekyll nuevo, en una carpeta vacía, con:

- `_config.yml`, `Gemfile` y `.gitignore`.
- `_layouts/base.html` (head, cabecera, `{{ content }}`, pie) y `_layouts/pagina.html` que herede de `base`.
- `_includes/cabecera.html` y `_includes/pie.html`. El menú se lee de `_data/menu.yml`.
- `assets/css/estilos.scss` con parciales en `_sass/` (variables, base, cabecera).
- `index.md` y una página `contacto.md` de prueba.
- Un `AGENTS.md` con la estructura, las convenciones y las reglas que se verifican (cópialo de este sitio y ajústalo).

## Dónde va

Todo en la raíz del sitio nuevo, con las mismas carpetas que este sitio (`_data`, `_includes`, `_layouts`, `_sass`, `assets`).

## Restricciones

- Sin temas ni gemas fuera de Jekyll y los complementos `jekyll-feed`, `jekyll-seo-tag`, `jekyll-sitemap`.
- Todas las rutas con `relative_url`; nada de estilos en línea.
- El menú solo en `_data/menu.yml`.
- Textos en español; datos de ejemplo inventados.

## Cómo se verifica

- `bundle exec jekyll build` termina sin errores ni advertencias.
- `bundle exec jekyll serve` muestra el inicio y el contacto con el menú funcionando.
- Agregar una entrada al menú en `_data/menu.yml` basta para que aparezca en todas las páginas.
```

Mira cuatro decisiones. **La lista cerrada** de lo que se crea evita que el asistente agregue un tema, un plugin o un generador de estilos «por si acaso». **«Sin temas ni gemas fuera de Jekyll y estos tres complementos»** pone un límite a las dependencias, que es la forma más común en que un sitio generado se vuelve difícil de actualizar. **El menú solo en `_data/menu.yml`** repite una regla del archivo de instrucciones, porque aquí el sitio todavía no tiene archivo y el asistente lo va a crear. Y **la última línea de la verificación** es una prueba de mantenibilidad: agregar una entrada al menú debe bastar para que aparezca en todas las páginas. Si hace falta editar cinco archivos para agregar una página, el esqueleto salió mal.

*Diagrama: **Dónde escribe cada prompt de crear.** Una tabla con los cinco prompts en filas y las partes del sitio en columnas (`_config.yml`, `_data/`, `_includes/`, `_layouts/`, `_sass/`, una carpeta nueva con guion bajo y la raíz). `esqueleto-sitio` crea todo en una carpeta nueva. `pagina-nueva` toca la raíz y `_data/`. `seccion-desde-datos` toca `_data/`, la raíz y, si hace falta, `_sass/`. `include-con-parametros` toca `_includes/` y la raíz. `coleccion-nueva` toca `_config.yml`, `_data/`, `_layouts/`, una carpeta nueva y la raíz. Ninguno toca `_site/` ni `Gemfile.lock`.* ([ver el diagrama](https://aaramirez.github.io/jekyll/14-prompts-para-crear.html#14-diagrama-2))

## Prompt para una página nueva que usa el layout y los includes existentes

Es el pedido que más vas a repetir. La diferencia con «hazme una página» está en que dice dónde va (`sobre-mi.md` en la raíz, con su `permalink`, la dirección fija de la página) y qué **no** hace: copiar el HTML de `base.html`.

### Prompt para la IA: Prompt para una página nueva

```
## Contexto

Este sitio es el portafolio de Rocío Andrade (Jekyll 4.4, GitHub Pages). Lee `AGENTS.md`. Las páginas usan el layout `pagina`, que hereda de `base`, y el menú sale de `_data/menu.yml`.

## Qué crear o cambiar

Crea una página «Sobre mí» con un título, dos párrafos sobre cómo trabaja Rocío y una lista de tres herramientas que usa (acuarela, tinta, tableta gráfica). Agrega la página al menú, entre «Talleres» y «Contacto».

## Dónde va

- La página: `sobre-mi.md` en la raíz, con front matter `layout: pagina`, `title`, `description` y `permalink: /sobre-mi/`.
- El menú: una entrada nueva en `_data/menu.yml`.

## Restricciones

- Usa el layout y los includes existentes; no copies el HTML de `base.html` ni de la cabecera.
- No escribas estilos en línea; si falta una clase, agrégala en `_sass/_base.scss`.
- Enlaces e imágenes con `relative_url`.

## Cómo se verifica

- `bundle exec jekyll build` sin errores ni advertencias.
- La página sale en `/sobre-mi/` y su entrada del menú tiene `aria-current="page"` solo ahí.
- `bundle exec htmlproofer ./_site --disable-external=true` pasa.
- `git diff` muestra solo `sobre-mi.md` y `_data/menu.yml`.
```

Un detalle del front matter que hace fallar esto en silencio: el valor de `description` es texto YAML (*YAML Ain't Markup Language*, el formato de los datos y del front matter), y un texto con dos puntos seguidos de un espacio (`Cómo trabaja Rocío: del boceto…`) **no es válido sin comillas**. Si el asistente lo escribe así, Jekyll avisa con un mensaje en amarillo, la página sale sin su layout y el build termina con código de salida 0 (*exit code*: el número con que termina un comando; 0 significa que no hubo errores). Lo verás en la práctica de este capítulo y se revisa en el capítulo 15. Una línea en `AGENTS.md` («los textos del front matter van entre comillas») lo evita.

La verificación incluye una comprobación que un humano suele pasar por alto: que `aria-current="page"` aparezca **solo** en la entrada de «Sobre mí» cuando estás en esa página. La cabecera del portafolio compara la dirección de cada entrada del menú con la de la página actual; si el asistente escribió mal el `permalink`, ninguna entrada se marca.

## Prompt para una sección generada desde un archivo de datos

Cuando un contenido se repite (servicios, experiencia, enlaces, un catálogo) conviene que sea un **dato** (*data*) y no HTML. El portafolio ya lo hace con los proyectos. Este prompt pide lo mismo para los servicios de Rocío.

### Prompt para la IA: Prompt para una sección desde un archivo de datos

```
## Contexto

Este sitio es el portafolio de Rocío Andrade (Jekyll 4.4). Lee `AGENTS.md`. Los proyectos ya salen de `_data/proyectos.yml`; quiero lo mismo para los servicios que ofrece.

## Qué crear o cambiar

Una sección «Servicios» en la página de inicio, con una tarjeta por servicio: libro infantil, cartel e identidad de marca. Cada servicio tiene `nombre`, `descripcion` y `desde_usd` (precio de partida).

## Dónde va

- Los datos: `_data/servicios.yml`.
- La sección: al final de `index.md`, recorriendo `site.data.servicios` con `for`.
- Los estilos, si hacen falta: `_sass/_tarjetas.scss`.

## Restricciones

- Los textos y precios viven solo en el archivo de datos, no en `index.md`.
- No toques los layouts ni el resto de la página de inicio.
- Sin estilos en línea.

## Cómo se verifica

- `bundle exec jekyll build` sin errores ni advertencias.
- Agregar un servicio nuevo en `_data/servicios.yml` agrega una tarjeta sin tocar nada más.
- `bundle exec htmlproofer ./_site --disable-external=true` pasa.
```

El prompt dice «los textos y precios viven solo en el archivo de datos» y «sin estilos en línea», y de esa pareja sale la prueba de oro: **agregar un servicio nuevo en `_data/servicios.yml` debe agregar una tarjeta sin tocar nada más**. Es la misma prueba del capítulo 7, escrita como criterio de terminado.

*Diagrama: **De un archivo de datos a la sección de la página.** A la izquierda, `_data/servicios.yml` con tres entradas (libro infantil, cartel e identidad de marca), cada una con `nombre`, `descripcion` y `desde_usd`. En el centro, la sección de `index.md`, un `for` sobre `site.data.servicios` que escribe una tarjeta por entrada. A la derecha, la página construida con tres tarjetas. Abajo, la prueba: agregar un cuarto servicio es agregar una entrada al archivo de datos, sin tocar `index.md` ni ninguna plantilla.* ([ver el diagrama](https://aaramirez.github.io/jekyll/14-prompts-para-crear.html#14-diagrama-3))

## Prompt para un componente (include) con parámetros

Un **include** con **parámetros** (*parameters*) es una pieza de HTML reutilizable a la que se le pasan valores: `{% include tarjeta-proyecto.html proyecto=p %}` en el portafolio. El prompt le pide al asistente uno nuevo para los botones.

### Prompt para la IA: Prompt para un include con parámetros

```
## Contexto

Este sitio es el portafolio de Rocío Andrade (Jekyll 4.4). Lee `AGENTS.md`. Ya existe `_includes/tarjeta-proyecto.html`, que recibe un parámetro `proyecto`. Lo mismo quiero para los botones.

## Qué crear o cambiar

Un include `boton.html` que reciba `texto` y `url` (y opcionalmente `clase`) y pinte un enlace con la clase `boton`. Sustituye el botón «Escríbeme para un encargo» de `index.md` por el include.

## Dónde va

- `_includes/boton.html`.
- El uso, en `index.md`: `{% include boton.html texto="Escríbeme para un encargo" url="/contacto/" %}`.

## Restricciones

- La `url` se pasa limpia (`/contacto/`) y el include aplica `relative_url`.
- Sin estilos en línea; la clase `boton` ya existe.
- No cambies el aspecto de la página.

## Cómo se verifica

- `bundle exec jekyll build` sin errores ni advertencias.
- El HTML generado de la página de inicio tiene el mismo botón que antes (compara el `_site` antes y después).
- `bundle exec htmlproofer ./_site --disable-external=true` pasa.
```

La restricción más sutil es la primera: «la `url` se pasa limpia (`/contacto/`) y el include aplica `relative_url`». Si el asistente deja que cada quien escriba la dirección completa, la regla 1 se rompe en cada uso. Y la verificación pide comparar el HTML de la portada antes y después: un refactor (cambiar cómo está hecho algo sin cambiar lo que se ve) se comprueba con un `diff` de lo generado. Si cambia algo más que espacios en blanco, el asistente cambió el aspecto de la página.

## Prompt para una colección nueva con su layout

El último pedido junta varias piezas: una **colección** (*collection*), su layout, una página que la lista y una entrada de menú. Es el más largo de los cinco, y el que más se beneficia de decir «sigue el patrón de `talleres`»: el asistente tiene un ejemplo concreto que imitar.

### Prompt para la IA: Prompt para una colección nueva

```
## Contexto

Este sitio es el portafolio de Rocío Andrade (Jekyll 4.4). Lee `AGENTS.md`. Ya existe la colección `talleres` (carpeta `_talleres/`, layout `taller`, `output: true`). Quiero otra para los cuadernos de bocetos.

## Qué crear o cambiar

Una colección `bocetos` con dos entradas de ejemplo. Cada una tiene `title`, `fecha`, `tecnica` y una imagen de `assets/img/`. Una página `/bocetos/` lista las entradas, y cada entrada tiene su propia dirección `/bocetos/:name/`.

## Dónde va

- `_config.yml`: la colección en `collections:` y su layout en `defaults:`.
- `_bocetos/` con las entradas; `_layouts/boceto.html`, que hereda de `base`.
- `bocetos.html` en la raíz, con layout `pagina`.
- Una entrada nueva en `_data/menu.yml`.

## Restricciones

- Sigue el patrón de `talleres` (mira `_layouts/taller.html` y `talleres.html`).
- Enlaces e imágenes con `relative_url`; sin estilos en línea.
- No cambies las colecciones ni los layouts existentes.

## Cómo se verifica

- `bundle exec jekyll build` sin errores ni advertencias; en `_site/bocetos/` hay una carpeta por entrada.
- El menú marca «Bocetos» como página actual en la lista y en cada entrada.
- `bundle exec htmlproofer ./_site --disable-external=true` pasa.
```

Fíjate en que el prompt apunta a archivos existentes (`_layouts/taller.html`, `talleres.html`) en lugar de describir cómo se hace una colección. Un asistente imita mejor lo que tiene delante que lo que le explican, y así el resultado queda en el mismo estilo que el resto del sitio. Mira también la última restricción: «no cambies las colecciones ni los layouts existentes». Sin ella, es habitual que el asistente «mejore» `taller.html` para que sirva a las dos colecciones, y el cambio se cuela en el diff.

> **Laboratorio interactivo: Prompt vago contra prompt completo: el mismo pedido y los dos árboles de archivos lado a lado**
>
> Elige uno de tres pedidos y compara, lado a lado, el prompt vago y el completo, los archivos que deja cada uno en el `git diff` y cuántos de ellos tienen problemas. Marca la casilla para resaltar lo que no debía estar. Simulado: los dos resultados están precalculados, escritos a partir de lo que suele salir de un pedido vago y de los prompts de este capítulo.
>
> Simulado: los dos árboles son respuestas precalculadas, escritas a partir de lo que suele salir de un pedido vago y de lo que piden los prompts de `cap14_prompts_para_crear/prompts/`. No hay modelo detrás.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/14-prompts-para-crear.html#14-lab-2

### Práctica (en la terminal): Pide una página con un prompt y comprueba el diff

Vas a probar el prompt `pagina-nueva.md` sobre una copia del proyecto, con Git para ver exactamente qué cambia (`git init` crea el historial; cada `commit` guarda una versión con un mensaje). Si usas un asistente de IA, pégale el prompt; si no, haz tú lo que pide, con el contenido que se da más abajo. Necesitas Ruby, Jekyll y Git (el curso «DevOps» tiene [Git a fondo](https://aaramirez.github.io/devops/02-git.html)). Descarga y descomprime [portafolio.zip](https://aaramirez.github.io/jekyll/portafolio.zip) y, desde la carpeta `portafolio`:

1. Haz una copia de la carpeta del capítulo y crea un punto de partida con Git. Si Git te pide nombre y correo, configúralos con `git config user.name` y `git config user.email`, solo para esta copia.

```
# Windows (PowerShell)
Copy-Item -Recurse cap14_prompts_para_crear prueba-sobre-mi
cd prueba-sobre-mi
git init
git add -A
git commit -m "Punto de partida"

# macOS y Linux
cp -r cap14_prompts_para_crear prueba-sobre-mi
cd prueba-sobre-mi
git init
git add -A
git commit -m "Punto de partida"
```

2. Abre el asistente con la carpeta `prueba-sobre-mi` y pégale el contenido de `prompts/pagina-nueva.md`. Si no usas uno, crea `sobre-mi.md` con este contenido y agrega al final de la lista de `_data/menu.yml`, antes de «Contacto», una entrada con `titulo: Sobre mí` y `url: /sobre-mi/`:

```
---
layout: pagina
title: Sobre mí
permalink: /sobre-mi/
description: "Cómo trabaja Rocío Andrade: del boceto a la acuarela y a la imagen final."
---

# Sobre mí

Empiezo cada encargo con bocetos a lápiz. Cuando el cliente elige uno, lo paso a acuarela o a tinta, según lo que cuente la imagen.

Trabajo despacio al principio y rápido al final: primero entender, después dibujar.

## Herramientas

- Acuarela
- Tinta
- Tableta gráfica
```

3. Mira qué cambió y construye el sitio:

```
git status --short
git diff --stat
bundle exec jekyll build
```

4. Quita las comillas de la línea `description`, guarda y construye de nuevo, esta vez con la opción que convierte el aviso en error. Después devuelve las comillas.

```
bundle exec jekyll build
bundle exec jekyll build --strict_front_matter
```

Después de cada uno, mira el código de salida:

```
# Windows (PowerShell)
$LASTEXITCODE

# macOS y Linux
echo $?
```

**Qué observar:** `git status --short` muestra dos líneas, ` M _data/menu.yml` y `?? sobre-mi.md`, y `git diff --stat` cuenta 2 inserciones en el menú: la página se creó sin tocar ninguna plantilla. Tras el primer `build`, `_site/sobre-mi/index.html` existe, y la entrada de «Sobre mí» es la única con `aria-current="page"` dentro de esa página. Sin comillas, el `build` normal imprime en amarillo `YAML Exception reading …/sobre-mi.md: mapping values are not allowed in this context`, termina con «done» y deja la página sin cabecera, pie ni layout; con `--strict_front_matter` falla con un error y código de salida 1. Medido en esta máquina con Jekyll 4.4.1. Al terminar, puedes borrar la carpeta `prueba-sobre-mi`.

### Práctica (en la terminal): Revisa la estructura de los prompts con un comando

Los cinco prompts tienen los mismos cinco apartados. Vas a comprobarlo con una línea, como un revisor que quiere asegurarse de que ningún pedido tiene una parte menos. Desde la carpeta `portafolio`:

```
# Windows (PowerShell)
cd cap14_prompts_para_crear
Get-ChildItem prompts\*.md | ForEach-Object { "$($_.Name) $((Select-String -Path $_.FullName -Pattern '^## ').Count)" }

# macOS y Linux
cd cap14_prompts_para_crear
grep -c '^## ' prompts/*.md
```

**Qué observar:** cada uno de los cinco prompts (`coleccion-nueva`, `esqueleto-sitio`, `include-con-parametros`, `pagina-nueva` y `seccion-desde-datos`) devuelve 5, uno por apartado, y `README.md` devuelve 2 porque es el índice. Un prompt nuevo que devuelva 4 se dejó una parte. Es una revisión parecida a las reglas de `AGENTS.md`: lo que se puede contar, se cuenta.

> **En la práctica.** El sitio donde está este curso, `aaramirez.github.io`, es un caso de «sección desde un archivo de datos». El índice de cursos no está escrito en HTML: sale de `_data/catalogo.yml`, un archivo que se genera con un script de otro repositorio (privado) y que lleva en su primera línea el aviso de no editarlo a mano. Una plantilla, `_includes/tarjeta-curso.html`, recibe una entrada como parámetro y dibuja la tarjeta con su estado («disponible» o «en preparación»). Agregar un curso al índice es agregar una entrada a los datos; nadie toca la plantilla. Es el resultado que pide el prompt de la sección desde datos.

## Lo que te llevas

**Pedir el resultado, dónde va y cómo se comprueba, no solo «hazme una página».** Un pedido para un sitio Jekyll tiene cinco partes: contexto, qué crear, dónde va, restricciones y cómo se verifica. Cada una cierra una decisión que, si no, toma el asistente con lo más probable. «Dónde va» importa de manera especial en Jekyll, porque la carpeta decide qué es un archivo. Los cinco prompts del capítulo (esqueleto, página, sección desde datos, include con parámetros y colección) viven en `prompts/`, se versionan como el sitio y terminan siempre en una comprobación que se puede correr.

## Pruébate

### Pruébate

- **¿Cuáles son las cinco partes de un prompt para el sitio y qué pregunta responde cada una?**
  Respuesta: Contexto (¿dónde trabaja?), qué crear (¿qué debe existir?), dónde va (¿en qué archivos?), restricciones (¿qué no puede hacer?) y cómo se verifica (¿cómo sé que está bien?).
- **¿Por qué «dónde va» merece su propio apartado en un sitio Jekyll?**
  Respuesta: Porque la carpeta decide qué es un archivo: `sobre-mi.md` en la raíz es una página, en `_posts/` sería un artículo y en `_data/` ni se publicaría.
- **Un asistente deja el texto de `description` con dos puntos y sin comillas. ¿Qué pasa al construir y cómo se detecta?**
  Respuesta: Jekyll muestra un aviso (`YAML Exception`) pero termina con código 0, y la página sale sin su layout. Se detecta leyendo la salida del build o con `bundle exec jekyll build --strict_front_matter`, que lo convierte en un error.
- **¿Cuál es la prueba de que una sección desde datos quedó bien hecha?**
  Respuesta: Que agregar una entrada nueva en el archivo de datos agregue una tarjeta sin tocar `index.md`, los layouts ni los estilos.
- **¿Por qué el prompt de la colección dice «sigue el patrón de `talleres`»?**
  Respuesta: Porque un asistente imita mejor un ejemplo concreto que una descripción, y así el resultado queda en el mismo estilo que el sitio.
- **¿Por qué el prompt del include pide comparar el HTML antes y después?**
  Respuesta: Porque es un *refactor* (*refactoring*, reorganizar el código sin cambiar lo que hace): no debe cambiar lo que ve la persona. Si el `diff` de `_site/` muestra algo más que espacios en blanco, el asistente cambió el aspecto.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el «problema de Noruega» de YAML y por qué importa cuando escribes datos a mano?
   Pista: busca «YAML Norway problem».
2. ¿Qué es `include_relative` en Jekyll y cuándo conviene en lugar de `include`?
   Pista: busca «jekyll include_relative».
3. ¿Qué es la ventana de contexto de un asistente y por qué un prompt muy largo puede funcionar peor que uno corto?
   Pista: busca «LLM context window long prompts performance».
4. ¿Qué es un prompt de sistema y en qué se parece a `AGENTS.md`?
   Pista: busca «system prompt vs user prompt».
5. ¿Cómo se guarda y comparte una biblioteca de prompts en un equipo, además de una carpeta en el repositorio?
   Pista: busca «prompt library team versioning».

## Para saber más

### Para saber más

- [Jekyll: front matter](https://jekyllrb.com/docs/front-matter/) · qué se puede poner en la cabecera de un archivo, en inglés
- [Jekyll: colecciones](https://jekyllrb.com/docs/collections/) · cómo se declara y se recorre una colección, en inglés
- [Jekyll: archivos de datos](https://jekyllrb.com/docs/datafiles/) · _data/ con YAML, JSON o CSV, en inglés
- [Jekyll: includes](https://jekyllrb.com/docs/includes/) · pasar parámetros a un include, en inglés
- [Ingeniería de software, capítulo 11: programar con asistentes y agentes de IA](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html) · el método general de pedir bien
