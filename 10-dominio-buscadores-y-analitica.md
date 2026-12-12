---
titulo: "Dominio propio, buscadores y analítica"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 10 de 16"
url: https://aaramirez.github.io/jekyll/10-dominio-buscadores-y-analitica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Dominio propio, buscadores y analítica

*El sitio de Rocío ya está en línea, pero en una dirección larga que lleva el nombre de GitHub, sin que ningún buscador sepa que existe y sin saber si alguien lo visita. Este capítulo arregla las tres cosas, y las arregla con el mismo método: lo que toda página debe llevar se pone una vez en el layout base. Primero, un dominio propio con HTTPS. Después, un complemento que escribe las etiquetas para buscadores y redes en cada página, otro que arma el mapa del sitio y otro que arma la fuente de novedades. Al final, la analítica con un gestor de etiquetas, que solo se enciende en producción, y un aviso de privacidad.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/10-dominio-buscadores-y-analitica.html.

Rocío ya publicó su portafolio, y funciona en `https://rocio-andrade-ejemplo.github.io/`. Pero esa dirección es larga, lleva el nombre de otra empresa y no es suya: si un día cambia de servicio, la dirección cambia. Además, nadie le ha avisado a Google que el sitio existe, y ella no sabe cuántas personas lo abren.

> **Imagínalo así.** Piensa en un local en un centro comercial. Un dominio propio es la placa con tu nombre en la puerta: el local puede mudarse de piso, pero la gente te sigue encontrando por el nombre. Las etiquetas para buscadores son el letrero que describe qué vendes. El mapa del sitio es el directorio que cuelga en la entrada. Y la analítica es el contador de personas que cuenta quién entra, con una regla: el contador tiene que estar en **todas** las puertas, porque una puerta sin contador es un dato que falta para siempre.

La carpeta de este capítulo es `cap10_dominio/`. Respecto de `cap09_github_pages/`, agrega un archivo `CNAME`, el `url` del dominio nuevo, tres complementos (`jekyll-seo-tag`, `jekyll-sitemap` y `jekyll-feed`), los campos `description` e `image` en las páginas y los artículos, dos includes de analítica, un aviso de privacidad y la página `privacidad.md`.

## Dominio propio: el archivo `CNAME`, los registros DNS y HTTPS

Un **dominio** (*domain name*) es el nombre que escribes en el navegador, como `rocioandrade.example`. Se alquila por años a un **registrador** (*registrar*), una empresa autorizada a venderlos, y es lo único de este capítulo que cuesta dinero. (En el curso usamos la terminación `.example`, que el estándar **RFC** 2606 (*Request for Comments*, «petición de comentarios»: la serie de documentos donde se publican los estándares de internet) reserva para ejemplos y que nadie puede comprar. Por eso el dominio de Rocío es ficticio y no se puede abrir.) GitHub Pages no cobra por usar tu dominio.

