---
titulo: "Proyecto final: tu sitio de punta a punta"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 16 de 16"
url: https://aaramirez.github.io/jekyll/16-proyecto-final.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Proyecto final: tu sitio de punta a punta

*El curso termina donde empezó, con un portafolio, pero ahora completo: blog, catálogo que sale de un archivo de datos, talleres, dominio propio, revisiones automáticas, instrucciones para un asistente de IA y una biblioteca de prompts. Este capítulo reúne todo en una lista de verificación, propone construirlo pedido por pedido con un asistente, lo publica y lo mide, y termina con la prueba que decide si el sitio es mantenible: agregar la página cincuenta, que en el sitio de Rocío es un proyecto nuevo, con una entrada de datos y una imagen, sin tocar ninguna plantilla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/16-proyecto-final.html.

## La lista de lo que debe tener el sitio

Quince capítulos y un solo proyecto: el portafolio de Rocío Andrade. En la carpeta `cap16_proyecto_final/` de [portafolio.zip](https://aaramirez.github.io/jekyll/portafolio.zip) está el sitio terminado, y junto a él un archivo, `LISTA.md`, con lo que debe cumplir antes de publicar. Esa lista es el proyecto: no pide un sitio bonito (eso depende de ti), sino un sitio **mantenible**, y cada punto se comprueba con un comando o mirando una página.

> **Imagínalo así.** Antes de entregar una casa, el constructor recorre cada cuarto con una lista: que la llave de cada puerta abra, que el agua salga de cada grifo, que cada interruptor encienda su luz. No mira si los colores gustan. La lista no hace mejor la casa; hace que nadie se lleve una sorpresa el primer día. `LISTA.md` es la de este sitio.

Los puntos se reparten en seis grupos, y cada grupo es un tramo del curso:

*Diagrama: **De la lista de verificación a los archivos del sitio terminado.** Seis grupos con los archivos donde se cumple cada uno. Estructura: `_layouts/base.html` (y `pagina`, `articulo`, `taller`), `_data/` y `_includes/`. Contenido: `_posts/`, `_drafts/`, `_talleres/`, `blog/index.html`, `proyectos.html` y `contacto.md`. Publicación: `_config.yml` (`url`, `baseurl`, plugins), `CNAME` y `.github/workflows/pages.yml`. Revisiones y mantenimiento: `htmlproofer` como paso de `pages.yml`, `lighthouse.yml` con su `lighthouserc.json` y `dependabot.yml`. Analítica y privacidad: los includes de analítica, `aviso-cookies.html` y `privacidad.md`. Instrucciones y prompts: `AGENTS.md`, `CLAUDE.md` y la carpeta `prompts/`.* ([ver el diagrama](https://aaramirez.github.io/jekyll/16-proyecto-final.html#16-diagrama-1))

- **Estructura** (capítulos 3 a 8 y 12): `jekyll build` sin errores ni advertencias; un solo `_layouts/base.html` del que heredan los demás; el menú solo en `_data/menu.yml`; los proyectos solo en `_data/proyectos.yml`; ni estilos en línea ni rutas escritas a pelo.
- **Contenido** (capítulos 6 y 7): al menos tres artículos y un blog que pagina de a dos; los talleres con su página; «Aves del páramo» con la insignia «En curso».
- **Publicación** (capítulos 9 y 10): `url`, `baseurl` y `CNAME` que coinciden con la dirección final; `pages.yml` que construye, revisa y publica; la fuente de Pages en «GitHub Actions»; `sitemap.xml` y `feed.xml` en el resultado.
- **Revisiones y mantenimiento** (capítulo 11): `htmlproofer` que pasa, Lighthouse CI en cada pull request y Dependabot vigilando `bundler` y `github-actions`.
- **Analítica y privacidad** (capítulo 10): sin `JEKYLL_ENV=production` no hay ningún script; con él, aparece en todas las páginas con el marcador `GTM-XXXXXXX`; la página `/privacidad/` existe y está enlazada desde el pie.
- **Instrucciones y prompts** (capítulos 13 a 15): `AGENTS.md` completo, `CLAUDE.md` que lo importa y `prompts/README.md` con la lista de los pedidos.

Solo hay un punto que no es un archivo: **agregar la página cincuenta no obligó a tocar ninguna plantilla**. Es el último de la sección de Contenido y es el que prueba todos los demás.

> **Laboratorio interactivo: Lista de verificación interactiva: marca cada punto y mira lo que falta para publicar**
>
> Marca los 23 puntos de `LISTA.md` y mira cuántos faltan para publicar y cuántos para mantener el sitio, con el comando que comprueba cada uno. Tres atajos cargan estados de ejemplo: empezar de cero, el sitio desordenado del capítulo 12 y la carpeta terminada. Es una lista de ayuda: no mira tu sitio, solo cuenta lo que marques.
>
> Los puntos son los de `LISTA.md` de la carpeta `cap16_proyecto_final/`. «Para publicar» marca los que conviene tener antes de la primera publicación; «Para mantener», los que mantienen el sitio sano después. Es una lista de ayuda: el laboratorio no mira tu sitio, solo cuenta lo que marques. Los atajos cargan un estado aproximado de dos carpetas del curso (el de la 12 es una estimación).
>
> Se usa en la página: https://aaramirez.github.io/jekyll/16-proyecto-final.html#16-lab-1

## Construirlo con el asistente, pedido por pedido

La regla de oro del tramo final del curso cabe en una línea: **un pedido, un diff, una revisión**. No le pidas al asistente «hazme el portafolio». Pídele el primer paso, mira el `git diff`, corre las comprobaciones y haz un commit. Después, el siguiente. Si algo sale mal, el commit anterior es donde vuelves, y el error tiene un solo pedido como sospechoso.

El orden que sigue este curso tiene tres etapas: crear, ordenar y revisar.

*Diagrama: **Construir el sitio pedido por pedido.** Diez pasos en tres bandas. Crear: 0, `AGENTS.md` (las reglas primero); 1, `esqueleto-sitio` (base, cabecera, pie y menú); 2, `pagina-nueva` («Sobre mí», «Contacto»); 3, `include-con-parametros` (botón, tarjeta); 4, `seccion-desde-datos` (el catálogo de proyectos); 5, `coleccion-nueva` (los talleres). Ordenar: 6, `pasar-a-datos` (lo repetido, a `_data/`); 7, `quitar-duplicados` (copias de HTML). Revisar: 8, `auditar` (solo lectura); 9, `revisar-cambio` (antes de cada commit). Cada paso termina con `build`, `htmlproofer` y un vistazo al diff.* ([ver el diagrama](https://aaramirez.github.io/jekyll/16-proyecto-final.html#16-diagrama-2))

1. **Primero las reglas** (paso 0). Antes de pedir una sola página, deja listos `AGENTS.md` y `CLAUDE.md` (capítulo 13). Es el único paso que haces tú, o con ayuda y mucho cuidado, porque todo lo demás depende de él. Comprueba que `CLAUDE.md` importa `AGENTS.md` y que ambos están en `exclude`.
2. **El esqueleto** (paso 1). El prompt `esqueleto-sitio.md`. Verifica que agregar una entrada en `_data/menu.yml` basta para que aparezca en todas las páginas. Si no, no sigas.
3. **Las páginas y las piezas** (pasos 2 y 3). `pagina-nueva.md` para «Sobre mí» y «Contacto»; `include-con-parametros.md` para los botones. En cada diff mira solo los archivos del apartado «Dónde va» del prompt.
4. **El catálogo y los talleres** (pasos 4 y 5). `seccion-desde-datos.md` para el catálogo de proyectos y `coleccion-nueva.md` para los talleres. La prueba es la del capítulo 14: un dato nuevo, una tarjeta nueva, ningún otro archivo.
5. **Ordenar** (pasos 6 y 7). Cuando el sitio ya existe, `pasar-a-datos.md` y `quitar-duplicados.md` pasan lo repetido a datos e includes. Aquí el `diff` de `_site` antes y después es la prueba.
6. **Revisar** (pasos 8 y 9). Antes de publicar, `auditar.md` da el estado del sitio sin tocarlo, y `revisar-cambio.md` se usa antes de cada commit para una segunda lectura.

Dos consejos para el trabajo con el asistente. **Cada pedido en un *commit*** (una versión guardada con su mensaje): así `git log` (el comando que lista los commits) cuenta la historia del sitio y cada cambio se puede revertir solo. Y **cuando el asistente se equivoca de una manera nueva, arregla el prompt o `AGENTS.md`**, no solo el sitio. Eso es lo que enseñan los capítulos 13 y 15: cada error se corrige una vez.

Un asistente de IA puede acelerar cada paso, pero no decide nada de lo que hace valioso al sitio: qué proyectos mostrar, cómo contarlos, qué dice «Sobre mí». Esa parte es tuya, y entra al sitio igual que todo lo demás: como un dato, un artículo o una página.

## Publicarlo, verificarlo y medirlo

La publicación no necesita nada nuevo: ya la tienes desde los capítulos 9 a 11. El sitio vive en un repositorio de GitHub (para publicar necesitas una **cuenta gratuita**, y en un plan gratuito el repositorio es público) y cada `git push` (subir tus commits a GitHub) a `main` dispara el flujo de `pages.yml`. El mismo archivo corre también en cada pull request a `main`: construye y pasa html-proofer, pero no publica. En la carpeta del proyecto son dos trabajos:

*Diagrama: **Del push a la página en línea, con las revisiones en el camino.** Cuatro participantes: tu computador, GitHub Actions, GitHub Pages y quien visita el sitio. Uno: `git push` a `main`. Dos: el trabajo «construir» instala Ruby, construye con `JEKYLL_ENV=production` y revisa con html-proofer; si falla, no se publica nada. Tres: el trabajo «publicar» sube el sitio a GitHub Pages. Cuatro: quien visita `rocioandrade.example` recibe la versión nueva. Aparte, en un pull request, `pages.yml` también corre: construye y pasa html-proofer, pero el trabajo «publicar» se salta; y el flujo `lighthouse.yml` construye y mide accesibilidad, SEO y rendimiento.* ([ver el diagrama](https://aaramirez.github.io/jekyll/16-proyecto-final.html#16-diagrama-3))

- **`construir`**: descarga el código, instala Ruby 3.3 y las gemas, configura Pages, construye con `JEKYLL_ENV=production`, revisa con `htmlproofer` y sube el resultado. Si cualquier paso falla, el trabajo termina en rojo y **no se publica nada**: la página en línea sigue siendo la anterior.
- **`publicar`**: solo corre si `construir` terminó bien y no en un pull request (`if: github.event_name != 'pull_request'`). Usa `actions/deploy-pages` y deja el sitio en su dirección.

Una razón para usar Actions y no la construcción clásica: la versión de Jekyll. La publicación clásica de GitHub Pages usa la versión que fija en su página de versiones, [pages.github.com/versions.json](https://pages.github.com/versions.json). Cuando la consulté para este capítulo (12 de diciembre de 2026), la última modificación era del 13 de agosto de 2025 y decía Jekyll 3.10.0 y Ruby 3.3.4. Este curso usa Jekyll 4.4.1 (la resuelta en el `Gemfile.lock` del proyecto, y la que corre en la acción) y varios complementos más nuevos. Con Actions, la versión es la tuya.

Para **medirlo** quedan dos cosas, y ambas ya están en el proyecto. La primera es `lighthouse.yml`, que en cada pull request mide cuatro páginas (inicio, proyectos, contacto y blog) con los umbrales de `lighthouserc.json`: accesibilidad y SEO mínimos de 0,9 como error; prácticas recomendadas de 0,9 y rendimiento de 0,8 como aviso. La segunda es lo que puedes medir en local. El sitio terminado, construido en esta máquina con Jekyll 4.4.1, genera 13 páginas HTML y Jekyll informa «done in» entre medio segundo y dos segundos, según la pasada, más `sitemap.xml`, `feed.xml` y `robots.txt`. Es un sitio chico: no esperes que tarde lo mismo con mil artículos.

### Práctica (en la terminal): Recorre la lista de verificación con comandos

Vas a comprobar con comandos varios de los puntos de `LISTA.md` sobre `cap16_proyecto_final/`. Necesitas Ruby y Jekyll como en el capítulo 2, y el proyecto de ejemplo, que descargas de [portafolio.zip](https://aaramirez.github.io/jekyll/portafolio.zip). Los comandos corren dentro de esa carpeta.

1. Construye en modo normal (desarrollo) y cuenta en cuántas páginas aparece el marcador de analítica. Debe ser cero.

```
# Windows (PowerShell)
cd cap16_proyecto_final
bundle exec jekyll build
(Select-String -Path (Get-ChildItem _site -Recurse -Filter *.html).FullName -Pattern 'GTM-XXXXXXX' -List).Count

# macOS y Linux
cd cap16_proyecto_final
bundle exec jekyll build
grep -rl "GTM-XXXXXXX" --include=*.html _site | wc -l
```

2. Construye en modo producción y repite la cuenta, y compara con el número de páginas HTML.

```
# Windows (PowerShell)
$env:JEKYLL_ENV = "production"
bundle exec jekyll build
(Select-String -Path (Get-ChildItem _site -Recurse -Filter *.html).FullName -Pattern 'GTM-XXXXXXX' -List).Count
(Get-ChildItem _site -Recurse -Filter *.html).Count
Remove-Item Env:JEKYLL_ENV

# macOS y Linux
JEKYLL_ENV=production bundle exec jekyll build
grep -rl "GTM-XXXXXXX" --include=*.html _site | wc -l
find _site -name '*.html' | wc -l
```

3. Comprueba que existen el mapa del sitio, el feed y la segunda página del blog.

```
# Windows (PowerShell)
Test-Path _site/sitemap.xml
Test-Path _site/feed.xml
Test-Path _site/blog/pagina2/index.html

# macOS y Linux
ls _site/sitemap.xml _site/feed.xml _site/blog/pagina2/index.html
```

4. Revisa el resultado con `html-proofer`. En macOS y Linux funciona tal cual; en Windows necesita la biblioteca libcurl, que no viene instalada, y sin ella el comando falla con «Could not open library 'libcurl'». Si te pasa, déjalo a la acción de GitHub (capítulo 11) o usa WSL (*Windows Subsystem for Linux*, un Linux dentro de Windows).

```
bundle exec htmlproofer ./_site --disable-external=true
```

**Qué observar:** medido en esta máquina, el paso 1 da 0 y el paso 2 da 13 de 13 páginas con el marcador: sin `production` el sitio no lleva analítica, y con ella la lleva toda página. El paso 3 da tres veces `True` (o las tres rutas en `ls`). Si tu paso 4 pasa, habrás comprobado a la vez los puntos de estructura, enlaces y recursos. Lo que **no** comprobó ningún comando es lo que dice «El menú vive solo en `_data/menu.yml`» o «sin tarjetas a mano»: eso se mira en el diff, como en el capítulo 15.

## Agregar la página cincuenta: la prueba de que es mantenible

Hay una prueba que dice si un sitio es mantenible, y es una sola: **¿puedes agregar la página cincuenta sin tocar las otras cuarenta y nueve ni las plantillas?** Un sitio de cincuenta páginas con el menú copiado en cada una necesita cincuenta ediciones por cada cambio. Uno bien hecho necesita agregar contenido y nada más.

En el portafolio, «la página cincuenta» es un proyecto nuevo de Rocío: «Aves del páramo», una serie de ilustraciones de 2026 que todavía está en curso. Para agregarlo hay que hacer exactamente dos cosas: una entrada en `_data/proyectos.yml` y una imagen en `assets/img/`. La entrada es esta:

```
- titulo: "Aves del páramo"
  slug: aves-del-paramo
  tipo: "Serie de ilustraciones"
  anio: 2026
  estado: en-curso
  imagen: aves-del-paramo-600.webp
  alt: "Formas verdes y doradas que sugieren aves entre la vegetación del páramo"
  resumen: "Una serie de ilustraciones de aves que viven por encima de los tres mil metros, en acuarela y tinta."
```

Fíjate en que la entrada tiene **ocho líneas** y dice `estado: en-curso`: es la palabra que la tarjeta del catálogo (`_includes/tarjeta-proyecto.html`) usa para mostrar la insignia «En curso». No hay que tocar la tarjeta ni la página de proyectos: la página los recorre con un `for`, ordenados por año, y la nueva aparece primero porque es de 2026.

*Diagrama: **La prueba de la página cincuenta.** A la izquierda, lo que cambia al agregar «Aves del páramo»: una entrada de ocho líneas en `_data/proyectos.yml` y la imagen `aves-del-paramo-600.webp`; además, `LISTA.md` y una línea de `exclude` en `_config.yml`, que son del capítulo y no del contenido (cinco archivos en total). En el centro, lo que no cambia: los layouts, los includes, los estilos, el menú, las páginas y los flujos de GitHub. A la derecha, el resultado en `/proyectos/`: aparece una tarjeta nueva con la insignia «En curso», y las otras tres siguen debajo. Agregar la página cincuenta no obligó a tocar ninguna plantilla.* ([ver el diagrama](https://aaramirez.github.io/jekyll/16-proyecto-final.html#16-diagrama-4))

Si te toca editar una plantilla para agregar contenido, hay un olor en el sitio. Vuelve al detector de olores del capítulo 12 y al archivo de instrucciones: probablemente el contenido está en el lugar equivocado (HTML escrito a mano en lugar de un dato), o la plantilla no tiene el parámetro que le falta.

### Práctica (en la terminal): La prueba de la página cincuenta con `git diff`

Vas a comparar las carpetas del capítulo 15 y del 16 para ver que lo único que cambia son un dato y una imagen, y a construir el sitio para ver la tarjeta nueva. Necesitas Git (basta para comparar dos carpetas, aunque no sean un repositorio) y el proyecto de ejemplo, que descargas de [portafolio.zip](https://aaramirez.github.io/jekyll/portafolio.zip). **Haz la comparación antes de construir**: si ya construiste alguna de las dos carpetas, borra su `_site` y su `.jekyll-cache`, o el diff los contará como archivos nuevos. Los comandos corren en la carpeta `portafolio`.

```
git diff --no-index --stat cap15_prompts_para_cambiar cap16_proyecto_final
git diff --no-index cap15_prompts_para_cambiar/_data/proyectos.yml cap16_proyecto_final/_data/proyectos.yml
```

Después construye la carpeta 16 y busca la insignia:

```
# Windows (PowerShell)
cd cap16_proyecto_final
bundle exec jekyll build
Select-String -Path _site/proyectos/index.html -Pattern 'En curso'

# macOS y Linux
cd cap16_proyecto_final
bundle exec jekyll build
grep -n 'En curso' _site/proyectos/index.html
```

**Qué observar:** el primer comando lista **5 archivos** (57 inserciones y 4 eliminaciones, medido aquí): `LISTA.md`, `README.md`, `_config.yml` (una línea, `LISTA.md` en `exclude`), `_data/proyectos.yml` (8 líneas) y la imagen `aves-del-paramo-600.webp`. Ninguno es un layout, un include o un estilo. El segundo muestra las ocho líneas de la entrada nueva. Al construir, `_site/proyectos/index.html` tiene cuatro tarjetas, y una línea con «En curso». `git diff --no-index` termina con código 1 cuando hay diferencias: no es un error.

> **En la práctica.** El sitio donde está este curso pasa la prueba cada vez que agrega un curso a su índice: el commit toca un solo archivo, `_data/catalogo.yml`, con unas pocas líneas, y ninguna plantilla. Sale de la misma idea del proyecto final: los contenidos que se repiten son datos, y los datos entran por un solo lugar. Es la diferencia entre un sitio que cada mes pide una tarde de trabajo y uno que, al cabo de años, sigue pidiendo un minuto por cambio. Este sitio lo hace desde 2015 con la construcción clásica de GitHub Pages; el tuyo, con Actions, lo hará igual.

## Lo que te llevas

**Un sitio que crece sin que crezca el trabajo de mantenerlo.** El proyecto final junta todo el curso en una lista que se puede comprobar: estructura sin copias, contenido en datos y colecciones, publicación con revisiones antes de publicar, analítica solo en producción, instrucciones y prompts versionados. Se construye pedido por pedido (un pedido, un diff, una revisión) y se publica con Actions, que construye, revisa y despliega. La prueba de que funciona es agregar la página cincuenta: una entrada de datos y una imagen, y el sitio la muestra sin tocar ninguna plantilla. Si hace falta editar plantillas para agregar contenido, algo está mal organizado y se corrige.

## Pruébate

### Pruébate

- **¿Qué dice la prueba de la página cincuenta?**
  Respuesta: Que agregar una página nueva (contenido) no debe obligar a tocar ninguna plantilla ni las páginas existentes. En el portafolio, «Aves del páramo» se agregó con una entrada en `_data/proyectos.yml` y una imagen.
- **Un cambio a `pages.yml` falla en el paso de `htmlproofer`. ¿Qué pasa con el sitio en línea?**
  Respuesta: Nada: el trabajo `construir` termina en rojo, `publicar` no corre y la página sigue siendo la versión anterior.
- **¿Por qué se usa GitHub Actions y no la construcción clásica de Pages en este proyecto?**
  Respuesta: Porque la clásica usa la versión de Jekyll que fija GitHub (3.10.0 cuando se consultó `pages.github.com/versions.json`), y el proyecto usa Jekyll 4.4. Con Actions la versión es la que pones en el `Gemfile`.
- **¿Qué dos comandos separados comprueban la regla de la analítica?**
  Respuesta: Construir sin `JEKYLL_ENV=production` y buscar el marcador, que no debe aparecer en ninguna página; y construir con él y buscarlo, que debe aparecer en todas.
- **¿Por qué se construye con el asistente «pedido por pedido» y no con un único pedido grande?**
  Respuesta: Porque cada pedido deja un diff pequeño que se puede revisar, comprobar y revertir solo; si algo sale mal, el error tiene un único pedido como sospechoso.
- **Para agregar un proyecto tienes que editar `proyectos.html`. ¿Qué indica?**
  Respuesta: Un olor: el contenido está donde no debe (HTML a mano en lugar de un dato) o a la plantilla le falta un parámetro. Se corrige antes de seguir, con el detector del capítulo 12.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un entorno de despliegue (*environment*) de GitHub y para qué sirve la línea `environment: github-pages` de `pages.yml`?
   Pista: busca «GitHub Actions environments deployment protection rules».
2. ¿Qué es un *pull request* de Dependabot y cómo se decide si aceptarlo?
   Pista: busca «Dependabot version updates pull request review».
3. ¿Qué cambia en un sitio cuando pasa de cincuenta páginas a cinco mil, y qué otras herramientas (Hugo, Eleventy) se diseñaron pensando en eso?
   Pista: busca «static site generator build time large sites».
4. ¿Qué es la caché de la red de distribución de contenido (CDN) que usa GitHub Pages y por qué un cambio puede tardar unos minutos en verse?
   Pista: busca «GitHub Pages CDN cache max-age».
5. ¿Qué licencia pondrías al código y al contenido de tu portafolio, y en qué se diferencian?
   Pista: busca «Creative Commons vs MIT license content code».

## Para saber más

### Para saber más

- [GitHub Pages: documentación](https://docs.github.com/en/pages) · publicar con una rama o con Actions, dominio propio y HTTPS, en inglés
- [Versiones de las dependencias de GitHub Pages](https://pages.github.com/versions.json) · qué versión de Jekyll y de cada complemento usa la construcción clásica
- [Jekyll: documentación](https://jekyllrb.com/docs/) · la referencia oficial, en inglés
- [html-proofer](https://github.com/gjtorikian/html-proofer) · el revisor de enlaces y HTML, en inglés
- [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci) · medir accesibilidad, SEO y rendimiento en cada pull request, en inglés
- [Aplicaciones web: cuándo un sitio estático no alcanza](https://aaramirez.github.io/aplicaciones-web/temario.html) · el siguiente paso si necesitas cuentas de usuario, pagos o datos que cambian a cada rato
