---
titulo: "Mantener el sitio: revisiones automáticas"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 11 de 16"
url: https://aaramirez.github.io/jekyll/11-mantener-y-verificar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Mantener el sitio: revisiones automáticas

*Un sitio con tres páginas se revisa con los ojos. Uno con cincuenta, no: un enlace roto, una imagen que ya no existe o una ruta mal escrita pasan sin que nadie los vea hasta que un visitante los encuentra. Este capítulo le pone al sitio de Rocío una máquina que revisa lo que se rompe siempre igual, antes de publicar. Primero, qué se rompe. Después, html-proofer, que lee la carpeta construida y busca enlaces e imágenes rotos, en cada push a main y en cada propuesta de cambio; Lighthouse CI, que mide accesibilidad y rendimiento en cada propuesta de cambio; y Dependabot, que avisa cuando una gema o una acción tiene versión nueva. Al final, cómo leer el registro cuando una construcción falla.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/11-mantener-y-verificar.html.

Hasta el capítulo anterior, el sitio de Rocío se publica solo cada vez que hace un **push** (*push*, «empujar»: enviar a GitHub los cambios que guardó con Git). Eso es una buena noticia y un riesgo: **también se publica solo cuando algo está roto**. Si borra una imagen que un artículo todavía usa, o cambia el `permalink` de un artículo que otro enlazaba, el flujo del capítulo 9 construye sin quejarse y entrega el sitio con el hueco.

> **Imagínalo así.** Piensa en la revisión de una casa antes de entregarla. Quien construye revisa lo que le importa en el momento, pero la inmobiliaria manda además a un inspector con una lista fija: las llaves abren, las ventanas cierran, el agua sale. El inspector no es más listo que el constructor; es **más constante**. Revisa lo mismo, en el mismo orden, en cada casa. En este capítulo, el inspector es una máquina que corre una lista fija sobre el sitio antes de entregarlo.

La carpeta de este capítulo es `cap11_mantener/`. Respecto de `cap10_dominio/`, agrega un paso `html-proofer` en `pages.yml` (que ahora corre también en cada **pull request**, *pull request*, «solicitud de cambio»: una propuesta de cambio en GitHub, hecha en una rama aparte antes de unirla a `main`, y en ese caso no publica), un flujo `lighthouse.yml` con su archivo de ajustes `lighthouserc.json`, la configuración de Dependabot en `.github/dependabot.yml` y una página `404.html`.

## Qué se rompe en un sitio que crece: enlaces, imágenes, rutas y estilos

Un sitio estático tiene la ventaja de que casi todo lo que puede fallar falla **igual**. Sirve hacer la lista:

