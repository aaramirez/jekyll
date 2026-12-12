---
titulo: "Instalar Jekyll y el primer sitio"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 02 de 16"
url: https://aaramirez.github.io/jekyll/02-instalar-y-primer-sitio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Instalar Jekyll y el primer sitio

*Antes de pasar el portafolio de Rocío a Jekyll hay que tener Jekyll en el computador. Este capítulo instala Ruby, Bundler y Jekyll en Windows, macOS y Linux con los comandos de la documentación oficial, crea el primer sitio con jekyll new y lo mira en el navegador con un servidor local que se regenera al guardar. También explica el Gemfile y por qué conviene que tu computador use la misma versión de Jekyll que GitHub, qué hacer si no quieres instalar nada y cómo leer los errores más comunes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/02-instalar-y-primer-sitio.html.

En el capítulo anterior viste por qué un generador. Ahora lo instalas y creas un sitio de prueba. La carpeta de este capítulo, `cap02_primer_sitio/`, es exactamente lo que crea el comando `jekyll new` con el tema por omisión, sin tocar: sirve de punto de partida y de comparación para lo que sigue. Todas las carpetas del curso (`cap02_primer_sitio/` a `cap16_proyecto_final/`) vienen en un solo archivo, `https://aaramirez.github.io/jekyll/portafolio.zip`.

Una advertencia honesta antes de empezar: la instalación de Ruby es la parte menos amable del curso. Es un paso que haces una vez, y casi todos los problemas del curso viven aquí. Por eso el capítulo termina con una sección de errores y cómo leerlos. Y si prefieres no instalar nada, hay un camino que lo evita (el de la quinta sección).

## Ruby y Bundler: lo justo para usarlos, con los comandos de cada sistema operativo

Jekyll está escrito en **Ruby** (un lenguaje de programación), y se distribuye como una **gema** (*gem*): un paquete de Ruby, como una aplicación de tu teléfono pero para este lenguaje. Para usarlo necesitas tres piezas, y nada más:

- **Ruby**, el lenguaje y su intérprete. Jekyll 4.4 pide Ruby 2.7 o más nuevo, según su documentación; en el curso usamos Ruby 3.x.
- **RubyGems** (el programa `gem`), el instalador de gemas. Viene con Ruby.
- **Bundler** (el programa `bundle`), que lee un archivo de lista de compras llamado `Gemfile` y se asegura de que tu sitio use **exactamente** las versiones de gemas que tú anotaste. Sin Bundler, cada computador usaría las que tenga a mano.

> **Imagínalo así.** Piensa en una receta de cocina. Ruby es la cocina, las gemas son los ingredientes que compras en el mercado, y Bundler es quien lee la receta (el `Gemfile`) y trae la marca y la cantidad exactas, para que el plato salga igual en tu casa, en la de tu vecino y en la cocina de GitHub.

Para Jekyll también hacen falta las **herramientas de compilación** (un compilador de C y `make`) porque algunas gemas traen partes escritas en C que se arman al instalarlas (por eso a veces ves el aviso «with native extensions», con extensiones nativas). Cada sistema las trae de una forma distinta, y esa es la diferencia entre los comandos de abajo.

Estos comandos son los de la documentación oficial de Jekyll (jekyllrb.com/docs/installation); la única variante es el instalador de Windows con `winget` (*Windows Package Manager*, el instalador de programas de Windows por línea de comandos), cuyo identificador se comprobó con `winget search` en esta máquina. Elige la pestaña de tu sistema y ejecútalos uno por uno.

**Windows.** La documentación recomienda RubyInstaller, un instalador de Ruby que incluye el kit de desarrollo (*DevKit*). Puedes bajarlo de rubyinstaller.org («Ruby+Devkit») o instalarlo con `winget`. Cuando `winget` termine, **cierra la terminal y abre una nueva**, para que Windows vea el cambio en el `PATH` (la lista de carpetas donde busca programas). Recién entonces ejecuta `ridk install` (el programa del kit), que abre un menú: elige la opción que instala MSYS2 (un entorno de herramientas de Linux para Windows) y su cadena de herramientas MINGW (el compilador de C), que es la que Jekyll necesita. Después, instala Jekyll.

```
# Windows (PowerShell)
winget install RubyInstallerTeam.RubyWithDevKit.3.3
ridk install
gem install jekyll bundler
```

**macOS.** El sistema trae un Ruby, pero la documentación de Jekyll recomienda no usarlo y, en su lugar, instalar uno propio con un administrador de versiones. Su guía usa **Homebrew** (el instalador de programas de macOS) y **chruby** con **ruby-install**.

