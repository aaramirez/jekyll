---
titulo: "Publicar en GitHub Pages"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 09 de 16"
url: https://aaramirez.github.io/jekyll/09-github-pages.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Publicar en GitHub Pages

*Tu portafolio ya se ve bien en localhost:4000, pero nadie más lo puede abrir. Este capítulo lo publica gratis y hace que cada push al repositorio lo vuelva a publicar. Primero, las dos clases de sitio de GitHub Pages: de usuario y de proyecto. Después, las dos formas de construirlo: la clásica, que lo hace GitHub con sus propias versiones, y la de GitHub Actions, que lo hace un flujo tuyo con cualquier versión. Al final, el error que más se repite, las rutas que se rompen cuando el sitio vive en una subcarpeta, y el archivo vacío que apaga Jekyll.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/09-github-pages.html.

Hasta aquí, el sitio de Rocío vive en una carpeta de su computador. Con `bundle exec jekyll serve` lo ve ella, en `http://localhost:4000`, y nadie más. (**Bundler**, el gestor de las gemas de Ruby, es quien arranca Jekyll con las versiones que dice el `Gemfile`.) Publicar es dejar que otro computador, siempre encendido, construya el sitio y lo entregue a quien lo pida. Y lo ideal es que cada **push** (*push*, «empujar»: enviar a GitHub los cambios que guardaste con Git) lo publique de nuevo.

> **Imagínalo así.** Piensa en la imprenta de un barrio. Tú llevas el original (tu texto, tus plantillas, tus datos); la imprenta lo convierte en folletos (el HTML) y los pone en el mostrador. Hay dos formas de trabajar con ella. En la primera, dejas el original y la imprenta usa su máquina de siempre, la que tiene, con las tintas que tiene: es barata y no preguntas nada, pero no puedes pedirle una tinta especial. En la segunda, le dejas tus propias instrucciones escritas («usa esta máquina, esta tinta, esta revisión») y ella las sigue. GitHub Pages es esa imprenta, y las dos formas son las dos construcciones de este capítulo.

La carpeta de este capítulo es `cap09_github_pages/`. Respecto de `cap08_estilos/`, agrega tres cosas: un `Gemfile` con Jekyll 4.4 y los complementos que usará el sitio, un flujo en `.github/workflows/pages.yml` que construye y publica, y la `url` final de github.io en `_config.yml`.

**Publicar exige una cuenta gratuita de GitHub.** Con ella, GitHub Pages publica los repositorios públicos sin costo. Todo lo que está en el repositorio, incluido el código fuente, lo puede leer cualquiera: nunca subas nada privado. Las prácticas de este capítulo que no necesitan cuenta (leer las versiones de GitHub, construir con otra `baseurl`, mirar el historial de un repositorio ajeno) están marcadas; la publicación en sí, sí la necesita.

## Sitio de usuario (`usuario.github.io`) y sitio de proyecto (`/proyecto/`)

**GitHub Pages** es el servicio de GitHub que publica como sitio web los archivos de un repositorio. Hay dos clases de sitio, y la diferencia importa más de lo que parece, porque decide en qué dirección vive el tuyo.

Un **sitio de usuario** (*user site*) es el sitio principal de una cuenta. Su repositorio se llama exactamente `<usuario>.github.io`, y vive en `https://<usuario>.github.io/`: sin subcarpeta, en la raíz del dominio. Cada cuenta tiene uno solo. El de Rocío sería el repositorio `rocio-andrade-ejemplo.github.io` y la dirección `https://rocio-andrade-ejemplo.github.io/`. (Ese usuario de GitHub no existe: es el ejemplo del curso.)

Un **sitio de proyecto** (*project site*) es el de un repositorio cualquiera, con el nombre que quieras. Vive en una subcarpeta con el nombre del repositorio: `https://<usuario>.github.io/<repositorio>/`. Cada repositorio puede tener uno. Si Rocío guarda un segundo sitio en un repositorio llamado `portafolio`, queda en `https://rocio-andrade-ejemplo.github.io/portafolio/`.

|  | Sitio de usuario | Sitio de proyecto |
|---|---|---|
| Nombre del repositorio | `rocio-andrade-ejemplo.github.io` | el que quieras, por ejemplo `portafolio` |
| Dirección | `https://rocio-andrade-ejemplo.github.io/` | `https://rocio-andrade-ejemplo.github.io/portafolio/` |
| `baseurl` en `_config.yml` | `""` (vacío) | `"/portafolio"` |
| Cuántos por cuenta | uno | uno por repositorio |

La última fila de la tabla es la que va a dar problemas más adelante. Por ahora, quédate con esto: **en un sitio de proyecto, todas las direcciones del sitio empiezan con el nombre del repositorio**.