- **Enlaces internos rotos.** Un enlace a `/blog/2025/cuentos-del-rio/` que se escribió a mano (la dirección real es `/blog/2025/como-ilustre-cuentos-del-rio/`), o que dejó de existir porque se cambió el `permalink` o se borró la página.
- **Imágenes rotas o sin texto alternativo.** El archivo cambió de nombre o de carpeta, o se agregó una imagen sin `alt`, algo que los lectores de pantalla necesitan (la accesibilidad del marcado está en [«Páginas web»](https://aaramirez.github.io/paginas-web/08-accesibilidad-del-marcado.html)).
- **Rutas que no llevan la `baseurl`.** El error del capítulo 9: funciona en tu computador y falla en el sitio de proyecto.
- **Enlaces a otros sitios que murieron.** Sitios que cierran, páginas que cambian de dirección. No es culpa tuya, pero la persona que hace clic lo ve igual.
- **Estilos que dejan de cargarse.** Un error de Sass que impide generar `estilos.css`, o una ruta mal escrita. La página sale sin diseño.
- **Cosas que faltan en la página.** La analítica olvidada del capítulo 10, una descripción que desapareció, una página sin `title`.
- **Errores de construcción.** Una etiqueta de Liquid sin cerrar, un include que no existe, una gema que no se instala.

Estas siete categorías tienen una cosa en común: **no necesitan criterio, solo constancia**. Una máquina las revisa mejor que una persona, y las revisa todas las veces. Y se reparten en tres lugares donde puede mirar la máquina: el resultado construido (`_site/`, donde se ven enlaces, imágenes y rutas), la página en un navegador (donde se miden accesibilidad y rendimiento) y el proceso de construcción (donde aparecen los errores).

Hay una trampa que conviene conocer desde ahora, porque ninguna de estas revisiones la ve. **No todos los errores detienen la construcción.** En esta máquina, un artículo con una línea mal escrita en su front matter (la ficha de datos entre rayas al inicio del archivo, escrita en **YAML**, *YAML Ain't Markup Language*, un formato de texto para datos; aquí, una descripción con comillas mal puestas) hizo que Jekyll imprimiera «Error: YAML Exception reading … _posts/2025-03-14-como-ilustre-cuentos-del-rio.md» y siguiera: la construcción terminó con éxito (código de salida 0). Pero el artículo no salió bien: Jekyll lo trató como si no tuviera front matter. Quedó en otra dirección (`/blog/2026/2025-03-14-como-ilustre-cuentos-del-rio/`, con la fecha de hoy y el nombre del archivo), sin título (en la lista del blog, un enlace vacío) y sin su descripción ni su imagen; y la dirección de siempre, `/blog/2025/como-ilustre-cuentos-del-rio/`, dejó de existir. `html-proofer` dio «finished successfully», porque nada enlazaba a la dirección vieja. Si algo la hubiera enlazado, sí habría fallado. La defensa es leer el registro de la construcción buscando la palabra `Error`, aunque la ejecución salga en verde.

*Diagrama: **Qué se rompe y quién lo mira.** Una tabla de tres columnas. A la izquierda, lo que se rompe: enlace interno roto, imagen perdida o sin `alt`, ruta sin `baseurl`, enlace externo muerto, estilo que no carga, algo que falta en la página y error de construcción. En el centro, el lugar donde se ve: la carpeta `_site/` construida, la página en un navegador y el registro de la construcción. A la derecha, la herramienta que lo revisa: `html-proofer` (enlaces, imágenes y rutas en `_site/`), Lighthouse CI (accesibilidad, rendimiento y SEO, *Search Engine Optimization*, optimización para buscadores, en el navegador) y el registro de la acción (errores de construcción). Una nota señala que un front matter roto puede dejar un artículo en otra dirección y sin título sin detener la construcción.* ([ver el diagrama](https://aaramirez.github.io/jekyll/11-mantener-y-verificar.html#11-diagrama-1))

## Revisar el resultado con `html-proofer`

**`html-proofer`** es una herramienta de línea de comandos, hecha en Ruby, que lee una carpeta de archivos HTML y revisa lo que hay en ellos. No lee tu código fuente de Jekyll: lee el **resultado**, `_site/`, que es lo que de verdad se entrega. Por defecto corre tres comprobaciones: enlaces (`Links`), imágenes (`Images`) y scripts (`Scripts`). La documentación de la herramienta las describe así: que cada enlace interno funcione (también las anclas, como `#contenido`), que cada imagen interna exista y tenga atributo `alt`, y que cada script interno exista.

Se instala como una gema, en un grupo aparte del `Gemfile` para que no se cargue al construir el sitio:

```
group :test do
  gem "html-proofer", "~> 4.4"
end
```

Este curso usa la serie 4.4 (4.4.3 en el ejemplo), porque la 5 exige Ruby 3.1 o más nuevo. Se corre sobre la carpeta construida:

```
bundle exec htmlproofer ./_site --disable-external=true
```

La opción `--disable-external=true` apaga la comprobación de enlaces **externos** (a otros sitios). Parece una pérdida, y es una decisión a favor de la estabilidad. Un enlace externo depende de un sitio que no controlas: puede estar caído un rato, limitar las consultas o bloquear a los programas. Si cada caída ajena detuviera tu publicación, aprenderías a ignorar el rojo. Los enlaces externos se revisan aparte, de vez en cuando, y los internos (los que sí controlas) en cada cambio.

Así respondió en esta máquina sobre `cap11_mantener/` construida para producción:

```
Running 3 checks (Images, Links, Scripts) in ["./_site"] on *.html files...
Checking 15 internal links
Checking internal link hashes in 13 files
Ran on 13 files!

HTML-Proofer finished successfully.
```

Y así, después de agregar a `contacto.md` un enlace a una dirección que no existe y una imagen sin `alt`, que además apunta a un archivo que no existe:

```
For the Images check, the following failures were found:

* At ./_site/contacto/index.html:102:

  image /assets/img/rocio-300.jpg does not have an alt attribute

* At ./_site/contacto/index.html:102:

  internal image /assets/img/rocio-300.jpg does not exist

For the Links > Internal check, the following failures were found:

* At ./_site/contacto/index.html:100:

  internally linking to /blog/2025/cuentos-del-rio/, which does not exist

HTML-Proofer found 3 failures!
```

Cada fallo dice **en qué archivo y en qué línea** del HTML construido, y qué pasó. La línea es de `_site/contacto/index.html`, no de `contacto.md`: ahí se ve que hay que traducir, pero el nombre de la carpeta (`contacto/`) y el texto del enlace suelen bastar para encontrar el origen. Cuando hay fallos, `html-proofer` termina con un código de salida distinto de cero, y ese código es lo que hace que una acción de GitHub se ponga en rojo.

Este paso vive en el flujo de publicación, **entre construir y subir**. Mira `cap11_mantener/.github/workflows/pages.yml`: el paso nuevo está dentro del trabajo `construir`, después de «Construir con Jekyll» y antes de «Subir el sitio construido»:

```
      - name: Revisar el resultado con html-proofer
        run: bundle exec htmlproofer ./_site --disable-external=true
```

Como `publicar` tiene `needs: construir` (capítulo 9), un sitio con enlaces o imágenes rotos **no se publica**: la página anterior sigue en línea hasta que se corrija. Esa es la idea del capítulo: que el fallo se vea antes de que lo vea el visitante.

Para que el fallo se vea aún más temprano, `pages.yml` cambia en tres lugares respecto del capítulo 9. El primero es el disparador: además del push a `main` y del botón «Run workflow», corre en cada pull request hacia `main`:

```
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:
```

El segundo es una condición en el trabajo `publicar`:

```
  publicar:
    needs: construir
    if: github.event_name != 'pull_request'
```

`github.event_name` dice qué evento disparó la ejecución. Así, un pull request **construye y revisa, pero no publica**: `construir` corre completo (con `html-proofer`) y `publicar` se salta. Solo un push a `main`, o el botón, entrega el sitio. Con un enlace roto, el pull request queda en rojo antes de que alguien lo una.

El tercer cambio, más discreto, está en la `concurrency` (la del capítulo 9, que impide dos publicaciones a la vez): pasa de `group: pages` a `group: pages-${{ github.ref }}`, un grupo por rama. Según la documentación de GitHub, en un mismo grupo solo puede haber una ejecución pendiente, y una pendiente nueva reemplaza a la anterior. Con un solo grupo, un pull request podía reemplazar a una publicación de `main` que esperaba su turno. Con un grupo por rama, un pull request no cancela una publicación pendiente de `main`.

Dos cosas más que saber de `html-proofer`:

- **Las rutas de una subcarpeta.** Si el sitio se construye con una `baseurl` como `/portafolio` (un sitio de proyecto), `html-proofer` busca en el disco `/portafolio/assets/…` y no lo encuentra, porque la carpeta `_site/` no está dentro de `/portafolio/`. En esta máquina, esa construcción produjo falsos fallos («internal image /portafolio/assets/img/… does not exist»). La herramienta tiene una opción, `--swap-urls`, para reescribir el prefijo antes de revisar; consulta su documentación según tu caso. En un sitio de usuario, como el de Rocío, con la `baseurl` vacía, no hace falta nada.
- **`alt` vacío es válido.** Por omisión, `<img alt="">` pasa, porque es la forma correcta de marcar una imagen decorativa. Lo que se marca es la imagen **sin** el atributo.

**En Windows**, `html-proofer` necesita la biblioteca `libcurl`. En esta máquina, al correrlo por primera vez falló con «Could not open library 'libcurl'», y hubo que ponerla al alcance de Ruby. En Linux y en las ejecuciones de GitHub Actions, la biblioteca ya viene, y no hace falta hacer nada. Lo más simple en Windows es no pelearte con eso: deja la revisión a la acción de GitHub (corre igual en cada push y en cada pull request) o usa WSL (*Windows Subsystem for Linux*, un Linux dentro de Windows) y corre allí los comandos de macOS y Linux. (Un aviso que sí aparece en Windows, «Process.fork is not supported by this Ruby», es inofensivo.)

*Diagrama: **La revisión antes de publicar.** Un flujo de izquierda a derecha con dos trabajos. El trabajo «construir» corre en tres casos: un push a `main`, un pull request hacia `main` y el botón «Run workflow». Sus pasos: «descargar el código», «instalar Ruby y las gemas», «configurar Pages», «construir con Jekyll» (`JEKYLL_ENV=production`), «revisar con `html-proofer`» (resaltado) y «subir el sitio construido». En el trabajo «publicar», que lleva `needs: construir` y `if: github.event_name != 'pull_request'`: «publicar en GitHub Pages». Una compuerta entre el paso de revisión y lo que sigue: si `html-proofer` encuentra fallos (código de salida distinto de cero), el trabajo termina en rojo, no se sube el artefacto y «publicar» no se ejecuta; la página en línea sigue siendo la anterior. Si todo está bien, un push a `main` sigue hasta publicar; en un pull request, «publicar» se salta y no entrega nada.* ([ver el diagrama](https://aaramirez.github.io/jekyll/11-mantener-y-verificar.html#11-diagrama-2))

### Práctica (en la terminal): Deja que `html-proofer` te diga qué rompiste

Vas a revisar el sitio de Rocío, romperlo a propósito y leer el informe. Trabaja en una **copia** de `cap11_mantener/`, no en la original. En macOS y Linux, los comandos funcionan tal cual. En Windows, `html-proofer` necesita `libcurl` (mira la nota de arriba): ahí corre solo la construcción, y la revisión (la última línea de macOS y Linux) la haces en WSL o la dejas a la acción de GitHub.

```
# Windows (PowerShell)
Copy-Item -Recurse cap11_mantener prueba-proofer
cd prueba-proofer
bundle install
$env:JEKYLL_ENV = "production"
bundle exec jekyll build
Remove-Item Env:JEKYLL_ENV

# macOS y Linux
cp -r cap11_mantener prueba-proofer
cd prueba-proofer
bundle install
JEKYLL_ENV=production bundle exec jekyll build
bundle exec htmlproofer ./_site --disable-external=true
```

1. Lee la salida de la primera revisión.
2. Abre `contacto.md` y agrega al final dos líneas: `Mira mi [proceso](/blog/2025/cuentos-del-rio/).` y `<img src="/assets/img/rocio-300.jpg" width="300" height="200">`.
3. Vuelve a construir y a correr `html-proofer`, con los mismos dos comandos de construcción y revisión. (En Windows, construye y abre `_site/contacto/index.html` para ver ahí la imagen y el enlace; la lista de fallos es la que dan macOS, Linux, WSL o la acción.)
4. Corrige el enlace (usa `/blog/2025/como-ilustre-cuentos-del-rio/`), cambia la imagen a una que exista (`/assets/img/rocio-400.jpg`) con `alt="Retrato de Rocío"`, y repite.

**Qué observar:** en esta máquina, la revisión limpia terminó con «HTML-Proofer finished successfully» después de revisar 15 enlaces internos en 13 archivos. Con los dos cambios, dio tres fallos: la imagen sin `alt`, la imagen que no existe y el enlace interno roto, cada uno con su archivo y su línea; y el comando terminó con código 1. El número de enlaces y de archivos cambia si cambias el sitio. Cuando termines, borra la carpeta `prueba-proofer`.

## Accesibilidad y rendimiento con Lighthouse en la integración continua

**Lighthouse** es la herramienta de Google que ya usaste en las herramientas del navegador en «Páginas web»: abre una página en un Chrome, la mide y da notas de 0 a 100 en cuatro categorías (rendimiento, accesibilidad, buenas prácticas y SEO). **Lighthouse CI** (*Continuous Integration*, integración continua) es el mismo programa, pero para correr **solos, en cada cambio**, con un archivo de umbrales: si una nota baja de lo que acordaste, el flujo falla. Qué mide el rendimiento a fondo (las Core Web Vitals) está en el capítulo de [rendimiento de «Frontend»](https://aaramirez.github.io/frontend/10-rendimiento.html); aquí solo se automatiza.

En el ejemplo corre en cada pull request, la propuesta de cambio de la que se habló al empezar. Es el momento ideal para revisar, porque todavía no se publicó nada. (Las ramas y los pull requests están en [«DevOps»](https://aaramirez.github.io/devops/02-git.html).) El flujo es `cap11_mantener/.github/workflows/lighthouse.yml`:

```
name: Lighthouse

on:
  pull_request:

permissions:
  contents: read

jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - name: Descargar el código
        uses: actions/checkout@v7

      - name: Instalar Ruby y las gemas
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.3"
          bundler-cache: true

      - name: Construir con Jekyll
        run: bundle exec jekyll build
        env:
          JEKYLL_ENV: production

      - name: Instalar Node
        uses: actions/setup-node@v7
        with:
          node-version: 22

      - name: Medir con Lighthouse CI
        run: npx --yes @lhci/cli@0.17.x autorun
```

Construye el sitio (igual que antes) e instala **Node** (*Node.js*, el entorno que ejecuta programas escritos en JavaScript fuera del navegador), donde corre Lighthouse CI (solo en el ejecutor de GitHub: no necesitas Node en tu computador, y no hay que instalar Docker). El comando `npx` (*Node Package eXecute*, «ejecutar un paquete de Node») baja Lighthouse CI y lo corre en el momento, sin instalarlo. Después corre `lhci autorun`, que mide las páginas, compara con los umbrales y, si quieres, sube los informes. Lo que mide y qué exige se escribe en `lighthouserc.json`, en la raíz:

```
{
  "ci": {
    "collect": {
      "staticDistDir": "./_site",
      "url": ["index.html", "proyectos/index.html", "contacto/index.html", "blog/index.html"],
      "numberOfRuns": 1
    },
    "assert": {
      "assertions": {
        "categories:accessibility": ["error", { "minScore": 0.9 }],
        "categories:seo": ["error", { "minScore": 0.9 }],
        "categories:best-practices": ["warn", { "minScore": 0.9 }],
        "categories:performance": ["warn", { "minScore": 0.8 }]
      }
    },
    "upload": { "target": "temporary-public-storage" }
  }
}
```

Cómo se lee, con la documentación de Lighthouse CI en la mano:

- **`collect`** dice qué medir. `staticDistDir` apunta a la carpeta construida, y Lighthouse CI levanta un servidor local solo para medirla; `url` lista las páginas, relativas a esa carpeta; `numberOfRuns` es cuántas veces medir cada una (por omisión son 3; una sola es más rápida pero más variable).
- **`assert`** dice qué exigir. Cada línea nombra una categoría, un **nivel** (`error` detiene el flujo; `warn` solo avisa) y una nota mínima de 0 a 1. Aquí, accesibilidad y SEO son obligatorios (0,9 mínimo) y rendimiento y buenas prácticas solo avisan. Esa asimetría es una decisión: la accesibilidad es algo que debes cumplir, mientras que el rendimiento varía de una corrida a otra.
- **`upload`** dice dónde dejar los informes. `temporary-public-storage` los sube a un almacenamiento **público y temporal**: cualquiera que tenga el enlace puede abrir el informe. La documentación lo advierte; para un portafolio es aceptable, y para algo privado no.

Esto es lo que midió en esta máquina sobre `cap11_mantener/` construido para producción (una corrida por página): la portada, `contacto/` y todas las categorías sacaron 100; `proyectos/` y `blog/` sacaron 100 en accesibilidad, buenas prácticas y SEO, y 96 en rendimiento. Con los umbrales de arriba, las cuatro páginas pasaron. Los números de rendimiento cambian con el computador y de una corrida a otra.

Y un contraste útil. Con los cambios de la práctica anterior (un enlace roto y una imagen sin `alt` que además no existe), Lighthouse CI midió en `contacto/` accesibilidad 94, buenas prácticas 96 y SEO 92: las notas bajaron, pero se quedaron sobre el umbral de 0,9 y ningún aserto falló. `html-proofer`, con el mismo cambio, dio tres fallos. Las dos herramientas **no se reemplazan**: una cuenta cosas concretas y exactas (este enlace no existe), y la otra mide una nota general con umbrales que tú eliges.

Dos precisiones sobre el flujo. Primero, el `@0.17.x` fija una serie de versiones de Lighthouse CI: acepta los parches de esa serie y no salta a otra por sorpresa. Como está escrito dentro de un comando, **Dependabot no lo ve** (la siguiente sección lo explica): si algún día quieres otra serie, la cambias tú. Segundo, mira qué no hay en este flujo: no corre `html-proofer`, y no hace falta, porque esa revisión vive en `pages.yml`, que corre también en cada pull request (`on: pull_request`, visto arriba). Un pull request con un enlace roto, entonces, queda en **rojo** en `construir`, aunque `publicar` se salte por su `if` y no entregue nada. Los dos flujos corren a la vez, cada uno con su resultado, y el pull request muestra las dos marcas.

*Diagrama: **Lighthouse CI en cada pull request.** Cinco participantes con líneas de vida: una persona, el repositorio, el flujo `lighthouse.yml`, el servidor local de Lighthouse CI y la pantalla del pull request. ① La persona abre un pull request. ② El repositorio dispara `lighthouse.yml` (y también `pages.yml`, que construye y revisa con `html-proofer`; esta figura sigue solo el primero). ③ El flujo construye el sitio con `JEKYLL_ENV=production`, instala Node y corre `lhci autorun`. ④ `lhci` levanta un servidor local sobre `_site/` y mide cuatro páginas con Chrome. ⑤ Compara las notas con `lighthouserc.json`: accesibilidad y SEO en nivel `error`, rendimiento y buenas prácticas en `warn`. ⑥ El resultado vuelve al pull request como una marca verde o roja. Una nota: «`upload` publica el informe en un almacenamiento público y temporal».* ([ver el diagrama](https://aaramirez.github.io/jekyll/11-mantener-y-verificar.html#11-diagrama-3))

## Actualizar Jekyll y las gemas sin sorpresas

Un sitio que no se toca durante un año acumula versiones viejas: Jekyll, sus complementos, las acciones de GitHub. Actualizar de golpe, después de mucho tiempo, es la forma de que algo se rompa y no sepas qué. Actualizar **un poco, seguido, con revisiones automáticas**, es la forma de que casi nunca pase nada.

Dos archivos controlan las versiones de las gemas, y conviene no confundirlos:

- El **`Gemfile`** dice qué rangos aceptas. `gem "jekyll", "~> 4.4"` significa «4.4 o más nueva, pero menor que 5.0»: acepta parches y versiones menores, y se detiene antes de un cambio mayor.
- El **`Gemfile.lock`** dice qué versiones exactas se instalaron (Jekyll 4.4.1, kramdown 2.6.1, Liquid 4.0.4, y así). Es el que hace que tu computador y el ejecutor de GitHub construyan igual. Se actualiza solo cuando tú lo pides.

Para ver qué hay de nuevo, Bundler tiene `bundle outdated`. Sobre `cap11_mantener/`, el 12 de diciembre de 2026, listó entre otras: `html-proofer` 4.4.3 con 5.2.3 disponible (el `Gemfile` pide `~> 4.4`, así que no la tomará), `jekyll-sass-converter` 3.0.0 con 3.1.0, `liquid` 4.0.4 con 5.14.1 y `sass-embedded` 1.69.5 con 1.109.0. Jekyll mismo, en 4.4.1, no aparecía: ya era la última. Las gemas que están dentro de lo que permite el `Gemfile` se actualizan con:

```
bundle update jekyll
bundle exec jekyll build
```

Y si prefieres actualizar todas las gemas dentro de sus rangos, sin saltar a una mayor, `bundle update`. Cambia el `Gemfile.lock`; construye, prueba y guarda el cambio con un **commit** (*commit*, un guardado de tus cambios, con una nota, en el historial de Git). Dos cuidados: lee la lista de cambios del proyecto antes de pasar a una versión **mayor** (de Jekyll 4 a 5, de Liquid 4 a 5), porque ahí es donde aparecen incompatibilidades; y si publicas con la construcción clásica, recuerda que GitHub usa sus propias versiones (capítulo 9), así que nada de esto cambia lo que se publica.

Hacerlo a mano funciona, pero se olvida. **Dependabot** es un servicio de GitHub que lo hace por ti: revisa cada cierto tiempo si hay versiones nuevas de tus dependencias, y por cada una **abre un pull request** que cambia el archivo correspondiente. Se configura con un archivo, `.github/dependabot.yml`, y el de Rocío vigila dos cosas:

```
version: 2
updates:
  - package-ecosystem: bundler
    directory: "/"
    schedule:
      interval: weekly
  - package-ecosystem: github-actions
    directory: "/"
    schedule:
      interval: weekly
```

`bundler` es el ecosistema de las gemas de Ruby (lee el `Gemfile` y el `Gemfile.lock`) y `github-actions` es el de las acciones que usan tus flujos (`actions/checkout@v7`, `ruby/setup-ruby@v1`, y las demás). Una vez por semana, Dependabot compara y, si hay algo, abre un pull request por cada actualización. Cada uno dispara los dos flujos de revisión del ejemplo: `pages.yml` (que construye el sitio y corre `html-proofer`, sin publicar) y `lighthouse.yml`. Así, una actualización que rompa la construcción o deje un enlace roto sale en rojo. Tú lees el pull request, miras el resultado y lo unes o lo cierras.

Lo que Dependabot **no** ve son versiones escritas dentro de un comando: `npx --yes @lhci/cli@0.17.x` en `lighthouse.yml` o `ruby-version: "3.3"` son texto para él. Esas se actualizan a mano, y conviene anotar una fecha para revisarlas.

*Diagrama: **El ciclo de actualizar sin sorpresas.** Un ciclo con cinco pasos. ① Dependabot revisa cada semana el `Gemfile` y los flujos. ② Si hay una versión nueva, abre un pull request que cambia `Gemfile.lock` o la versión de una acción. ③ El pull request dispara las revisiones automáticas: se construye el sitio, corre `html-proofer` (en `pages.yml`) y corre Lighthouse CI. ④ Una persona lee el resultado: verde, se une a `main`; rojo, se lee el registro y se corrige o se cierra. ⑤ Al unirse a `main`, el flujo de publicación construye, revisa con `html-proofer` y publica. A un costado, la lista de lo que Dependabot no ve: versiones escritas dentro de un comando, como `@lhci/cli@0.17.x`.* ([ver el diagrama](https://aaramirez.github.io/jekyll/11-mantener-y-verificar.html#11-diagrama-4))

### Práctica (en la terminal): Mira qué versiones están desactualizadas

Vas a pedirle a Bundler la lista de gemas con versiones nuevas y a distinguir las que tu `Gemfile` deja pasar de las que no. No cambia nada.

```
cd cap11_mantener
bundle install
bundle outdated
```

1. Mira las columnas `Current` (la del `Gemfile.lock`), `Latest` (la última publicada) y `Requested` (lo que pide tu `Gemfile`).
2. Busca `jekyll` y `html-proofer`.
3. Para las que tienen `Requested` vacío, piensa: ¿las eligió el `Gemfile` o las trajo otra gema?

**Qué observar:** el 12 de diciembre de 2026, `html-proofer` mostraba 4.4.3 en `Current` y 5.2.3 en `Latest`, con `~> 4.4` en `Requested`: la serie 5 existe pero tu `Gemfile` no la deja entrar, a propósito. `jekyll` no figuraba: estaba al día. La mayoría de las gemas de la lista no tienen `Requested` porque las trajo otra gema (por ejemplo `liquid`, que trae Jekyll): se actualizan con `bundle update` mientras Jekyll lo permita. Tu lista será distinta si la corres otro día, y eso es lo que hace útil a Dependabot.

## Un sitio que falla al construir: leer el registro de la acción

Tarde o temprano, una ejecución sale en rojo. La reacción útil es leer **en orden** y no adivinar. El **registro** (*log*) de una ejecución es el texto que escribió cada paso. Para llegar a él, en la pestaña «Actions» del repositorio, entras a la ejecución, eliges el trabajo que falló (`construir`) y abres el paso marcado en rojo. La receta, de arriba abajo:

1. **Busca el primer paso en rojo.** Los siguientes suelen estar «omitidos» y no dicen nada. El trabajo `publicar` también aparece sin correr, y está bien: es lo que debe pasar.
2. **Despliega ese paso y busca la primera línea de error**, que suele empezar por `Error`, `Liquid Exception` o el nombre de la herramienta. Lo que viene después, una cascada de líneas `from C:/…`, es el recorrido interno de Ruby: no hace falta leerlo.
3. **Anota el archivo y la línea** que el mensaje nombra.
4. **Reproduce en local.** `bundle exec jekyll build` (con `JEKYLL_ENV=production` si el error es de producción) debe dar el mismo mensaje. Si quieres el recorrido completo, `--trace`.
5. **Corrige, prueba y haz push.** Cada push repite el flujo. Para repetir sin cambiar nada, el botón «Re-run jobs» o el `workflow_dispatch` que tiene `pages.yml`.

Los mensajes que más aparecen, medidos en esta máquina sobre una copia de `cap11_mantener/` con el error puesto a propósito:

| Qué pasó | Qué dice el registro | Qué hacer |
|---|---|---|
| Una etiqueta `{% if %}` sin cerrar en el layout base | `Liquid Exception: Liquid syntax error (line 26): 'if' tag was never closed in …/_layouts/base.html` | Abrir el archivo en esa línea y agregar el `{% endif %}` |
| Un include con el nombre mal escrito | `Liquid Exception: Could not locate the included file 'pie-de-pagina.html' in any of ["…/_includes"]…` | Corregir el nombre o crear el archivo |
| Una gema en el `Gemfile` sin instalar | `Could not find gem 'jekyll-archives' in locally installed gems.` (Bundler) | Instalarla con `bundle install` y guardar el `Gemfile.lock` |
| Un `Gemfile.lock` hecho en Windows, sin la plataforma Linux | `Your bundle only supports platforms ["x64-mingw32"] but your local platform is x86_64-linux.` seguido de `bundle lock --add-platform x86_64-linux` | Correr ese comando y guardar el `Gemfile.lock` |
| Un enlace o una imagen rotos | `internally linking to /blog/…, which does not exist` (html-proofer) | Corregir la dirección; el informe da archivo y línea |
| Un front matter con YAML mal formado | `Error: YAML Exception reading …/_posts/….md: … did not find expected key` (la construcción **sigue**, y el artículo cambia de dirección y pierde su título) | Corregir el YAML: comillas, dos puntos, sangría |

La última fila repite algo que ya se dijo: no todo error es un rojo. Si la ejecución sale en verde pero algo se ve mal, abre el paso «Construir con Jekyll» y busca la palabra `Error`: ese mensaje sí está ahí. Compara además las direcciones del mapa del sitio con las que esperabas.

*Diagrama: **Cómo leer una ejecución en rojo.** Una captura esquemática de la pantalla de una ejecución. A la izquierda, los trabajos: «construir» con una cruz roja y «publicar» en gris, omitido. A la derecha, los pasos de «construir» en lista: «Descargar el código» y «Instalar Ruby y las gemas» con marca verde, «Configurar Pages» con marca verde, «Construir con Jekyll» con cruz roja y desplegado, y «Revisar con html-proofer» y «Subir el sitio construido» en gris. Dentro del paso rojo, el registro, con tres anotaciones numeradas: ① la primera línea que dice `Liquid Exception`, ② el nombre del archivo y la línea, ③ la cascada de líneas `from …` que no hace falta leer. Debajo, el último paso de la receta: reproducir en local con `bundle exec jekyll build`.* ([ver el diagrama](https://aaramirez.github.io/jekyll/11-mantener-y-verificar.html#11-diagrama-5))

> **Laboratorio interactivo: La revisión automática: rompe un enlace, haz push y mira la acción en rojo con el error exacto**
>
> Elige qué rompes (un enlace, una imagen sin `alt`, un include, el `Gemfile.lock`) y cómo llega el cambio: un push a `main` o un pull request (que dispara los dos flujos, `pages.yml` y `lighthouse.yml`). Pulsa «Hacer push» y mira la ejecución: qué pasos salen en verde, cuál sale en rojo, el registro con el error exacto y si «publicar» se ejecuta. Después, corrige y vuelve a empujar. El laboratorio simula las ejecuciones; los mensajes son los medidos en `cap11_mantener`.
>
> Simulado. Los pasos son los de los dos flujos de `cap11_mantener`: `pages.yml` corre en un push a main y también en un pull request (construye y revisa, pero en el pull request no publica), y `lighthouse.yml` corre solo en un pull request. Los mensajes de error son los que dieron Jekyll, Bundler y html-proofer 4.4.3 en esa carpeta con el mismo error puesto a propósito (las rutas del disco se abrevian con «…»). Las notas de Lighthouse de la tercera opción también se midieron ahí.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/11-mantener-y-verificar.html#11-lab-1

### Práctica (en la terminal): Lee un error de construcción y compara con el mapa del sitio

Vas a romper una copia del sitio de tres maneras distintas, una por una, y a leer qué dice Jekyll y si la construcción se detiene. Trabaja en una copia, no en la original.

```
# Windows (PowerShell)
Copy-Item -Recurse cap11_mantener prueba-errores
cd prueba-errores
bundle install
bundle exec jekyll build

# macOS y Linux
cp -r cap11_mantener prueba-errores
cd prueba-errores
bundle install
bundle exec jekyll build
```

1. Abre `_layouts/base.html` y cambia `{% include pie.html %}` por `{% include pie-de-pagina.html %}`. Construye con `bundle exec jekyll build` y lee el mensaje. Devuelve el cambio.
2. En el mismo archivo, escribe `{% if page.title %}` antes de `<main id="contenido">` y no lo cierres. Construye y lee el mensaje. Devuelve el cambio.
3. Abre `_posts/2025-03-14-como-ilustre-cuentos-del-rio.md` y cambia en el front matter `description: "` por `description: "mal: "`. Construye con `JEKYLL_ENV=production`. Fíjate en si el mensaje aparece y en si la construcción terminó. Mira qué carpetas hay dentro de `_site/blog/` y qué direcciones tiene `_site/sitemap.xml`.

**Qué observar:** en esta máquina, el caso 1 dio «Liquid Exception: Could not locate the included file 'pie-de-pagina.html' in any of […/_includes]», con el nombre del archivo y de la carpeta donde lo buscó; el caso 2 dio «Liquid syntax error (line 26): 'if' tag was never closed in …/_layouts/base.html». En los dos, la construcción se detuvo y no se escribió el sitio completo. El caso 3 dio «Error: YAML Exception reading …/_posts/2025-03-14-como-ilustre-cuentos-del-rio.md: … did not find expected key», pero la construcción terminó con éxito. El mapa del sitio siguió con 12 direcciones, pero una era distinta: `/blog/2026/2025-03-14-como-ilustre-cuentos-del-rio/` en lugar de `/blog/2025/como-ilustre-cuentos-del-rio/`, y en `_site/blog/` la carpeta `2025/` ya no tenía ese artículo. Un registro verde no es lo mismo que un sitio correcto. Borra la carpeta `prueba-errores` al terminar.

## Lo que te llevas

**Que una máquina revise lo que se rompe siempre igual.** Un sitio que crece rompe enlaces, imágenes, rutas y estilos de formas repetibles, y todo eso se puede revisar sin criterio. `html-proofer` (4.4.3, con `--disable-external=true`) lee `_site/` y falla con archivo y línea si un enlace o una imagen interna no existe o una imagen no tiene `alt`; como vive dentro del trabajo `construir`, un sitio roto no llega a `publicar`. `pages.yml` corre también en cada pull request, así que el enlace roto sale en rojo antes de unir el cambio, y `publicar`, con su `if`, solo corre con el push a `main`. Lighthouse CI corre en cada pull request, construye el sitio y exige accesibilidad y SEO de al menos 0,9 según `lighthouserc.json`. Dependabot abre un pull request por cada versión nueva de una gema o una acción. Y cuando una ejecución sale en rojo, se lee en orden: primer paso rojo, primera línea de error, archivo y línea, reproducir en local. Ten presente lo que ninguna revisión ve: un front matter roto puede dejar un artículo en otra dirección y sin título con la construcción en verde. En el capítulo siguiente, qué hace que un sitio se pueda mantener antes de que algo se rompa.

## Pruébate

### Pruébate

- **¿Por qué `html-proofer` revisa `_site/` y no los archivos fuente de Jekyll?**
  Respuesta: Porque `_site/` es lo que de verdad se entrega: las rutas, los enlaces y las imágenes ya están resueltos por Liquid, `relative_url` y los permalinks. En el código fuente solo hay plantillas.
- **¿Para qué sirve `--disable-external=true` y qué se pierde con ella?**
  Respuesta: Apaga la revisión de enlaces a otros sitios, que dependen de terceros y hacen fallar la publicación por motivos ajenos. Se pierde la detección automática de enlaces externos muertos, que conviene revisar aparte de vez en cuando.
- **¿Qué pasa con un enlace roto en un pull request y por qué no se publica el sitio de un pull request?**
  Respuesta: `pages.yml` corre también con `pull_request`: construye y corre `html-proofer`, que falla, y el pull request queda en rojo. El trabajo `publicar` lleva `if: github.event_name != 'pull_request'`, así que se salta: solo un push a `main` (o el botón «Run workflow») entrega el sitio.
- **¿Qué es un pull request y por qué es el momento ideal para revisar?**
  Respuesta: Una propuesta de cambio en GitHub: alguien muestra sus cambios en una rama aparte antes de unirlos a `main`. Es ideal porque todavía no se publicó nada y las revisiones automáticas corren sobre lo propuesto.
- **¿Qué significa `@0.17.x` en `npx --yes @lhci/cli@0.17.x` y por qué Dependabot no lo ve?**
  Respuesta: Fija la serie 0.17 de Lighthouse CI: acepta sus parches, pero no una serie posterior. Sigue el esquema de versionado semántico (mayor.menor.parche), donde un cambio de versión mayor puede romper cosas. Dependabot no lo ve porque está escrito dentro de un comando, no en un `Gemfile` ni en una acción.
- **¿Qué diferencia hay entre `error` y `warn` en `lighthouserc.json`?**
  Respuesta: `error` hace fallar el flujo si la nota queda por debajo del mínimo; `warn` solo lo anota en el registro y deja pasar.
- **¿Qué significa `gem "html-proofer", "~> 4.4"` y por qué no instala la 5.2.3?**
  Respuesta: Acepta 4.4 o más nueva pero menor que 5.0; la 5.2.3 es una versión mayor y queda fuera del rango.
- **Una ejecución sale en rojo. ¿Cuál es el primer paso que debes mirar y qué buscas en él?**
  Respuesta: El primer paso marcado en rojo; en su registro, la primera línea de error, con el nombre del archivo y la línea, y se ignora la cascada de líneas `from …`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **código de salida** (*exit code*) de un programa y por qué un cero significa «todo bien» y cualquier otro número, «algo falló»?
   Pista: busca «exit status 0 convention».
2. ¿Qué son las **Core Web Vitals** y qué miden las notas de rendimiento de Lighthouse?
   Pista: busca «web.dev Core Web Vitals».
3. ¿Qué diferencia hay entre integración continua, entrega continua y despliegue continuo?
   Pista: busca «CI vs CD vs CD».
4. ¿Cuánto tiempo guarda Lighthouse CI los informes en `temporary-public-storage` y qué alternativa hay para guardarlos de forma privada?
   Pista: busca «lhci temporary-public-storage» y «lhci server».
5. ¿Cuánto tiempo conserva GitHub un **artefacto** (*artifact*) de una ejecución y cómo se descarga para inspeccionarlo?
   Pista: busca «GitHub Actions artifacts retention».
6. ¿Qué es **Chrome sin interfaz** (*headless Chrome*) y por qué Lighthouse CI lo necesita en un servidor sin pantalla?
   Pista: busca «headless Chrome».

## Para saber más

### Para saber más

- [html-proofer](https://github.com/gjtorikian/html-proofer) · el repositorio de la herramienta: comprobaciones, opciones y ejemplos, en inglés
- [Lighthouse CI: empezar](https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/getting-started.md) · el recorrido oficial para medir en cada cambio, en inglés
- [Lighthouse CI: configuración](https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md) · collect, assert y upload con todas sus opciones, en inglés
- [Referencia de opciones de Dependabot](https://docs.github.com/es/code-security/dependabot/working-with-dependabot/dependabot-options-reference) · los ecosistemas, los horarios y lo demás, en español
- [Jekyll con GitHub Actions](https://jekyllrb.com/docs/continuous-integration/github-actions/) · la guía de Jekyll para la integración continua, en inglés
- [Bundler: bundle outdated](https://bundler.io/man/bundle-outdated.1.html) · cómo ver qué gemas tienen versiones nuevas, en inglés