Conectarlo son tres cosas: decirle a GitHub cuál es tu dominio, decirle al mundo en el **DNS** (*Domain Name System*, sistema de nombres de dominio) que ese dominio apunta a GitHub, y activar HTTPS. Cómo funciona el DNS por dentro está en [«Cómo funciona un telco»](https://aaramirez.github.io/telco/09-la-web-y-las-apis.html); aquí solo hace falta saber que en el panel de tu registrador se agregan **registros** (*records*), cada uno con un tipo y un valor.

### Los registros DNS

Para el dominio «desnudo» (*apex domain*, el que no lleva nada delante, `rocioandrade.example`), la documentación de GitHub pide registros `A`, que dicen «este nombre está en esta dirección **IP**» (*Internet Protocol*, el número que identifica a un computador en la red), y opcionalmente `AAAA`, que dicen lo mismo para las direcciones **IPv6** (*IP version 6*, la versión nueva, con números más largos). Para el subdominio `www`, pide un registro `CNAME`, que dice «este nombre es un alias de este otro nombre».

| Para | Tipo | Valor |
|---|---|---|
| `rocioandrade.example` | `A` (cuatro registros) | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
| `rocioandrade.example` | `AAAA` (opcional, cuatro registros) | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
| `www.rocioandrade.example` | `CNAME` | `rocio-andrade-ejemplo.github.io` |

Tres precisiones de la documentación. Primero, el `CNAME` apunta a `<usuario>.github.io`, **sin** el nombre del repositorio. Segundo, si tu registrador ofrece registros `ALIAS` o `ANAME` (dos nombres que dan los registradores a un registro que apunta el dominio desnudo a otro nombre, como lo hace el `CNAME` con `www`), puedes usar uno de ellos hacia `rocio-andrade-ejemplo.github.io` en lugar de los cuatro `A`. Tercero, GitHub desaconseja con fuerza los registros comodín (`*.rocioandrade.example`): dejan abierta la puerta a que otra persona se haga pasar por un subdominio tuyo. Por la misma razón GitHub recomienda **verificar** el dominio en tu cuenta (con un registro `TXT`, *text record*, un registro que guarda un texto, aquí un código de verificación, que él te indica) antes de conectarlo. Los cambios del DNS pueden tardar hasta 24 horas en verse en todo el mundo.

Una pista sobre cómo se ve esto desde afuera: los cuatro `A` no son de Rocío; son los de GitHub, y los comparten todos los sitios de Pages. En la práctica siguiente los mirarás con una herramienta de consulta.

### El archivo `CNAME`

Hay dos lugares donde se dice cuál es el dominio, y confundirlos es común. En la **configuración del repositorio** (Settings → Pages → «Custom domain»), escribes `rocioandrade.example` y pulsas «Save». Y el **archivo `CNAME`** es un archivo de texto, sin extensión, en la raíz del sitio, con una sola línea: el dominio, sin `https://`. El de `cap10_dominio/` dice:

```
rocioandrade.example
```

El papel del archivo depende de la construcción que elegiste en el capítulo 9:

- **Si publicas desde una rama**, guardar el dominio en la configuración hace que GitHub agregue ese archivo `CNAME` a tu rama con un commit. Si trabajas desde tu computador, antes del siguiente `git push` hay que traer ese commit con `git pull --rebase`; si no, el `push` se rechaza.
- **Si publicas con GitHub Actions** (como Rocío), la documentación de GitHub es clara: no se crea ningún archivo `CNAME`, y si ya hay uno, se ignora y no hace falta. El dominio se configura solo en los ajustes del repositorio (o con la API).

El ejemplo conserva el `CNAME` de todos modos: es inofensivo, Jekyll lo copia a `_site/CNAME` (así salió en esta máquina), y el mismo repositorio funcionaría si algún día volviera a publicar desde una rama. Pero no cuentes con él para configurar el dominio con Actions.

Por último, cambia `_config.yml`: la `url` pasa a ser el dominio, y la `baseurl` sigue vacía (el dominio propio apunta a la raíz). Ya viste en el capítulo 9 que `url` se usa para las direcciones completas, y desde ahora lo usarán el mapa del sitio y las etiquetas para redes.

```
url: "https://rocioandrade.example"
baseurl: ""
```

### HTTPS

**HTTPS** (*HTTP Secure*) cifra lo que viaja entre el navegador y el servidor. Para eso el servidor necesita un **certificado** (*TLS certificate*), un documento que prueba que es dueño del dominio. GitHub Pages lo resuelve solo: cuando guardas el dominio comprueba tu DNS, pide un certificado a **Let's Encrypt** (una autoridad de certificación gratuita) y lo renueva sin que hagas nada. Cuando esté listo, marca la casilla **Enforce HTTPS** («forzar HTTPS», en la configuración de Pages) para que quien escriba `http://` sea enviado a `https://`. La documentación advierte que esa casilla puede tardar hasta 24 horas en estar disponible, y que si el sitio carga imágenes, estilos o scripts por `http://` el navegador los bloquea como «contenido mixto»: por eso las rutas del sitio son relativas o `https`.

*Diagrama: **De un dominio propio a GitHub Pages.** Tres franjas. A la izquierda, «tu registrador»: el panel del DNS de `rocioandrade.example` con cuatro registros `A` (de `185.199.108.153` a `185.199.111.153`), cuatro `AAAA` opcionales y un `CNAME` de `www` hacia `rocio-andrade-ejemplo.github.io`. Al centro, «GitHub»: el repositorio, la configuración de Pages con «Custom domain» y «Enforce HTTPS», y el archivo `CNAME` que solo se crea al publicar desde una rama. A la derecha, «Let's Encrypt», que entrega el certificado. Abajo, el recorrido de una persona: escribe `rocioandrade.example` (①), el DNS responde con una de las cuatro IP (②), el navegador pide la página por HTTPS (③) y GitHub responde con la página y su certificado (④). Una nota: «el DNS puede tardar hasta 24 horas».* ([ver el diagrama](https://aaramirez.github.io/jekyll/10-dominio-buscadores-y-analitica.html#10-diagrama-1))

*Diagrama: **Dos fases: conectar el dominio y visitarlo.** Cuatro participantes con líneas de vida: el navegador, el DNS, GitHub Pages y Let's Encrypt. A la derecha, las dos fases. Fase 1, al guardar el dominio (una sola vez): ① GitHub Pages consulta el DNS, ② el DNS le muestra los registros que pusiste, ③ GitHub Pages le pide un certificado a Let's Encrypt y ④ Let's Encrypt lo entrega. Fase 2, en cada visita: ⑤ el navegador le pregunta al DNS qué dirección IP tiene `rocioandrade.example`, ⑥ el DNS responde con una de las cuatro de GitHub, ⑦ el navegador pide la página por HTTPS y ⑧ GitHub Pages responde con su certificado y la página. Lee la figura de arriba abajo: el tiempo avanza hacia abajo, y cada flecha es un mensaje entre dos participantes.* ([ver el diagrama](https://aaramirez.github.io/jekyll/10-dominio-buscadores-y-analitica.html#10-diagrama-5))

### Práctica (en la terminal): Lee el DNS de un sitio de GitHub Pages

Vas a preguntarle al DNS dónde vive un sitio de Pages y a ver cómo responde a `http://`. Usas la dirección de este sitio, `aaramirez.github.io`, porque el dominio de Rocío es ficticio. No necesitas cuenta ni instalar nada en Windows y macOS; en Linux, `dig` viene en el paquete `dnsutils` (Debian y Ubuntu) o `bind-utils` (Fedora).

```
# Windows (PowerShell)
Resolve-DnsName aaramirez.github.io -Type A
Resolve-DnsName aaramirez.github.io -Type AAAA
curl.exe -I http://aaramirez.github.io/

# macOS y Linux
dig aaramirez.github.io +noall +answer -t A
dig aaramirez.github.io +noall +answer -t AAAA
curl -I http://aaramirez.github.io/
```

1. En la primera consulta, anota las direcciones y compáralas con la tabla de arriba.
2. En la segunda, mira si hay respuesta.
3. En el `curl`, mira la primera línea y el encabezado `Server`.

**Qué observar:** en esta máquina, la primera consulta devolvió cuatro registros `A`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153` y `185.199.111.153`, exactamente los de la documentación (el orden cambia de una consulta a otra). La consulta `AAAA` no devolvió nada para `aaramirez.github.io`: los registros `AAAA` que GitHub publica son para quien configura un dominio propio, y la respuesta de un `github.io` puede variar. El `curl` mostró `HTTP/1.1 301 Moved Permanently` y `Server: GitHub.com`: GitHub redirige de `http://` a `https://`. El **TTL** (*Time To Live*, tiempo de vida: los segundos que quien consulta puede guardar la respuesta antes de volver a preguntar) de los registros baja con el tiempo y cambia en cada consulta.

## `jekyll-seo-tag`: las etiquetas para buscadores y redes en todas las páginas (qué es cada una y por qué está en Páginas web)

Para que un buscador muestre bien tu página y para que un chat dibuje una tarjeta cuando alguien pega tu enlace, el `<head>` de cada página necesita un grupo de etiquetas: el título, la descripción, la dirección canónica, las etiquetas **Open Graph** (el protocolo, creado por Facebook, con el que una página dice qué título, descripción e imagen mostrar al compartirla), las de las tarjetas de X y unos **datos estructurados** (*structured data*) en **JSON-LD** (*JavaScript Object Notation for Linked Data*, datos escritos en JSON que los buscadores leen, con el vocabulario de schema.org). **Qué es cada una y por qué importa** está en [«Páginas web», capítulo 11](https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html); aquí no se repite. Lo que sí hace este curso es no escribirlas a mano en cada página.

**`jekyll-seo-tag`** es un complemento de Jekyll que escribe todo ese grupo a partir de los datos de la página y del sitio. Se instala en tres pasos, todos ya hechos en `cap10_dominio/`:

1. `gem "jekyll-seo-tag", "~> 2.8"` en el `Gemfile` (el capítulo 9 ya lo dejó).
2. `jekyll-seo-tag` en la lista `plugins:` de `_config.yml`. Los complementos de Jekyll se activan ahí; es un error común dejarlo solo en el `Gemfile` y no ver ningún efecto.
3. `{% seo %}` en el `<head>` del layout base, en lugar del `<title>` y el `<meta name="description">` que se escribían a mano.

```
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  {% seo %}
  <link rel="icon" href="{{ '/assets/img/favicon.svg' | relative_url }}" type="image/svg+xml">
  <link rel="stylesheet" href="{{ '/assets/css/estilos.css' | relative_url }}">
  {% feed_meta %}
  {% include analitica-head.html %}
</head>
```

Una sola línea, `{% seo %}`, y todas las páginas del sitio quedan cubiertas. De dónde saca los datos, según la documentación del complemento:

| La etiqueta sale de… | Dónde se escribe |
|---|---|
| El título de la página | `title` en el front matter de la página |
| El nombre del sitio | `title` en `_config.yml` |
| La descripción | `description` en el front matter; si falta, la de `_config.yml` |
| La imagen para compartir | `image` en el front matter (o en `defaults`); si falta, no hay imagen |
| El autor | `author` en el front matter o en `_config.yml` |
| Direcciones completas (`canonical`, `og:url`, la imagen) | `url` y `baseurl` de `_config.yml` |
| El idioma | `lang` de `_config.yml` |

Así quedó la cabecera de la página de inicio de `cap10_dominio/`, construida en esta máquina (recortada):

```
<title>Rocío Andrade | Ilustradora y diseñadora gráfica en Medellín. Libros infantiles, carteles e identidades de marca.</title>
<meta property="og:title" content="Rocío Andrade" />
<meta name="description" content="Ilustro libros infantiles, carteles e identidades de marca. Mira mi experiencia, mis proyectos y escríbeme para tu próximo encargo." />
<link rel="canonical" href="https://rocioandrade.example/" />
<meta property="og:url" content="https://rocioandrade.example/" />
<meta property="og:site_name" content="Rocío Andrade" />
<meta property="og:image" content="https://rocioandrade.example/assets/img/compartir.jpg" />
<meta property="og:type" content="website" />
<meta name="twitter:card" content="summary_large_image" />
<script type="application/ld+json">{"@context":"https://schema.org","@type":"WebSite", …}</script>
```

Fíjate en tres cosas. La imagen se escribió en el front matter como una ruta, `/assets/img/compartir.jpg`, y el complemento la volvió una dirección completa con la `url` del sitio: las redes necesitan direcciones absolutas. El título de la página de inicio sale como «nombre del sitio | descripción» porque su título es el mismo del sitio. Y `twitter:card` pasó a `summary_large_image` porque hay imagen: sin imagen sería `summary`.

Para una página concreta basta su front matter. Este es el de un artículo de Rocío:

```
---
title: Cómo ilustré Cuentos del río
description: "El proceso de doce ilustraciones a doble página: del boceto a la acuarela final."
image: /assets/img/cuentos-del-rio-600.webp
---
```

Con esos tres campos, el artículo sale con `og:type` de `article`, su propia imagen y su descripción, y el título con el nombre del sitio detrás (`Cómo ilustré Cuentos del río | Rocío Andrade`). El resto de páginas hereda la imagen de la portada por `defaults` en `_config.yml`:

```
defaults:
  - scope:
      path: ""
    values:
      image: /assets/img/compartir.jpg
```

Una advertencia práctica: las direcciones de `og:image` y de `canonical` salen con la `url` de `_config.yml`. Mientras el dominio sea ficticio, ningún chat puede descargar la imagen de ejemplo; con un dominio real, sí.

*Diagrama: **De los datos al `<head>`.** A la izquierda, tres fuentes: el front matter de la página (`title`, `description`, `image`, `author`), `_config.yml` (`title`, `description`, `url`, `lang`, `author`) y los `defaults` (la imagen por omisión). En el centro, la etiqueta `{% seo %}` del layout base. A la derecha, lo que escribe: el `<title>`, la `description`, `canonical` y `og:url`, `og:title`, `og:image` y `og:type`, `twitter:card` y un bloque de datos estructurados en JSON-LD. Debajo, una nota: «el complemento no escribe lo que no sabe: sin `image`, no hay `og:image`».* ([ver el diagrama](https://aaramirez.github.io/jekyll/10-dominio-buscadores-y-analitica.html#10-diagrama-2))

> **Laboratorio interactivo: Vista previa al compartir: cambia el front matter y mira cómo se ve el enlace en un chat**
>
> Edita el título, la descripción y la imagen de una página de Rocío. A la izquierda ves el front matter; en el centro, las etiquetas que escribiría `jekyll-seo-tag`; a la derecha, la tarjeta que dibujaría un chat. Cambia el tipo de página, borra la descripción o la imagen y mira qué cambia, y qué avisos aparecen. El laboratorio implementa un subconjunto de las reglas del complemento y lo dice; el resultado real de un chat varía.
>
> Simulado. Implementa un subconjunto de las reglas de `jekyll-seo-tag` 2.9.1, medidas en `cap10_dominio`: el título («página | sitio», o «sitio | descripción» si la página se llama como el sitio), la descripción de la página o la del sitio, la imagen convertida en dirección completa con `url`, `og:type` según el tipo y `twitter:card` según haya imagen. La tarjeta es un dibujo: cada chat decide su forma, y pide la imagen a una dirección real que aquí, con dominio ficticio, no existe.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/10-dominio-buscadores-y-analitica.html#10-lab-1

## Mapa del sitio (`jekyll-sitemap`), fuente RSS (`jekyll-feed`) y datos estructurados desde el front matter

El mismo método (un complemento, una línea en `plugins:`, nada en cada página) genera otros dos archivos útiles.

**`jekyll-sitemap`** escribe `sitemap.xml`, el **mapa del sitio** (*sitemap*): una lista de todas las direcciones públicas, para que un buscador las encuentre sin tener que seguir enlaces. En esta máquina, `cap10_dominio/` generó un mapa con 12 direcciones: los tres artículos, los dos talleres, la portada, `proyectos/`, `blog/` y su segunda página, `contacto/`, `privacidad/` y `talleres/`. No incluye los borradores (no están construidos) ni los archivos que no son páginas. También genera `robots.txt`, un archivo que les dice a los buscadores qué pueden rastrear, con una línea `Sitemap: https://rocioandrade.example/sitemap.xml` que apunta al mapa. (Para qué sirven los dos archivos, [«Páginas web» lo explica](https://aaramirez.github.io/paginas-web/11-buscadores-y-redes.html).) Si una página no debe salir, se agrega `sitemap: false` en su front matter, algo que hará la página 404 en el capítulo 11. Y las direcciones salen con la `url`: por eso importa que sea la final.

**`jekyll-feed`** escribe `feed.xml`, una **fuente de novedades** (*feed*): un archivo que un lector de noticias, como Feedly o NetNewsWire, consulta para avisarle a quien se suscribió que hay un artículo nuevo. Se la conoce como «fuente **RSS**» (*Really Simple Syndication*, «sindicación realmente simple»); el formato que genera este complemento es Atom ([RFC 4287](https://www.rfc-editor.org/rfc/rfc4287)), un formato hermano que los lectores entienden igual. Contiene los artículos del blog. Para que los lectores la encuentren sola, el layout base incluye `{% feed_meta %}` en el `<head>`, que escribe un `<link rel="alternate" type="application/atom+xml" …>`.

Y los datos estructurados, esa etiqueta `<script type="application/ld+json">` de arriba, salen también del front matter: `jekyll-seo-tag` los escribe con el título, la descripción, la imagen, el autor y, en un artículo, la fecha. En esta máquina, la portada salió como `WebSite` y el artículo «Cómo ilustré Cuentos del río», como `BlogPosting` con su autora, Rocío Andrade. No escribes JSON a mano: cambiar el front matter cambia el JSON.

*Diagrama: **Tres complementos, lo que escribe cada uno.** A la izquierda, la carpeta del sitio con las páginas, los artículos y `_config.yml`. Tres flechas llevan a tres cuadros: `jekyll-seo-tag`, que escribe etiquetas dentro de cada página; `jekyll-sitemap`, que escribe `sitemap.xml` y `robots.txt` en la raíz; y `jekyll-feed`, que escribe `feed.xml`. A la derecha, quién lee cada cosa: un buscador y un chat leen las etiquetas, un buscador lee el mapa y el `robots.txt`, un lector de noticias lee la fuente. Debajo, el dato común: los tres usan `url` de `_config.yml` para armar direcciones completas.* ([ver el diagrama](https://aaramirez.github.io/jekyll/10-dominio-buscadores-y-analitica.html#10-diagrama-3))

## Analítica con un gestor de etiquetas: un include en el layout base y ninguna página sin él

Un **gestor de etiquetas** (*tag manager*) es un servicio al que el sitio le entrega **un solo fragmento de código** y desde cuyo panel, en lugar de cambiar el sitio, se activan las herramientas de medición. El más usado es **Google Tag Manager**, y su fragmento viene en dos partes: un script que va en el `<head>` y una etiqueta `<noscript>`, para navegadores sin JavaScript, que va justo después de abrir el `<body>`. Cada cuenta tiene un identificador con forma `GTM-XXXXXXX`. En el sitio de Rocío ese valor es un **marcador** a propósito: ponlo con el tuyo, y nunca publiques un identificador que no sea de tu cuenta, porque con él cualquiera puede mandar datos falsos a tus informes.

La analítica es la regla perfecta para un include. Las dos partes viven en `_includes/analitica-head.html` y `_includes/analitica-body.html`. El primero:

```
{%- if jekyll.environment == "production" and site.gtm_id -%}
<script>(function(w,d,s,l,i){ … })(window,document,'script','dataLayer','{{ site.gtm_id }}');</script>
{%- endif -%}
```

El script completo es el que entrega Google; aquí se recorta con `…`. Mira la condición: **solo se escribe si se construye para producción y si hay un identificador**. `jekyll.environment` vale `development` cuando haces `bundle exec jekyll serve` y `production` cuando construyes con `JEKYLL_ENV=production`, como hace el flujo del capítulo 9. Así, tus pruebas en `localhost` no ensucian las estadísticas. `analitica-body.html` hace lo mismo con la etiqueta `<noscript>`.

El identificador vive en `_config.yml`, un solo lugar:

```
gtm_id: "GTM-XXXXXXX"
```

Y los dos includes se llaman **una vez**, en `_layouts/base.html`: el del `<head>` dentro del `<head>`, el del cuerpo justo después de `<body>`. Como todos los layouts heredan de `base` (capítulo 5), **toda página que use un layout lleva la analítica sin que nadie se acuerde**. Esa es la frase del capítulo: lo que toda página debe llevar va en el layout base, no en cada página.

La regla se rompe cuando alguien escribe una página con su propio `<html>` completo, sin layout. Es el error más común: no falla nada, el sitio se ve bien, y esa página queda ciega. En el capítulo 12 hay un sitio así. Y hay una forma de encontrarlo. Construyes para producción y buscas los archivos HTML que **no** tienen el script:

### Práctica (en la terminal): Compara desarrollo y producción, y encuentra la página sin analítica

Vas a construir dos veces `cap10_dominio/` (con y sin `JEKYLL_ENV=production`) y a contar cuántas veces aparece el gestor de etiquetas en la portada. Después, harás la misma búsqueda en la copia desordenada del capítulo 12, que tiene una página sin analítica. No necesitas cuenta ni conexión a internet. En PowerShell, `$env:JEKYLL_ENV` dura toda la sesión: si en el capítulo 9 no quitaste la variable, la primera construcción ya saldría en producción y daría 2 en lugar de 0. Por eso el bloque de Windows empieza y termina quitándola con `Remove-Item Env:JEKYLL_ENV`.

```
# Windows (PowerShell)
Remove-Item Env:JEKYLL_ENV -ErrorAction SilentlyContinue
cd cap10_dominio
bundle exec jekyll build
(Select-String -Path _site\index.html -Pattern 'googletagmanager' -SimpleMatch).Count
$env:JEKYLL_ENV = "production"
bundle exec jekyll build
(Select-String -Path _site\index.html -Pattern 'googletagmanager' -SimpleMatch).Count
cd ..\cap12_sitio_desordenado
bundle exec jekyll build
Get-ChildItem _site -Recurse -Filter *.html | Where-Object { -not (Select-String -Path $_.FullName -Pattern 'googletagmanager.com/gtm.js' -SimpleMatch -Quiet) } | ForEach-Object { $_.FullName }
Remove-Item Env:JEKYLL_ENV

# macOS y Linux
cd cap10_dominio
bundle exec jekyll build
grep -c googletagmanager _site/index.html
JEKYLL_ENV=production bundle exec jekyll build
grep -c googletagmanager _site/index.html
cd ../cap12_sitio_desordenado
JEKYLL_ENV=production bundle exec jekyll build
grep -rL "googletagmanager.com/gtm.js" _site --include=*.html
```

1. Compara los dos conteos de la portada.
2. Abre `_site/index.html` de `cap10_dominio` (la última construcción) y busca `GTM-XXXXXXX`.
3. En la salida de la última línea, lee qué archivo no tiene el script.

**Qué observar:** en esta máquina, la construcción de desarrollo dio 0 y la de producción dio 2 (el script del `<head>` y la etiqueta `<noscript>`, cada una en su línea). En la copia del capítulo 12, de 13 páginas HTML solo una, `contacto/index.html`, salió sin el script: tiene su propio `<html>` y olvidó el include. Un sitio de cincuenta páginas con una así no avisa; solo tiene un hueco en los datos. (En PowerShell, la última línea tarda un poco más en un sitio grande.)

*Diagrama: **La analítica en el layout base.** Una pila de tres capas. Arriba, tres páginas (`index.md`, `proyectos.html`, un artículo) que usan un layout y por eso reciben todo lo de abajo. En medio, el layout base con sus piezas en orden: `{% seo %}`, `{% feed_meta %}`, `analitica-head.html` en el `<head>`, `analitica-body.html` justo después de `<body>`. Abajo, `_config.yml` con `gtm_id`. A un costado, una página «suelta» con su propio `<html>` que no pasa por el layout: queda sin analítica, marcada en rojo. Una condición dice «solo si `jekyll.environment` es `production` y hay `gtm_id`».* ([ver el diagrama](https://aaramirez.github.io/jekyll/10-dominio-buscadores-y-analitica.html#10-diagrama-4))

> **Laboratorio interactivo: Busca la página que no tiene analítica: el layout base contra una página suelta**
>
> Un sitio de cinco páginas, con el layout base y los includes de analítica. Cambia el modo de construcción (desarrollo o producción), pasa una página de «usa el layout» a «tiene su propio HTML» y busca, como lo haría `grep`, las páginas sin el gestor de etiquetas. Verás por qué una página olvidada no avisa y por qué el layout lo evita. El laboratorio simula la construcción con las reglas de `cap10_dominio` y de `cap12_sitio_desordenado`.
>
> Simulado con las reglas de `cap10_dominio` y de `cap12_sitio_desordenado`: los includes de analítica solo escriben si se construye con `JEKYLL_ENV=production` y hay `gtm_id` (aquí, el marcador `GTM-XXXXXXX`). Una página que usa un layout hereda lo que ponga `base.html`; una con su propio HTML solo lleva lo que se escribió en ella.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/10-dominio-buscadores-y-analitica.html#10-lab-2

## Privacidad y aviso de cookies

Medir visitas es tratar datos de otras personas, y por eso conviene decirlo. El ejemplo hace dos cosas, ambas pequeñas.

Una es el include `_includes/aviso-cookies.html`, que escribe un aviso breve **solo cuando la analítica está activa** (con la misma condición: producción y `gtm_id`), y se llama desde el layout base, al final:

```
{%- if jekyll.environment == "production" and site.gtm_id -%}
<aside class="aviso-cookies" aria-label="Aviso de privacidad">
  <p>Este sitio mide las visitas de forma anónima con un gestor de etiquetas. Lee la <a href="{{ '/privacidad/' | relative_url }}">política de privacidad</a>.</p>
</aside>
{%- endif -%}
```

La otra es la página `privacidad.md`, escrita en lenguaje llano, con cuatro apartados: qué se mide, qué hace el formulario de contacto, cómo evitar que te midan y cómo escribir con dudas. El pie de todas las páginas enlaza a ella.

Hay que ser claros con lo que esto es. **Es un aviso, no una autorización.** Informa que hay medición, pero no le pide permiso a nadie ni deja rechazarla. Para un portafolio personal con estadísticas agregadas puede bastar en algunos países, y no en otros: las leyes de protección de datos cambian (el Reglamento General de Protección de Datos, RGPD, en la Unión Europea; la Ley 1581 de 2012 en Colombia; otras en otros países), y varias exigen el consentimiento previo antes de cargar herramientas de medición. Si tu sitio recibe visitas de un lugar que lo exige, necesitas un banner de consentimiento real, que se configura en el propio gestor de etiquetas. Este curso no da asesoría legal: te deja el lugar donde va el aviso y el hábito de escribirlo.

> **En la práctica.** **El hueco que nadie ve.** Imagina un sitio de cuarenta páginas, todas con el mismo layout, y una, la de «Talleres», escrita tiempo atrás con su propio `<html>`. Las estadísticas dirían que «nadie» visita los talleres, justo lo que se quiere vender, y la explicación sería otra: la página sí recibe visitas, pero no mide. Nada falla, nada avisa. Se encuentra con la búsqueda de esta sección: construir para producción y listar los archivos de `_site` sin el script del gestor de etiquetas. Los equipos que mantienen sitios estáticos corren esa búsqueda (o una revisión automática como la del capítulo siguiente) antes de publicar, porque lo que toda página debe llevar no puede depender del cuidado de nadie.

## Lo que te llevas

**Lo que toda página debe llevar va en el layout base, no en cada página.** Un dominio propio se conecta con cuatro registros `A` (y cuatro `AAAA`) para el dominio desnudo y un `CNAME` a `<usuario>.github.io` para `www`; con Actions, el dominio se configura en los ajustes (el archivo `CNAME` solo cuenta al publicar desde una rama), y HTTPS llega solo con Let's Encrypt cuando marcas «Enforce HTTPS». `jekyll-seo-tag` escribe las etiquetas para buscadores y redes desde el front matter con un `{% seo %}`; `jekyll-sitemap` escribe `sitemap.xml` y `robots.txt`; `jekyll-feed` escribe `feed.xml`. Los tres se activan en `plugins:` y dependen de `url`. La analítica es un par de includes llamados desde el layout base, que solo se escriben en producción y con un `gtm_id`; una página con su propio `<html>` la pierde sin avisar, y se encuentra con una búsqueda. Y el aviso de privacidad informa, pero no es un consentimiento. En el capítulo siguiente, una máquina que revisa todo esto antes de publicar.

## Pruébate

### Pruébate

- **¿Qué registros DNS hacen falta para que `rocioandrade.example` y `www.rocioandrade.example` lleguen a GitHub Pages?**
  Respuesta: Cuatro registros `A` (y, si quieres IPv6, cuatro `AAAA`) para `rocioandrade.example`, con las direcciones de GitHub, y un registro `CNAME` de `www` hacia `rocio-andrade-ejemplo.github.io`, sin el nombre del repositorio.
- **Publicas con GitHub Actions y quieres usar tu dominio. ¿Alcanza con crear el archivo `CNAME`?**
  Respuesta: No: con Actions, GitHub ignora el archivo `CNAME`. El dominio se escribe en Settings → Pages → «Custom domain» (o con la API).
- **¿Por qué `_config.yml` lleva `url: "https://rocioandrade.example"` y no la dirección de github.io?**
  Respuesta: Porque `jekyll-seo-tag`, `jekyll-sitemap` y `jekyll-feed` usan `url` para armar direcciones completas, y deben apuntar al dominio por el que se visita el sitio.
- **Pusiste `jekyll-sitemap` en el `Gemfile` pero no en `plugins:` de `_config.yml`. ¿Se genera el mapa?**
  Respuesta: No: los complementos se activan en `plugins:`; el `Gemfile` solo los instala.
- **¿Por qué el include de analítica pregunta por `jekyll.environment`?**
  Respuesta: Para que solo se escriba al construir para producción (`JEKYLL_ENV=production`): así tus pruebas en `localhost` no cuentan como visitas.
- **Una página no sale en las estadísticas. ¿Qué puede ser y cómo lo compruebas?**
  Respuesta: Probablemente tiene su propio `<html>` y no usa el layout base. Se comprueba construyendo para producción y buscando los archivos de `_site` que no contienen el script del gestor de etiquetas (`grep -rL` o su equivalente).
- **Tu sitio con `https://` carga una imagen por `http://`. ¿Qué pasa y por qué?**
  Respuesta: Es «contenido mixto» (*mixed content*): la página es segura pero un recurso no lo es, y el navegador lo bloquea. Por eso las rutas del sitio son relativas o `https`.
- **¿Qué diferencia hay entre RSS y Atom, y para qué sirve un lector de noticias?**
  Respuesta: Son dos formatos de fuente de novedades; `jekyll-feed` genera Atom y los lectores lo entienden igual. El lector (*feed reader*) consulta ese archivo y avisa a quien se suscribió cuando hay un artículo nuevo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **registro `TXT`** y cómo lo usa GitHub para verificar que un dominio es tuyo?
   Pista: busca «verifying your custom domain for GitHub Pages».
2. ¿Por qué un registro `CNAME` no puede convivir con otros registros en el dominio desnudo, y cómo resuelven eso los `ALIAS`?
   Pista: busca «CNAME at the apex» y «ALIAS record».
3. ¿Qué es **Let's Encrypt**, qué es el protocolo **ACME** y por qué sus certificados duran solo unos meses?
   Pista: busca «How It Works» en el sitio de Let's Encrypt.
4. ¿Qué es una **cadena de confianza** de certificados (certificado raíz, intermedio y del sitio) y por qué tu navegador confía en uno emitido por Let's Encrypt?
   Pista: busca «Let's Encrypt chain of trust» y «root certificate store».
5. ¿Qué es el **modo de consentimiento** (*Consent Mode*) de Google y cuándo hace falta un banner de consentimiento?
   Pista: busca «Google Tag Manager consent mode».
6. ¿Quién administra la raíz del DNS, cómo se decide qué terminaciones existen (`.com`, `.co`) y qué otros nombres se reservan para pruebas, además de `.example`?
   Pista: busca «IANA root zone database» y «[RFC 6761](https://www.rfc-editor.org/rfc/rfc6761)».

## Para saber más

### Para saber más

- [Administrar un dominio personalizado para tu sitio de GitHub Pages](https://docs.github.com/es/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) · los registros DNS, el archivo CNAME y los pasos, en español
- [Verificar tu dominio personalizado para GitHub Pages](https://docs.github.com/es/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages) · cómo evitar que otra persona use tu dominio, en español
- [jekyll-seo-tag: uso](https://github.com/jekyll/jekyll-seo-tag/blob/master/docs/usage.md) · qué campos lee el complemento, en inglés
- [jekyll-sitemap](https://github.com/jekyll/jekyll-sitemap) · el complemento del mapa del sitio, con sus exclusiones, en inglés
- [jekyll-feed](https://github.com/jekyll/jekyll-feed) · el complemento de la fuente de novedades, en inglés
- [Google Tag Manager: instalar en un sitio web](https://developers.google.com/tag-platform/tag-manager/web) · el fragmento de código en dos partes, en inglés