```
# macOS
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install chruby ruby-install
ruby-install ruby 3.3.4
echo "source $(brew --prefix)/opt/chruby/share/chruby/chruby.sh" >> ~/.zshrc
echo "source $(brew --prefix)/opt/chruby/share/chruby/auto.sh" >> ~/.zshrc
echo "chruby ruby-3.3.4" >> ~/.zshrc
gem install jekyll bundler
```

(Cierra la terminal y ábrela de nuevo antes del último comando. Si usas Bash, cambia `~/.zshrc` por `~/.bash_profile`. La documentación de Jekyll usa como ejemplo una versión más nueva, `3.4.1`: cualquier Ruby 3 reciente sirve; aquí se usa 3.3 para coincidir con el que usa GitHub.)

**Linux.** Instala Ruby con las herramientas de compilación usando el gestor de paquetes de tu distribución:

```
# Linux (Ubuntu y Debian)
# Linux (Fedora)
sudo apt-get install ruby-full build-essential zlib1g-dev
sudo dnf install ruby ruby-devel openssl-devel redhat-rpm-config gcc-c++ @development-tools
```

Y, para no instalar gemas como administrador (la documentación lo desaconseja), configura una carpeta de gemas en tu usuario y después instala Jekyll y Bundler:

```
# Linux
echo '# Install Ruby Gems to ~/gems' >> ~/.bashrc
echo 'export GEM_HOME="$HOME/gems"' >> ~/.bashrc
echo 'export PATH="$HOME/gems/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
gem install jekyll bundler
```

### Práctica (en la terminal): Comprueba tu instalación

Vas a pedirle a cada programa que diga su versión. Solo lee: no instala ni cambia nada.

```
ruby -v
gem -v
bundle -v
jekyll -v
```

1. Abre una terminal nueva y ejecuta los cuatro comandos, uno por uno.
2. Compara cada versión con lo que pide el curso: Ruby 3 y Jekyll 4.4. En esta máquina (Windows con RubyInstaller) la respuesta fue la de abajo; la tuya tendrá otros números según lo que instalaste:

```
ruby 3.0.4p208 (2022-04-12 revision 3fa771dded) [x64-mingw32]
3.2.33
Bundler version 2.5.23
jekyll 4.4.1
```

**Qué observar:** cada comando imprime una versión y ningún error. Si alguno dice «no se reconoce» o `command not found`, la terminal no encuentra el programa: ciérrala, abre otra y, si sigue igual, mira la tabla de errores al final del capítulo.

Una nota sobre lo que se ejecutó aquí: en esta máquina (Windows) se probaron `jekyll new`, `bundle exec jekyll build` y `serve`, y los demás comandos de Windows se comprobaron solo con `winget search`. Los comandos de macOS y Linux son los de la documentación de Jekyll y no se ejecutaron en este computador. Si algo no coincide con tu sistema, la fuente que manda es jekyllrb.com/docs/installation.

