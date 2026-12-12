---
titulo: "El archivo de instrucciones del sitio"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 13 de 16"
url: https://aaramirez.github.io/jekyll/13-instrucciones-del-proyecto.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El archivo de instrucciones del sitio

*Le pides a un asistente de IA una página «Sobre mí» y te devuelve una página que se ve bien. También te devuelve el menú copiado, un estilo en línea y una ruta escrita a pelo, porque nadie le dijo cómo está hecho tu sitio. Este capítulo enseña el remedio: un archivo de texto en el repositorio que el asistente lee antes de tocar nada. Qué lleva, cómo se llama según el asistente, cuáles reglas se pueden comprobar con un comando y una plantilla para un sitio Jekyll, la del portafolio de Rocío.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/13-instrucciones-del-proyecto.html.

## Por qué un asistente desordena un sitio: no sabe dónde va cada cosa

Hasta aquí aprendiste a hacer un sitio con Jekyll y a mantenerlo ordenado: el menú en un solo lugar, los estilos en `_sass/`, los proyectos en un archivo de datos. En este último tramo del curso entra un nuevo colaborador: un **asistente de IA** (*AI assistant*), un programa que lee tu repositorio, escribe y cambia archivos y puede correr comandos. El método general de trabajar con uno (qué es un agente, cómo se revisa, qué límites tiene) está en [«Ingeniería de software», capítulo 11](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html). Aquí se ve solo lo propio de un sitio Jekyll, y lo primero es entender por qué un asistente lo desordena.

> **Imagínalo así.** Piensa en un colaborador que cada mañana llega a tu taller sin recordar nada de ayer. Sabe dibujar, sabe de carpinteros y de tintas, pero no sabe que aquí las plantillas se guardan en una gaveta, que el menú se cambia en un solo papel pegado a la pared y que nadie pinta a mano sobre el marco. Si le pides «haz un cartel», hará un buen cartel donde encuentre sitio, con lo primero que tenga a mano. No es descuido: nadie le contó las reglas de la casa.

Un asistente no ve tu sitio como tú. Ve archivos. Si le pides «agrega una página Sobre mí al menú», abre un par, copia el que más se parece y rellena lo que falta con lo más probable. Lo más probable, en la web, es lo que más se ha escrito: una página HTML completa, con su `head`, su cabecera y un `style="…"` para que se vea igual. Cada pieza de ese resultado funciona. El problema es lo que rompe sin avisar: el menú queda en dos lugares, la analítica no llega a la página nueva y una ruta escrita a pelo se rompe el día que el sitio cambia de dirección.