*Diagrama: **Usuario o proyecto: dos formas de dirección.** Dos columnas. A la izquierda, el sitio de usuario: el repositorio `rocio-andrade-ejemplo.github.io` se publica en la raíz, `https://rocio-andrade-ejemplo.github.io/`, y su `baseurl` es vacía. A la derecha, el sitio de proyecto: el repositorio `portafolio` se publica en una subcarpeta, `https://rocio-andrade-ejemplo.github.io/portafolio/`, y su `baseurl` es `/portafolio`. Una franja inferior muestra que los dos comparten el mismo dominio `rocio-andrade-ejemplo.github.io`: el de proyecto «cuelga» del de usuario.* ([ver el diagrama](https://aaramirez.github.io/jekyll/09-github-pages.html#09-diagrama-1))

## La construcción clásica: rama, carpeta y los complementos permitidos

En la **construcción clásica** (*classic build*, o publicar «desde una rama»), tú solo subes el código fuente del sitio, tal como está en tu carpeta, y GitHub ejecuta Jekyll por ti. Se activa en el repositorio, en «Settings», en la barra lateral «Pages», en «Build and deployment», en «Source»: eliges **Deploy from a branch**, escoges la rama (por ejemplo `main`) y la carpeta (`/ (root)` o `/docs`), y pulsas «Save». Desde ese momento, cada push a esa rama construye y publica.

Es lo más corto que hay: no escribes ningún flujo. Pero la construcción clásica tiene una condición que conviene entender: **GitHub usa sus propias versiones**, no las tuyas.

GitHub publica la lista de lo que usa en `https://pages.github.com/versions.json`. El 12 de diciembre de 2026 decía, entre otras cosas, que la construcción clásica usa Jekyll 3.10.0, kramdown 2.4.0, Liquid 4.0.4 y Ruby 3.3.4 (*Ruby*, el lenguaje de programación en el que está escrito Jekyll), y que el convertidor de **Sass** (*Syntactically Awesome Style Sheets*, el lenguaje de estilos que se convierte en CSS, del capítulo 8) es `jekyll-sass-converter` 1.5.2. Compara con lo que usa este curso en tu computador: Jekyll 4.4.1, con `jekyll-sass-converter` 3.0.0. Son versiones distintas de Jekyll, y un sitio hecho con Jekyll 4 puede construirse bien en tu computador y fallar (o verse distinto) en la construcción clásica. Un ejemplo concreto es el Sass del capítulo 8: los parciales de Rocío se cargan con `@use`, y el convertidor de la construcción clásica usa Sass 3.7.4 (la entrada `sass` de `versions.json`), una versión anterior a `@use`. Ese sitio, tal cual, no se podría construir con la forma clásica sin reescribir sus estilos. Lo que pongas en tu `Gemfile` no cambia esas versiones: en esta construcción, GitHub no lee tu `Gemfile` para elegirlas. (Para reproducir la construcción clásica en local, el capítulo 2 explicó la gema `github-pages`, que fija las mismas versiones que GitHub.)

Con los **complementos** (*plugins*) pasa lo mismo. Jekyll puede extenderse con complementos, pero la construcción clásica se ejecuta en modo seguro (`safe: true`, un ajuste que no puedes cambiar) y solo carga una lista cerrada:

- **Siempre activos**, que no puedes apagar: `jekyll-coffeescript`, `jekyll-default-layout`, `jekyll-gist`, `jekyll-github-metadata`, `jekyll-optional-front-matter`, `jekyll-paginate`, `jekyll-readme-index`, `jekyll-titles-from-headings` y `jekyll-relative-links`.
- **Permitidos, pero hay que activarlos** en el `plugins:` de `_config.yml`: los demás de `versions.json`, como `jekyll-feed`, `jekyll-seo-tag`, `jekyll-sitemap`, `jekyll-redirect-from` y `jekyll-remote-theme`.
- **Todo lo demás no existe**: ni un complemento de otra persona ni uno que escribas tú en `_plugins/`. La documentación de GitHub lo dice sin rodeos: GitHub Pages no puede construir sitios con complementos que no están en la lista.

Mira lo que eso significa para Rocío. Su sitio usa `jekyll-paginate` (siempre activo), y desde el capítulo 10 usará `jekyll-feed`, `jekyll-seo-tag` y `jekyll-sitemap` (permitidos). Todo cabe en la construcción clásica. Pero si algún día quiere archivos por categoría con `jekyll-archives`, que no está en la lista, tendrá que cambiar de construcción.

Una cosa más, que se ve en el caso real del final del capítulo: aunque no escribas ningún flujo, una construcción clásica **también corre en GitHub Actions**. En la pestaña «Actions» de un repositorio que publica desde una rama aparece una ejecución llamada «pages build and deployment» por cada push. Tú no la configuras; GitHub la pone.

### Práctica (en el navegador): Las versiones que usa GitHub, contra las tuyas

Vas a leer la lista oficial de lo que usa la construcción clásica y a compararla con lo que tienes instalado. No necesitas cuenta.

1. Abre `https://pages.github.com/versions.json`. Es un archivo de datos: los nombres a la izquierda, las versiones a la derecha.
2. Busca `jekyll`, `kramdown`, `ruby`, `jekyll-sass-converter`, `sass` y `jekyll-seo-tag`, y anota cada versión.
3. Busca los complementos que empiezan con `jekyll-` y mira si están `jekyll-feed`, `jekyll-sitemap` y `jekyll-paginate`. Busca `jekyll-archives` y `jekyll-toc`.
4. Este último paso no es del navegador: abre una terminal, entra en `cap09_github_pages/`, corre `bundle exec jekyll -v` y `bundle list` y compara.

**Qué observar:** el 12 de diciembre de 2026, `versions.json` decía `jekyll` 3.10.0, `sass` 3.7.4 y `jekyll-seo-tag` 2.8.0; en esta máquina, el sitio de ejemplo se construyó con Jekyll 4.4.1 y `jekyll-seo-tag` 2.9.1. `jekyll-archives` y `jekyll-toc` no aparecen: un sitio que los use no se puede construir con la forma clásica. La lista cambia con el tiempo (el archivo trae la fecha de su última modificación): si hoy ves otras versiones, eso también es un resultado.

## Construir con GitHub Actions: cualquier versión y cualquier complemento

La otra forma de publicar es **construir con GitHub Actions**. **GitHub Actions** es el servicio de GitHub que ejecuta, en un computador alquilado por unos minutos, las instrucciones de un archivo que tú escribes en el repositorio. Para publicar un sitio, esas instrucciones son: baja el código, instala Ruby, construye con Jekyll y entrega el resultado a GitHub Pages. Como el computador es nuevo en cada ejecución y las instrucciones son tuyas, puedes usar la versión de Jekyll que quieras y los complementos que quieras. (La integración continua, que es este mismo mecanismo aplicado a revisar código, se explica en [«DevOps»](https://aaramirez.github.io/devops/03-integracion-continua.html).)

Se activa en «Settings → Pages → Build and deployment → Source», eligiendo **GitHub Actions** en lugar de «Deploy from a branch». Después, un archivo `.github/workflows/pages.yml` en el repositorio dice qué hacer. Este es el de Rocío, `cap09_github_pages/.github/workflows/pages.yml`, en dos partes. La primera dice cuándo corre y con qué permisos:

```
name: Publicar el sitio

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false
```

- `on` es el disparador: cada push a `main`, y también el botón «Run workflow» de la pestaña Actions (`workflow_dispatch`).
- `permissions` es lo que el flujo puede hacer: leer el código, escribir en Pages y pedir un permiso de identidad (`id-token`) que `deploy-pages` usa para demostrar que el despliegue viene de este repositorio.
- `concurrency` evita que dos publicaciones corran a la vez. Con `cancel-in-progress: false`, GitHub deja terminar la ejecución que está en curso y conserva **una sola** pendiente por grupo: si llegan varios pushes seguidos, las pendientes más viejas se cancelan y solo espera la más reciente. Así una publicación a medias nunca se interrumpe.

La segunda parte son los dos **trabajos** (*jobs*): `construir`, que arma el sitio, y `publicar`, que lo entrega. Cada trabajo es una lista de **pasos** (*steps*), y cada paso usa una **acción** (*action*), una pieza reutilizable que alguien ya escribió, o corre un comando:

```
jobs:
  construir:
    runs-on: ubuntu-latest
    steps:
      - name: Descargar el código
        uses: actions/checkout@v7

      - name: Instalar Ruby y las gemas
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.3"
          bundler-cache: true

      - name: Configurar Pages
        id: pages
        uses: actions/configure-pages@v6

      - name: Construir con Jekyll
        run: bundle exec jekyll build --baseurl "${{ steps.pages.outputs.base_path }}"
        env:
          JEKYLL_ENV: production

      - name: Subir el sitio construido
        uses: actions/upload-pages-artifact@v5

  publicar:
    needs: construir
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.despliegue.outputs.page_url }}
    steps:
      - name: Publicar en GitHub Pages
        id: despliegue
        uses: actions/deploy-pages@v5
```

Lee los pasos de `construir` como una receta:

1. **`actions/checkout`** baja el código del repositorio al computador de la ejecución.
2. **`ruby/setup-ruby`** instala Ruby 3.3 y, con `bundler-cache: true`, instala las gemas del `Gemfile.lock` y las guarda para la próxima vez: por eso la segunda ejecución es más rápida.
3. **`actions/configure-pages`** le pregunta a GitHub dónde vivirá el sitio y entrega, entre otros datos, `base_path`: vacío en un sitio de usuario, `/portafolio` en uno de proyecto.
4. **`bundle exec jekyll build`** construye el sitio, con dos detalles. Pasa `--baseurl` con ese `base_path`, para que el mismo flujo sirva sin tocar `_config.yml` en un sitio de usuario o de proyecto. Y fija `JEKYLL_ENV=production`, la variable que enciende la analítica del capítulo 10 (en tu computador no se carga).
5. **`actions/upload-pages-artifact`** empaqueta la carpeta `_site/` como un **artefacto** (*artifact*): un archivo comprimido que el siguiente trabajo recibe.

Y `publicar` tiene un solo paso: **`actions/deploy-pages`** toma el artefacto y lo entrega a GitHub Pages. `needs: construir` obliga a que no empiece si `construir` falló, así que **un sitio que no construye nunca se publica**. Esa idea, que un paso previo pueda detener la publicación, es la que el capítulo 11 aprovecha para revisar enlaces antes de entregar.

*Diagrama: **Dos formas de construir.** Dos columnas, de izquierda a derecha, una por forma. «Desde una rama (clásica)»: tu push llega a la rama; GitHub construye con sus versiones fijas (Jekyll 3.10.0 el 12/12/2026) y solo los complementos de su lista; sale la página. A la derecha, «Con GitHub Actions»: tu push llega a la rama; un flujo `pages.yml` tuyo instala Ruby, usa tu `Gemfile` (Jekyll 4.4.1), construye con cualquier complemento, sube el artefacto y lo despliega; sale la página. Debajo, filas de comparación: quién elige las versiones (GitHub / tú), complementos (lista cerrada / cualquiera), archivos extra (ninguno / `pages.yml` y `Gemfile.lock` con plataforma Linux), pasos extra como revisar enlaces (no se pueden / se agregan al flujo).* ([ver el diagrama](https://aaramirez.github.io/jekyll/09-github-pages.html#09-diagrama-2))

Dos detalles para que el flujo funcione a la primera. El `Gemfile.lock`, que registra las versiones exactas de cada gema, se genera en tu computador, y en Windows solo anota gemas para Windows. El computador de la ejecución es Linux, así que hay que agregar esa plataforma una sola vez y guardar el cambio:

```
bundle lock --add-platform x86_64-linux
```

En `cap09_github_pages/Gemfile.lock` ya está hecho: las últimas líneas del archivo, bajo `PLATFORMS`, listan la plataforma `x86_64-linux`. Si lo olvidas, la ejecución falla en el paso de Ruby, y el capítulo 11 enseña a leer ese error. El segundo detalle: no necesitas Docker ni nada en tu máquina para que el flujo corra. Todo ocurre en el computador de GitHub.

¿Cuál conviene? Para Rocío, y para casi cualquier sitio nuevo, **GitHub Actions**: la guía «About GitHub Pages and Jekyll» de GitHub la llama el enfoque recomendado (aunque la página sobre la fuente de publicación sugiere la rama cuando no necesitas controlar la construcción), te deja usar Jekyll 4 igual que en local (así lo que ves en `localhost` es lo que se publica) y te deja agregar pasos de revisión. La construcción clásica sirve para un sitio pequeño que solo usa Jekyll y complementos de la lista, y no quiere un archivo más. Hay otra diferencia útil: la construcción clásica tiene un límite flexible de 10 construcciones por hora; el de Actions no lo tiene.

*Diagrama: **El viaje de un push hasta la página en línea.** Cinco participantes con sus líneas de vida: tu computador, el repositorio en GitHub, el trabajo «construir», el trabajo «publicar» y la persona que visita. ① `git push` envía el cambio a la rama `main`. ② El repositorio dispara el flujo `pages.yml`. ③ «construir» descarga el código, instala Ruby y las gemas, pregunta `base_path`, construye con `JEKYLL_ENV=production` y sube `_site/` como artefacto. ④ «publicar» (solo si construir terminó bien) despliega el artefacto en Pages. ⑤ La persona abre la dirección y recibe la página nueva. Una barra lateral indica que todo el tramo ③–④ tarda de uno a unos pocos minutos, y que un fallo en ③ detiene el viaje: no hay ④.* ([ver el diagrama](https://aaramirez.github.io/jekyll/09-github-pages.html#09-diagrama-3))

> **Laboratorio interactivo: El viaje de un cambio: haz un commit y sigue la construcción hasta la página en línea**
>
> Elige cómo publica el repositorio (rama o GitHub Actions) y qué cambias, escribe la nota del **commit** (*commit*, «confirmar»: un guardado de tus cambios, con una nota, en el historial de Git) y empuja. Avanza paso a paso por la ejecución: ves qué hace cada etapa, qué archivo se produce y por qué se detiene cuando algo falla. Los tiempos y los registros son de ejemplo (el laboratorio simula la ejecución; los comandos y las acciones son los de `pages.yml`).
>
> Simulado. Los pasos, los comandos y los nombres de las acciones son los de `pages.yml` y los de la construcción clásica; los mensajes de error de Jekyll y de Bundler son los reales. La excepción es el aviso de `jekyll-archives` en la construcción clásica, que es una simulación (GitHub no documenta el mensaje exacto). Los tiempos y el identificador del commit son de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/09-github-pages.html#09-lab-1

## `baseurl` y `relative_url`: el error de las rutas que más se repite

Aquí está el problema que anunciaba la tabla. Imagina que la hoja de estilos de Rocío se llama `estilos.css` y vive en `assets/css/`. En su sitio de usuario, el navegador la pide en `/assets/css/estilos.css`, y el servidor la encuentra. Pero si el mismo sitio vive en el repositorio `portafolio`, el archivo está en `/portafolio/assets/css/estilos.css`. Una página que pida `/assets/css/estilos.css` no encuentra nada: el servidor busca en la raíz de `rocio-andrade-ejemplo.github.io`, donde ese archivo no existe. El resultado es un sitio sin estilos, con imágenes rotas y enlaces que llevan a páginas que no existen. Es el error de despliegue más común de los sitios de proyecto.

Jekyll lo resuelve con dos ajustes y un filtro:

- **`url`** (en `_config.yml`) es el dominio: `https://rocio-andrade-ejemplo.github.io`, sin barra final.
- **`baseurl`** es la subcarpeta donde vive el sitio: `""` en un sitio de usuario y `"/portafolio"` en uno de proyecto, siempre con barra inicial y sin barra final.
- **`relative_url`** es el filtro de Liquid que pone la `baseurl` delante de una ruta. Lo viste en el [capítulo 4](https://aaramirez.github.io/jekyll/04-liquid.html).

Con el filtro, la plantilla no cambia entre un sitio y otro; cambia solo la `baseurl`. Esto es el `<head>` de `cap09_github_pages/_layouts/base.html`:

```
<link rel="icon" href="{{ '/assets/img/favicon.svg' | relative_url }}" type="image/svg+xml">
<link rel="stylesheet" href="{{ '/assets/css/estilos.css' | relative_url }}">
```

Y esto es lo que sale, según la `baseurl` con la que se construya:

| `baseurl` | Lo que Jekyll escribe en `_site/index.html` |
|---|---|
| `""` (sitio de usuario) | `href="/assets/css/estilos.css"` |
| `"/portafolio"` (sitio de proyecto) | `href="/portafolio/assets/css/estilos.css"` |

Cada ruta del sitio pasa por `relative_url`: la hoja de estilos, las imágenes, los enlaces del menú y hasta el enlace del logotipo. Una sola ruta escrita a mano, como `href="/proyectos/"`, queda sin la `baseurl` y se rompe en el sitio de proyecto. Hay un segundo filtro, **`absolute_url`**, que pone delante `url` y `baseurl` (`https://rocio-andrade-ejemplo.github.io/portafolio/…`). Se usa donde hace falta una dirección completa, como la etiqueta `canonical` del capítulo 10. Más adelante verás que `jekyll-seo-tag` y `jekyll-sitemap` ya lo hacen por ti.

Hay dos formas de fijar la `baseurl`. En un sitio que solo vive en un lugar, la escribes en `_config.yml`. En un flujo como el de arriba, la pasas en la línea de comandos con `--baseurl`, tomando `base_path` de `configure-pages`: así el mismo código sirve para un sitio de usuario y uno de proyecto. Y en tu computador, `jekyll serve` con una `baseurl` sirve el sitio bajo esa subcarpeta: con `baseurl: "/portafolio"`, lo abres en `http://localhost:4000/portafolio/`. Es la forma de probar antes de publicar.

*Diagrama: **Una ruta, dos sitios.** Arriba, la ruta que escribe la plantilla: `{{ '/assets/css/estilos.css' | relative_url }}`. Una flecha baja a dos casillas. A la izquierda, sitio de usuario, `baseurl` vacía: sale `/assets/css/estilos.css`, que el servidor encuentra en la raíz de `rocio-andrade-ejemplo.github.io` (marca verde). A la derecha, sitio de proyecto, `baseurl` `/portafolio`: sale `/portafolio/assets/css/estilos.css`, que el servidor encuentra dentro de la subcarpeta del repositorio (marca verde). Abajo, el caso que falla: la ruta escrita a mano `/assets/css/estilos.css` en el sitio de proyecto, que el servidor busca en la raíz y no encuentra (marca roja, «404»).* ([ver el diagrama](https://aaramirez.github.io/jekyll/09-github-pages.html#09-diagrama-4))

### Práctica (en la terminal): Construye con otra `baseurl` y mira qué pasa con las rutas

Vas a construir dos veces el mismo sitio como si viviera en el repositorio `portafolio`: primero la carpeta que usa `relative_url`, y después la copia desordenada del capítulo 12, que escribe las rutas a mano. No necesitas cuenta.

```
# Windows (PowerShell)
cd cap09_github_pages
$env:JEKYLL_ENV = "production"
bundle exec jekyll build --baseurl "/portafolio"
Select-String -Path _site\index.html -Pattern 'href=|src=' | Select-Object -First 4
cd ..\cap12_sitio_desordenado
bundle exec jekyll build --baseurl "/portafolio"
Select-String -Path _site\proyectos\index.html -Pattern 'href="/|src="/' | Select-Object -First 4
Remove-Item Env:JEKYLL_ENV

# macOS y Linux
cd cap09_github_pages
JEKYLL_ENV=production bundle exec jekyll build --baseurl "/portafolio"
grep -E 'href=|src=' _site/index.html | head -4
cd ../cap12_sitio_desordenado
JEKYLL_ENV=production bundle exec jekyll build --baseurl "/portafolio"
grep -E 'href="/|src="/' _site/proyectos/index.html | head -4
```

1. En la salida de la primera carpeta, mira cómo empieza cada `href` y cada `src`.
2. En la salida de la segunda, haz lo mismo.
3. Borra `_site/` de las dos carpetas cuando termines (`bundle exec jekyll clean`). En PowerShell, la variable `JEKYLL_ENV` dura toda la sesión: el comando `Remove-Item Env:JEKYLL_ENV` del final la quita, para que tus próximas construcciones no salgan en modo producción.

**Qué observar:** en esta máquina, la primera carpeta escribió `href="/portafolio/assets/img/favicon.svg"` y `href="/portafolio/assets/css/estilos.css"`: la `baseurl` se agregó sola, en todas las rutas. La segunda dejó `href="/assets/img/favicon.svg"` y `href="/assets/css/estilos.css"` tal cual: con la `baseurl` de proyecto, esa página pediría sus estilos a la raíz y los perdería. Si usas Git Bash en Windows, no escribas `--baseurl "/portafolio"` allí: Git Bash convierte el texto que empieza con `/` en una ruta de Windows, y en esta máquina el resultado fue `/C:/Program%20Files/Git/portafolio/assets/css/estilos.css`. En PowerShell no pasa. Si estás en Git Bash, antepón `MSYS_NO_PATHCONV=1` al comando de Jekyll.

Esa copia desordenada es el tema del capítulo 12. Por ahora, la regla: **toda ruta que empieza con `/` pasa por `relative_url`**.

> **Laboratorio interactivo: Rutas rotas: cambia `baseurl` y mira qué enlaces e imágenes se pierden**
>
> Elige el tipo de sitio donde se publica (de usuario o de proyecto), escribe la `baseurl` y alterna entre una plantilla que usa `relative_url` y una que escribe las rutas a mano. Una tabla muestra la dirección que pide cada enlace, imagen y hoja de estilos, y si el servidor la encuentra. Debajo, la página tal como se vería, con y sin estilos. El laboratorio simula el servidor con una regla simple: el sitio existe solo bajo su carpeta.
>
> Simulado. El «servidor» del laboratorio sigue una sola regla: el sitio existe bajo su carpeta (la raíz en un sitio de usuario, `/portafolio/` en uno de proyecto) y no existe en ningún otro lado. Jekyll 4.4.1 normaliza la `baseurl` (medido: `portafolio`, `/portafolio/` y `/portafolio` dan lo mismo), pero escríbela siempre con barra inicial y sin barra final.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/09-github-pages.html#09-lab-2

## `.nojekyll`: publicar HTML ya generado sin que Jekyll lo toque

Hay sitios que no necesitan Jekyll: ya son HTML terminado. Se generan con otra herramienta (Hugo, Eleventy, Astro, un programa tuyo) y se suben tal cual. Si publicas ese HTML desde una rama, la construcción clásica lo procesa igual con Jekyll, y Jekyll tiene reglas que pueden estropearlo: ignora los archivos y carpetas que empiezan con `_`, `.` o `#`, y lee como plantilla cualquier archivo que empiece con el **front matter** (*front matter*, la ficha entre rayas `---` que abre un archivo y guarda sus datos, como el título).

La solución es un archivo **vacío**, llamado `.nojekyll`, en la raíz de la rama que se publica. La documentación de GitHub lo dice así: crea un archivo vacío con ese nombre y GitHub Pages no corre Jekyll; publica la rama tal cual. No necesita contenido: lo que cuenta es que exista.

Con la construcción de GitHub Actions no hace falta. Ahí tú decides qué se sube: el artefacto es la carpeta que armaste, y no pasa por Jekyll a menos que tu flujo lo ejecute. `.nojekyll` es para el que publica una carpeta de HTML ya hecho desde una rama.

Este es un caso real, y el que estás usando mientras lees: los cursos de esta biblioteca, incluido este, no se construyen con Jekyll. Cada curso es un repositorio con HTML ya generado por un programa en Python, y tiene un archivo `.nojekyll`. Más abajo se cuenta completo.

*Diagrama: **Con y sin `.nojekyll`.** Dos carriles. Arriba, una rama con `_plantillas/`, `index.md` y `assets/`, sin `.nojekyll`: la construcción clásica corre Jekyll, que ignora lo que empieza con guion bajo y convierte el Markdown; sale un sitio con `_site/`. Abajo, una rama con HTML ya generado (`index.html`, `curso.css`, `_next/`) y un archivo `.nojekyll` vacío: GitHub Pages lo publica tal cual, incluidas las carpetas con guion bajo. Una nota dice «con GitHub Actions no hace falta: tú subes la carpeta que quieres».* ([ver el diagrama](https://aaramirez.github.io/jekyll/09-github-pages.html#09-diagrama-5))

## Lo mínimo de Git para publicar (Git a fondo está en DevOps)

Publicar un sitio con Jekyll es publicar un repositorio. Ya viste en [«Páginas web»](https://aaramirez.github.io/paginas-web/10-publicar.html) los cinco comandos para subir una carpeta por primera vez (`git init`, `git add`, `git commit`, `git remote add` y `git push`) y cómo instalar Git y entrar a tu cuenta. Aquí solo se agrega lo propio de un sitio con Jekyll. Git a fondo (ramas, fusiones, volver atrás, trabajo en equipo) está en [«DevOps»](https://aaramirez.github.io/devops/02-git.html).

**Qué subir y qué no.** Jekyll crea carpetas que se regeneran y no deben viajar: `_site/` (el resultado), `.jekyll-cache/` (una caché), `vendor/` y `.bundle/` (las gemas instaladas). Se dejan fuera con un archivo `.gitignore`. El de `cap09_github_pages/` dice:

```
_site
.sass-cache
.jekyll-cache
.jekyll-metadata
vendor
.bundle
```

Sí viaja el `Gemfile.lock`: así tu computador y la ejecución de GitHub instalan las mismas versiones.

**El ciclo de cada cambio** son los mismos tres comandos de siempre. Con Actions, el `git push` dispara el flujo:

```
git status
git add .
git commit -m "Agrego el proyecto Aves del páramo"
git push
```

En este ejemplo, el cambio fue una entrada nueva al final de `_data/proyectos.yml`: el catálogo `/proyectos/` se genera de ese archivo, y el proyecto aparece solo.

`git status` te dice qué cambió antes de guardar; es el hábito que más errores evita. Y la ejecución aparece en la pestaña «Actions» del repositorio, con una marca verde si salió bien y una roja si no. Dos cosas más de la práctica de publicar:

- Si GitHub agregó un commit al repositorio (por ejemplo, el archivo `CNAME` del capítulo 10, al guardar un dominio desde la configuración), `git push` puede ser rechazado. Se resuelve con `git pull --rebase`, que trae ese cambio antes de enviar el tuyo.
- Con una construcción clásica, un `git push` también puede quedar «en cola» si ya hay una construcción en curso. Con Actions, `concurrency` decide ese orden.

## El caso real: este mismo sitio

El repositorio `aaramirez.github.io`, el del sitio donde lees este curso, es público, y tiene dos lecciones para este capítulo.

**Es una construcción clásica, desde 2015.** El primer commit del repositorio es del 17 de octubre de 2015. No tiene carpeta `.github/workflows` ni `Gemfile`: GitHub lo construye con Jekyll desde la rama, con sus versiones y los complementos de su lista. En su pestaña «Actions» se ven las ejecuciones «pages build and deployment»: tres trabajos (`build`, `report-build-status` y `deploy`) y, dentro de `build`, el paso que descarga una imagen de contenedor propia de GitHub (`jekyll-build-pages`), que ejecuta Jekyll. Tú no tienes que instalar nada de eso.

**El resto del sitio no es Jekyll.** Su `_config.yml` y sus plantillas arman la portada, las páginas y los artículos. Pero el índice de cursos sale de un archivo de datos, `_data/catalogo.yml`, que dice en su primera línea que lo genera un script de otro repositorio (privado) y que no se edita a mano; el índice lo recorre con el include `tarjeta-curso.html`. Y cada curso, como este, es un repositorio aparte, con HTML que ya generó un programa en Python y un archivo `.nojekyll` vacío en su raíz. GitHub Pages lo sirve como un sitio de proyecto bajo `aaramirez.github.io/<curso>/`. Es el caso de `.nojekyll` de la sección anterior: no hace falta Jekyll cuando el HTML ya está hecho. Y es una respuesta a «cuándo Jekyll no basta»: para páginas con una estructura propia que sale de un programa, Jekyll no ayuda.

> **Un caso real.** Un sitio personal y de cursos mantenido por una sola persona desde 2015. La portada, el CV y los artículos viven en un repositorio con Jekyll y construcción clásica: sin flujo propio, sin `Gemfile`, con un include para la analítica en el layout base y un archivo de datos que otro programa rellena. Cada curso es un repositorio aparte, con HTML generado por un programa en Python y un archivo `.nojekyll`, publicado como sitio de proyecto bajo el mismo dominio. Dos mecanismos de publicación conviven bajo una dirección, y ninguno necesitó un servidor propio. La práctica siguiente te deja verlo tú mismo.

### Práctica (en el navegador): Lee el historial de publicaciones de un sitio real

Vas a mirar las ejecuciones de la construcción clásica de un repositorio público. No necesitas cuenta para leerlas.

1. Abre `https://github.com/aaramirez/aaramirez.github.io/actions`. Verás una lista de ejecuciones llamadas «pages build and deployment».
2. Abre una ejecución reciente. Mira sus trabajos en el diagrama de arriba.
3. Abre el trabajo `build` y despliega el paso «Build with Jekyll». Lee la primera parte del registro: la versión de Jekyll y la carpeta de origen.
4. En la pestaña «Code» del mismo repositorio, busca la carpeta `.github`. Mira también si hay un archivo `Gemfile`. Abre `https://github.com/aaramirez/jekyll/` (el repositorio de este curso) y busca el archivo `.nojekyll`.

**Qué observar:** la ejecución de la construcción clásica tiene tres trabajos (`build`, `report-build-status` y `deploy`) y no hay ningún `pages.yml` en el repositorio: GitHub lo pone solo. El repositorio no tiene carpeta `.github/workflows` ni `Gemfile`. El repositorio de este curso, en cambio, tiene un `.nojekyll`. El resultado exacto puede variar si el repositorio cambia: lo que importa es identificar quién construye (GitHub) y con qué versiones (las suyas).

## Lo que te llevas

**Cada push publica: el repositorio es el sitio.** GitHub Pages publica gratis un repositorio público, como sitio de usuario (`<usuario>.github.io`, en la raíz) o de proyecto (`/<repositorio>/`, en una subcarpeta). Se puede construir de dos formas: desde una rama, donde GitHub usa sus versiones (Jekyll 3.10.0 el 12 de diciembre de 2026) y una lista cerrada de complementos, o con GitHub Actions, donde un `pages.yml` tuyo instala las versiones que elijas, construye con `JEKYLL_ENV=production`, sube `_site/` y lo despliega. Una construcción que falla nunca publica. En un sitio de proyecto, todas las rutas empiezan con la `baseurl`, y por eso toda ruta pasa por `relative_url`. Y un archivo vacío `.nojekyll` publica HTML ya generado sin que Jekyll lo toque. En el capítulo siguiente, el dominio propio, y que los buscadores y los visitantes encuentren el sitio.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre `https://rocio-andrade-ejemplo.github.io/` y `https://rocio-andrade-ejemplo.github.io/portafolio/`, y cómo se llama el repositorio de cada una?**
  Respuesta: La primera es un sitio de usuario: su repositorio se llama `rocio-andrade-ejemplo.github.io` y vive en la raíz. La segunda es un sitio de proyecto: el repositorio se llama `portafolio` y vive en una subcarpeta con ese nombre.
- **¿Qué `baseurl` lleva cada uno?**
  Respuesta: El de usuario, vacía (`""`); el de proyecto, `"/portafolio"`, con barra inicial y sin barra final.
- **Tu sitio usa `jekyll-archives`. ¿Puedes publicarlo con la construcción clásica?**
  Respuesta: No: no está en la lista de complementos permitidos, y GitHub Pages no construye con complementos fuera de ella. Hay que construir con GitHub Actions, o construir en local y publicar el resultado.
- **¿Por qué el trabajo `publicar` lleva `needs: construir`?**
  Respuesta: Para que no empiece si `construir` falló: así un sitio que no se construye bien nunca llega a estar en línea.
- **Un enlace de tu menú dice `href="/proyectos/"` escrito a mano. Funciona en tu computador, pero en el sitio de proyecto lleva a un error 404. ¿Por qué, y cómo se arregla?**
  Respuesta: Porque en el sitio de proyecto la página no está en `/proyectos/` sino en `/portafolio/proyectos/`; la ruta escrita a mano no lleva la `baseurl`. Se arregla pasándola por el filtro: `{{ '/proyectos/' | relative_url }}`.
- **¿Para qué sirve un archivo `.nojekyll` y cuándo no hace falta?**
  Respuesta: Para que una publicación desde una rama no pase por Jekyll, y el HTML se publique tal cual. No hace falta si publicas con GitHub Actions, porque ahí tú decides qué carpeta se sube.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **contenedor** (*container*) y qué hace una imagen de contenedor como la que aparece en el registro de la construcción clásica?
   Pista: busca «qué es un contenedor de software», sin necesidad de instalar nada.
2. ¿Qué es una **rama** (*branch*) de Git y por qué casi todos los repositorios nuevos usan `main` y los antiguos, `master`?
   Pista: busca «git default branch main master».
3. ¿Qué es una **versión semántica** (*semantic versioning*) y qué quiere decir `~> 4.4` en un `Gemfile`?
   Pista: busca «pessimistic version constraint bundler».
4. ¿Qué es un **entorno** de despliegue (`environment`) en GitHub y qué protege?
   Pista: busca «GitHub Actions deployment environments».
5. ¿Qué otros servicios publican sitios estáticos gratis (Netlify, Cloudflare Pages, GitLab Pages) y en qué se parecen y se diferencian de GitHub Pages?
   Pista: busca sus páginas de precios y límites.

## Para saber más

### Para saber más

- [Qué es GitHub Pages](https://docs.github.com/es/pages/getting-started-with-github-pages/what-is-github-pages) · los tipos de sitio, la dirección de cada uno y las condiciones de uso, en español
- [Configurar una fuente de publicación](https://docs.github.com/es/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · publicar desde una rama o con un flujo de GitHub Actions, en español
- [Límites de GitHub Pages](https://docs.github.com/es/pages/getting-started-with-github-pages/github-pages-limits) · tamaño del sitio, ancho de banda y construcciones por hora, en español
- [Versiones de las dependencias](https://pages.github.com/versions.json) · la lista de versiones y complementos de la construcción clásica, en inglés
- [Jekyll en GitHub Pages](https://jekyllrb.com/docs/github-pages/) · la guía de Jekyll para publicar y la gema github-pages, en inglés
- [El flujo de Jekyll de GitHub](https://github.com/actions/starter-workflows/blob/main/pages/jekyll.yml) · la plantilla oficial de GitHub Actions para sitios con Jekyll, en inglés