*Diagrama: **Las piezas que se instalan, de abajo hacia arriba.** Una pila de cuatro capas. Abajo, el sistema operativo con sus herramientas de compilación (en Windows, el kit DevKit de RubyInstaller; en macOS, las herramientas de línea de comandos y Homebrew; en Linux, `build-essential` o el grupo de desarrollo). Encima, Ruby y RubyGems (el programa `gem`). Encima, Bundler (el programa `bundle`). Arriba, Jekyll y sus complementos como gemas. A la derecha, una flecha del `Gemfile` a Bundler, que anota las versiones exactas en `Gemfile.lock`. A la izquierda, la nota: «se instala una vez por computador; el Gemfile es por sitio».* ([ver el diagrama](https://aaramirez.github.io/jekyll/02-instalar-y-primer-sitio.html#02-diagrama-1))

## `jekyll new` y lo que crea

Con Jekyll instalado, crear un sitio es un comando. Ve a una carpeta de trabajo (por ejemplo, tu carpeta personal) y ejecuta `jekyll new primer-sitio`. Jekyll crea la carpeta `primer-sitio`, escribe los archivos iniciales y además corre por ti `bundle install`, que descarga las gemas que el `Gemfile` pide. En esta máquina, ese comando tardó unos 11,5 segundos con las gemas ya en caché (medido con `time`; la primera vez, con descargas, será más):

```
Running bundle install in C:/Users/tu-nombre/primer-sitio...
  Bundler: Fetching gem metadata from https://rubygems.org/...........
  Bundler: Resolving dependencies...
  Bundler: Bundle complete! 7 Gemfile dependencies, 40 gems now installed.
  Bundler: Use `bundle info [gemname]` to see where a bundled gem is installed.
New jekyll site installed in C:/Users/tu-nombre/primer-sitio.
```

Lo que aparece en la carpeta, contado archivo por archivo (es lo que trae `cap02_primer_sitio/`):

| Archivo o carpeta | Para qué sirve |
|---|---|
| `_config.yml` | La configuración del sitio: título, descripción, tema y complementos. Un archivo de texto en un formato llamado **YAML** (*YAML Ain't Markup Language*), de líneas `clave: valor`. Lo ves a fondo en el capítulo 3. |
| `index.markdown` | La página de inicio. Empieza con una ficha entre dos líneas `---` (el **front matter**, el capítulo 3) que dice qué plantilla usar. |
| `about.markdown` | Otra página, con su dirección (`permalink: /about/`). |
| `_posts/2026-12-12-welcome-to-jekyll.markdown` | Un artículo de ejemplo. El nombre empieza con la fecha: `AÑO-MES-DÍA-título`. |
| `404.html` | La página que se muestra cuando una dirección no existe. |
| `Gemfile` y `Gemfile.lock` | La lista de gemas y la lista exacta de lo que quedó instalado. |
| `.gitignore` | Le dice a Git (*sistema de control de versiones*) qué carpetas no guardar (`_site`, `.jekyll-cache`, `vendor`…). |

Fíjate también en lo que **no** está. No hay carpeta `_layouts`, ni `_includes`, ni `_sass`, ni CSS. Todo eso lo trae el tema, que es una gema llamada **minima** y vive fuera de tu carpeta. Para ver dónde, ejecuta `bundle info minima` dentro del sitio: en esta máquina respondió `* minima (2.5.2)` y una ruta dentro de las gemas de Ruby, con sus `_layouts` (`default`, `home`, `page` y `post`), sus `_includes` y sus `_sass`. Cuando quieras cambiar el aspecto, copias uno de esos archivos a tu carpeta y el tuyo gana (lo ves en el capítulo 8). Este curso empieza desde cero, sin tema, justamente para que veas cada pieza.

*Diagrama: **Lo que crea `jekyll new`.** Dos columnas. A la izquierda, el árbol de la carpeta `primer-sitio/` con sus siete entradas: `_config.yml`, `_posts/`, `404.html`, `about.markdown`, `index.markdown`, `Gemfile` y `Gemfile.lock`, cada una con una etiqueta de una línea (configuración, artículos, página de error, página, inicio, gemas pedidas, gemas instaladas). A la derecha, otra caja en línea punteada, «dentro de la gema minima, fuera de tu carpeta», con `_layouts/`, `_includes/` y `_sass/`. Una flecha punteada de `_config.yml` (`theme: minima`) a esa caja dice «el tema aporta lo que no ves».* ([ver el diagrama](https://aaramirez.github.io/jekyll/02-instalar-y-primer-sitio.html#02-diagrama-2))

## `bundle exec jekyll serve`: el sitio en tu computador y la recarga en vivo

Para ver el sitio, no hace falta publicarlo: Jekyll trae un servidor propio. Entra en la carpeta del sitio y ejecuta `bundle exec jekyll serve`. Al terminar de construir (*build*: armar el sitio completo en la carpeta `_site`), imprime la dirección donde escucha, `http://127.0.0.1:4000/` (también funciona `http://localhost:4000/`). Ábrela en el navegador: ahí está tu primer sitio. `127.0.0.1` es la dirección de **tu propio computador** y `4000` el **puerto** (la «puerta» por la que escucha). Nadie más en internet puede verlo.

¿Por qué `bundle exec` delante? Porque le dice a Bundler: «ejecuta Jekyll con las versiones del `Gemfile.lock` de esta carpeta, no con las que haya instaladas por ahí». Sin esas dos palabras, el sistema puede usar otra versión de Jekyll y verás errores que no tienen nada que ver con tu sitio.

El servidor hace dos cosas. La primera es **construir** el sitio a una carpeta llamada `_site` (el capítulo 3 explica qué contiene). La segunda es **vigilar** tus archivos: cada vez que guardas uno, Jekyll vuelve a construir **el sitio completo**; en uno chico, eso tarda décimas de segundo. (La opción `--incremental` reconstruye solo lo cambiado, pero es experimental y el curso no la usa.) En la prueba, al añadir una línea a `about.markdown` con el servidor encendido, Jekyll escribió en su registro `Regenerating: 1 file(s) changed` y, en el siguiente renglón, `about.markdown` y `...done in 0.1567114 seconds`: una décima de segundo, y la página nueva ya respondía. La construcción inicial del sitio de ejemplo fue de 1,3 a 1,5 segundos en las tres veces que se midió.

Dos advertencias que ahorran frustración:

- **El navegador no se recarga solo.** Jekyll regenera los archivos, pero tú tienes que refrescar la pestaña (F5). Hay una opción, `--livereload`, que recarga la pestaña por ti, y la documentación de Jekyll la describe, pero depende de una gema (*EventMachine*) con una parte compilada. En esta máquina (Windows con Ruby 3.0.4) falló con `Unable to load the EventMachine C extension` y el servidor no arrancó. Si te pasa, no pierdes nada: deja el servidor sin esa opción y refresca a mano.
- **`_config.yml` no se vuelve a leer solo.** Lo dice el mismo archivo, en un comentario cerca del inicio: si lo cambias, detén el servidor (Ctrl+C en la terminal) y vuelve a arrancarlo.

Otras opciones útiles de `serve`, de la misma documentación: `--port 4001` si el 4000 está ocupado, `--drafts` para ver también los borradores (capítulo 6) y `--open-url` para abrir el navegador al arrancar. Para detener el servidor, Ctrl+C. Para construir **sin** servidor, solo `bundle exec jekyll build`: en esta máquina, el comando completo (arrancar Ruby y construir el sitio de ejemplo) tardó unos 4,2 segundos en total.

*Diagrama: **Lo que pasa cuando guardas un archivo con `jekyll serve` encendido.** Cuatro participantes de izquierda a derecha: tu editor, la carpeta del sitio, Jekyll (el servidor) y el navegador. El tiempo corre hacia abajo. ① Tú guardas `about.markdown` en el editor. ② Jekyll, que vigila la carpeta, ve el cambio. ③ Jekyll vuelve a construir el sitio completo y lo escribe en `_site/`. ④ Tú refrescas el navegador (F5). ⑤ El navegador pide la página a `127.0.0.1:4000` y recibe la versión nueva. Una barra a la derecha marca «una décima de segundo» junto a los pasos ② y ③, y una nota sobre ④: «con `--livereload` este paso es automático».* ([ver el diagrama](https://aaramirez.github.io/jekyll/02-instalar-y-primer-sitio.html#02-diagrama-3))

### Práctica (en la terminal): Crea tu primer sitio y míralo en el navegador

Vas a crear un sitio nuevo con `jekyll new`, encender el servidor local, cambiar un texto y ver cómo se regenera. Necesitas Jekyll instalado (la sección anterior). No publica nada: todo queda en tu computador y la carpeta se puede borrar al final.

```
# Windows (PowerShell)
cd "$HOME"
jekyll new primer-sitio
cd primer-sitio
bundle info minima
bundle exec jekyll serve

# macOS y Linux
cd ~
jekyll new primer-sitio
cd primer-sitio
bundle info minima
bundle exec jekyll serve
```

1. Cuando el servidor diga `Server running...`, abre `http://localhost:4000/` en el navegador. Haz clic en «About» y en el título del artículo de ejemplo.
2. Sin detener el servidor, abre `about.markdown` con tu editor de texto, cambia una frase y guarda. Mira la terminal y después refresca la pestaña del navegador.
3. Cambia ahora el `title` de `_config.yml`, guarda y refresca: ¿cambió el título del sitio? Detén el servidor con Ctrl+C, vuelve a arrancarlo con el último comando y refresca otra vez.
4. Cuando termines, detén el servidor con Ctrl+C.

**Qué observar:** al guardar `about.markdown`, la terminal imprime `Regenerating: 1 file(s) changed` con el nombre del archivo y un `...done in` de décimas de segundo; al refrescar, ves tu frase. Con `_config.yml`, en cambio, no pasa nada hasta que reinicias el servidor: es el comportamiento que el propio archivo anuncia. `bundle info minima` te mostró la carpeta oculta donde vive el tema, con los `_layouts` que tu sitio usa sin tenerlos. Si `jekyll new` o `bundle exec jekyll serve` falla, la última sección te dice cómo leer el mensaje.

> **Laboratorio interactivo: La terminal simulada: corre cada comando y mira qué aparece**
>
> Es un simulador (no ejecuta nada de verdad): sus respuestas son las de una corrida real en Windows, recortadas. Corre los comandos en orden, con los botones o escribiéndolos, y mira a la derecha cómo crecen las carpetas. Prueba también a equivocarte: ejecutar `bundle exec jekyll build` fuera de la carpeta del sitio, o `cd primer-sitio` antes de `jekyll new`. El botón «Edita about.markdown» simula cambiar un archivo con el servidor encendido.
>
> Simulado: no ejecuta nada de verdad. Los mensajes son los de una corrida real en Windows (Ruby 3.0.4, Jekyll 4.4.1), recortados, con la ruta acortada a `C:/Users/tu-nombre`. En tu computador cambiarán las versiones, las rutas y los tiempos.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/02-instalar-y-primer-sitio.html#02-lab-1

## El `Gemfile` y la gema `github-pages`: la misma versión que usa GitHub

El `Gemfile` que creó `jekyll new` dice, en lo esencial:

```
source "https://rubygems.org"
gem "jekyll", "~> 4.4.1"
gem "minima", "~> 2.5"
group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.12"
end
```

Cada línea `gem` dice qué gema usar y, con `~>`, qué versiones aceptas. `~> 4.4.1` quiere decir «4.4.1 o una versión posterior de la rama 4.4», pero no la 4.5. El `Gemfile.lock`, que Bundler escribe solo, anota la versión exacta de cada gema (aquí, 39 entradas en su sección `GEM`, con Jekyll 4.4.1 entre ellas; el aviso «40 gems now installed» de `jekyll new` cuenta además a Bundler) y la versión de Bundler que lo generó. **Ese archivo sí se guarda en Git**, porque es lo que hace que tu computador, el de un colega y el servidor construyan con lo mismo. (Los archivos `Gemfile` y `Gemfile.lock` no se publican en el sitio: Jekyll los deja fuera por omisión.)

Aquí aparece un detalle que te puede costar horas si no lo sabes. La construcción clásica de GitHub Pages (la que corre sola cuando subes tus archivos, sin configurar nada) **no usa la última versión de Jekyll**. Usa un paquete de gemas congeladas llamado `github-pages`, que fija cada versión. Lo que usa hoy se consulta en `https://pages.github.com/versions.json`: el 12 de diciembre de 2026 decía `jekyll: 3.10.0`, `kramdown: 2.4.0`, `liquid: 4.0.4`, `jekyll-seo-tag: 2.8.0`, `jekyll-feed: 0.17.0` y `ruby: 3.3.4`, con el archivo modificado por última vez el 13 de agosto de 2025. La gema `github-pages` en RubyGems (233 al 3 de noviembre de 2026) también pide `jekyll = 3.10.0`.

La consecuencia es doble:

- Tu computador, con `jekyll new` de hoy, tiene Jekyll **4.4.1**. GitHub, en la construcción clásica, tiene **3.10.0**. Casi todo lo que verás en el curso funciona igual en las dos, pero no todo (por ejemplo, el capítulo 8 usa un convertidor de **Sass**, *Syntactically Awesome Style Sheets*, un lenguaje que se convierte en CSS, más nuevo).
- Hay dos maneras de resolverlo. La primera, usar la misma versión que GitHub **localmente**: en el `Gemfile` se comenta la línea `gem "jekyll"` y se activa `gem "github-pages", group: :jekyll_plugins` (el propio `Gemfile` que crea `jekyll new` trae esa línea comentada y lo explica). La segunda, que es la que usa el portafolio de Rocío desde el capítulo 9, es **construir con GitHub Actions** (*acciones de GitHub*, el servicio de GitHub que ejecuta tareas automáticas sobre tu repositorio): tú decides la versión, la de tu `Gemfile`, y GitHub solo publica el resultado.

*Diagrama: **Dos versiones de Jekyll, dos maneras de cerrar la brecha.** Arriba, dos columnas: «Tu computador: `jekyll new` de hoy, Jekyll 4.4.1» y «GitHub Pages, construcción clásica: Jekyll 3.10.0 (consultado el 12 de diciembre de 2026)». Debajo, dos salidas. Salida A: «el `Gemfile` usa `github-pages` y tu computador queda con Jekyll 3.10.0» (misma versión, pero atada a la de GitHub). Salida B: «construir con GitHub Actions desde el capítulo 9 y usar Jekyll 4.4.1 en los dos lados» (tú decides la versión). Una línea de «lo que el curso usa»: portafolio de Rocío con Jekyll 4.4.1 y Actions.* ([ver el diagrama](https://aaramirez.github.io/jekyll/02-instalar-y-primer-sitio.html#02-diagrama-4))

### Práctica (en la terminal): La versión de tu computador y la de GitHub

Vas a comparar la versión de Jekyll que tienes con la que usa la construcción clásica de GitHub Pages. Solo lee y no instala nada.

```
# Windows (PowerShell)
cd "$HOME\primer-sitio"
bundle exec jekyll -v
(curl.exe -s https://pages.github.com/versions.json | ConvertFrom-Json).jekyll

# macOS y Linux
cd ~/primer-sitio
bundle exec jekyll -v
curl -s https://pages.github.com/versions.json | grep -o '"jekyll":"[^"]*"'
```

1. El segundo comando muestra la versión de tu sitio.
2. El tercero pide el archivo público de versiones de GitHub Pages y muestra la de Jekyll. Si prefieres el navegador, abre `https://pages.github.com/versions.json` y busca `"jekyll"`.
3. Abre también el `Gemfile` de `primer-sitio` y busca la línea que menciona `github-pages`.

**Qué observar:** el 12 de diciembre de 2026, en esta máquina, tu Jekyll era `4.4.1` y el de GitHub, `3.10.0`: una diferencia de versión mayor. La línea de `github-pages` en el `Gemfile` está comentada con `#`: es la opción A de la figura. El archivo `versions.json` cambia cuando GitHub actualiza sus gemas, así que tu consulta puede dar otro número.

## El camino sin instalar nada: editar en GitHub y dejar que Pages construya

Hay un camino que evita Ruby por completo, y vale la pena conocerlo, porque a veces es lo que necesitas (editar desde un computador prestado, desde la tablet, o probar la idea antes de instalar). Con una cuenta gratuita de GitHub, creas un repositorio llamado `TU-USUARIO.github.io`, agregas archivos desde el navegador (el botón «Add file» y «Create new file») y activas GitHub Pages desde la rama. GitHub construye el sitio con Jekyll **por ti**, en sus servidores, cada vez que guardas un archivo: no hay Ruby, ni Bundler, ni `bundle exec` en tu máquina. Los detalles (el nombre exacto del repositorio, los pasos de «Settings → Pages», cuánto tarda) están en el capítulo 9, y la edición en línea con un editor completo también está disponible con la tecla `.` en un repositorio, según la documentación de GitHub.

Este camino tiene un costo: el ciclo de cambio es largo (guardas, esperas que GitHub construya, miras) y los errores se leen en una página de la web, no en tu terminal. Por eso conviene tener Jekyll también en local: el servidor responde en décimas de segundo, y cuando algo falla, el mensaje aparece al lado de lo que escribiste. Como regla: el camino sin instalar sirve para empezar y para arreglos chicos; el local, para trabajar de verdad.

*Diagrama: **Dos caminos para ver tu sitio.** Dos filas con sus pasos y su tiempo de espera. Primera fila, «En tu computador»: instalas Ruby y Jekyll una vez; editas un archivo; `bundle exec jekyll serve` regenera en una décima de segundo; refrescas el navegador. Segunda fila, «Solo en GitHub»: cuenta gratuita y repositorio; editas un archivo en la web; GitHub construye en sus servidores; esperas (según su documentación, hasta 10 minutos) y abres la dirección pública. Cada fila lleva a la derecha un recuadro con lo bueno y lo malo: el primero, rápido y con errores a la vista, pero con instalación; el segundo, sin instalación, pero lento y con errores en una página de la web.* ([ver el diagrama](https://aaramirez.github.io/jekyll/02-instalar-y-primer-sitio.html#02-diagrama-5))

## Errores comunes al instalar y cómo leerlos

Un error de Jekyll es largo y asusta, pero se lee con una regla: **busca la primera línea que diga qué pasó**, normalmente la que empieza con el tipo de error (`Liquid Exception`, de **Liquid**, el lenguaje de plantillas de Jekyll; `YAML Exception`, `Could not locate…`) y nombra un archivo. Las líneas que empiezan con `from ...` son el rastro interno de Ruby (*backtrace*): no hace falta leerlas, y Jekyll las oculta salvo que le pidas `--trace`. Estos son los que se vieron al preparar el capítulo, con sus mensajes reales (las rutas se acortan):

| Lo que ves | Qué significa | Qué hacer |
|---|---|---|
| `jekyll` o `ruby` «no se reconoce» o `command not found` | La terminal no encuentra Ruby: no está instalado o el `PATH` no se actualizó | Cierra la terminal y abre una nueva; en Windows, reinicia si sigue igual (lo dice la documentación). Ejecuta `ruby -v` para comprobar |
| `Could not locate Gemfile or .bundle/ directory` | Estás en una carpeta que no es un sitio Jekyll | `cd` a la carpeta que tiene el `Gemfile` y repite |
| `Gem::Ext::BuildError: ERROR: Failed to build gem native extension`, con líneas `checking for openssl/ssl.h... no` y al final `An error occurred while installing openssl (4.0.2)` | Una gema necesita compilar código en C y faltan las herramientas o las bibliotecas (*headers*); a veces la gema es demasiado nueva para tu Ruby | Mira el nombre de la gema en la última línea. Instala las herramientas de compilación de la primera sección y, si sigue, actualiza Ruby. En esta máquina salió al probar `github-pages` con Ruby 3.0.4 |
| `Your user account isn't allowed to install to the system RubyGems` | Estás intentando instalar gemas en el Ruby del sistema | No uses `sudo`: instala un Ruby propio (chruby, RubyInstaller) o configura `GEM_HOME` como en la sección de Linux |
| `YAML Exception reading ...: mapping values are not allowed in this context at line 2 column 12` | El front matter de **una página** tiene un error de YAML: aquí, un título con dos puntos sin comillas. Jekyll avisa y sigue con las demás páginas | Mira el archivo y la línea que nombra; pon comillas al valor: `title: "Roto: sin cerrar"` |
| `...\_config.yml): mapping values are not allowed in this context at line 1 column 12 (Psych::SyntaxError)` | **`_config.yml`** tiene un error de YAML (aquí, el mismo título sin comillas) y Jekyll se detiene: no construye nada | Corrige la línea que nombra, igual que arriba: `title: "Roto: sin cerrar"` |
| `Liquid Exception: Liquid syntax error (line 1): Unknown tag 'si'` | Escribiste `{% si %}` y Liquid no conoce esa etiqueta | Revisa el nombre de la etiqueta (`if`, `for`, `assign`…). El capítulo 4 las enseña |
| `Liquid Exception: Could not locate the included file 'no-existe.html' in any of [...]` | Un `include` apunta a un archivo que no está en `_includes` | Revisa el nombre y la carpeta |
| `Unable to load the EventMachine C extension` | `--livereload` no pudo cargar su parte compilada | Arranca `serve` sin esa opción |
| `Build Warning: Layout 'noexiste' requested in … does not exist` | El front matter pide un layout que no existe | Es un aviso, no un error: la página se construye sin plantilla. Corrige el nombre de `layout` |

Dos más, sin mensaje que citar. Si Jekyll dice `Configuration file: (INVALID)` y «Using defaults», tu `_config.yml` es YAML válido pero no es una lista de `clave: valor` (por ejemplo, tiene solo texto suelto), y Jekyll lo ignoró entero: míralo. Y si el puerto 4000 está ocupado por otro programa, arranca con `--port 4001`.

*Diagrama: **Cómo leer un error de Jekyll.** Un diagrama de pasos de arriba hacia abajo con un ejemplo real al lado. Primer paso: «Busca la primera línea que diga qué pasó», con el ejemplo `Liquid Exception: Liquid syntax error (line 1): Unknown tag 'si' in t.md`. Segundo paso: «Anota el archivo y la línea», con el recuadro `t.md, línea 1` marcado. Tercer paso: «Ignora las líneas `from ...`: son el rastro interno», con un bloque de tres líneas `from ...rb:` en gris atenuado. Cuarto paso: «Corrige y vuelve a construir», que cierra el ciclo con una flecha de regreso al primero.* ([ver el diagrama](https://aaramirez.github.io/jekyll/02-instalar-y-primer-sitio.html#02-diagrama-6))

> **En la práctica.** Equipos que mantienen un sitio con Jekyll rara vez dejan cada instalación al azar. Anotan la versión de Ruby en el repositorio (en un archivo `.ruby-version` o en el flujo de GitHub Actions), guardan el `Gemfile.lock` y piden a quien llegue que ejecute `bundle install` y `bundle exec jekyll serve`: los mismos dos comandos de este capítulo. Cuando algo falla en una máquina y funciona en otra, casi siempre es una diferencia de versión: por eso el `Gemfile.lock` es el archivo que no se borra.

## Lo que te llevas

**Probar en local con las mismas versiones que en producción.** Jekyll es una gema de Ruby: se instala con Ruby, RubyGems y Bundler, con los comandos de cada sistema, y se usa dentro de cada sitio con `bundle exec`. `jekyll new nombre` crea un sitio mínimo con un tema; `bundle exec jekyll serve` lo sirve en `http://localhost:4000/` y regenera en décimas de segundo cuando guardas un archivo, menos `_config.yml`, que exige reiniciar el servidor. El `Gemfile` lista las gemas y el `Gemfile.lock`, que va en Git, fija las versiones exactas. La construcción clásica de GitHub Pages usa Jekyll 3.10.0 (según `versions.json`, 12 de diciembre de 2026) y la tuya, probablemente 4.4: se cierra la brecha con la gema `github-pages` o, mejor, construyendo con GitHub Actions. Y un error de Jekyll se lee de arriba abajo: la primera línea que dice qué pasó, y el archivo y la línea que nombra.

## Pruébate

### Pruébate

- **¿Qué es una gema y para qué sirve Bundler?**
  Respuesta: Una gema es un paquete de Ruby, como Jekyll o un tema. Bundler lee el `Gemfile` e instala exactamente las versiones que pide, para que el sitio se construya igual en cualquier computador.
- **¿Para qué se escribe `bundle exec` antes de `jekyll serve`?**
  Respuesta: Para que Jekyll corra con las versiones del `Gemfile.lock` de esa carpeta y no con las que estén instaladas en el sistema.
- **Cambias el `title` en `_config.yml` con el servidor encendido y la página no cambia. ¿Qué haces?**
  Respuesta: Detienes el servidor (Ctrl+C) y lo vuelves a arrancar: Jekyll no vuelve a leer `_config.yml` mientras corre.
- **¿Por qué tu sitio local y el publicado por la construcción clásica de GitHub Pages pueden comportarse distinto?**
  Respuesta: Porque tu Jekyll es más nuevo (4.4.1 en esta prueba) y GitHub, con la gema `github-pages`, usa uno más viejo (3.10.0). Se arregla usando `github-pages` en tu `Gemfile` o construyendo con GitHub Actions.
- **¿Qué línea de un error de Jekyll lees primero y cuáles ignoras?**
  Respuesta: Lees la primera que dice el tipo de error y nombra un archivo y una línea (por ejemplo, `Liquid Exception: … Unknown tag 'si' in t.md`). Ignoras las que empiezan con `from`, que son el rastro interno.
- **Si no quieres instalar Ruby, ¿qué alternativa tienes y cuál es su costo?**
  Respuesta: Crear el repositorio en GitHub y editar desde el navegador: GitHub construye el sitio con Jekyll por ti. El costo es que cada cambio tarda más en verse y los errores se leen en una página web.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el `PATH` en macOS y Linux y cómo se edita?
   Pista: busca «PATH environment variable bash zsh».
2. ¿Qué es un administrador de versiones de Ruby (chruby, rbenv, rvm) y qué problema resuelve frente a instalar un solo Ruby?
   Pista: busca «ruby version manager comparison».
3. ¿Cuándo conviene fijar una versión con `=` en vez de `~>` en un `Gemfile`?
   Pista: busca «Bundler gemfile version pinning».
4. ¿Qué es WSL (*Windows Subsystem for Linux*) y cuándo conviene para instalar Jekyll en Windows?
   Pista: busca «Jekyll on WSL».
5. ¿Qué es un puerto de red y por qué Jekyll usa el 4000?
   Pista: busca «qué es un puerto TCP».

## Para saber más

### Para saber más

- [Instalación de Jekyll](https://jekyllrb.com/docs/installation/) · los requisitos y las guías por sistema operativo (macOS, Ubuntu, otros Linux, Windows), en inglés
- [Jekyll en Windows](https://jekyllrb.com/docs/installation/windows/) · la instalación con RubyInstaller y sus advertencias, en inglés
- [Estructura de directorios](https://jekyllrb.com/docs/structure/) · qué es cada carpeta y archivo de un sitio, en inglés
- [Versiones de dependencias de GitHub Pages](https://pages.github.com/versions/) · qué versión de Jekyll y de cada gema usa la construcción clásica, en inglés
- [Acerca de GitHub Pages y Jekyll](https://docs.github.com/es/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll) · cómo construye GitHub tu sitio, en español
- [Bundler](https://bundler.io/) · el sitio oficial del administrador de dependencias, en inglés
