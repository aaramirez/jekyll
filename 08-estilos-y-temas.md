---
titulo: "Estilos y temas"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 08 de 16"
url: https://aaramirez.github.io/jekyll/08-estilos-y-temas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Estilos y temas

*Hasta ahora el sitio de Rocío funcionaba, pero se veía con un solo archivo de estilos escrito a mano. Este capítulo le da orden: el CSS se divide en piezas con Sass, la carpeta de recursos guarda las imágenes y los guiones, y el diseño completo se puede comprar hecho, como un tema, o escribir propio. Verás qué trae un tema, cómo cambiar solo una pieza de él, y por qué Rocío eligió no usar ninguno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/08-estilos-y-temas.html.

En el capítulo 7 el sitio ya tiene datos, colecciones y valores por defecto. Falta lo que ve la gente: color, tipografía, espacios. Hay tres caminos, y este capítulo los recorre:

1. **Escribir el CSS propio**, que es lo que hace Rocío, ordenado con Sass.
2. **Usar un tema**, un diseño ya hecho que se instala con una línea de configuración.
3. **Mezclar**: un tema, y cambiar solo las piezas que no te gustan.

Este capítulo no enseña CSS: la cascada, la caja, Flexbox y el diseño adaptable están en el curso [Páginas web](https://aaramirez.github.io/paginas-web/04-css-cascada-y-caja.html). Aquí importa **cómo Jekyll prepara y entrega** el CSS.

> **Imagínalo así.** Piensa en el vestuario de una obra de teatro. Puedes alquilar un vestuario completo, que queda bien enseguida pero se parece al de otras obras (un tema). Puedes coser uno a medida, que es tuyo pero cuesta tiempo (CSS propio). O alquilar el vestuario y mandar a arreglar solo el sombrero (un tema con una pieza sobrescrita). Y en cualquier caso, quien cose lo hace por piezas (mangas, cuello, botones) y no de un solo trozo: eso son los parciales de Sass.

La carpeta de este capítulo es `cap08_estilos/`. Respecto de `cap07_datos_y_colecciones/`, el archivo `assets/css/estilos.css` desaparece y en su lugar hay cinco parciales en `_sass/` y un punto de entrada, `assets/css/estilos.scss`.

## Sass: variables y archivos parciales en `_sass` (CSS a fondo está en Páginas web)

**Sass** (*Syntactically Awesome Style Sheets*, hojas de estilo con sintaxis más potente) es un lenguaje que se parece a CSS y se **compila** (*compile*, traducir de un lenguaje a otro) a CSS: tú escribes `.scss` (*Sassy CSS*, la forma de Sass que es un CSS corriente con extras), Jekyll lo convierte en `.css` al construir el sitio, y el navegador solo ve el resultado. Jekyll trae el compilador incluido. Aporta tres cosas.

**Variables.** Un valor que se repite se escribe una vez. En `_sass/_variables.scss`:

```
// Valores de Sass: se usan al compilar y salen como variables CSS.
$acento: #b4472f;
$ancho-maximo: 60rem;
$punto-ancho: 48rem;
```

Una variable de Sass empieza con `$`. Y para que el valor llegue a una **variable CSS** (*custom property*, propiedad personalizada que el navegador conoce), se escribe con `#{…}`, una **interpolación** (*interpolation*, meter el valor de una variable dentro de otro texto):

```
:root {
  --color-acento: #{$acento};
  --ancho-maximo: #{$ancho-maximo};
}
```

**Parciales** (*partials*). Un archivo cuyo nombre empieza con guion bajo, como `_base.scss`, no produce un `.css` por sí solo: es una pieza que otro archivo carga. Cada pieza de Rocío tiene una tarea:

| Parcial | Contiene |
|---|---|
| `_variables.scss` | los colores, las fuentes, los espacios y el modo oscuro (*dark mode*, colores claros sobre fondo oscuro que el visitante pide en su sistema) |
| `_base.scss` | el reinicio de estilos, el cuerpo, los títulos, los enlaces y el enlace «Saltar al contenido» |
| `_cabecera.scss` | la marca y el menú |
| `_tarjetas.scss` | las tarjetas de proyecto |
| `_articulo.scss` | el texto de los artículos |

**Un punto de entrada.** El archivo que los reúne es `assets/css/estilos.scss`, y lo único especial que tiene es que **empieza con dos líneas de tres guiones** (un front matter vacío), la señal para que Jekyll lo procese en lugar de copiarlo tal cual:

```
---
---
@use "variables";
@use "base";
@use "cabecera";
@use "tarjetas";
@use "articulo";
```

`@use` carga un parcial por su nombre, sin guion bajo y sin extensión. El resultado es un solo archivo, `_site/assets/css/estilos.css`, y la página sigue diciendo `<link rel="stylesheet" href="/assets/css/estilos.css">`: para el navegador, nada cambió.

Algunas reglas del compilador que conviene saber:

- `@use` da a cada parcial un **espacio de nombres** (*namespace*, un prefijo que evita confundir nombres iguales de archivos distintos): en `_base.scss`, `@use "variables" as v;` permite escribir `v.$punto-ancho` para usar una variable de otro parcial.
- Los comentarios `//` se quitan al compilar; los `/* … */` se quedan en el CSS.
- Cambiar el orden de los `@use` cambia el orden del CSS resultante, y en CSS el orden cuenta cuando dos reglas se pisan.
- En `sass:` de `_config.yml` puedes pedir el resultado comprimido: `style: compressed`. En esta máquina, el CSS de Rocío pasó de 8 653 a 6 135 bytes al activarlo.
- Junto al `.css`, Jekyll escribe un `.css.map` (*source map*, mapa de origen): es lo que permite que las herramientas del navegador te muestren que una regla viene de `_cabecera.scss` y no solo del `.css` compilado.

Hay una advertencia de **compatibilidad** que importa mucho. Este código usa `@use`, la sintaxis moderna de Sass, que entienden Jekyll 4 y su compilador actual. Pero la construcción **clásica** de GitHub Pages (la que se activa sin escribir un flujo de trabajo) usa un conjunto de versiones fijo, publicado en `pages.github.com/versions.json`: al 12 de diciembre de 2026, Jekyll 3.10.0 con el convertidor de Sass 1.5.2, que usa el compilador antiguo (la gema `sass` 3.x). Lo probé: ese compilador **no entiende `@use`** y lo deja escrito tal cual en el CSS, que el navegador ignora. En esa ruta se usa `@import`. En el [capítulo 9](https://aaramirez.github.io/jekyll/09-github-pages.html) se publica con **GitHub Actions**, que construye con el Jekyll 4 que tú elijas, y por eso el código de este capítulo funciona.

*Diagrama: **De cinco parciales a un CSS.** A la izquierda, la carpeta `_sass/` con sus cinco parciales (`_variables`, `_base`, `_cabecera`, `_tarjetas`, `_articulo`). Al centro, `assets/css/estilos.scss`, con su front matter vacío y cinco líneas `@use`. Una flecha etiquetada «Jekyll + Sass (al construir)» va hacia `_site/assets/css/estilos.css`, y otra más pequeña hacia `estilos.css.map`. A la derecha, el navegador, que solo recibe el `.css`. Debajo, una nota: «el visitante nunca ve `.scss`».* ([ver el diagrama](https://aaramirez.github.io/jekyll/08-estilos-y-temas.html#08-diagrama-1))

### Práctica (en la terminal): Cambia una variable y mira todo el sitio cambiar de color

Vas a modificar `$acento` en un solo lugar y comprobar que sale en el CSS compilado. Necesitas la carpeta `cap08_estilos/` del proyecto `portafolio`.

```
# Windows (PowerShell)
Copy-Item -Recurse cap08_estilos mi-estilo
cd mi-estilo

# macOS y Linux
cp -r cap08_estilos mi-estilo
cd mi-estilo
```

1. Instala y construye una vez, y mira el valor del acento en el CSS que salió:

```
bundle install
bundle exec jekyll build
```

```
# Windows (PowerShell)
Select-String -Path _site\assets\css\estilos.css -Pattern "color-acento"

# macOS y Linux
grep "color-acento" _site/assets/css/estilos.css
```

2. Abre `_sass/_variables.scss`, cambia `#b4472f` por `#2f6f8f` en la línea `$acento` y vuelve a construir. Repite el `grep` o el `Select-String` de arriba.
3. Para verlo, arranca el servidor y abre `http://localhost:4000`:

```
bundle exec jekyll serve
```

Con el servidor activo, vuelve a cambiar el color: Jekyll recompila al guardar, y basta con recargar la página.

**Qué observar:** en el CSS compilado aparece una línea `--color-acento: #2f6f8f` (la del modo claro) y otra con el color del modo oscuro (`#f08a6c`), que **no** cambió: esa línea se escribió a mano en `_variables.scss`, porque el color del modo oscuro es otro. Cambiaste un valor en un archivo y se movieron los enlaces, las insignias y los botones; eso es lo que compra una variable. Cuando termines, detén el servidor con `Ctrl+C`.

## La carpeta de recursos: CSS, imágenes y JavaScript

Todo lo que no es una página (imágenes, hojas de estilos, guiones, tipos de letra, el PDF del currículo) se llama **recurso** (*asset*) o archivo estático. La convención es poner todo en `assets/`, con una subcarpeta por tipo. En el sitio de Rocío:

```
assets/
├── css/
│   └── estilos.scss
└── img/
    ├── cuentos-del-rio-600.webp
    ├── rocio-400.avif
    └── favicon.svg …
```

Jekyll no tiene reglas especiales para el nombre `assets`: es una convención que usan casi todos los temas, y así quien llegue al proyecto sabe dónde buscar. Lo que sí tiene reglas es **qué se copia y qué se procesa**:

- **Un archivo sin front matter se copia tal cual** a `_site/` con la misma ruta: una imagen, un `.js`, un `.pdf`.
- **Un archivo con front matter se procesa**, aunque sea `.css` o `.js`. Si es `.scss` o `.sass`, además se compila a `.css`. Eso es lo que pasa con `estilos.scss`.
- Un archivo con front matter pasa por **Liquid**. Se puede aprovechar (poner `{{ site.title }}` en un guion), pero es una trampa si tu CSS o JavaScript tiene dos llaves seguidas (`{{`), que Liquid intentará interpretar.
- Las carpetas y archivos que empiezan por guion bajo, punto, almohadilla o tilde no se copian, salvo que los indiques en `include:`.

Para referirte a un recurso desde una plantilla, usa el filtro `relative_url`, igual que con los enlaces: `{{ '/assets/css/estilos.css' | relative_url }}`. Así el sitio funciona igual en la raíz de un dominio que en una subcarpeta (`baseurl`).

Una regla para el JavaScript: el sitio de Rocío no tiene ninguno, y no por falta de ganas. Cada guion es otro archivo que cargar y otra cosa que se puede romper. Si el día de mañana agregas un menú que se abre y se cierra, el guion se guarda en `assets/js/menu.js` y se carga al final del `body` con `defer` (*defer*, «aplazar»: el navegador baja el guion sin detener la página y lo ejecuta cuando ella termina de leerse). Para las imágenes, el tamaño, el formato y los atributos `width` y `height` están en el capítulo [Texto, color e imágenes de «Páginas web»](https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html).

*Diagrama: **Qué hace Jekyll con cada archivo de `assets/`.** Un árbol con cuatro archivos y una flecha a cada destino en `_site/`. `img/cuentos-del-rio-600.webp` (sin front matter): se copia igual. `js/menu.js` (sin front matter): se copia igual. `css/estilos.scss` (con front matter vacío): se compila y sale como `css/estilos.css` más `estilos.css.map`. `js/datos.js` (con front matter y Liquid): se procesa con Liquid y se copia como `.js`. Una nota: «con front matter, se procesa; sin él, se copia».* ([ver el diagrama](https://aaramirez.github.io/jekyll/08-estilos-y-temas.html#08-diagrama-2))

## Temas como gema y `remote_theme`

Un **tema** (*theme*) es un diseño empaquetado: layouts, includes, estilos y a veces recursos, listos para usar con tu contenido. Hay dos formas de instalarlo.

**Como gema.** Una **gema** (*gem*) es un paquete de Ruby. Es el camino que ya viste en el [capítulo 2](https://aaramirez.github.io/jekyll/02-instalar-y-primer-sitio.html), con `minima`, el tema que trae `jekyll new`. Dos líneas lo activan:

```
# Gemfile
gem "minima", "~> 2.5"
```

```
# _config.yml
theme: minima
```

Mira dónde quedaron los archivos del tema: no están en tu carpeta, sino en la gema instalada. `bundle info --path minima` te dice dónde (córrelo dentro de `cap02_primer_sitio/`, la carpeta que usa `minima`).

**Como tema remoto** (`remote_theme`). Un tema puede vivir en un repositorio de GitHub sin ser una gema. El complemento `jekyll-remote-theme` lo baja al construir:

```
# _config.yml
remote_theme: pages-themes/cayman
plugins:
  - jekyll-remote-theme
```

La forma es `PROPIETARIO/REPOSITORIO`, y puedes fijar una versión con `@`: `pages-themes/cayman@v0.2.0`. Para correr el sitio en tu máquina, el complemento debe estar también en el Gemfile (`gem "jekyll-remote-theme"`).

Cuál elegir depende de dónde publiques. La [documentación de GitHub Pages](https://docs.github.com/es/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll) lo dice así:

- La construcción **clásica** acepta `theme:` solo con una lista de **trece temas** aprobados: Architect, Cayman, Dinky, Hacker, Leap day, Merlot, Midnight, Minima, Minimal, Modernist, Slate, Tactile y Time machine. Cualquier otro se instala con `remote_theme`.
- Con **GitHub Actions** (capítulo 9), construyes tú mismo y puedes usar cualquier tema que sea una gema.

Antes de instalar un tema que no escribiste, haz tres comprobaciones: que se **mantenga** (mira la fecha del último cambio), que **funcione con tu versión de Jekyll** (el README lo dice) y que su **licencia** permita usarlo. Un tema abandonado es una dependencia que un día deja de construir.

*Diagrama: **Tres formas de poner estilo.** Tres columnas. `theme: minima`: los archivos viven dentro de la gema instalada, se activa con una línea en `_config.yml` y una en el Gemfile, y funciona en la construcción clásica solo si el tema está en la lista de trece. `remote_theme: dueño/repo`: los archivos se bajan de GitHub al construir, funciona con el complemento `jekyll-remote-theme`, sirve para cualquier tema público. Sin tema: el CSS está en tu propio repositorio, en `_sass/` y `assets/`, con tus propios layouts, no depende de nadie. Una fila inferior compara cuánto control da cada uno: poco, poco y total.* ([ver el diagrama](https://aaramirez.github.io/jekyll/08-estilos-y-temas.html#08-diagrama-3))

> **Laboratorio interactivo: Un mismo contenido con minima, con el CSS de Rocío y sin estilos**
>
> Cambia entre las tres opciones y mira cómo la misma lista de proyectos cambia de aspecto. Con el CSS de Rocío, mueve el selector de color (el equivalente de `$acento`) y activa el modo oscuro del sistema para ver cómo responde el diseño.
>
> Real: las hojas de estilo que ves son las compiladas por Jekyll en esta máquina, con `sass: style: compressed`: la de `minima` 2.5.2 (`main.css`) y la de Rocío (`estilos.css`). El contenido es el mismo; cambia el HTML porque cada una espera sus propias clases.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/08-estilos-y-temas.html#08-lab-1

## Sobrescribir un archivo del tema sin copiarlo todo

Supón que `minima` te gusta, salvo el pie. No hace falta copiar el tema entero ni hacer un tema nuevo: Jekyll busca cada archivo primero en **tu sitio** y solo después en el tema. Si existe `_includes/footer.html` en tu proyecto, gana sobre el de la gema. Así que lo que sigue es:

1. Encontrar el archivo en la gema.
2. **Copiar solo ese archivo** a la misma ruta en tu sitio.
3. Editarlo.

Para el paso uno:

```
bundle info --path minima
```

Eso imprime la carpeta de la gema, con una carpeta `_includes` dentro que tiene `footer.html`, `header.html`, `head.html`, `social.html`… En la práctica de abajo lo haces.

Lo que sirve así (lo dice la documentación de Jekyll sobre temas): `_layouts`, `_includes`, `_sass`, `assets` y `_data`. Pero hay un matiz con los estilos que **comprobé construyendo** y que no es evidente: si copias solo un parcial, como `_sass/minima/_base.scss`, **tu copia no se usa**. El archivo `_sass/minima.scss` del tema lo carga con una ruta relativa, y Sass lo busca primero junto a él, en la gema. Hay dos formas de cambiar los estilos de un tema:

- **Agregar y redefinir desde el punto de entrada.** Creas `assets/main.scss` (el archivo que el tema compila a `main.css`) con front matter vacío, **redefines las variables antes del `@import`** y escribes tus reglas al final:

```
---
---
$brand-color: #b4472f;
@import "minima";
.site-title { letter-spacing: 0.1em; }
```

Funciona porque las variables de `minima` están escritas con `!default`: si ya existe una con ese nombre, no la pisan.

- **Copiar también `_sass/minima.scss`**, el que importa los parciales, y entonces tus parciales sí valen. El costo: si una versión nueva del tema agrega un parcial, el tuyo no lo carga.

La primera es la que conviene casi siempre. La regla general: **copia lo mínimo**. Cada archivo copiado es un archivo que ya no se actualiza con el tema y que te toca mantener.

> **Laboratorio interactivo: Copia archivos de minima a tu sitio y mira cuál gana**
>
> Marca los archivos que copiarías a tu sitio. Verás la estructura que resulta, qué versión de cada archivo usa Jekyll y cuántos tienes que mantener a partir de ahora, incluida la trampa de los parciales de Sass.
>
> Real: los nombres son los archivos de `minima` 2.5.2 (los que muestra `bundle info --path minima`). Para los layouts, los includes y los archivos de `assets`, gana el del sitio si tiene la misma ruta; para Sass hay una trampa que el laboratorio muestra.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/08-estilos-y-temas.html#08-lab-2

### Práctica (en la terminal): Sobrescribe el pie de minima y cambia su color

Vas a cambiar el pie del tema con un solo archivo y su color con un punto de entrada. Necesitas la carpeta `cap02_primer_sitio/`, que usa `minima`.

```
# Windows (PowerShell)
Copy-Item -Recurse cap02_primer_sitio mi-tema
cd mi-tema

# macOS y Linux
cp -r cap02_primer_sitio mi-tema
cd mi-tema
```

1. Averigua dónde está la gema y mira cómo se llaman sus includes:

```
bundle install
bundle info --path minima
```

```
# Windows (PowerShell)
Get-ChildItem "$(bundle info --path minima)\_includes" -Name

# macOS y Linux
ls "$(bundle info --path minima)/_includes"
```

2. Copia **solo** el pie a tu sitio:

```
# Windows (PowerShell)
New-Item -ItemType Directory -Force _includes | Out-Null
Copy-Item "$(bundle info --path minima)\_includes\footer.html" _includes\footer.html

# macOS y Linux
mkdir -p _includes
cp "$(bundle info --path minima)/_includes/footer.html" _includes/footer.html
```

3. Abre `_includes/footer.html` y, justo antes de la etiqueta de cierre `</footer>`, agrega una línea: `<p>Hecho con cariño en Medellín.</p>`. Construye y busca el texto en el resultado:

```
bundle exec jekyll build
```

```
# Windows (PowerShell)
Select-String -Path _site\index.html -Pattern "con cariño"

# macOS y Linux
grep "con cariño" _site/index.html
```

4. Ahora los estilos: crea `assets/main.scss` con este contenido, vuelve a construir y mira el CSS:

```
---
---
$brand-color: #b4472f;
@import "minima";
```

**Qué observar:** el texto nuevo aparece en el HTML aunque tu carpeta solo tiene **un** archivo de `_includes`: el resto del tema (cabecera, layouts) sigue viniendo de la gema. En el CSS compilado, `#b4472f` reemplaza al azul por defecto de los enlaces, porque `$brand-color` se definió antes del `@import`. (Para ver el truco de los parciales, copia `_sass/minima/_base.scss` a tu sitio, agrégale una regla visible y construye: no aparecerá. Con `_sass/minima.scss` copiado también, sí.) Borra `_site` y `.jekyll-cache` al terminar.

## Sin tema: un CSS propio con variables y modo oscuro

Rocío no usa tema. Sus razones son las que dan casi todos los que escriben su propio CSS: su portafolio **es** su diseño (una ilustradora no puede parecerse a la plantilla de otra), el sitio es chico (cuatro layouts, tres includes, cinco parciales), y un tema añade cosas que no necesita (suscripción RSS, *Really Simple Syndication*, un formato para seguir un sitio desde un lector de noticias; comentarios; íconos de redes) y una dependencia más que revisar. El costo es real: el CSS lo mantiene ella.

Lo que hace que ese CSS sea mantenible no es Sass: son las variables CSS, que se declaran en `:root` y se usan con `var()`:

```
:root {
  --color-fondo: #fffaf5;
  --color-texto: #2b2522;
  --color-acento: #b4472f;
}
body { background: var(--color-fondo); color: var(--color-texto); }
```

La diferencia con las variables de Sass es **cuándo viven**:

|  | Variable de Sass (`$acento`) | Variable CSS (`--color-acento`) |
|---|---|---|
| ¿Cuándo existe? | solo al compilar: en el CSS final ya no está | en el navegador, mientras se ve la página |
| ¿Puede cambiar con el visitante? | no | sí: modo oscuro, un botón de tamaño de letra |
| ¿Sirve en un `@media` (*media query*, regla que aplica estilos solo si se cumple una condición, como el ancho de la pantalla)? | sí (`v.$punto-ancho`) | no: `var()` no funciona dentro de la condición de un `@media` |

Por eso el código de Rocío usa **las dos, cada una para lo suyo**: `$punto-ancho` se usa en la condición de un `@media`, donde una variable CSS no puede entrar, y `--color-acento` es la que usa el CSS y la que cambia en el modo oscuro.

El **modo oscuro** es el mejor ejemplo. No se reescribe ninguna regla: solo se redefinen las variables cuando el sistema del visitante lo pide.

```
@media (prefers-color-scheme: dark) {
  :root {
    --color-fondo: #1d1a18;
    --color-texto: #f3ebe4;
    --color-acento: #f08a6c;
  }
}
```

Es, además, una decisión de **accesibilidad**: quien trabaja de noche o tiene sensibilidad a la luz pide el modo oscuro en su sistema, y la página lo respeta sin que haga nada. Junto con `color-scheme: light dark` en `:root`, el navegador también adapta sus controles (barras de desplazamiento, campos de formulario). Cada color del modo oscuro lo elige a mano quien diseña: invertir los claros no basta, porque el acento tiene que mantener el contraste con su fondo (en el código está anotado el contraste del acento claro: 5,2 a 1 sobre el fondo).

Cómo ordenar un CSS propio, según la cabecera del archivo de Rocío: variables primero, luego base (reinicio y tipografía), después maquetación, componentes, ajustes para pantallas distintas y, al final, las preferencias del usuario (modo oscuro, movimiento reducido). Ese orden también es el de los `@use`.

*Diagrama: **Variable de Sass frente a variable CSS.** Una línea de tiempo con tres momentos: «escribes» (el archivo `.scss` con `$acento`), «Jekyll compila» (el valor se copia dentro de `--color-acento`, y `$acento` desaparece) y «el visitante abre la página» (el navegador usa `--color-acento`). Debajo, dos filas: arriba, un `@media (min-width: 48rem)` que usa `$punto-ancho` (porque se resuelve al compilar); abajo, un `@media (prefers-color-scheme: dark)` que redefine `--color-acento` (porque se resuelve en el navegador, y cambia con el sistema del visitante).* ([ver el diagrama](https://aaramirez.github.io/jekyll/08-estilos-y-temas.html#08-diagrama-4))

> **En la práctica.** Minima, el tema que viene con `jekyll new`, trae cuatro layouts (`default`, `home`, `page`, `post`), diez archivos de `_includes` y 9 421 bytes de CSS compilado desde tres parciales. El sitio de Rocío, sin tema, tiene cuatro layouts (`base`, `pagina`, `articulo`, `taller`), tres includes (`cabecera`, `pie`, `tarjeta-proyecto`) y 8 653 bytes de CSS sin comprimir desde cinco parciales. Los tamaños se parecen; lo que cambia es de quién es cada línea. Cuando algo no te guste en `minima`, tienes que buscarlo en la gema y sobrescribirlo; cuando no te guste algo en tu propio CSS, lo cambias donde está. Y como el sitio de Rocío solo tiene tres includes, una persona (o un asistente) puede leerlo entero en minutos.

*Diagrama: **Cómo decide Jekyll qué archivo usar.** Un diagrama de decisión. Jekyll necesita `_includes/footer.html`. Primera pregunta: «¿existe en tu sitio?». Si sí: usa el tuyo y se detiene. Si no, segunda pregunta: «¿hay un tema activo?». Si sí: lo busca en la gema (o en el repositorio de `remote_theme`) y usa el del tema. Si no: error de archivo no encontrado. Una nota al pie: «con `_sass`, lo que importa es quién escribe la línea `@import`: la ruta relativa se resuelve primero junto al archivo que la contiene».* ([ver el diagrama](https://aaramirez.github.io/jekyll/08-estilos-y-temas.html#08-diagrama-5))

### Práctica (en el navegador): Mira el modo oscuro de Rocío sin cambiar tu sistema

Los navegadores permiten simular la preferencia de color del sistema, para probar sin cambiarla.

1. Abre cualquier sitio que respete `prefers-color-scheme`, o el sitio de la carpeta `cap08_estilos/` con `bundle exec jekyll serve` en `http://localhost:4000`.
2. Abre las herramientas del navegador (`F12`), y en Chrome o Edge busca el menú de tres puntos, **Más herramientas, Renderizado**, y el campo **Emular la función multimedia prefers-color-scheme**. En Firefox, en el inspector, los iconos de sol y luna.
3. Elige **dark** y mira cómo cambian el fondo, el texto y el acento.
4. En el panel de estilos, selecciona la etiqueta `body` y fíjate en los valores de `var(--color-fondo)`: el navegador muestra qué variable usa cada regla y de dónde viene.

**Qué observar:** al elegir `dark`, no se recarga nada: el navegador sustituye los valores de las variables y todo lo que las usa cambia a la vez. En el panel de estilos, si el sitio fue compilado con su mapa (`.css.map`), cada regla indica el parcial de origen (`_base.scss`, `_tarjetas.scss`), no el archivo compilado.

## Lo que te llevas

**Un buen sitio guarda el diseño en un solo lugar, y ese lugar es el que tú elijas.** El CSS se ordena con Sass en parciales que un punto de entrada reúne: las variables de Sass resuelven lo que se decide al compilar; las variables CSS, lo que cambia en el navegador, como el modo oscuro. Los recursos viven en `assets/`: sin front matter se copian, con front matter se procesan. Un tema (como gema, o con `remote_theme`) te regala un diseño, y Jekyll busca cada archivo primero en tu sitio: copia solo lo que cambies, y para los estilos redefine las variables en tu propio `assets/main.scss` en vez de copiar parciales. Y si el diseño es lo que te distingue, un CSS propio es una decisión razonable. Con esto termina el bloque de construcción: en el capítulo siguiente, el sitio sale a internet.

## Pruébate

### Pruébate

- **¿Por qué `assets/css/estilos.scss` empieza con dos líneas de tres guiones, aunque no tenga nada dentro?**
  Respuesta: Porque un archivo sin front matter se copia sin tocar; con él, Jekyll lo procesa, y en el caso de `.scss`, lo compila a `.css`.
- **¿Qué pasa con un parcial como `_base.scss` si ningún archivo lo carga?**
  Respuesta: Nada: un parcial no produce un `.css` por sí solo; solo se compila cuando otro archivo lo trae con `@use` o `@import`.
- **¿En qué se diferencia `$acento` de `--color-acento`?**
  Respuesta: `$acento` es una variable de Sass y solo existe al compilar; `--color-acento` es una variable CSS, existe en el navegador y puede cambiar con el modo oscuro. En el código, `#{$acento}` pasa el valor de una a la otra.
- **¿Qué necesitas para usar `remote_theme` y por qué importa dónde publicas?**
  Respuesta: El complemento `jekyll-remote-theme` y una línea `remote_theme: dueño/repo`. En la construcción clásica de GitHub Pages sirve para temas fuera de los trece aprobados; con GitHub Actions puedes usar cualquier tema.
- **Copiaste `_sass/minima/_base.scss` a tu sitio y no ves ningún cambio. ¿Por qué?**
  Respuesta: Porque el `minima.scss` del tema carga sus parciales con una ruta relativa y Sass encuentra primero el suyo. Soluciones: redefinir variables en tu propio `assets/main.scss`, o copiar también `_sass/minima.scss`.
- **Tu código usa `@use` y la construcción clásica de GitHub Pages deja el CSS roto. ¿Qué pasa y cómo se arregla?**
  Respuesta: El compilador antiguo que usa la construcción clásica no entiende `@use` y lo deja sin compilar. Se arregla publicando con GitHub Actions (capítulo 9), que construye con Jekyll 4, o escribiendo `@import`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **sistema de diseño** (*design system*) y en qué se parece un tema de Jekyll a uno pequeño?
   Pista: busca «design system tokens».
2. ¿Qué es un **token de diseño** y cómo se relaciona con las variables CSS?
   Pista: busca «design tokens CSS custom properties».
3. ¿Cómo se compara escribir CSS con Sass con usar un marco como Tailwind o Bootstrap, y cuándo conviene cada uno?
   Pista: busca «Sass vs Tailwind».
4. ¿Qué diferencia hay entre `@use` y `@import` en Sass y por qué `@import` se considera obsoleto?
   Pista: busca «Sass @import deprecated».
5. ¿Cómo se puede dar al visitante un botón para elegir entre modo claro y oscuro, además de respetar su sistema?
   Pista: busca «dark mode toggle prefers-color-scheme localStorage».
6. ¿Qué es el contraste de color y cómo se mide para saber si un texto es legible?
   Pista: busca «WCAG contrast ratio».

## Para saber más

### Para saber más

- [Themes](https://jekyllrb.com/docs/themes/) · cómo funciona un tema como gema, dónde están sus archivos y cómo sobrescribirlos, en inglés
- [Assets](https://jekyllrb.com/docs/assets/) · Sass y CoffeeScript, archivos con front matter y la carpeta de recursos, en inglés
- [Sass: @use](https://sass-lang.com/documentation/at-rules/use/) · la documentación de referencia de @use, en inglés
- [Agregar un tema a tu sitio de GitHub Pages](https://docs.github.com/es/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll) · los trece temas admitidos y remote_theme
- [jekyll-remote-theme](https://github.com/benbalter/jekyll-remote-theme) · el complemento y su forma de declarar el tema
- [Páginas web: cascada y caja](https://aaramirez.github.io/paginas-web/04-css-cascada-y-caja.html) · el CSS a fondo, en este mismo curso de la biblioteca