*Diagrama: **Con y sin archivo de instrucciones.** Arriba, el mismo pedido: «Agrega una página Sobre mí al menú». A la izquierda, sin archivo: el asistente solo ve el pedido y los archivos que abre, adivina (copia HTML completo, pega el menú, agrega estilos en línea, escribe rutas fijas) y entrega `sobre-mi.html` con todo propio, más un enlace escrito a mano en `cabecera.html`, sin correr ninguna revisión. A la derecha, con `AGENTS.md`: lee primero la estructura, las convenciones, los comandos y las reglas, y entrega `sobre-mi.md` con su *front matter* (el bloque de datos entre `---` al inicio de la página), una entrada en `_data/menu.yml` y las revisiones en verde. Es un resultado típico, simulado en el laboratorio de este capítulo.* ([ver el diagrama](https://aaramirez.github.io/jekyll/13-instrucciones-del-proyecto.html#13-diagrama-1))

La solución no es un asistente más listo, sino uno informado. Lo que le falta es lo que tú sabes y no escribiste: la estructura del sitio, las convenciones y lo que nunca se hace. Un **archivo de instrucciones** (*instructions file*) es justo eso, escrito una vez, en el repositorio, donde el asistente lo lee al empezar cada sesión. La idea es la del capítulo 12: escribir cada cosa una sola vez. Antes eran el menú y el pie; ahora son también las reglas de la casa.

## Qué va en el archivo: estructura, convenciones, comandos y reglas

El archivo del portafolio de Rocío, `AGENTS.md`, está en `cap13_instrucciones/` y tiene 55 líneas. Todas sus partes responden a una pregunta que el asistente se haría si pudiera preguntar. Son cinco.

*Diagrama: **Anatomía de `AGENTS.md`.** Un documento con cinco bloques, de arriba abajo, y a la derecha la pregunta que responde cada uno. Estructura: el árbol de carpetas y para qué sirve cada una (¿dónde va cada cosa?). Convenciones: nombres en minúsculas con guiones, artículos con fecha, clases CSS en español (¿cómo se llama?). Comandos: `bundle exec jekyll serve`, `build` (construir el sitio) y `htmlproofer` (*html-proofer*, el revisor de enlaces y HTML) (¿cómo lo compruebo?). Reglas que se verifican: siete reglas numeradas (¿qué no se rompe?). Qué no tocar: `_site/`, `Gemfile.lock`, la `url` y el `CNAME` (¿qué no se toca?). Abajo, el tamaño: 55 líneas, un archivo corto.* ([ver el diagrama](https://aaramirez.github.io/jekyll/13-instrucciones-del-proyecto.html#13-diagrama-2))

**La estructura** es el árbol de carpetas con una línea por cada una. Es lo que el asistente más necesita, porque de ella sale casi toda decisión de «dónde pongo esto». En el archivo de Rocío:

```
_config.yml            configuración (título, url, plugins, colecciones, defaults)
_data/                 menu.yml, proyectos.yml, redes.yml: la única fuente de esos datos
_includes/             piezas pequeñas: cabecera, pie, tarjeta-proyecto, analitica-head/body, aviso-cookies
_layouts/              base (el HTML completo) y pagina, articulo, taller (heredan de base)
_posts/                artículos del blog: AAAA-MM-DD-titulo.md
_sass/                 parciales de estilos; assets/css/estilos.scss los reúne
```

Fíjate en la frase «la única fuente de esos datos»: no solo dice qué hay, dice qué manda. Quien lea el archivo sabe que el menú no se toca en `cabecera.html`.

**Las convenciones** son los nombres: archivos y carpetas en minúsculas, sin tildes y con guiones (`acuarela-para-principiantes.md`), artículos como `_posts/AAAA-MM-DD-titulo-con-guiones.md`, clases CSS en español, textos del sitio en español. Parecen detalles (el `README` es el archivo de presentación de un repositorio), y son los que hacen que un archivo nuevo se vea igual que los otros 49.

**Los comandos** son las líneas que el asistente puede correr para comprobarse a sí mismo. Deben ser ejecutables, completos y sin el símbolo del prompt, igual que en este curso (`htmlproofer` en Windows pide además una biblioteca, libcurl: se explica en el capítulo 16):

```
bundle install
bundle exec jekyll serve
bundle exec jekyll build
bundle exec htmlproofer ./_site --disable-external=true
```

**Las reglas que se verifican** son lo más valioso: lo que no se rompe, escrito de forma que se pueda comprobar. Se ven en la sección siguiente. Por último, **qué no tocar**: `_site/` y `.jekyll-cache/` (son resultado, se regeneran), `Gemfile.lock` (solo cambia al actualizar gemas a propósito) y el valor de `url` y el `CNAME`, que son el dominio del sitio.

Una regla de estilo para todo el archivo: **corto y concreto**, porque uno largo gasta el espacio del asistente y se sigue peor (el límite recomendado está en el capítulo 11 de «Ingeniería de software»). «Usa `bundle exec jekyll build`» rinde más que «construye bien el sitio». Y cuando no sepas qué poner, mira lo que ya repites en cada pedido: eso es lo que falta en el archivo.

## `CLAUDE.md`, `AGENTS.md` y sus parecidos: el mismo propósito

Cada asistente buscó su propio nombre para este archivo, y eso se volvió un problema: varios asistentes, varios archivos con el mismo texto. El intento de arreglarlo es **`AGENTS.md`**, un archivo Markdown en la raíz del repositorio con formato abierto, que lee una larga lista de asistentes (la lista y el contexto del formato están en [«Ingeniería de software», capítulo 11](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html)). Otros tienen su propio nombre: **`CLAUDE.md`** es el de Claude Code, el asistente de línea de comandos de Anthropic. Los nombres cambian y la idea no: un texto en el repositorio que se lee al empezar.

¿Cuál usar? El del portafolio resuelve el problema con una sola línea. `AGENTS.md` tiene el texto real y `CLAUDE.md` solo lo importa:

```
@AGENTS.md
```

La **importación** (*import*) con `@ruta` es una función de la memoria de Claude Code: el archivo importado se expande y se carga junto con el que lo cita. Según su documentación, las rutas relativas se resuelven desde el archivo que importa, los archivos importados pueden importar a su vez otros hasta cuatro niveles, y un `@` dentro de un código en línea o de un bloque de código no importa nada (se toma como texto). Por eso `CLAUDE.md` lleva el `@AGENTS.md` suelto, sin comillas ni comillas invertidas.

*Diagrama: **Un solo texto, varios lectores.** En el centro, `AGENTS.md` en la raíz del repositorio, con las instrucciones reales. A la izquierda, asistentes que lo leen directamente según agents.md (Codex, Cursor, Gemini CLI, el agente de GitHub Copilot). Abajo, `CLAUDE.md` con una sola línea, `@AGENTS.md`, que lo importa para Claude Code. A la derecha, una nota: otros asistentes tienen su propio nombre de archivo, como `.github/copilot-instructions.md` en GitHub Copilot. Se mantiene un solo texto.* ([ver el diagrama](https://aaramirez.github.io/jekyll/13-instrucciones-del-proyecto.html#13-diagrama-3))

Hay un detalle que explica por qué no basta con dejar `AGENTS.md` solo cuando usas Claude Code. Según su documentación, Claude Code lee `AGENTS.md` por sí mismo **solo si no existe ningún `CLAUDE.md`** en la carpeta de trabajo ni encima de ella; si existen los dos, lee `CLAUDE.md` y listo. Así que, si algún día alguien agrega un `CLAUDE.md` con sus preferencias, `AGENTS.md` dejaría de leerse. Con `CLAUDE.md` importándolo, queda cubierto en los dos casos. (Leer `AGENTS.md` directamente es una función reciente de Claude Code: mira su documentación para saber desde qué versión y cómo se configura. Es un buen ejemplo de que estas herramientas cambian rápido y conviene mirar la fuente.)

Otra consecuencia de Jekyll, que no tiene ningún otro tipo de proyecto: **Jekyll copia al sitio los archivos que no procesa**, salvo los que le pides dejar fuera con `exclude` (*excluir*, una lista en `_config.yml`). Un `AGENTS.md` o un `CLAUDE.md` en la raíz, sin front matter, se publican tal cual en `https://tu-sitio/AGENTS.md`, y la carpeta `prompts/` del capítulo 14 también. Comprobado en esta máquina: construido sin ellos en `exclude`, el `_site` trae `AGENTS.md` y `CLAUDE.md`. Por eso el `_config.yml` del portafolio los lista:

```
exclude:
  - README.md
  - lighthouserc.json
  - Gemfile
  - Gemfile.lock
  - vendor
  - AGENTS.md
  - CLAUDE.md
```

La carpeta `prompts/` se suma a esa lista en el capítulo 14, cuando aparece.

## Reglas que se verifican: lo que el asistente debe correr antes de terminar

Las reglas del archivo de Rocío son siete. Están escritas para que cada una tenga una comprobación, y esa es la diferencia entre una regla y un deseo.

1. Todo enlace y toda ruta de recurso interna usa `relative_url`. Nada de `/assets/...` escrito a pelo.
2. El menú vive solo en `_data/menu.yml`.
3. Nada de estilos en línea ni etiquetas `<style>`.
4. Toda página con layout hereda de `base`.
5. Los proyectos salen de `_data/proyectos.yml`, sin tarjetas a mano.
6. La analítica va solo en los includes y solo se pinta con `JEKYLL_ENV=production` (la variable de entorno que le dice a Jekyll que construya para publicar), con el marcador `GTM-XXXXXXX`.
7. Antes de terminar: `bundle exec jekyll build` sin errores ni advertencias y `bundle exec htmlproofer ./_site --disable-external=true` en verde.

La séptima es la que convierte a las otras seis en algo más que un consejo: **«terminado» significa que dos comandos pasan**, y no que el asistente lo diga. Algunas de las otras reglas también se pueden comprobar con un comando simple, con `grep` (*global regular expression print*, busca un texto en los archivos; en PowerShell se usa `Select-String`). Otras solo las ve una persona leyendo el *diff* (*diferencias*, lo que cambió entre una versión y otra, el resultado de `git diff`). La figura las separa.

*Diagrama: **Reglas que se verifican.** Arriba, un ciclo: el asistente cambia archivos, construye con `jekyll build`, revisa con `htmlproofer` y entrega solo con todo en verde; si algo falla, corrige y vuelve a correr. Abajo, dos columnas. A la izquierda, lo que ve un comando: la regla 1 (`relative_url`) con un `grep` de `href="/`, la regla 3 (sin estilos en línea) con un `grep` de `style="`, la regla 6 (analítica) con un build de producción y un `grep` del identificador, y la regla 7 con `build` y `htmlproofer`. A la derecha, lo que solo ve quien lee el diff: la regla 2 (menú en `_data`), la regla 4 (herencia de `base`) y la regla 5 (proyectos en `_data`). Una nota recuerda que las instrucciones son contexto, no candados.* ([ver el diagrama](https://aaramirez.github.io/jekyll/13-instrucciones-del-proyecto.html#13-diagrama-4))

Hay una trampa que conviene conocer: **que `build` y `htmlproofer` den verde no significa que todo esté bien**. No miran estilos, menús ni copias. Y el propio `build` puede callar un error: un *front matter* con un dato mal escrito produce un aviso en amarillo y un código de salida 0 (*exit code*, el número con que termina un comando: 0 es «sin errores»), con la página sin su layout. Se ve en los capítulos 14 y 15, con el caso de los dos puntos en una descripción. Las reglas 1 a 6 existen precisamente para lo que esos dos comandos no ven.

Y un límite: estos archivos son **contexto, no configuración que se haga cumplir** (*context, not enforced configuration*). El asistente casi siempre los sigue, pero «casi siempre» no alcanza para lo que nunca debe pasar: eso se bloquea con permisos o ganchos del asistente, como explica el capítulo 11 de «Ingeniería de software», no con una línea del archivo.

> **Laboratorio interactivo: El mismo pedido con y sin archivo de instrucciones: compara la estructura de archivos que resulta**
>
> Elige un pedido (una página «Sobre mí» o el proyecto «Aves del páramo») y enciende o apaga cada una de las siete reglas de `AGENTS.md`. El laboratorio muestra los archivos que tocaría el asistente, los problemas que aparecen cuando falta una regla y cuáles atraparía un comando y cuáles solo una persona leyendo el diff. Simulado: las respuestas están precalculadas a partir de las piezas que eliges, no hay ningún modelo detrás.
>
> Simulado: no se llama a ningún asistente. Las respuestas están precalculadas a partir de lo que suele pasar cuando una regla falta (el asistente copia lo que ve y no corre nada) y de lo que dice `AGENTS.md` de la carpeta `cap13_instrucciones/`. Elige un pedido y apaga o enciende las reglas: la lista de archivos y los problemas cambian.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/13-instrucciones-del-proyecto.html#13-lab-1

### Práctica (en la terminal): Las reglas de `AGENTS.md` como comandos: una carpeta limpia contra la desordenada

Vas a comprobar tres reglas del archivo con comandos de una línea, primero sobre el sitio ordenado (`cap13_instrucciones/`) y luego sobre la copia desordenada a propósito (`cap12_sitio_desordenado/`). Necesitas el proyecto de ejemplo, que descargas de [portafolio.zip](https://aaramirez.github.io/jekyll/portafolio.zip), y Ruby con Jekyll como en el capítulo 2. Los comandos corren en la carpeta `portafolio`.

1. Regla 3 (sin estilos en línea): busca `style="` en los archivos HTML que escribes, sin mirar `_site`.

```
# Windows (PowerShell)
cd cap13_instrucciones
Get-ChildItem -Recurse -Filter *.html | Where-Object { $_.FullName -notmatch '_site' } | Select-String 'style="'

# macOS y Linux
cd cap13_instrucciones
grep -rn 'style="' --include=*.html --exclude-dir=_site .
```

2. Regla 1 (`relative_url`): busca rutas que empiezan por `href="/` o `src="/` escritas a pelo.

```
# Windows (PowerShell)
Get-ChildItem -Recurse -Filter *.html | Where-Object { $_.FullName -notmatch '_site' } | Select-String '(href|src)="/'

# macOS y Linux
grep -rnE '(href|src)="/' --include=*.html --exclude-dir=_site .
```

3. Repite los dos pasos en la carpeta desordenada (`cd ../cap12_sitio_desordenado`).
4. Regla 6 (analítica): construye en modo producción y lista las páginas que **no** traen el identificador de marcador. Sigue en `cap12_sitio_desordenado`.

```
# Windows (PowerShell)
$env:JEKYLL_ENV = "production"
bundle exec jekyll build
Get-ChildItem _site -Recurse -Filter *.html | Where-Object { -not (Select-String -Path $_.FullName -Pattern 'GTM-XXXXXXX' -Quiet) } | ForEach-Object { $_.FullName }

# macOS y Linux
JEKYLL_ENV=production bundle exec jekyll build
grep -rL "GTM-XXXXXXX" --include=*.html _site
```

**Qué observar:** en `cap13_instrucciones` los pasos 1 y 2 no devuelven nada, lo que significa que la regla se cumple. En `cap12_sitio_desordenado`, medido en esta máquina, el paso 1 devuelve 13 líneas con `style="` y el paso 2, 31 con rutas escritas a pelo, repartidas entre `index.html`, `proyectos.html` y `contacto.html`. El paso 4 lista una sola página, `_site/contacto/index.html`: es la que quedó sin el include de analítica. Fíjate en que ningún comando entiende «un menú copiado» o «una tarjeta repetida»; para esas reglas hace falta leer. En PowerShell, `$env:JEKYLL_ENV` queda puesta en esa ventana: ciérrala o borra la variable con `Remove-Item Env:JEKYLL_ENV` antes de seguir.

## Una plantilla de instrucciones para un sitio Jekyll

Esta es la plantilla del curso. Es el `AGENTS.md` del portafolio, sin los datos de Rocío, listo para copiar y ajustar. Cambia lo que sea tuyo (el nombre, las carpetas que no tengas) y borra las reglas que tu sitio no use.

```
# Instrucciones para trabajar en este sitio

Sitio de <quién>, hecho con Jekyll 4.4 y publicado en GitHub Pages con GitHub Actions.

## Estructura

_config.yml   configuración (título, url, plugins, colecciones, defaults)
_data/        menu.yml, proyectos.yml: la única fuente de esos datos
_includes/    piezas pequeñas: cabecera, pie, tarjeta-proyecto, analítica
_layouts/     base (el HTML completo) y los demás, que heredan de base
_posts/       artículos: AAAA-MM-DD-titulo.md
_sass/        parciales de estilos; assets/css/estilos.scss los reúne
assets/img/   imágenes
prompts/      pedidos listos para repetir

## Convenciones de nombres

- Archivos y carpetas en minúsculas, sin tildes, con guiones.
- Clases CSS en español y en minúsculas con guiones.
- Textos del sitio en español.

## Comandos

bundle install
bundle exec jekyll serve
bundle exec jekyll build
JEKYLL_ENV=production bundle exec jekyll build
bundle exec htmlproofer ./_site --disable-external=true

## Reglas que se verifican

1. Todo enlace y toda ruta de recurso interna usa relative_url.
2. El menú vive solo en _data/menu.yml.
3. Nada de estilos en línea ni etiquetas <style>.
4. Toda página con layout hereda de base.
5. Los proyectos salen de _data/proyectos.yml.
6. La analítica va solo en sus includes y solo con JEKYLL_ENV=production.
7. Antes de terminar: build sin errores ni advertencias y htmlproofer en verde.

## Qué no tocar

- _site/ y .jekyll-cache/: son resultado.
- Gemfile.lock: solo al actualizar gemas a propósito.
- url y CNAME: son el dominio del sitio.
```

Tres consejos para que siga siendo útil. **Se revisa como código**: el archivo va en el repositorio, un cambio en él pasa por la misma revisión que uno en el sitio. **Crece con los errores**: cada vez que el asistente haga algo mal que podría haberse evitado con una línea, agrega la línea. Y **se prueba**: dale un pedido pequeño y mira si la respuesta respeta cada regla, como en el laboratorio. Si una regla no se puede comprobar, reescríbela hasta que se pueda: «los estilos van en `_sass/`» es mejor que «mantén el CSS ordenado».

### Práctica (en el navegador): Compara un archivo de instrucciones real con el de Rocío

Vas a leer un `AGENTS.md` de un proyecto público y a compararlo con la plantilla de este capítulo. No necesitas cuenta ni instalar nada.

1. Abre [el `AGENTS.md` del repositorio de agents.md](https://github.com/agentsmd/agents.md/blob/main/AGENTS.md) y léelo entero: es corto.
2. Anota sus secciones y cuáles de las cinco partes del capítulo trae (estructura, convenciones, comandos, reglas, qué no tocar).
3. Busca una regla que diga qué comando **no** correr, y pregúntate cuál sería su equivalente en el sitio de Rocío.
4. Abre [la página de memoria de Claude Code](https://code.claude.com/docs/en/memory), busca la sección «AGENTS.md» y la tabla que dice qué lee Claude Code según los archivos que haya. Busca también la importación con `@ruta` y el límite recomendado de líneas.

**Qué observar:** el archivo de ese proyecto no tiene «estructura» como árbol; trae comandos, convenciones y una regla sobre un comando que no se debe correr dentro de una sesión del asistente. Sus reglas dicen qué hacer y por qué, pero ninguna dice qué comando prueba que se cumplió; las de Rocío terminan en un `grep` o en `build` y `htmlproofer`, y por eso son más fáciles de verificar. En la documentación de Claude Code verás que, si existe un `CLAUDE.md`, es el que se lee, y que importar `AGENTS.md` desde él es la forma que la documentación recomienda para compartir un solo archivo. Esta documentación cambia: lo que veas hoy puede ser distinto cuando la leas.

> **En la práctica.** El repositorio donde se escribe este mismo curso tiene un archivo de instrucciones para el asistente que lo ayuda a escribir. Dice qué carpetas se editan (el temario, los capítulos, los laboratorios, las figuras), cuál se genera y no se toca a mano (el sitio que lees) y qué se corre después de cada cambio para regenerarlo. Es la misma idea que `AGENTS.md`: la regla «nunca edites a mano lo generado» vive en el repositorio, no en la memoria de quien trabaja. Funciona igual si la persona que escribe cambia, o si el asistente es otro.

## Lo que te llevas

**Las reglas del sitio escritas en el repositorio, no en la memoria de alguien.** Un asistente de IA desordena un sitio porque no sabe dónde va cada cosa: rellena lo que falta con lo más probable. Un archivo de instrucciones (`AGENTS.md`, con `CLAUDE.md` importándolo para Claude Code) le da la estructura, las convenciones, los comandos y las reglas. Las reglas valen si se pueden verificar, y la primera de todas es que «terminado» quiere decir que `jekyll build` y `htmlproofer` pasan. El archivo es contexto, no un candado: lo que nunca debe pasar se bloquea con permisos. Y recuerda excluirlo del sitio en `_config.yml`.

## Pruébate

### Pruébate

- **¿Por qué un asistente sin instrucciones copia el HTML completo de otra página en lugar de crear una que herede de `base`?**
  Respuesta: Porque no sabe que existe `base`: ve archivos y rellena lo que falta con lo más probable, que es el HTML completo que más se ha escrito en la web. Las instrucciones le dicen cómo está hecho este sitio.
- **¿Cuáles son las cinco partes del archivo de instrucciones del portafolio?**
  Respuesta: Estructura (el árbol y para qué sirve cada carpeta), convenciones de nombres, comandos, reglas que se verifican y qué no tocar.
- **¿Qué hace la línea `@AGENTS.md` dentro de `CLAUDE.md`?**
  Respuesta: Importa `AGENTS.md`: Claude Code lo expande y lo carga junto con `CLAUDE.md`. Así hay un solo texto para todos los asistentes, y se lee aunque exista un `CLAUDE.md`.
- **¿Por qué se listan `AGENTS.md`, `CLAUDE.md` y `prompts/` en `exclude`?**
  Respuesta: Porque Jekyll copia al sitio los archivos que no procesa. Sin `exclude`, estos archivos quedarían publicados en la dirección del sitio.
- **Un asistente entrega un cambio y dice que todo pasó. ¿Qué dos comandos pides que corra y qué no ven?**
  Respuesta: `bundle exec jekyll build` y `bundle exec htmlproofer ./_site --disable-external=true`. No ven estilos en línea, un menú copiado ni tarjetas repetidas: esas reglas se comprueban con un `grep` o leyendo el diff.
- **¿Por qué no alcanza con escribir «nunca publiques» en `AGENTS.md`?**
  Respuesta: Porque el archivo es contexto, no configuración que se haga cumplir: el asistente casi siempre lo sigue, pero no siempre. Lo que nunca debe pasar se bloquea con los permisos o con un gancho.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un archivo `.cursorrules` o una carpeta `.cursor/rules` y en qué se parece a `AGENTS.md`?
   Pista: busca «Cursor rules documentation».
2. ¿Qué diferencia hay entre las instrucciones de un proyecto y las preferencias personales que cada persona guarda en su carpeta de usuario?
   Pista: busca «CLAUDE.md user scope vs project scope».
3. ¿Qué es una inyección de instrucciones (*prompt injection*) y por qué un archivo de un repositorio ajeno podría usarla contra tu asistente?
   Pista: busca «prompt injection coding agents repository».
4. ¿Qué es un *hook* de Git y cómo podría correr `jekyll build` antes de cada commit?
   Pista: busca «git pre-commit hook».
5. ¿Qué es la Linux Foundation y qué proyectos aloja además de AGENTS.md?
   Pista: busca «Linux Foundation projects list».

## Para saber más

### Para saber más

- [AGENTS.md](https://agents.md/) · el formato abierto, con ejemplos y la lista de asistentes que lo leen, en inglés
- [How Claude remembers your project](https://code.claude.com/docs/en/memory) · CLAUDE.md, importaciones con @ruta y lectura de AGENTS.md, en inglés
- [Adding repository custom instructions for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions) · las instrucciones del repositorio en GitHub Copilot, en inglés
- [Claude Code: permisos](https://code.claude.com/docs/en/permissions) · lo que sí se puede hacer cumplir, en inglés
- [Ingeniería de software, capítulo 11: programar con asistentes y agentes de IA](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html) · el método general
- [Agentes personales, capítulo 4: instrucciones permanentes](https://aaramirez.github.io/agentes-personales/04-instrucciones.html) · el mismo archivo de instrucciones, explicado para quien no programa
- [Jekyll: la opción exclude](https://jekyllrb.com/docs/configuration/options/) · cómo dejar archivos fuera del sitio, en inglés
