# Sitios con Jekyll y GitHub Pages

> Cómo se hace un sitio estático con Jekyll, cómo se publica gratis en GitHub Pages y qué pedirle a un asistente de IA para que genere páginas con una estructura que se pueda mantener.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/jekyll/

---

# Tabla de contenido

*Los 16 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/temario.html.

## Parte 1 · Lo estático y Jekyll

Por qué un generador de sitios estáticos y cómo está armado un sitio de Jekyll.

### 01. Por qué un generador de sitios estáticos

Del HTML escrito a mano a las plantillas: qué problema resuelven Jekyll y sus parecidos.

- El problema: el mismo menú copiado en cincuenta archivos
- Sitio estático, sitio dinámico y lo que hay en medio
- Historia: Jekyll (2008) y el blog como texto en un repositorio
- Jekyll, Hugo, Eleventy y Astro: en qué se parecen y cuándo elegir cada uno
- Cuándo un sitio estático no alcanza (las aplicaciones están en Aplicaciones web)

**Laboratorios**

- Cambia el menú de un sitio de diez páginas: a mano, archivo por archivo, y con una plantilla. Cuenta los archivos que tocas

**Lo que te llevas:** Escribir cada cosa una sola vez y dejar que el generador la repita.

### 02. Instalar Jekyll y el primer sitio

Ruby, Bundler y Jekyll en cada sistema operativo, `jekyll new` y el servidor local que recarga solo.

- Ruby y Bundler: lo justo para usarlos, con los comandos de cada sistema operativo
- `jekyll new` y lo que crea
- `bundle exec jekyll serve`: el sitio en tu computador y la recarga en vivo
- El `Gemfile` y la gema `github-pages`: la misma versión que usa GitHub
- El camino sin instalar nada: editar en GitHub y dejar que Pages construya
- Errores comunes al instalar y cómo leerlos

**Laboratorios**

- La terminal simulada: corre cada comando y mira qué carpetas y archivos aparecen

**Lo que te llevas:** Probar en local con las mismas versiones que en producción.

### 03. La estructura de un sitio Jekyll

Qué es cada carpeta con guion bajo, qué es el front matter y cómo se convierte todo en la carpeta `_site`.

- `_config.yml`: la configuración y las variables del sitio
- `_layouts`, `_includes`, `_data`, `_posts` y `_sass`
- El front matter: la ficha YAML de cada página
- Lo que se procesa y lo que se copia tal cual
- `_site`: el resultado, que nunca se edita a mano
- El orden de la construcción: leer, renderizar Liquid, convertir Markdown y escribir

**Laboratorios**

- El recorrido de un archivo: elige uno del proyecto y mira por qué etapas pasa hasta llegar a `_site`
- Explorador de un sitio real: abre cada carpeta de este mismo sitio y mira qué página genera

**Lo que te llevas:** Fuente y resultado separados: se edita la fuente y se regenera.

## Parte 2 · Plantillas, contenido y datos

Liquid, layouts, includes, Markdown, datos y colecciones: las piezas que evitan repetir.

### 04. Liquid: objetos, etiquetas y filtros

El lenguaje de plantillas de Jekyll: mostrar variables, decidir, repetir y transformar texto.

- Objetos: `{{ page.title }}`, `site` y `content`
- Etiquetas: `if`, `for`, `assign` y `capture`
- Filtros: fechas, texto, listas y `relative_url`
- Espacios en blanco y el control con `{%-` y `-%}`
- Lo que Liquid no puede hacer, a propósito

**Laboratorios**

- Patio de Liquid: escribe una plantilla y unos datos y mira el HTML que sale, con los errores marcados
- Encadena filtros sobre una lista de proyectos: ordena, filtra y agrupa, y mira cada resultado intermedio

**Lo que te llevas:** La plantilla decide cómo se ve; los datos, qué se muestra.

### 05. Layouts e includes: no repetir HTML

Una plantilla de página que envuelve a otras y piezas pequeñas que se reúsan con parámetros.

- El layout base: `head`, encabezado, `{{ content }}` y pie
- Layouts que heredan de otro: página, artículo y proyecto
- Includes: el menú, la tarjeta y el pie como piezas sueltas
- Includes con parámetros: una tarjeta para cualquier proyecto
- Cuándo un include y cuándo un layout

**Laboratorios**

- Muñecas rusas: cambia el layout de una página y mira cómo se envuelven las capas
- La tarjeta con parámetros: pasa otros datos al include y mira la tarjeta cambiar

**Lo que te llevas:** Componentes pequeños con parámetros, ensamblados por layouts.

### 06. Contenido: páginas, artículos y Markdown

Escribir en Markdown, organizar artículos por fecha y armar direcciones limpias.

- Markdown con kramdown: lo básico y sus extensiones
- Páginas y artículos (`_posts`): el nombre del archivo con fecha
- Enlaces permanentes (`permalink`) y direcciones limpias
- Borradores, categorías y etiquetas
- Extractos, paginación y lista de artículos
- Imágenes y archivos dentro del contenido

**Laboratorios**

- Cambia el `permalink` de un artículo y mira la dirección final y qué enlaces se rompen
- Editor de Markdown con la vista de kramdown al lado

**Lo que te llevas:** El contenido en Markdown, sin HTML de presentación adentro.

### 07. Datos y colecciones

Archivos YAML como base de datos del sitio y colecciones para lo que no es un artículo.

- `_data`: YAML, JSON y CSV como fuente única
- Generar una sección completa desde un archivo de datos: el catálogo de proyectos
- Colecciones: proyectos, cursos o recetas con su propia carpeta
- `defaults` en `_config.yml`: el front matter que no hay que repetir
- Datos que vienen de otro repositorio o de un script
- El caso de este sitio: el índice de cursos sale de un solo archivo

**Laboratorios**

- Edita el archivo de datos y mira cómo el catálogo se redibuja: agrega, cambia el estado y ordena
- Datos o colección: clasifica diez contenidos y mira la estructura de carpetas que resulta

**Lo que te llevas:** Una fuente de datos única; las páginas se generan de ella.

### 08. Estilos, recursos y temas

Sass en Jekyll, los recursos estáticos y los temas: usarlos, sobrescribirlos o no usarlos.

- Sass: variables y archivos parciales en `_sass` (CSS a fondo está en Páginas web)
- La carpeta de recursos: CSS, imágenes y JavaScript
- Temas como gema y `remote_theme`
- Sobrescribir un archivo del tema sin copiarlo todo
- Sin tema: un CSS propio con variables y modo oscuro

**Laboratorios**

- Cambia el tema del sitio y mira qué se conserva y qué cambia
- Sobrescribe un include del tema y mira cuál gana

**Lo que te llevas:** Los estilos en un solo lugar, con variables, y el tema como punto de partida, no como jaula.

## Parte 3 · Publicar en GitHub Pages

Del repositorio a una dirección pública, con dominio propio, buscadores, analítica y revisiones automáticas.

### 09. Publicar en GitHub Pages

Sitio de usuario y de proyecto, la construcción clásica y la de GitHub Actions, y `baseurl`.

- Sitio de usuario (`usuario.github.io`) y sitio de proyecto (`/proyecto/`)
- La construcción clásica: rama, carpeta y los complementos permitidos
- Construir con GitHub Actions: cualquier versión y cualquier complemento
- `baseurl` y `relative_url`: el error de las rutas que más se repite
- `.nojekyll`: publicar HTML ya generado sin que Jekyll lo toque
- Lo mínimo de Git para publicar (Git a fondo está en DevOps)

**Laboratorios**

- El viaje de un cambio: haz un commit y sigue la construcción hasta la página en línea
- Rutas rotas: cambia `baseurl` y mira qué enlaces e imágenes se pierden

**Lo que te llevas:** Cada push publica: el repositorio es el sitio.

### 10. Dominio propio, buscadores y analítica

Un dominio con HTTPS, que los buscadores entiendan el sitio y saber quién lo visita.

- Dominio propio: el archivo `CNAME`, los registros DNS y HTTPS
- `jekyll-seo-tag`: las etiquetas para buscadores y redes en todas las páginas (qué es cada una y por qué está en Páginas web)
- Mapa del sitio (`jekyll-sitemap`), fuente RSS (`jekyll-feed`) y datos estructurados desde el front matter
- Analítica con un gestor de etiquetas: un include en el layout base y ninguna página sin él
- Privacidad y aviso de cookies

**Laboratorios**

- Vista previa al compartir: cambia el front matter y mira cómo se ve el enlace en un chat
- Busca la página que no tiene analítica: el layout base contra una página suelta

**Lo que te llevas:** Lo que toda página debe llevar va en el layout base, no en cada página.

### 11. Mantener el sitio: revisiones automáticas

Una acción de GitHub que revisa enlaces, HTML y accesibilidad antes de publicar, y dependencias al día.

- Qué se rompe en un sitio que crece: enlaces, imágenes, rutas y estilos
- Revisar el resultado con `html-proofer`
- Accesibilidad y rendimiento con Lighthouse en la integración continua
- Actualizar Jekyll y las gemas sin sorpresas
- Un sitio que falla al construir: leer el registro de la acción

**Laboratorios**

- La revisión automática: rompe un enlace, haz push y mira la acción en rojo con el error exacto

**Lo que te llevas:** Que una máquina revise lo que se rompe siempre igual.

## Parte 4 · Generar con IA, sin perder el orden

Qué hace mantenible un sitio y qué pedirle a un asistente de IA para que lo amplíe sin desordenarlo.

### 12. Qué hace mantenible un sitio Jekyll

Las reglas que permiten agregar la página cincuenta sin tocar las otras cuarenta y nueve.

- Una fuente para cada cosa: datos, estilos, menú y analítica
- Includes pequeños con parámetros, layouts pocos
- Convenciones de nombres de archivos y carpetas
- Nada de HTML de presentación dentro del contenido
- Señales de un sitio que se desordena: duplicados, estilos en línea y rutas fijas

**Laboratorios**

- Detector de olores: carga un sitio de ejemplo y marca los duplicados, los estilos en línea y las rutas fijas

**Lo que te llevas:** Agregar contenido no debería obligar a tocar plantillas.

### 13. El archivo de instrucciones del sitio

Un archivo en el repositorio que le dice a cualquier asistente de IA cómo está hecho el sitio y qué reglas no se rompen.

- Por qué un asistente desordena un sitio: no sabe dónde va cada cosa
- Qué va en el archivo: estructura, convenciones, comandos y reglas
- `CLAUDE.md`, `AGENTS.md` y sus parecidos: el mismo propósito
- Reglas que se verifican: lo que el asistente debe correr antes de terminar
- Una plantilla de instrucciones para un sitio Jekyll

**Laboratorios**

- El mismo pedido con y sin el archivo de instrucciones: compara la estructura de archivos que resulta

**Lo que te llevas:** Las reglas del sitio escritas en el repositorio, no en la memoria de alguien.

### 14. Prompts para crear: el sitio, una página, una sección

Pedidos listos para usar, con su estructura: contexto, qué crear, dónde va y cómo se verifica.

- La anatomía de un buen pedido: contexto, resultado, restricciones y verificación
- Prompt para el esqueleto de un sitio nuevo con una estructura mantenible
- Prompt para una página nueva que usa el layout y los includes existentes
- Prompt para una sección generada desde un archivo de datos
- Prompt para un componente (include) con parámetros
- Prompt para una colección nueva con su layout

**Laboratorios**

- Arma tu prompt: elige las piezas del pedido y mira cómo cambia lo que genera el asistente
- Prompt vago contra prompt completo: el mismo pedido y los dos árboles de archivos lado a lado

**Lo que te llevas:** Pedir el resultado, dónde va y cómo se comprueba, no solo «hazme una página».

### 15. Prompts para cambiar y revisar

Pedidos para ordenar lo existente, auditarlo y revisar lo que generó el asistente antes de publicar.

- Prompt para encontrar y quitar duplicados
- Prompt para pasar contenido repetido a un archivo de datos
- Prompt para cambiar el diseño sin tocar el contenido
- Prompt para auditar enlaces, accesibilidad y analítica
- Revisar lo que hizo el asistente: el diff, la construcción local y las revisiones automáticas
- Una biblioteca de prompts del sitio, versionada en el repositorio

**Laboratorios**

- Revisa el diff de un cambio generado: marca lo que aceptas y lo que pides corregir

**Lo que te llevas:** El asistente propone; el diff, la construcción y las revisiones deciden.

### 16. Proyecto final: tu sitio de punta a punta

El portafolio con blog y catálogo, publicado con dominio, revisiones automáticas, instrucciones y biblioteca de prompts.

- La lista de lo que debe tener el sitio
- Construirlo con el asistente, pedido por pedido
- Publicarlo, verificarlo y medirlo
- Agregar la página cincuenta: la prueba de que es mantenible

**Laboratorios**

- Lista de verificación interactiva: marca cada punto y mira lo que falta para publicar

**Lo que te llevas:** Un sitio que crece sin que crezca el trabajo de mantenerlo.

---

# Por qué un generador de sitios estáticos

*La página de Rocío Andrade tiene tres archivos HTML y cada uno repite el mismo menú. Ahora quiere agregar un blog, talleres y una página de privacidad: de tres archivos pasa a diez, y cada cambio del menú se vuelve una ronda de copiar y pegar. Este capítulo cuenta qué problema resuelve un generador de sitios estáticos, qué es un sitio estático y qué hay entre él y uno dinámico, de dónde salió Jekyll, en qué se parece a Hugo, Eleventy y Astro, y cuándo un sitio estático no alcanza.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/01-por-que-un-generador.html.

En el curso [«Páginas web»](https://aaramirez.github.io/paginas-web/) hiciste la página de Rocío Andrade, una ilustradora de Medellín: tres archivos HTML (inicio, proyectos y contacto), una hoja de estilos y unas imágenes. Funciona, está publicada y se ve bien. Ahora Rocío quiere que su página crezca: un blog donde cuenta cómo ilustra, una página para sus talleres y una de privacidad. De tres archivos pasa a diez, y de diez, con el tiempo, a cincuenta.

Ese crecimiento es donde el HTML escrito a mano empieza a doler. Este curso sigue a Rocío mientras pasa su página a **Jekyll**, un programa que arma el sitio a partir de plantillas, datos y texto, y la publica gratis en GitHub Pages. Este primer capítulo no instala nada todavía: explica el porqué.

## El problema: el mismo menú copiado en cincuenta archivos

Abre cualquiera de las tres páginas de Rocío tal como quedaron en «Páginas web». Todas empiezan igual: el mismo `<head>`, el mismo encabezado con el menú (Inicio, Proyectos, Contacto) y, al final, el mismo pie. Lo único que cambia de una a otra es el contenido del medio, y una pequeña marca: en cada copia del menú, el enlace de la página donde estás lleva `aria-current="page"` (un atributo que le dice a un lector de pantalla «aquí estás»).

Con tres páginas, copiar y pegar es razonable. Pero fíjate en lo que pasa cuando Rocío agrega «Talleres» al menú:

| Páginas del sitio | Archivos que hay que abrir y editar | Si te saltas uno |
|---|---|---|
| 3 | 3 | Un enlace menos en una página |
| 10 | 10 | Un visitante que no encuentra Talleres desde Contacto |
| 50 | 50 | Menús distintos según la página: nadie sabe cuál es el correcto |

El costo crece con el número de páginas, y el error es silencioso: nada avisa que el menú de `contacto.html` quedó viejo. Y no solo es el menú. El pie, el título del sitio, los enlaces a las hojas de estilo y la etiqueta de analítica viven igual: repetidos en cada archivo.

> **Imagínalo así.** Imagina una oficina que escribe sus cartas a mano, una por una, y en cada hoja dibuja el membrete (el nombre, la dirección, el teléfono). Si se muda, hay que corregir cada carta guardada. Ahora imagina que la oficina compra un bloc de hojas con el membrete ya impreso: escribe solo lo que cambia (el destinatario y el mensaje) y, si se muda, manda reimprimir el bloc una vez. Un generador de sitios hace lo mismo: el membrete (el menú, el encabezado, el pie) se escribe una vez, y cada página solo trae lo suyo.

Un **generador de sitios estáticos** (*static site generator*) es un programa que lee tus archivos de contenido y tus **plantillas** (*templates*: moldes de página con huecos), y escribe como resultado un sitio HTML completo. Tú editas el molde una vez; el generador lo repite en todas las páginas. La parte repetida deja de existir en tus archivos: solo existe en el resultado.

*Diagrama: **El mismo menú, de dos maneras.** A la izquierda, «A mano»: diez archivos (`index.html`, `proyectos.html`, `contacto.html` y siete más), cada uno con su copia del encabezado y del menú dibujada adentro; una flecha de cambio («agregar Talleres») toca los diez, y un archivo queda con el menú viejo, marcado en rojo. A la derecha, «Con una plantilla»: un solo archivo `_layouts/base.html` con el menú, y diez archivos que solo traen su contenido; la misma flecha de cambio toca un archivo y las diez páginas resultantes salen con el menú nuevo. Debajo de cada lado, la cuenta: «10 archivos tocados» contra «1 archivo tocado».* ([ver el diagrama](https://aaramirez.github.io/jekyll/01-por-que-un-generador.html#01-diagrama-1))

Prueba tú mismo la diferencia. En el laboratorio, cambia el menú de un sitio de diez páginas a mano, página por página, y después con una plantilla, y cuenta cuántos archivos abres.

> **Laboratorio interactivo: Cambia el menú de un sitio de diez páginas: a mano y con una plantilla**
>
> Elige cuántas páginas tiene el sitio de Rocío y qué cambio hace en el menú (agregar «Talleres» o renombrar «Proyectos» como «Portafolio»). Pulsa «A mano» y edita las páginas una por una; fíjate en cuáles quedan con el menú viejo si una se te pasa. Después pulsa «Con una plantilla» y repite el mismo cambio. La lectura cuenta los archivos que tocaste.
>
> Simulado: el sitio de Rocío con sus páginas, y un menú que cambia. El tiempo usa un supuesto (un minuto por archivo abierto y editado); cambia de persona a persona.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/01-por-que-un-generador.html#01-lab-1

Hay un detalle que explica por qué copiar y pegar es peor de lo que parece: las copias del menú **no son idénticas**. En cada una, el enlace de la página actual lleva su marca `aria-current="page"`. Si algún día automatizas el reemplazo con «buscar y reemplazar», tropiezas con esa diferencia. Una plantilla la resuelve con una pregunta («¿esta es la página actual?») que el capítulo 4 enseña con **Liquid** (el lenguaje de plantillas de Jekyll).

### Práctica (en el navegador): Mira cómo una plantilla repite el encabezado

Vas a comparar el código fuente de dos páginas de un sitio real hecho con Jekyll, para ver lo que una plantilla repite. No hace falta instalar nada ni registrarte.

1. Abre `https://aaramirez.github.io/` en Chrome, Edge o Firefox. Pulsa Ctrl+U (en macOS, Cmd+Opt+U en Chrome o Cmd+U en Firefox) para ver el código fuente. Otra forma: escribe `view-source:https://aaramirez.github.io/` en la barra de direcciones.
2. Busca la línea que contiene `aria-label="Principal"`: es el menú del sitio. Anótala.
3. Abre en otra pestaña `view-source:https://aaramirez.github.io/indice/` y busca la misma línea.
4. Compara las dos líneas, enlace por enlace. Después baja al final de cada una y compara el pie (`<footer>`).

**Qué observar:** el menú y el pie son idénticos en las dos páginas, con una sola diferencia: el `aria-current="page"` está en «Inicio» en la primera y en «Artículos» en la segunda. En esta consulta (12 de diciembre de 2026), el menú ocupaba la línea 31 de las dos páginas. Nadie escribió ese menú dos veces: es una plantilla repetida por el generador. Cómo se arma esa marca de página actual lo ves en el capítulo 4.

### Práctica (en la terminal): Comprueba que dos páginas comparten el menú

Vas a descargar dos páginas del mismo sitio y a buscar en ellas la línea del menú, desde la terminal. Solo lees páginas públicas.

```
# Windows (PowerShell)
curl.exe -s https://aaramirez.github.io/ -o inicio.html
curl.exe -s https://aaramirez.github.io/indice/ -o indice.html
Select-String -Path inicio.html,indice.html -Pattern 'aria-label="Principal"'

# macOS y Linux
curl -s https://aaramirez.github.io/ -o inicio.html
curl -s https://aaramirez.github.io/indice/ -o indice.html
grep -n 'aria-label="Principal"' inicio.html indice.html
```

1. Los dos primeros comandos guardan las páginas en la carpeta donde estás. El tercero busca en ellas la línea del menú.
2. Mira el número de línea que muestra cada resultado y el texto de los enlaces.

**Qué observar:** la búsqueda devuelve una línea por archivo, en la misma posición (la 31 en esta consulta), con los mismos tres enlaces. Las dos copias del menú salen de una sola plantilla. Borra los dos archivos descargados cuando termines.

## Sitio estático, sitio dinámico y lo que hay en medio

Un **sitio estático** (*static site*) es un sitio cuyas páginas ya están hechas antes de que alguien las pida: el servidor las entrega tal cual, iguales para todos. Un **sitio dinámico** (*dynamic site*) arma cada página en el momento en que la piden, con un programa que corre en el servidor y suele consultar una base de datos: una tienda que muestra tu carrito, un banco que muestra tu saldo. El capítulo 10 de «Páginas web» explica qué hace un servidor con cada tipo.

La diferencia útil no es «con movimiento» o «sin movimiento», sino **cuándo se arma la página**. Hay tres momentos posibles:

| Cuándo se arma el HTML | Quién lo arma | Ejemplo |
|---|---|---|
| Al escribirlo | Tú, a mano | Las tres páginas de Rocío en «Páginas web» |
| Al construir el sitio | El generador, en tu computador o en un servidor de GitHub, una vez por cambio | El sitio de Rocío con Jekyll |
| Al pedirlo | Un programa en el servidor, cada vez | Una tienda en línea |

Un sitio hecho con Jekyll está en la fila del medio. Parece dinámico para quien lo escribe (hay plantillas, datos, bucles) pero es estático para quien lo visita: el trabajo ocurre **antes**, en la **construcción** (*build*), y lo que se publica es una carpeta de HTML, CSS e imágenes. Por eso se publica gratis en GitHub Pages: para el servidor, entregar archivos es casi lo más barato que existe.

*Diagrama: **Tres momentos para armar una página.** Una línea de tiempo con tres filas. Primera fila, «A mano»: tú escribes cada `.html` y los copias al servidor; el visitante recibe el archivo. Segunda fila, «Con un generador»: tú escribes plantillas, datos y Markdown; el generador los combina en la construcción y deja una carpeta `_site/` de HTML que se copia al servidor; el visitante recibe el archivo. Tercera fila, «Dinámico»: el visitante pide una página y un programa del servidor consulta una base de datos y la arma en ese momento. Una marca vertical separa «antes de publicar» de «cuando alguien la pide»: las dos primeras filas arman todo a la izquierda de la marca; la tercera, a la derecha.* ([ver el diagrama](https://aaramirez.github.io/jekyll/01-por-que-un-generador.html#01-diagrama-2))

¿Y lo que hay en medio? «Estático» no quiere decir «sin interacción». Un sitio estático puede tener piezas vivas que **no** corren en su servidor:

- **JavaScript en el navegador**: un buscador dentro del sitio, un modo oscuro, un mapa. El navegador de la visitante hace el trabajo.
- **Servicios externos** a los que la página les habla: el formulario de contacto de Rocío envía a un servicio de formularios (en el ejemplo, `httpbin.org`, un servicio público de prueba); la analítica se carga desde Google Tag Manager; los comentarios, un botón de pago o un inicio de sesión pueden venir de terceros.
- **Datos que cambian y se reconstruyen**: el sitio se vuelve a construir cada vez que cambia un archivo de datos o, en algunos casos, cada noche. La visitante ve la versión de la última construcción.

Esa mezcla (páginas estáticas y servicios para lo que cambia por visitante) es lo que de verdad usan casi todos los sitios chicos y medianos. El servidor sigue entregando archivos; lo vivo está en el navegador y en servicios que alguien más mantiene.

*Diagrama: **Del texto al sitio publicado.** De izquierda a derecha. En «Lo que tú escribes»: un archivo `index.md` con su ficha, un `_layouts/base.html`, un `_data/menu.yml` y un `estilos.css`. Una flecha entra al recuadro central, «Jekyll (el generador)», que lee, combina y escribe. De él sale una carpeta `_site/` con `index.html`, `proyectos.html`, `contacto.html` y los estilos. Otra flecha lleva la carpeta a «Un servidor de archivos» (GitHub Pages) y, por último, al navegador de una visitante, que recibe cada archivo tal como está. Una franja sobre el generador dice «aquí ocurre todo el trabajo, una vez por cambio»; otra, sobre el servidor, «aquí solo se entregan archivos».* ([ver el diagrama](https://aaramirez.github.io/jekyll/01-por-que-un-generador.html#01-diagrama-3))

Para ver por dentro cómo se arma una página dinámica y por qué existió antes la web de documentos, mira el capítulo [«La web de documentos»](https://aaramirez.github.io/aplicaciones-web/01-la-web-de-documentos.html) y el de [CGI](https://aaramirez.github.io/aplicaciones-web/02-cgi.html) en «Aplicaciones web». Aquí basta una idea: un generador mueve el trabajo de armar la página del momento en que alguien la pide al momento en que tú la publicas.

## Historia: Jekyll (2008) y el blog como texto en un repositorio

**Jekyll** lo creó Tom Preston-Werner, cofundador de GitHub, y lo presentó el 17 de noviembre de 2008 en un artículo llamado «Blogging Like a Hacker» (bloguear como un hacker). Lo que cuenta ahí es el cansancio de un escritor con los motores de blogs de la época: quería escribir artículos, no «darle estilo a un montón de páginas de plantilla, moderar comentarios todo el día y quedarse siempre atrás de la última versión del programa». Su respuesta fue un programa que toma una carpeta de plantillas, la pasa por los convertidores **Textile** (un formato de texto simple, de la familia de Markdown) y Liquid y entrega un sitio estático completo, «listo para servir con Apache (un programa servidor de páginas web) o con tu servidor favorito».

Las ideas de fondo, que siguen vigentes, son tres:

1. **El contenido es texto.** Cada artículo es un archivo que abres con tu editor de siempre. No hay panel de administración ni base de datos.
2. **El sitio vive en un repositorio** (*repository*, una carpeta de proyecto con su historial). Como son archivos de texto, los guarda **Git** (*sistema de control de versiones*, el que guarda fotos sucesivas de una carpeta). Cada cambio queda registrado, se puede deshacer y se puede publicar con un comando.
3. **El resultado es estático.** No hay nada que atacar, mantener ni escalar en el servidor.

Un mes después llegó la otra pieza. El 18 de diciembre de 2008, GitHub presentó **GitHub Pages** (páginas de GitHub): si creabas un repositorio con tu nombre de usuario y le subías contenido, GitHub lo publicaba solo, «sin FTP, sin scp, sin rsync, nada: solo un `git push`» (los tres primeros son programas para copiar archivos a un servidor; `git push` es el comando de Git que envía tus cambios a GitHub). Y, como lo cuenta el mismo anuncio, GitHub pasaba cada repositorio de Pages por Jekyll, «mi propio generador de sitios que sabe de blogs, creado a propósito para esto». Desde entonces, Jekyll y GitHub Pages van juntos.

Con los años, Jekyll fue cambiando de versiones: la 3.0 salió en octubre de 2015, la 4.0 en agosto de 2019 y, al escribir este capítulo, la última es la 4.4.1 (enero de 2025), según RubyGems, el registro de paquetes de Ruby. Pero la construcción clásica de GitHub Pages (la que corre sola, sin configurar nada) usa una versión más vieja, Jekyll 3.10.0, según el archivo público `pages.github.com/versions.json`. El capítulo 2 explica esa diferencia y el capítulo 9 muestra cómo saltarla.

Otros nombres de la historia, para ubicarte: **Markdown**, el formato de texto simple que usarás para escribir, lo creó John Gruber en 2004; **Liquid** lo hizo Shopify para que sus clientes pudieran editar sus tiendas sin poder ejecutar código peligroso (lo ves en el capítulo 4). Y Jekyll está escrito en **Ruby**, un lenguaje de programación, por eso se instala con las herramientas de Ruby. No necesitas saber Ruby: Jekyll se usa, no se programa.

*Diagrama: **Una línea de tiempo corta.** Una línea horizontal con seis marcas. 2008: Jekyll (17 de noviembre) y GitHub Pages (18 de diciembre), una sobre la otra. 2013: Hugo, un generador escrito en Go (el repositorio nace en julio). 2015: Jekyll 3.0, y el sitio de este curso, `aaramirez.github.io`, que tiene su primera versión ese octubre. 2018: Eleventy, un generador en JavaScript (el paquete se publica en enero). 2019: Jekyll 4.0. 2021 y 2022: Astro, un generador en JavaScript con componentes (el repositorio nace en marzo de 2021; la versión 1.0 llega en agosto de 2022). Cada marca lleva el lenguaje del generador con un color.* ([ver el diagrama](https://aaramirez.github.io/jekyll/01-por-que-un-generador.html#01-diagrama-4))

## Jekyll, Hugo, Eleventy y Astro: en qué se parecen y cuándo elegir cada uno

Jekyll no es el único. Hay cientos de generadores de sitios estáticos y cuatro nombres aparecen siempre. Todos hacen, en el fondo, lo mismo: **leen** archivos de contenido (casi siempre Markdown), **datos** (archivos YAML, JSON o CSV: tres formatos de texto para listas y tablas) y **plantillas**; los **combinan** y **escriben** una carpeta de HTML. Todos tienen el concepto de layout (la plantilla de página), de pieza reutilizable, de datos del sitio y de **colección** (*collection*, un grupo de archivos del mismo tipo, como los artículos). Lo que cambia es el lenguaje con el que están hechos, el lenguaje de sus plantillas y la filosofía.

|  | **Jekyll** | **Hugo** | **Eleventy** (11ty) | **Astro** |
|---|---|---|---|---|
| Escrito en | Ruby | Go | JavaScript, con *Node.js* (el programa que corre JavaScript fuera del navegador) | JavaScript y *TypeScript* (JavaScript con tipos de datos), con Node.js |
| Plantillas | Liquid | Plantillas de Go | Varios lenguajes a elegir, entre ellos Liquid | Componentes `.astro`, que pueden usar *React*, *Vue* y otras bibliotecas para pantallas interactivas |
| Nació | 2008 | 2013 | 2018 | 2021 |
| Su punto fuerte | GitHub Pages lo construye sin configurar nada | Un solo programa, sin dependencias, muy rápido en sitios grandes | Muy flexible y sin una sola forma de hacer las cosas | Sitios de contenido con piezas interactivas; envía JavaScript solo donde hace falta |
| Elígelo si… | Quieres publicar en GitHub Pages con el menor esfuerzo | Tu sitio tiene miles de páginas y quieres construirlo rápido | Ya sabes JavaScript y quieres libertad | Tu sitio mezcla texto con componentes interactivos |

Una advertencia: las promesas de velocidad dependen mucho del sitio y de la máquina; no compares generadores por lo que dice su portada, mide con tu propio sitio. (En este capítulo no se mide ninguno.)

¿Por qué este curso usa Jekyll? Por tres razones prácticas. Primera, **GitHub Pages lo entiende de fábrica**: subes archivos y el sitio se construye. Segunda, **Liquid, layouts, includes, datos y colecciones** son ideas que vas a reencontrar, con otros nombres, en los otros tres. Tercera, el mismo sitio donde lees este curso, `aaramirez.github.io`, es un Jekyll real que puedes mirar por dentro (el capítulo 3 lo desarma). Lo que aprendas aquí lo reutilizas si un día cambias de generador; lo que cambia es la sintaxis, no la idea.

*Diagrama: **Cuatro generadores, una misma idea.** Arriba, una banda común que dice «leen texto, plantillas y datos → escriben una carpeta de HTML». Debajo, cuatro columnas: Jekyll (Ruby, Liquid, 2008), Hugo (Go, plantillas de Go, 2013), Eleventy (JavaScript, varios lenguajes, 2018) y Astro (JavaScript, componentes, 2021). Cada columna tiene una frase de cuándo elegirla: GitHub Pages sin configurar, sitios con miles de páginas, libertad total en JavaScript, contenido con piezas interactivas. Una flecha en la base de las cuatro columnas converge en el mismo resultado: la carpeta de salida con HTML, CSS e imágenes.* ([ver el diagrama](https://aaramirez.github.io/jekyll/01-por-que-un-generador.html#01-diagrama-5))

## Cuándo un sitio estático no alcanza (las aplicaciones están en Aplicaciones web)

Un sitio estático resuelve muchísimo, pero hay cosas que no puede hacer por sí mismo, porque **cada visitante necesita algo distinto** o porque **algo tiene que cambiar en el servidor**. Si tu respuesta es «sí» a alguna de estas preguntas, piensa en algo más que en un sitio estático:

- ¿Cada persona debe ver cosas distintas según quién es (su carrito, su saldo, su perfil)?
- ¿Alguien tiene que **iniciar sesión** y el servidor debe saber quién es?
- ¿Se guardan datos nuevos en el servidor, como pedidos, mensajes o reservas?
- ¿Hay **pagos** o información que no puede estar a la vista de todos?
- ¿La información debe aparecer **al instante**, sin esperar a una nueva construcción (una cotización en vivo, un chat)?
- ¿Quienes editan el contenido no pueden usar archivos de texto ni Git, y necesitan un panel?

Casi nunca hace falta pasar a una aplicación completa. Muchos de esos casos se resuelven con un sitio estático **más un servicio**: un servicio de formularios para recibir mensajes, un proveedor de inicio de sesión, un **CMS sin cabeza** (*headless CMS*: un panel de edición que guarda el contenido y deja que el sitio lo lea y lo publique) para quienes no usan Git, o pagos con una página alojada por el proveedor. Si el servicio no alcanza, ahí sí hace falta una aplicación web: lo ves en el curso [«Aplicaciones web»](https://aaramirez.github.io/aplicaciones-web/temario.html).

Hay un segundo límite, más sutil: el **tamaño**. Cada cambio vuelve a construir el sitio completo. Para un portafolio o un blog, la construcción tarda segundos; para un sitio de decenas de miles de páginas, puede volverse lenta, y ahí los generadores más rápidos (como Hugo) o la reconstrucción parcial importan. Para un sitio de este curso, no es un problema.

*Diagrama: **¿Alcanza un sitio estático?** Un árbol de decisión de arriba hacia abajo. Primera pregunta: «¿Cada visitante ve algo distinto, inicia sesión o guarda datos en el servidor?». Si no, camino directo a «Sitio estático con un generador (Jekyll)». Si sí, segunda pregunta: «¿Lo resuelve un servicio de terceros (formulario, inicio de sesión, pagos alojados, comentarios)?». Si sí, «Sitio estático más servicios»; si no, «Una aplicación web (curso Aplicaciones web)». A un lado, otra pregunta: «¿Quien edita no usa Git?», con la salida «Un CMS sin cabeza sobre el sitio estático». Cada salida tiene un ejemplo: el portafolio de Rocío, su formulario de contacto, una tienda con carrito.* ([ver el diagrama](https://aaramirez.github.io/jekyll/01-por-que-un-generador.html#01-diagrama-6))

El portafolio de Rocío cae en el primer cuadro: sus visitantes ven todos lo mismo, y su formulario de contacto lo atiende un servicio externo. Por eso el sitio estático le alcanza, y por eso este curso lo construye de punta a punta.

> **En la práctica.** El sitio donde lees este curso, `aaramirez.github.io`, es un Jekyll real, publicado en GitHub Pages desde 2015. Pero los cursos que cuelgan de él no lo son: cada curso es un repositorio aparte, con HTML que armó un generador en Python y un archivo `.nojekyll` que le dice a GitHub Pages que no lo procese. Cada uno se sirve como un sitio de proyecto bajo `aaramirez.github.io/<curso>/`. Dos ejemplos del mismo dueño en el mismo servidor, cada uno con la herramienta que le conviene; en los capítulos 3 y 9 vuelves sobre este caso.

## Lo que te llevas

**Escribir cada cosa una sola vez y dejar que el generador la repita.** Un sitio de muchas páginas repite partes (el menú, el pie, el `head`, los estilos) y, copiadas a mano, cada cambio toca tantos archivos como páginas haya, con el riesgo de olvidar una. Un generador de sitios estáticos lee contenido, plantillas y datos y escribe una carpeta de HTML: lo repetido vive en un solo archivo. El sitio sigue siendo estático para quien lo visita, porque el trabajo ocurre al construir y no al pedir cada página; por eso se publica gratis. Jekyll lo creó Tom Preston-Werner en 2008, GitHub Pages lo construye de fábrica y Hugo, Eleventy y Astro resuelven lo mismo con otro lenguaje. Un sitio estático deja de alcanzar cuando cada visitante debe ver algo distinto, iniciar sesión o guardar datos en el servidor, y casi siempre se arregla con un servicio externo antes que con una aplicación completa.

## Pruébate

### Pruébate

- **¿Por qué cambiar el menú de un sitio de cincuenta páginas escrito a mano es más riesgoso que cambiarlo en uno de tres?**
  Respuesta: Porque hay que abrir y editar cincuenta archivos, y si uno se pasa de largo, queda un menú distinto sin que nada avise. El costo y el riesgo crecen con el número de páginas.
- **¿Qué quiere decir que un sitio hecho con Jekyll es estático, si Jekyll usa plantillas y bucles?**
  Respuesta: Que las plantillas y los bucles se evalúan al construir el sitio, no cuando alguien pide una página. Lo que se publica es una carpeta de HTML ya armado, igual para todos.
- **¿En qué momento se arma el HTML en un sitio escrito a mano, en uno con generador y en uno dinámico?**
  Respuesta: Al escribirlo (tú), al construir el sitio (el generador, una vez por cambio) y al pedirlo (un programa en el servidor, cada vez).
- **¿Qué dos cosas presentó Tom Preston-Werner en 2008 que hicieron popular al blog como texto en un repositorio?**
  Respuesta: Jekyll, el 17 de noviembre, y GitHub Pages, el 18 de diciembre, que publica un repositorio con un `git push` y lo pasa por Jekyll.
- **Un compañero te propone un sitio estático para una tienda con carrito y pagos. ¿Qué le respondes?**
  Respuesta: Que el carrito y el pago necesitan servidor (cada persona ve algo distinto y se guardan datos), así que un sitio estático solo alcanza si las partes vivas las atiende un servicio de terceros, como una página de pago alojada; si no, hace falta una aplicación web.
- **¿Por qué lo que aprendes con Jekyll sirve si mañana usas Eleventy o Hugo?**
  Respuesta: Porque los cuatro leen texto, plantillas y datos y escriben HTML, y comparten ideas como layout, pieza reutilizable, datos y colección; cambia la sintaxis, no el concepto.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se escribe un título, una lista y un enlace en Textile y en Markdown?
   Pista: busca «Textile markup language syntax».
2. ¿Qué CMS sin cabeza existen y qué cuesta cada uno?
   Pista: busca «headless CMS static site generator pricing».
3. ¿Qué diferencia hay entre generar un sitio estático (*SSG*), renderizarlo en el servidor (*SSR*) y renderizarlo en el navegador?
   Pista: busca «SSG SSR CSR diferencias».
4. ¿Qué es una CDN (*Content Delivery Network*) y por qué los sitios estáticos se llevan tan bien con ella?
   Pista: busca «qué es una CDN».
5. ¿Qué ventajas y desventajas tiene distribuir un programa como un solo archivo ejecutable?
   Pista: busca «single binary deployment pros cons».

## Para saber más

### Para saber más

- [Blogging Like a Hacker](http://tom.preston-werner.com/2008/11/17/blogging-like-a-hacker.html) · el artículo original de Tom Preston-Werner (2008) donde presenta Jekyll, en inglés
- [GitHub Pages](https://github.com/blog/272-github-pages) · el anuncio de GitHub Pages (18 de diciembre de 2008), en inglés
- [Jekyll, sitio oficial](https://jekyllrb.com/) · la documentación de Jekyll, en inglés
- [Acerca de GitHub Pages y Jekyll](https://docs.github.com/es/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll) · cómo usa GitHub Pages a Jekyll, en español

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

---

# La estructura de un sitio Jekyll

*El portafolio de Rocío ya es un sitio Jekyll, pero todavía se parece mucho a sus tres archivos HTML. Este capítulo abre la carpeta y explica qué hace cada pieza: el archivo de configuración, las carpetas con guion bajo, la ficha YAML que lleva cada página, lo que Jekyll procesa y lo que copia tal cual, la carpeta de resultado y el orden en que Jekyll lee, transforma y escribe. Al final recorres un archivo por sus etapas y desarmas por dentro un sitio real: el mismo donde lees este curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html.

El sitio de Rocío que usas en este capítulo está en `cap03_estructura/`. Es su página de «Páginas web» pasada a Jekyll con el mínimo de cambios: sus tres páginas (`index.md`, `proyectos.html` y `contacto.md`), la hoja de estilos y las imágenes en `assets/`, una sola plantilla `_layouts/base.html` que contiene el HTML común, y un `_config.yml` corto. El menú sigue escrito a mano en la plantilla y los textos de cada página, en su archivo: lo que cambia es **quién arma** las páginas.

Para construirla: `bundle install` y `bundle exec jekyll serve`, como en el capítulo anterior.

## `_config.yml`: la configuración y las variables del sitio

`_config.yml` es el archivo donde le dices a Jekyll cosas que valen para **todo** el sitio. El de Rocío, tal como está en la carpeta:

```
# Configuración del sitio de Rocío Andrade. Reinicia `jekyll serve` después de cambiarla.
title: Rocío Andrade
description: Ilustradora y diseñadora gráfica en Medellín. Libros infantiles, carteles e identidades de marca.
lang: es

exclude:
  - README.md
  - Gemfile
  - Gemfile.lock
  - vendor
```

Está escrito en **YAML** (*YAML Ain't Markup Language*), un formato de texto para datos que Jekyll usa en casi todas partes. Se lee fácil con cuatro reglas:

- Una línea `clave: valor` es un dato. Los dos puntos van pegados a la clave y seguidos de un espacio.
- Una lista se escribe con un guion por elemento, uno por línea, con sangría (espacios al inicio) bajo su clave: es el caso de `exclude`.
- La sangría **son espacios**, nunca tabuladores, y significa pertenencia.
- Todo lo que sigue a `#` es un comentario.

Un valor con dos puntos o con comillas adentro conviene ponerlo entre comillas (`title: "Roto: sin cerrar"`); sin ellas, Jekyll se queja: si el error está en `_config.yml`, no construye nada; si está en el front matter de una página, avisa con un `YAML Exception` y sigue con las demás (el capítulo 2 muestra los dos mensajes).

Lo importante es lo que Jekyll hace con el archivo: convierte cada clave en una **variable del sitio** (*site variable*) que puedes usar en cualquier plantilla con la forma `{{ site.clave }}`. En `base.html` de Rocío hay dos: `{{ site.title }}` escribe «Rocío Andrade» en el enlace de la marca, y `{{ site.description }}` llena la `meta description`. Cambias el título en un solo lugar y cambia en todas las páginas. (La sintaxis de las dobles llaves es **Liquid**, que ves a fondo en el capítulo 4.)

Además de lo que tú escribes, Jekyll agrega variables propias: `site.time` (la hora de la construcción), `site.pages` (la lista de páginas), `site.posts` (los artículos) y otras. Y puedes inventar las que quieras: `lang: es` está ahí para que, a partir del capítulo 4, la plantilla escriba `<html lang="{{ site.lang }}">` sin repetir «es».

Algunas claves que verás en el curso, con el capítulo donde aparecen: `url` y `baseurl` (capítulo 9), `plugins` (el 10), `collections` (*colecciones*, grupos de archivos del mismo tipo) y `defaults` (*valores por omisión*: claves de front matter que se aplican a todas las páginas de un tipo), ambas en el 7; `permalink` (la dirección final de una página, el 6) y `exclude` (esta sección y la cuarta). La regla que no se olvida: **`_config.yml` solo se lee al arrancar**. Si lo cambias con `jekyll serve` encendido, detén el servidor y arráncalo de nuevo.

> **Imagínalo así.** `_config.yml` es la hoja de datos de la casa que pegas junto al tablero de llaves: el nombre de la familia, la dirección, el idioma, qué habitaciones no se alquilan. Todo el que entra a la casa (cada página) consulta la misma hoja, y cuando algo cambia, se corrige en un solo papel.

*Diagrama: **De una clave del `_config.yml` a una página.** Tres columnas de izquierda a derecha. A la izquierda, el `_config.yml` de Rocío con sus claves `title`, `description`, `lang` y la lista `exclude`. En el centro, el `_layouts/base.html` con los dos puntos donde se usan: `{{ site.title }}` en el enlace de la marca, y `{{ site.description }}` en la `meta description`. A la derecha, el HTML de `_site/index.html`: `<a class="marca" href="/">Rocío Andrade</a>` y `<meta name="description" content="Ilustradora y diseñadora gráfica en Medellín…">`. Flechas unen cada clave con su hueco y su resultado; `lang` y `exclude` tienen una nota: «`lang` se usa desde el capítulo 4» y «`exclude` le dice a Jekyll qué no procesar».* ([ver el diagrama](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-diagrama-1))

## `_layouts`, `_includes`, `_data`, `_posts` y `_sass`

Jekyll reconoce un puñado de carpetas por su nombre. Empiezan con un guion bajo, y eso las marca como **especiales**: Jekyll las **lee**, pero no las copia al sitio. La tabla de abajo es el mapa de todo el curso; en este capítulo solo hay `_layouts`, y cada una de las demás se estrena en un capítulo:

| Carpeta | Qué guarda | Se estrena en |
|---|---|---|
| `_layouts/` | Las **plantillas de página** (*layouts*): el esqueleto HTML en el que se envuelve cada página | Aquí (`base.html`) y en el capítulo 5 |
| `_includes/` | Las **piezas reutilizables** (*includes*): el menú, el pie, una tarjeta | Capítulo 5 |
| `_posts/` | Los **artículos** (*posts*) del blog, con la fecha en el nombre del archivo | Capítulo 6 |
| `_drafts/` | Borradores de artículos, sin fecha, que no se publican | Capítulo 6 |
| `_data/` | **Datos** en YAML, JSON o CSV (formatos de texto para listas y tablas) que las plantillas leen: el menú, los proyectos | Capítulo 7 |
| `_sass/` | Los **parciales de Sass**, hojas de estilo en pedazos que se compilan a CSS | Capítulo 8 |
| `_site/` | El **resultado** de la construcción | Sección 5 de este capítulo |

(Hay carpetas con otro papel que no empiezan con guion bajo: `assets/`, donde Rocío guarda CSS e imágenes, es una carpeta común y corriente que Jekyll copia, y de la que se habla en la sección 4.) Detalles de la documentación de Jekyll que vale la pena guardar:

- **`_layouts/` y `_includes/`** son las dos carpetas de plantillas. El layout es el **molde grande** (el cuerpo completo de una página) y el include, la **pieza pequeña** que se pega dentro. Rocío solo tiene el primero, `base.html`, con todo el HTML.
- **`_posts/`** exige un nombre con forma `AÑO-MES-DÍA-título.md`: la fecha del artículo sale del nombre.
- **`_data/`** carga sola todos los archivos `.yml`, `.yaml`, `.json`, `.csv` y `.tsv`: un archivo `menu.yml` queda disponible como `site.data.menu`.
- **`_sass/`**, a diferencia de las otras, no se lee sola: un archivo de `assets/` la importa (capítulo 8).

Fíjate en el `base.html` de Rocío, que es el único archivo de plantilla de esta carpeta. Completo, porque es corto:

```
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{{ page.title }}</title>
  <meta name="description" content="{{ site.description }}">
  <link rel="icon" href="/assets/img/favicon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="/assets/css/estilos.css">
</head>
<body>
  <a class="saltar" href="#contenido">Saltar al contenido</a>

  <header class="cabecera">
    <a class="marca" href="{{ '/' | relative_url }}">{{ site.title }}</a>
    <nav aria-label="Principal">
      <ul class="menu">
        <li><a href="/">Inicio</a></li>
        <li><a href="/proyectos.html">Proyectos</a></li>
        <li><a href="/contacto.html">Contacto</a></li>
      </ul>
    </nav>
  </header>

  <main id="contenido">
    {{ content }}
  </main>

  <footer class="pie">
    <p>© 2026 Rocío Andrade. Sitio hecho con Jekyll.</p>
  </footer>
</body>
</html>
```

Es el HTML de «Páginas web» con tres objetos de Liquid: `{{ page.title }}` (el título de **cada** página), `{{ site.description }}` y `{{ site.title }}` (los de `_config.yml`); un filtro, `relative_url`, que escribe bien la ruta de la marca (capítulo 4); y uno más, el más importante, `{{ content }}`: el lugar donde Jekyll pega el contenido de la página que está construyendo. Rocío tiene tres páginas y un solo molde: lo que se repetía (el `head`, el menú, el pie) ya vive una sola vez. Cómo hacer que el menú y el año dejen de estar escritos a mano es el tema del capítulo 4.

*Diagrama: **El mapa de carpetas.** El árbol de `cap03_estructura/` a la izquierda y, a la derecha, lo que cada parte hace. Las carpetas con guion bajo en un color («Jekyll las lee, no las copia»), con `_layouts/base.html` resaltado porque es la única que tiene contenido en este capítulo; `_includes/`, `_posts/`, `_drafts/`, `_data/` y `_sass/` dibujadas con trazo punteado y su capítulo («aparece en el capítulo 5», «en el 6», «en el 7», «en el 8»). `assets/` en otro color («se copia tal cual»), y `index.md`, `proyectos.html` y `contacto.md` en un tercero («se procesan»). Aparte, `_site/` en gris con la etiqueta «sale de aquí, nunca se edita».* ([ver el diagrama](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-diagrama-2))

### Un sitio real por dentro: el que estás leyendo

El sitio donde lees este curso, `aaramirez.github.io`, es un Jekyll de verdad, publicado con la construcción clásica de GitHub Pages desde 2015 (su primer *commit*, un punto guardado en el historial de Git, es del 17 de octubre de ese año). Tiene el mismo esquema que el de Rocío, más grande. Esto es lo que se ve al mirar su repositorio, que es público:

- **No hay `Gemfile` ni carpeta `.github/workflows`**: no los necesita. Con la construcción clásica, GitHub construye el sitio solo, con sus versiones de Jekyll.
- **`_config.yml`** fija el título, la descripción, el idioma (`es`), el convertidor de Markdown (kramdown, con *syntax highlighting*, resaltado de sintaxis: colorea el código) y una regla de direcciones para los artículos: `permalink: none`, que arma la ruta con las categorías y el nombre del artículo. Pide `include: _pages` (para que Jekyll lea esa carpeta con guion bajo) y excluye algunos directorios con demos viejas. También define los `defaults`: todo artículo y toda página usan el layout `inner`.
- **`_layouts/`** tiene cuatro: `base.html` (el esqueleto, con el menú, el pie y la analítica), y tres que **heredan** de él (*inherit*: se construyen sobre él, como una plantilla que se mete dentro de otra): `default`, `inner` (el de los artículos) y `cv` (el de la página del CV).
- **`_includes/`** tiene cuatro piezas: la etiqueta de analítica en dos partes (`gtm-head.html` y `gtm-body.html`), la tarjeta de cada curso (`tarjeta-curso.html`) y una pequeña que escribe fechas en español (`fecha.html`).
- **`_data/`** tiene ocho archivos: el menú (`nav.yml`), el catálogo de cursos (`catalogo.yml`), el CV (`cv.yml`) y algunos más. **El catálogo se genera con un script de otro repositorio, privado**: su primera línea dice «Generado por … No editar a mano». Es el caso del capítulo 7.
- **`_posts/`** tiene 100 archivos, en subcarpetas por tema: 99 son artículos en Markdown y uno es un PDF. Al construir una copia del repositorio en esta máquina, 71 se publicaron; 28 tienen `published: false`.

> **Imagínalo así.** Piensa en una imprenta pequeña. La plancha del encabezado (el layout), las viñetas que se repiten (los includes) y la libreta de direcciones (los datos) están guardadas en un cuarto de trabajo, y no salen a la calle. Lo que sale a la calle son las páginas ya impresas, y las imágenes y los PDF que simplemente se fotocopian. Abrir el cuarto de trabajo de un sitio real es lo que hace el laboratorio.

Los cursos que cuelgan de este sitio, en cambio, **no son Jekyll**: cada uno es un repositorio aparte con HTML ya generado por un programa en Python y un archivo `.nojekyll`, y GitHub Pages los sirve bajo `aaramirez.github.io/<curso>/` como sitios de proyecto (el capítulo 9 explica el archivo). Es un ejemplo de cuándo Jekyll no hace falta: como el HTML llega ya generado, no hay nada que procesar, y el `.nojekyll` le avisa a GitHub Pages que lo deje así.

> **Laboratorio interactivo: Explorador de un sitio real: abre cada carpeta de este mismo sitio y mira qué página genera**
>
> Recorre la estructura de `aaramirez.github.io`: toca cada carpeta o archivo y mira qué es, qué hace Jekyll con él y qué produce en `_site`. Usa el filtro para ver solo lo que se publica, lo que no, o las plantillas y los datos. Los números salen de construir una copia del repositorio en esta máquina.
>
> Esta es la estructura del repositorio de `aaramirez.github.io` (el sitio donde lees el curso). Toca un elemento para ver qué es y qué produce. Los números salen de construir una copia en esta máquina: 77 páginas HTML y 97 archivos en `_site`.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-lab-2

## El front matter: la ficha YAML de cada página

Cada página que Jekyll debe procesar empieza con una **ficha** entre dos líneas de tres guiones. Se llama **front matter** (*materia frontal*) y es YAML, igual que `_config.yml`. Así empieza `index.md`:

```
---
layout: base
title: Rocío Andrade · Ilustradora y diseñadora gráfica en Medellín
---
```

Después de la segunda línea de guiones viene el contenido de la página. Esa es toda la receta: una ficha arriba, el contenido abajo. Las dos claves de la ficha de Rocío hacen cosas distintas:

- `layout: base` le dice a Jekyll que envuelva esta página en `_layouts/base.html`. Sin la clave, la página sale sin plantilla; y si el nombre no existe, Jekyll avisa con `Layout 'x' requested in … does not exist`.
- `title` es un dato de la página. Dentro de la plantilla se lee como `{{ page.title }}`: la `page` es la página que se está construyendo, y cada clave de su ficha es una de sus propiedades. Por eso `<title>` cambia de una página a otra: la de contacto dice «Contacto · Rocío Andrade», la de proyectos, «Proyectos · Rocío Andrade».

Puedes inventar las claves que quieras (`autor`, `resumen`, `destacado: true`) y usarlas como `{{ page.autor }}`. Algunas claves tienen significado especial para Jekyll y las irás conociendo: `permalink` (la dirección final, capítulo 6), `date` y `categories` (los artículos), `published: false` (no publicar), `description` y otras de los complementos.

Dos reglas que ahorran confusiones. Primero: **sin front matter, Jekyll no procesa el archivo**; aunque tenga `{{ }}` adentro, lo copia tal cual (más abajo, en la cuarta sección, lo comprobarás). Segundo: la ficha puede ir **vacía**: dos líneas `---` seguidas bastan para pedirle a Jekyll que procese el archivo.

Los tres puntos donde falla la ficha, todos de YAML: olvidar los `---` de cierre, poner dos puntos dentro de un valor sin comillas y usar tabuladores. Cuando falla, el error nombra el archivo y la línea.

*Diagrama: **Anatomía de una página de Jekyll.** El archivo `index.md` de Rocío dividido en tres zonas, de arriba abajo. Zona 1, dos líneas `---` como una cerca. Zona 2, entre ellas, la ficha YAML: `layout: base` y `title: Rocío Andrade · Ilustradora…`. Zona 3, debajo de la segunda cerca, el contenido: `<section class="presentacion">…`. A la derecha, flechas: `layout` lleva a «elige la plantilla `_layouts/base.html`»; `title` lleva a «queda como `page.title`»; el contenido lleva a «se pega donde dice `{{ content }}`».* ([ver el diagrama](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-diagrama-3))

## Lo que se procesa y lo que se copia tal cual

Jekyll decide archivo por archivo qué hacer, con una regla simple:

1. **Con front matter**: se **procesa**. Se evalúa su Liquid (`{{ }}` y `{% %}`), si es Markdown (`.md`, `.markdown`) se convierte a HTML, y se envuelve en su layout.
2. **Sin front matter**: se **copia tal cual**, sin tocar un byte. Así viajan el CSS, las imágenes, los PDF, los `.txt`.
3. **Con guion bajo, punto, `#` o `~` al inicio del nombre**: se **ignora** (no se copia). Eso protege `_layouts`, `.git`, `.gitignore` y las carpetas especiales. Se puede forzar con `include:` en `_config.yml`: el sitio de este curso lo hace con una carpeta (`_pages`).
4. **En la lista `exclude:`** de `_config.yml`: se **ignora** también. Jekyll además excluye por su cuenta `Gemfile`, `Gemfile.lock`, `node_modules` y las carpetas de gemas de `vendor`; las que Rocío agrega (`README.md`) son para que su documentación no se publique.

En el sitio de Rocío, el reparto es este:

| En el código fuente | Qué hace Jekyll | Resultado en `_site/` |
|---|---|---|
| `index.md`, `contacto.md` | Procesa y convierte Markdown a HTML, en `base.html` | `index.html`, `contacto.html` |
| `proyectos.html` | Procesa (no convierte: ya es HTML), en `base.html` | `proyectos.html` |
| `assets/css/estilos.css` y `assets/img/` (13 archivos) | Copia | los mismos archivos, en las mismas rutas |
| `_config.yml`, `_layouts/base.html` | Los lee (no los copia) | nada |
| `README.md` | Ignora (está en `exclude`) | nada |
| `Gemfile`, `Gemfile.lock`, `.gitignore` | Ignora (de fábrica) | nada |

Fíjate en que `index.md` pasa a ser `index.html`: la extensión del resultado la decide la conversión, no el nombre del archivo fuente.

*Diagrama: **Qué pasa con cada archivo del sitio de Rocío.** A la izquierda, la lista de archivos de `cap03_estructura/`, cada uno con una etiqueta de color: «se procesa» (`index.md`, `contacto.md`, `proyectos.html`), «se copia» (`assets/css/estilos.css`, `assets/img/*`), «se lee» (`_config.yml`, `_layouts/base.html`) y «se ignora» (`README.md`, `Gemfile`, `Gemfile.lock`, `.gitignore`). A la derecha, la carpeta `_site/` con lo que llega: `index.html`, `contacto.html`, `proyectos.html` y `assets/` completo. Las flechas de «se procesa» pasan por un recuadro «Jekyll» y las de «se copia» lo evitan por un carril de abajo; las de «se lee» entran a Jekyll y no salen; las de «se ignora» terminan en una cruz.* ([ver el diagrama](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-diagrama-4))

### Práctica (en la terminal): Compara el código fuente con `_site`

Vas a construir el sitio de Rocío del capítulo 3 y a comparar, archivo por archivo, lo que escribiste con lo que Jekyll produjo. No cambia nada en tus archivos. Necesitas haber instalado Jekyll (capítulo 2) y tener la carpeta `cap03_estructura/` del código de ejemplo, que se descarga en `https://aaramirez.github.io/jekyll/portafolio.zip` (descomprímelo en tu carpeta de trabajo).

```
# Windows (PowerShell)
cd portafolio\cap03_estructura
bundle install
bundle exec jekyll build
tree _site /F

# macOS y Linux
cd portafolio/cap03_estructura
bundle install
bundle exec jekyll build
find _site -type f | sort
```

1. Cuenta las páginas HTML de `_site` y compáralas con los archivos de la raíz del código fuente.
2. Busca en la lista los archivos que **no** están: `README.md`, `Gemfile`, `_config.yml`, `_layouts`. Y los que sí están pero no escribiste con ese nombre: `index.html` (tu fuente es `index.md`).
3. Abre `_site/index.html` y `index.md` y compáralos: el `head` y el menú del resultado no están en `index.md`; vienen de `base.html`.
4. Busca el título de cada página en el resultado:

```
# Windows (PowerShell)
Select-String -Path _site\*.html -Pattern '<title>'

# macOS y Linux
grep -n '<title>' _site/*.html
```

**Qué observar:** `_site` tiene tres páginas (`contacto.html`, `index.html`, `proyectos.html`) más `assets/`, con el CSS y las 13 imágenes copiados tal cual. Son 17 archivos en total, medidos en esta máquina. `index.md` tiene 81 líneas y `index.html`, 107: las 26 de más son, sobre todo, el `head`, el menú y el pie de `base.html`. Cada página trae su propio `<title>` (el de `index.html` dice «Rocío Andrade · Ilustradora y diseñadora gráfica en Medellín»), aunque el `head` está escrito una sola vez. El `bundle install` crea además `Gemfile.lock` y la construcción, la carpeta oculta `.jekyll-cache`: no entran en `_site`.

### Práctica (en la terminal): Qué se procesa y qué se copia: dos archivos casi iguales

Vas a crear dos archivos de texto con el mismo contenido, uno sin front matter y otro con la ficha vacía, y a ver qué hace Jekyll con cada uno. Hazlo sobre una **copia** de `cap03_estructura/`, no sobre el original. Necesitas un editor de texto.

1. En la carpeta del sitio crea `copiado.txt` con una sola línea: `Sitio: {{ site.title }}`.
2. Crea `procesado.txt` con tres líneas: `---`, `---` y `Sitio: {{ site.title }}`.
3. Construye y mira los dos resultados:

```
# Windows (PowerShell)
bundle exec jekyll build
Get-Content _site\copiado.txt
Get-Content _site\procesado.txt

# macOS y Linux
bundle exec jekyll build
cat _site/copiado.txt
cat _site/procesado.txt
```

4. Ahora crea a mano `_site/mio.txt` con cualquier texto y vuelve a ejecutar `bundle exec jekyll build`. Mira si sigue ahí.

**Qué observar:** en esta máquina, `copiado.txt` salió idéntico, con las llaves incluidas: `Sitio: {{ site.title }}`, porque no tiene front matter y Jekyll no lo procesa. `procesado.txt`, con la ficha vacía, salió como `Sitio: Rocío Andrade`: Jekyll evaluó el Liquid. Y `_site/mio.txt` desapareció en la siguiente construcción, que es lo que explica la próxima sección. El mismo experimento con un `.md`: sin ficha, `nota.md` se copió como `nota.md`; con la ficha vacía, `nota2.md` salió como `nota2.html`, ya convertida de Markdown.

## `_site`: el resultado, que nunca se edita a mano

`_site/` es la carpeta donde Jekyll escribe el resultado: el sitio terminado, listo para servir. Es **lo único que un visitante ve**. Tiene la misma forma que el sitio publicado: la ruta de cada archivo en `_site` es la ruta de su dirección (`_site/proyectos.html` es `…/proyectos.html`).

La regla de oro: **nunca se edita a mano**. Hay dos razones:

1. **Cada construcción la reescribe.** Jekyll no solo regenera los archivos: borra de `_site` lo que no vino de la construcción. Lo viste en la práctica: el `mio.txt` que pusiste a mano desapareció. Cualquier arreglo que hagas ahí se pierde en el siguiente cambio.
2. **No es la fuente.** El texto de una página vive en `index.md`, no en `index.html`. Si arreglas el resultado y no la fuente, el error vuelve a aparecer la próxima vez.

Por eso `_site/` va en el `.gitignore` (el de la carpeta lo trae: `_site`, `.jekyll-cache`, `vendor`…): no se guarda en Git, porque se puede reconstruir en cualquier momento. Y en la construcción clásica de GitHub Pages, ni siquiera la subes: GitHub construye la suya en sus servidores y publica esa.

Este es el patrón del capítulo, y de todo el curso: **fuente y resultado separados**. Se edita la fuente, se regenera y se mira el resultado. Es lo mismo que haces con cualquier programa: no editas el archivo ejecutable, editas el código y lo compilas.

*Diagrama: **Fuente y resultado: de qué lado se edita.** Dos cajas grandes unidas por una flecha gruesa que dice «`bundle exec jekyll build`». A la izquierda, «La fuente»: `index.md`, `_layouts/`, `assets/`, con un lápiz y la nota «aquí se edita, aquí va Git». A la derecha, «El resultado»: `_site/`, con una cruz sobre el lápiz y la nota «aquí no se edita». Debajo, un ciclo: «edito la fuente → construyo → miro `_site`», y una línea punteada roja desde «edito `_site` a mano» hacia «la próxima construcción lo borra». Una nota: «`_site` va en el `.gitignore`».* ([ver el diagrama](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-diagrama-5))

## El orden de la construcción: leer, renderizar Liquid, convertir Markdown y escribir

Cuando ejecutas `bundle exec jekyll build` (o cuando `serve` regenera un cambio), Jekyll hace siempre las mismas etapas, en el mismo orden. La documentación oficial las nombra así: preparar los complementos, **leer** los archivos, correr los **generadores**, **renderizar** (con tres pasos propios) y **escribir**. Para tu primer sitio, es más útil verlas como cinco:

1. **Leer** (*read*): Jekyll lee `_config.yml`, recorre la carpeta y separa cada archivo en front matter y contenido. Decide, por la regla de la sección anterior, qué se procesa y qué se copia. Aquí cargan también `_data/` y se arma la lista de páginas.
2. **Liquid**: en cada archivo procesado, Jekyll evalúa el Liquid del **contenido** (`{{ }}` y `{% %}`). Es una sola pasada: el resultado no se vuelve a evaluar, y el Liquid de la ficha YAML queda sin tocar.
3. **Convertir** (*convert*): según la **extensión**, el contenido pasa por un convertidor. Un `.md` pasa por **kramdown** (el convertidor de Markdown de Jekyll) y se vuelve HTML; un `.scss`, por Sass, y queda CSS. Un `.html` no se convierte. Esa es la razón de que `index.md` y `proyectos.html` den el mismo tipo de resultado por caminos distintos. Y Markdown dentro de un `.html` queda sin convertir: lo decide la extensión.
4. **Layout**: el contenido ya convertido se mete en su layout, en el lugar de `{{ content }}`; si el layout tiene un `layout:` propio, se mete en el siguiente, como muñecas rusas (capítulo 5). El layout también pasa por Liquid: ahí se llenan `{{ page.title }}` y `{{ site.title }}`.
5. **Escribir** (*write*): Jekyll escribe el resultado en `_site/`, copia los archivos estáticos y borra lo sobrante.

Un detalle de kramdown se ve en el resultado: en `index.md`, las etiquetas `<source ...>` de las imágenes están escritas con `>` y, en `_site/index.html`, salen cerradas con ` />`. Es el convertidor, que reescribe el HTML que le pasaste en un `.md`. En `proyectos.html`, que es `.html`, no pasa.

*Diagrama: **Las etapas de la construcción, con `index.md` como ejemplo.** Una línea de cinco cajas de izquierda a derecha, cada una con su producto debajo. 1. Leer: «`index.md` se parte en ficha (`layout: base`, `title: …`) y contenido». 2. Liquid: «se evalúan las `{{ }}` y `{% %}` del contenido (aquí no hay)». 3. Convertir: «kramdown pasa de Markdown a HTML; el HTML que ya había se conserva». 4. Layout: «el resultado entra en `base.html` donde dice `{{ content }}`, y se llenan `page.title` y `site.title`». 5. Escribir: «`_site/index.html`». Debajo, un segundo carril para el archivo estático: `estilos.css` salta de «Leer» directamente a «Escribir».* ([ver el diagrama](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-diagrama-6))

> **Laboratorio interactivo: El recorrido de un archivo: elige uno del proyecto y mira por qué etapas pasa**
>
> Elige un archivo del sitio de Rocío (una página, el CSS, una imagen, `README.md`, `_config.yml`…) y avanza por las cinco etapas. En cada una ves qué le hace Jekyll, en qué estado queda y por qué. Prueba las dos casillas: quitar el front matter de una página, o quitar `README.md` de `exclude`, y mira dónde cambia el recorrido.
>
> Los archivos son los de `cap03_estructura/`. Las líneas y los tamaños son los medidos al construir ese sitio en esta máquina; el recorrido sigue el orden de la documentación de Jekyll.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html#03-lab-1

> **En la práctica.** Cuando un equipo hereda un sitio Jekyll que no escribió, lo primero que hace es abrir esta misma lista: `_config.yml` (qué opciones tiene), `_layouts/` (cuántas plantillas hay y cuál es la base), `_includes/` y `_data/` (qué se reutiliza y de dónde salen los datos). Con esos cuatro lugares se entiende el sitio en minutos, y se sabe dónde tocar: el texto en la página, el aspecto en la plantilla, la lista en el dato. Es también lo primero que le muestras a un asistente de IA para que no desordene el sitio (la cuarta parte del curso).

## Lo que te llevas

**Fuente y resultado separados: se edita la fuente y se regenera.** Un sitio Jekyll tiene un `_config.yml` cuyas claves son variables (`site.title`), carpetas con guion bajo que Jekyll lee y no copia (`_layouts`, `_includes`, `_data`, `_posts`, `_sass`) y páginas con una ficha YAML, el front matter, que dice qué layout usar y trae sus propios datos (`page.title`). Jekyll procesa lo que tiene front matter, copia tal cual lo que no lo tiene, e ignora lo que empieza con guion bajo, punto o está en `exclude`. El resultado vive en `_site/`, que cada construcción reescribe: nunca se edita a mano y no va en Git. El orden es siempre el mismo: leer, evaluar Liquid, convertir Markdown, meter en el layout y escribir.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre `{{ site.title }}` y `{{ page.title }}`?**
  Respuesta: `site.title` sale de `_config.yml` y es igual en todo el sitio. `page.title` sale del front matter de cada página y cambia de una a otra.
- **¿Qué pasa con un archivo `.txt` que tiene `{{ site.title }}` y no tiene front matter?**
  Respuesta: Jekyll lo copia tal cual a `_site`, con las llaves, porque sin front matter no lo procesa.
- **Cambias el `title` del `_config.yml` con el servidor encendido y la página sigue igual. ¿Por qué y qué haces?**
  Respuesta: Porque `_config.yml` solo se lee al arrancar; detienes el servidor y lo vuelves a arrancar.
- **¿Por qué no conviene arreglar un error directamente en `_site/index.html`?**
  Respuesta: Porque la siguiente construcción reescribe `_site` y borra el arreglo, y porque el texto verdadero vive en la fuente (`index.md`): el error volvería a aparecer.
- **¿En qué se diferencia un layout de un include?**
  Respuesta: Un layout es la plantilla de una página completa, el molde grande donde se pega `{{ content }}`; un include es una pieza pequeña (un menú, una tarjeta) que se inserta dentro de otra plantilla.
- **¿En qué orden hace Jekyll sus etapas con un archivo `.md` que tiene front matter?**
  Respuesta: Lee y separa la ficha; evalúa el Liquid del contenido; convierte el Markdown a HTML; lo mete en su layout; y escribe el resultado en `_site`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es YAML y qué diferencia hay entre YAML y JSON? ¿Por qué Jekyll acepta los dos en `_data`?
   Pista: busca «YAML vs JSON».
2. ¿Qué es Sass y qué ventajas tiene sobre escribir CSS directamente?
   Pista: busca «sass-lang.com guide».
3. ¿Qué es kramdown y en qué se diferencia de otros convertidores de Markdown, como CommonMark?
   Pista: busca «kramdown vs commonmark».
4. ¿Qué es la carpeta `.jekyll-cache` y para qué la usa Jekyll?
   Pista: busca «jekyll .jekyll-cache».
5. ¿Qué otros estilos de `permalink` trae Jekyll (`date`, `pretty`, `ordinal`) y en qué se diferencian?
   Pista: busca «jekyll permalinks built-in styles».

## Para saber más

### Para saber más

- [Estructura de directorios](https://jekyllrb.com/docs/structure/) · qué es cada carpeta y archivo, en la documentación de Jekyll, en inglés
- [Front matter](https://jekyllrb.com/docs/front-matter/) · la ficha de cada página y las variables especiales, en inglés
- [Proceso de renderizado](https://jekyllrb.com/docs/rendering-process/) · las etapas de la construcción: Liquid, convertidores y layouts, en inglés
- [Configuración](https://jekyllrb.com/docs/configuration/) · todas las opciones de _config.yml, en inglés
- [Archivos estáticos](https://jekyllrb.com/docs/static-files/) · cómo trata Jekyll lo que no procesa, en inglés
- [Repositorio de aaramirez.github.io](https://github.com/aaramirez/aaramirez.github.io) · el sitio real del caso, público en GitHub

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

---

# Layouts e includes: no repetir HTML

*En el capítulo 3 el menú, el encabezado y el pie de tu sitio vivían en un solo archivo, la plantilla base. Eso resuelve el primer problema, pero todavía hay cosas que se repiten: el marco de un artículo no es el de una página suelta, y la tarjeta de un proyecto se escribiría una vez por proyecto. Este capítulo parte la plantilla en capas que se envuelven (los layouts) y en piezas pequeñas que se reúsan con parámetros (los includes), y termina con una regla para decidir cuál usar en cada caso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/05-layouts-e-includes.html.

Hasta aquí, el sitio de Rocío tiene una sola plantilla, `base.html`, con todo el HTML adentro. Sirve para tres páginas. Pero Rocío va a escribir artículos, y un artículo necesita un título, una fecha y unas etiquetas que una página de contacto no tiene. Si pones todo eso en `base.html`, la plantilla se llena de condiciones. Si copias `base.html` a un segundo archivo, vuelves al problema de la copia.

Jekyll da dos herramientas para esto, y se parecen más de lo que parece:

- el **layout** (*layout*, plantilla de página) es un marco que **envuelve** el contenido de una página, y puede estar envuelto por otro marco;
- el **include** (*include*, pieza incluida) es un trozo de HTML que **se pega** en el lugar donde lo llamas, con valores que le pasas.

> **Imagínalo así.** Piensa en un regalo. La caja grande es el layout base: lleva el logo de la tienda y el papel de seda. Dentro va una caja mediana, el layout de artículo, con una tarjeta de felicitación. Dentro va el regalo, el contenido de tu página. Los includes son las piezas sueltas que usas para armar cada caja: el moño, el sello, la etiqueta con el nombre. El moño es el mismo en todas las cajas, pero cambias el nombre de la etiqueta en cada una.

La carpeta de este capítulo es `cap05_layouts_e_includes/`, del proyecto `portafolio` que bajas de `https://aaramirez.github.io/jekyll/portafolio.zip`. Respecto de `cap04_liquid/`, agrega los layouts `pagina` y `articulo` y los includes `cabecera`, `pie` y `tarjeta-proyecto`. Las instrucciones para correr cada carpeta están en el [capítulo 2](https://aaramirez.github.io/jekyll/02-instalar-y-primer-sitio.html), y el lenguaje de las llaves, `{{ }}` y `{% %}`, en el [capítulo 4](https://aaramirez.github.io/jekyll/04-liquid.html): aquí solo lo usamos.

## El layout base: `head`, encabezado, `{{ content }}` y pie

Abre `_layouts/base.html`. Es el documento HTML completo, con un hueco:

```
<!doctype html>
<html lang="{{ site.lang }}">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{{ page.title | default: site.title }}</title>
  <meta name="description" content="{{ page.description | default: site.description }}">
  <link rel="icon" href="{{ '/assets/img/favicon.svg' | relative_url }}" type="image/svg+xml">
  <link rel="stylesheet" href="{{ '/assets/css/estilos.css' | relative_url }}">
</head>
<body>
  <a class="saltar" href="#contenido">Saltar al contenido</a>

  {% include cabecera.html %}

  <main id="contenido">
    {{ content }}
  </main>

  {% include pie.html %}
</body>
</html>
```

Hay tres cosas. Lo que se repite en todas las páginas (`head`, enlace para saltar al contenido, `main`) está escrito una sola vez. Lo que cambia según la página sale de variables, como `page.title`. Y el hueco es `{{ content }}`: Jekyll lo reemplaza por **el contenido de la página que está usando el layout**, ya convertido a HTML.

Una página elige su layout en el **front matter** (*front matter*, la ficha YAML entre las líneas `---` al principio del archivo; la viste en el [capítulo 3](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html)):

```
---
layout: base
title: Contacto · Rocío Andrade
---
```

Al construir, Jekyll toma el cuerpo de la página (lo que va debajo de la ficha), lo convierte a HTML, abre `_layouts/base.html` (el nombre del archivo sin la extensión) y escribe ese HTML donde dice `{{ content }}`. Las variables del front matter de la página quedan disponibles como `page.…` dentro del layout: por eso `{{ page.title }}` muestra «Contacto · Rocío Andrade».

La convención de la documentación de Jekyll es llamar `default.html` al layout base. En este curso lo llamamos `base.html`, que dice mejor lo que es. El nombre da igual: lo que importa es que el archivo y el `layout:` coincidan.

Dos detalles que ahorran tiempo:

- **Un layout que no existe** hace que la página se escriba sin marco, solo el contenido, y Jekyll avisa en la terminal con `Build Warning: Layout 'noexiste' requested in malo.md does not exist.` (lo comprobé en esta máquina). Si tu página sale «pelada», lee la terminal y revisa el nombre del `layout:`.
- **`layout: none`** en una página le dice a Jekyll que no use ninguno. Sirve para archivos que no son HTML, como un `feed.xml`.

*Diagrama: **Lo que hay dentro de `base.html`.** A la izquierda, el archivo `_layouts/base.html` con sus partes en orden: `head` con título, descripción, icono y hoja de estilos; enlace «Saltar al contenido»; el include `cabecera.html`; `main` con `{{ content }}`; el include `pie.html`. Flechas punteadas llevan los dos includes a sus archivos en `_includes/`, y una flecha lleva `{{ content }}` al cuerpo de la página, a la derecha. Debajo, una nota: lo que sale de variables (`page.title`, `page.description`, `site.lang`) lo lee el layout de la página y del `_config.yml`.* ([ver el diagrama](https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-diagrama-1))

## Layouts que heredan de otro: página, artículo y proyecto

El layout base envuelve todo, pero no sabe qué es lo que envuelve. Una página como «Proyectos» puede ir con su `<h1>` dentro de un `<article>`; un artículo del blog necesita además la fecha y las etiquetas. Cada una de esas diferencias es un layout pequeño que **hereda** (*inherit*, toma el marco de otro y le agrega solo lo suyo) del base: en su propio front matter dice `layout: base`. A esa relación se le llama **herencia** (*inheritance*).

Mira `_layouts/pagina.html`, completo:

```
---
layout: base
---
<article class="pagina">
  {{ content }}
</article>
```

Son tres líneas de HTML. No repite `head`, ni menú, ni pie: todo eso lo pone `base`. Y `_layouts/articulo.html` agrega lo suyo:

```
---
layout: base
---
<article class="articulo">
  <header>
    <h1>{{ page.title }}</h1>
    <p class="fechas"><time datetime="{{ page.date | date_to_xmlschema }}">{{ page.date | date: "%d/%m/%Y" }}</time>
      {%- for categoria in page.categories %} · {{ categoria }}{% endfor %}</p>
  </header>

  {{ content }}

  {%- if page.tags.size > 0 %}
  <footer>
    <ul class="etiquetas">
      {%- for etiqueta in page.tags %}
      <li>{{ etiqueta }}</li>
      {%- endfor %}
    </ul>
  </footer>
  {%- endif %}
</article>
```

(Aún no hay artículos en esta carpeta: llegan en el [capítulo 6](https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html), y este layout ya está listo para recibirlos.)

Así, una página que dice `layout: pagina` pasa por **dos** layouts. La cadena es un pequeño flujo, y se lee de adentro hacia afuera (el esquema de más abajo, «Muñecas rusas», la dibuja con estos mismos tres pasos):

1. Jekyll convierte el cuerpo de `index.md` a HTML. Eso es su `content`.
2. Lo escribe dentro de `pagina.html`, en `{{ content }}`. Ahora el resultado es `<article class="pagina">…</article>`.
3. Como `pagina.html` dice `layout: base`, ese resultado pasa a ser el `content` de `base.html`, y se escribe dentro de `<main>`.

Se pueden apilar tantos como haga falta, pero conviene no pasar de tres. Mira lo que pasa en el laboratorio.

> **Laboratorio interactivo: Muñecas rusas: cambia el layout de una página y mira cómo se envuelven las capas**
>
> Elige una página del sitio y cambia su `layout:` en el front matter. Las cajas de la izquierda muestran las capas que la envuelven, y a la derecha ves el HTML que sale, con cada línea pintada del color de la capa que la puso. Prueba también quitar el `layout: base` del layout `articulo` y escribir un nombre que no existe.
>
> Simulado: el laboratorio arma la cadena de layouts como lo hace Jekyll, con una versión abreviada de cada archivo del proyecto (`cap05_layouts_e_includes/`). El HTML real es más largo.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-lab-1

Hay otro detalle útil: un layout tiene sus propias variables. Si escribes en el front matter de `articulo.html` una línea como `clase: articulo`, dentro de ese layout la lees como `{{ layout.clase }}`, no como `page.clase`. `page` siempre es la página que se está construyendo, la de más afuera.

*Diagrama: **Muñecas rusas, o el flujo de la cadena de layouts.** Tres rectángulos encajados. El más grande es `base.html` (rotulado «head, cabecera, main, pie»). Dentro, `pagina.html` (rotulado `<article class="pagina">`). Dentro, el contenido de `index.md` en gris. Debajo, una segunda muñeca: `base.html` envuelve a `articulo.html` (con título, fecha y etiquetas) que envuelve al texto de un artículo. A la derecha, una flecha con la lista numerada de los tres pasos de la cadena (el contenido se convierte a HTML, entra en `pagina.html`, ese resultado entra en `base.html`) y el texto «el `content` de cada capa es el resultado de la capa de adentro».* ([ver el diagrama](https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-diagrama-2))

¿Y el layout «proyecto» que anuncia el temario? En el sitio de Rocío no hace falta: cada proyecto es una entrada de un archivo de datos y se pinta con una tarjeta (un include), no con una página propia. El tercer layout del sitio, `taller`, llega en el [capítulo 7](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html), cuando haya talleres con su propia página. Si un día cada proyecto tuviera una página con su historia, ahí sí sería un layout `proyecto`, hijo de `base`, igual que `articulo`.

*Diagrama: **Quién hereda de quién.** Árbol de tres niveles. Abajo, las páginas: `index.md`, `proyectos.html` y `contacto.md` (con `layout: pagina`), y el artículo «Cómo ilustré Cuentos del río» (con `layout: articulo`). En el medio, los layouts `pagina` y `articulo`. Arriba, `base`. Cada flecha dice «layout:». Un recuadro punteado, «taller (capítulo 7)», cuelga también de `base`.* ([ver el diagrama](https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-diagrama-3))

### Práctica (en la terminal): Cambia una pieza y mira cuántas páginas cambian

Vas a copiar la carpeta del capítulo, cambiar un layout y un include, y ver que cada cambio llega a todas las páginas que lo usan. Necesitas Ruby, Bundler y el proyecto `portafolio` del capítulo 2.

```
# Windows (PowerShell)
Copy-Item -Recurse cap05_layouts_e_includes mi-portafolio
cd mi-portafolio

# macOS y Linux
cp -r cap05_layouts_e_includes mi-portafolio
cd mi-portafolio
```

```
bundle install
bundle exec jekyll serve
```

1. Abre `http://localhost:4000/` y `http://localhost:4000/proyectos.html`. Deja el servidor corriendo.
2. Abre `_layouts/base.html` en tu editor y, justo antes de `{% include pie.html %}`, agrega la línea `<p class="aviso">Hecho en Medellín.</p>`. Guarda, espera un segundo y recarga las tres páginas (`/`, `/proyectos.html` y `/contacto.html`).
3. Ahora abre `_includes/pie.html` y cambia «Sitio hecho con Jekyll» por «Hecho con Jekyll y paciencia». Guarda y recarga.
4. Detén el servidor con `Ctrl+C`.

**Qué observar:** el aviso aparece en las tres páginas, aunque editaste un solo archivo, y el pie también. Fíjate que no tocaste `index.md`, `proyectos.html` ni `contacto.md`: ninguna de las tres sabe que existe un pie. Si la edición no aparece, mira la terminal: Jekyll reconstruye solo cuando guardas, y un error de Liquid sale ahí, no en el navegador.

## Includes: el menú, la tarjeta y el pie como piezas sueltas

Un layout envuelve. Un **include** se pega. Es un archivo dentro de `_includes/` que llamas desde cualquier plantilla (o desde una página) con una etiqueta:

```
{% include cabecera.html %}
```

Jekyll busca `cabecera.html` en `_includes/`, lee su contenido, lo procesa como cualquier plantilla (con Liquid adentro) y lo escribe en el lugar de la etiqueta. Las tres piezas de este capítulo:

| Archivo | Qué es | Quién lo llama |
|---|---|---|
| `_includes/cabecera.html` | El nombre del sitio y el menú, con `aria-current` (*aria-current*, marca de accesibilidad que dice «aquí estás») en la página actual | `base.html` |
| `_includes/pie.html` | El año y el aviso del pie | `base.html` |
| `_includes/tarjeta-proyecto.html` | La tarjeta de un proyecto | `proyectos.html` |

Mira `cabecera.html`: es el menú del capítulo 4 sacado de `base.html` a su propio archivo. Hoy sigue escrito a mano, tres `<li>`, y en el [capítulo 7](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html) lo reemplazará una lista que sale de un archivo de datos. Pero la razón de sacarlo ya se ve: `base.html` quedó corto y se lee de un vistazo, y el menú tiene su propio lugar. Si mañana el menú crece, no abres el archivo del `head`.

Hay una diferencia con los layouts que explica casi todo. Un layout es **uno por página** (con herencia, una cadena); un include se puede usar **cuantas veces quieras** en una misma página, y también dentro de otro include. Por eso la tarjeta es un include: en `proyectos.html` se usa tres veces.

Una advertencia sobre la **ruta**: el nombre que escribes en `{% include %}` es relativo a `_includes/`, sin barra inicial. `{% include componentes/tarjeta.html %}` busca `_includes/componentes/tarjeta.html`. Para incluir un archivo que está junto a la página, no en `_includes/`, existe `include_relative`, que casi nunca necesitarás.

*Diagrama: **Las piezas de una página.** A la izquierda, `proyectos.html` (con `layout: pagina`). Arriba, la cadena de layouts `pagina` → `base`. `base` llama a `cabecera.html` y `pie.html`; `proyectos.html` llama tres veces a `tarjeta-proyecto.html`. A la derecha, la página resultante, una columna con cabecera, tres tarjetas y pie, con cada bloque del color de la pieza que lo puso: layouts en azul, includes en verde, contenido de la página en gris.* ([ver el diagrama](https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-diagrama-4))

## Includes con parámetros: una tarjeta para cualquier proyecto

Un include que siempre dice lo mismo, como el pie, es útil. Uno que **recibe valores** lo es mucho más. Mira cómo `proyectos.html` pide una tarjeta:

```
<ul class="proyectos">
  {%- assign ordenados = page.proyectos | sort: "anio" | reverse %}
  {%- for p in ordenados %}
    {% include tarjeta-proyecto.html proyecto=p %}
  {%- endfor %}
</ul>
```

Después del nombre del archivo viene `proyecto=p`: un **parámetro** (*parameter*), con un nombre (`proyecto`) y un valor (la variable `p`, un proyecto de la lista). Dentro del include, los parámetros viven bajo la palabra `include`: lo ves en `_includes/tarjeta-proyecto.html`.

```
{%- assign p = include.proyecto -%}
<li class="tarjeta">
  <article>
    <img src="{{ '/assets/img/' | append: p.imagen | relative_url }}" width="600" height="400" loading="lazy"
         alt="{{ p.alt }}">
    <div class="tarjeta-texto">
      {%- if p.estado == "en-curso" %}
      <p class="insignia">En curso</p>
      {%- endif %}
      <h2 id="{{ p.slug }}">{{ p.titulo }}</h2>
      <p class="fechas"><time datetime="{{ p.anio }}">{{ p.anio }}</time> · {{ p.tipo }}</p>
      <p>{{ p.resumen }}</p>
    </div>
  </article>
</li>
```

La primera línea copia `include.proyecto` a una variable más corta, `p`, para no escribir `include.proyecto.titulo` seis veces. Todo lo demás es HTML con huecos: título, año, tipo, resumen, imagen y su texto alternativo. La insignia «En curso» solo existe si el proyecto tiene `estado: en-curso`; con los tres proyectos de hoy no se ve, y en el [capítulo 16](https://aaramirez.github.io/jekyll/16-proyecto-final.html) aparecerá con «Aves del páramo».

*Diagrama: **Una llamada, una tarjeta.** De izquierda a derecha. Primero, la llamada `{% include tarjeta-proyecto.html proyecto=p %}` con la variable `p` apuntando a «Mercado de flores» (los seis campos escritos debajo). Segundo, el include `tarjeta-proyecto.html` con sus huecos `{{ p.titulo }}`, `{{ p.anio }}`, `{{ p.tipo }}` y `{{ p.resumen }}` rellenos con esas flechas. Tercero, la tarjeta resultante: imagen, título, «2025 · Cartel» y el resumen. Abajo, la misma llamada con otro proyecto produce otra tarjeta con la misma forma.* ([ver el diagrama](https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-diagrama-5))

Cuando pasas un parámetro, puede ser:

- **un texto**, entre comillas: `{% include nota.html texto="Hola" %}`;
- **una variable**, sin comillas: `proyecto=p`. Si lo que quieres pasar es un elemento de una lista, primero lo guardas en una variable: `{% assign primero = page.proyectos | first %}` y después `proyecto=primero`. Escribir `proyecto=page.proyectos[0]` directamente en la llamada da error en Jekyll 4.4.1 (`Invalid syntax for include tag`, lo comprobé);
- **un número**: `columnas=3`.

Y varios a la vez, separados por espacios: `{% include tarjeta-proyecto.html proyecto=p mostrar_resumen=false %}`. Dentro del include, `include.mostrar_resumen` valdría `false`.

El texto de un parámetro **no puede llevar llaves**. Si quieres pasar «Versión {{ site.title }}», primero lo guardas en una variable con `capture` y pasas la variable:

```
{% capture saludo %}Hola desde {{ site.title }}{% endcapture %}
{% include nota.html texto=saludo %}
```

Tres trampas comunes, con lo que ocurre de verdad:

- **Un parámetro que olvidas pasar no da error.** `include.proyecto` queda vacío, y la tarjeta sale con huecos: sin título, sin imagen. Jekyll no avisa. Por eso conviene un valor por defecto cuando el parámetro es opcional: `{{ include.titulo | default: "Sin título" }}`.
- **Un `assign` dentro del include sigue vivo fuera de él.** En esta carpeta, probé una página que llamaba al include y después mostraba `{{ p.titulo }}`: antes de la llamada salía vacío y, después, mostraba el título del proyecto. Las variables que creas en un include no desaparecen al terminar. Elige nombres claros y no reuses uno que te importe.
- **Jekyll no tiene `{% render %}`.** Esa etiqueta existe en el Liquid de Shopify, y en tutoriales de otros sistemas la verás. En Jekyll se usa `{% include %}`.

> **Laboratorio interactivo: La tarjeta con parámetros: pasa otros datos al include y mira la tarjeta cambiar**
>
> Escribe los valores de un proyecto (título, año, tipo, estado y resumen) y mira cómo el mismo include `tarjeta-proyecto.html` produce una tarjeta distinta. Debajo ves la llamada que lo pidió y el HTML que salió. Prueba dejar un campo vacío o marcar el estado «en curso».
>
> Simulado: JavaScript hace lo que hace el include `tarjeta-proyecto.html` del proyecto. Las imágenes son bloques de color con su nombre de archivo.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-lab-2

### Práctica (en la terminal): Cuenta cuántas veces se usa cada pieza

Jekyll puede decirte qué archivos de plantilla usó al construir y cuántas veces. Es la forma más rápida de ver la diferencia entre un layout y un include.

```
bundle exec jekyll build --profile
```

1. Corre el comando dentro de `mi-portafolio` (o de `cap05_layouts_e_includes`). Al final aparece la tabla «Site Render Stats».
2. Busca las filas `_layouts/base.html`, `_layouts/pagina.html`, `_includes/cabecera.html`, `_includes/pie.html` y `_includes/tarjeta-proyecto.html`, y mira la columna `Count`.
3. Agrega un cuarto proyecto a la lista del front matter de `proyectos.html` (copia uno de los tres y cambia su título y su `slug`). Vuelve a correr el comando.

**Qué observar:** en la medición de esta máquina (Jekyll 4.4.1), `base.html`, `cabecera.html` y `pie.html` se usaron 3 veces cada uno, una por página (inicio, proyectos y contacto), y `tarjeta-proyecto.html` se usó 3 veces porque `proyectos.html` la llama una vez por proyecto. Con el cuarto proyecto, la tarjeta sube a 4 y los demás siguen en 3: un include se cuenta por llamada; un layout, por página. Los tiempos cambian en cada máquina y en cada corrida.

## Cuándo un include y cuándo un layout

Los dos evitan repetir, y a veces cuesta elegir. Estas preguntas sirven casi siempre:

| Pregunta | Si la respuesta es sí… |
|---|---|
| ¿Envuelve **toda** la página (o todo el cuerpo de un tipo de página)? | Layout |
| ¿Hay un solo hueco, el contenido, y lo demás es marco? | Layout |
| ¿Aparece **varias veces** en la misma página, o en páginas de layouts distintos? | Include |
| ¿Necesita recibir datos distintos en cada uso? | Include con parámetros |
| ¿Es una pieza pequeña con nombre propio (el menú, el pie, una tarjeta, un aviso)? | Include |

Reglas de dedo para que el sitio siga siendo fácil de leer:

- **Pocos layouts.** Tres o cuatro bastan para casi cualquier sitio personal: `base`, `pagina`, `articulo`. Cada layout nuevo es otro lugar donde buscar.
- **Includes pequeños, con una sola tarea.** Una pieza que pinta una tarjeta; otra que pinta el menú. Si un include tiene más de unas treinta líneas, probablemente son dos includes.
- **Un nombre que diga qué es**, en minúsculas y con guiones: `tarjeta-proyecto.html`, no `inc2.html`.
- **No exageres.** Jekyll lee y procesa cada include cada vez que lo llamas: la documentación avisa que usar demasiados alarga la construcción. Para un sitio personal no se nota; no conviertas cada etiqueta `<img>` en un include.

*Diagrama: **¿Layout o include?** Un árbol de decisión con cuatro preguntas. «¿Envuelve toda la página?» sí lleva a «layout» (ejemplo: `articulo`); no lleva a «¿se repite o recibe datos distintos?», cuyo sí lleva a «include con parámetros» (ejemplo: `tarjeta-proyecto`) y cuyo no lleva a «¿es una pieza con nombre propio?», cuyo sí lleva a «include simple» (ejemplo: `pie`) y cuyo no lleva a «déjalo en la página».* ([ver el diagrama](https://aaramirez.github.io/jekyll/05-layouts-e-includes.html#05-diagrama-6))

> **En la práctica.** Minima, el tema con que nace todo sitio de Jekyll, usa exactamente esta estructura. Su carpeta `_layouts/` tiene cuatro archivos: `default.html` (el base, con `head`, encabezado, `{{ content }}` y pie) y `home.html`, `page.html` y `post.html`, que dicen `layout: default` en su front matter y agregan solo lo suyo. Su carpeta `_includes/` tiene piezas como `head.html`, `header.html` y `footer.html`, que `default.html` llama una vez cada una. Lo puedes comprobar abriendo la carpeta del tema con `bundle info --path minima`, dentro de `cap02_primer_sitio/`, que es la carpeta que usa `minima`, como se explica en el capítulo 8. Un sitio de documentación con cien páginas se arma igual que el de Rocío: tres capas de layouts y una docena de includes.

## Lo que te llevas

**Componentes pequeños con parámetros, ensamblados por layouts.** Un layout es un marco que envuelve el contenido de una página, el hueco es `{{ content }}`, y puede heredar de otro con `layout:` en su propio front matter: `pagina` y `articulo` heredan de `base`. Un include es una pieza que se pega con `{% include archivo.html %}`, se puede usar muchas veces y recibe parámetros (`proyecto=p`) que dentro se leen como `include.proyecto`. Un parámetro olvidado no da error, solo sale vacío, y un `assign` dentro del include no se borra al salir. Para decidir: marco de toda la página, layout; pieza que se repite o recibe datos, include. Cambia una vez, en el layout o en el include, y cambian todas las páginas. En el capítulo siguiente, el contenido que va dentro de esos marcos: Markdown, artículos y direcciones limpias.

## Pruébate

### Pruébate

- **¿Qué pasa con el contenido de `index.md` si su front matter dice `layout: pagina`, y `pagina.html` dice `layout: base`?**
  Respuesta: Jekyll lo convierte a HTML y lo escribe en el `{{ content }}` de `pagina.html`; ese resultado se escribe en el `{{ content }}` de `base.html`. Se leen de adentro hacia afuera.
- **¿Cómo lees dentro de un include un parámetro que pasaste como `proyecto=p`?**
  Respuesta: Como `include.proyecto`, con la palabra `include` delante. Muchos include lo copian a una variable corta con `assign`.
- **Una página sale sin cabecera, sin pie y sin estilos. ¿Cuál es la primera sospecha?**
  Respuesta: Que el nombre del `layout:` no coincide con ningún archivo de `_layouts/`, o que la página no lo declara. Jekyll escribe solo el contenido y, si el nombre no existe, deja un `Build Warning` en la terminal.
- **Quieres un recuadro de aviso que usarás cuatro veces en un artículo, con un texto distinto cada vez. ¿Layout o include?**
  Respuesta: Include con parámetros (`texto=…`): se repite en la misma página y recibe datos distintos.
- **¿Por qué `{% include tarjeta-proyecto.html proyecto=p %}` aparece tres veces en el perfil de `--profile` y `base.html` también tres, si son cosas distintas?**
  Respuesta: Porque un include se cuenta cada vez que se llama (tres proyectos en una página) y un layout, cada vez que se usa para una página (tres páginas). Coinciden por casualidad.
- **¿Se puede pasar `texto="Hola {{ site.title }}"` a un include?**
  Respuesta: No: el texto de un parámetro no puede llevar llaves. Se guarda antes en una variable con `capture` y se pasa la variable, sin comillas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace el complemento `jekyll-include-cache` con su etiqueta `{% include_cached %}` y cuándo no conviene usarla?
   Pista: busca «jekyll-include-cache» en GitHub.
2. ¿Qué es el **ámbito** de una variable (en inglés, *scope*) y por qué el `{% render %}` de Shopify no deja ver afuera lo que se crea adentro, al contrario de `{% include %}`?
   Pista: busca «liquid render variable scope» y «shopify liquid include deprecated».
3. ¿Qué es la herencia de plantillas en otros sistemas (por ejemplo, `extends` y `block` en Jinja2 o en Django) y en qué se parece a `layout:` dentro de un layout?
   Pista: busca «Jinja2 template inheritance».
4. ¿Qué es una **pieza de interfaz reutilizable** en el desarrollo de aplicaciones (en inglés, *component*) y por qué es un nombre común para algo parecido a un include?
   Pista: busca «componente web» o «UI component».
5. ¿Qué significa `date_to_xmlschema` y por qué el atributo `datetime` de la etiqueta `time` pide ese formato?
   Pista: busca «ISO 8601» y «datetime attribute».

## Para saber más

### Para saber más

- [Layouts](https://jekyllrb.com/docs/layouts/) · la guía oficial de layouts y herencia de Jekyll, en inglés
- [Includes](https://jekyllrb.com/docs/includes/) · la etiqueta include, los parámetros y include_relative, en inglés
- [Minima](https://github.com/jekyll/minima) · el código del tema por defecto de Jekyll, un ejemplo real de layouts e includes
- [Estructura de directorios](https://jekyllrb.com/docs/structure/) · qué es cada carpeta con guion bajo

---

# Contenido: páginas, artículos y Markdown

*Los layouts ya envuelven el contenido; ahora hay que escribirlo. Este capítulo enseña a redactar páginas y artículos en Markdown, sin una sola etiqueta de presentación, y a dejar que Jekyll ponga la fecha, la dirección y la lista. Verás el nombre de archivo con fecha de un artículo, cómo se arma su dirección (y qué enlaces se rompen si la cambias), los borradores, las categorías y las etiquetas, los extractos, la paginación del blog y cómo poner imágenes dentro de un texto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html.

Rocío quiere un blog donde contar cómo hace cada proyecto. Con HTML a mano, cada artículo sería un archivo con todo el marco repetido y una lista de artículos que habría que actualizar a mano. Con lo que ya sabes, un artículo es un archivo corto: una ficha con el título, un texto y nada más. El menú, la fecha, las etiquetas y la lista los pone Jekyll.

> **Imagínalo así.** Piensa en un cuaderno de apuntes con un archivador. Tú solo escribes el texto de cada nota a mano, con la fecha en la esquina, y la guardas en el cajón. La secretaria (Jekyll) las pasa en limpio con el membrete de la casa, las ordena de la más nueva a la más vieja, arma el índice y pone el número de página. Tú no vuelves a pensar en el membrete.

La carpeta de este capítulo es `cap06_contenido/`. Respecto de `cap05_layouts_e_includes/`, agrega `_posts/` con tres artículos, `_drafts/` con un borrador, `blog/index.html` con la lista paginada, direcciones limpias (`/proyectos/`, `/contacto/`) y la gema (*gem*, paquete de Ruby) `jekyll-paginate`. También cambia `_includes/cabecera.html`: sus enlaces usan las rutas limpias y aparece un enlace nuevo, «Blog», que se marca como página actual con `page.url contains '/blog/'` (así queda marcado también en cada artículo).

## Markdown con kramdown: lo básico y sus extensiones

**Markdown** (*Markdown*, lenguaje de marcado ligero) es una forma de escribir texto con estructura usando signos que se leen bien aun sin convertir: `#` para un título, `*` para énfasis, `-` para una lista. Jekyll lo convierte a HTML con **kramdown** (*kramdown*, el conversor de Markdown de Jekyll, escrito en Ruby), y por defecto lo hace en modo **GFM** (*GitHub Flavored Markdown*, la variante que usa GitHub). Lo comprobé en el código de Jekyll 4.4.1: `input: GFM` es su valor por defecto.

Lo básico, con lo que sale en HTML:

| Escribes | Sale |
|---|---|
| `# Mi título` | `<h1 id="mi-título">Mi título</h1>` |
| `## Una sección` | `<h2 id="una-sección">Una sección</h2>` |
| `*énfasis*` y `**negrita**` | `<em>énfasis</em>` y `<strong>negrita</strong>` |
| una palabra entre acentos graves | `<code>palabra</code>` |
| `[texto](https://jekyllrb.com)` | `<a href="https://jekyllrb.com">texto</a>` |
| `![descripción](/ruta/imagen.webp)` | `<img src="/ruta/imagen.webp" alt="descripción" />` |
| `- uno` (una línea por elemento) | `<ul><li>uno</li>…</ul>` |
| `1. primero` | `<ol><li>primero</li>…</ol>` |
| `> una cita` | `<blockquote><p>una cita</p></blockquote>` |

Una **línea en blanco** separa los párrafos. Para que dos líneas queden juntas en el mismo párrafo, basta saltar de línea una sola vez: kramdown las une (`hard_wrap` está en `false`).

Cada título recibe un `id` automático, que sirve para enlazar a una sección: `## Cómo ilustré el río` queda como `<h2 id="cómo-ilustré-el-río">`. Con GFM, las tildes se conservan; la regla de los `id` es la de GitHub, y por eso en el sitio puedes enlazar a `#cómo-ilustré-el-río`.

Kramdown también convierte las comillas rectas en tipográficas y los guiones dobles en rayas: `"hola"` sale como “hola”, `--` como una raya corta (–) y `...` como un solo signo de puntos suspensivos (…). Es lo que se llama **comillas inteligentes** (*smart quotes*).

Además de lo básico, kramdown trae extensiones que usarás de vez en cuando. Esto es lo que comprobé en esta máquina al convertir un texto de prueba:

| Extensión | Escribes | Sale |
|---|---|---|
| Tabla | una fila de títulos, una fila de guiones y las filas de datos, separadas por barras verticales | `<table>` con `<thead>` y `<tbody>` |
| Código con color | tres acentos graves y `ruby` | `<div class="language-ruby highlighter-rouge">…` |
| Tachado | `~~tachado~~` | `<del>tachado</del>` |
| Clase o `id` | `{: .destacado #mi-id}` en la línea de abajo | el párrafo recibe `class="destacado" id="mi-id"` |
| Nota al pie | `texto[^1]` y `[^1]: la nota` | un número que enlaza a la nota |
| Lista de definiciones | `Término` y debajo `: definición` | `<dl><dt>…</dt><dd>…</dd></dl>` |
| Markdown dentro de HTML | `<div markdown="1">` | el contenido del `div` se convierte |

Dos cosas que **no** hace, y que sorprenden:

- **No vuelve enlace una dirección suelta.** `https://example.com` queda como texto; hay que escribir `<https://example.com>` o `[texto](https://example.com)`.
- **No procesa Markdown dentro de un bloque HTML**, salvo que le agregues `markdown="1"`. Si escribes `<div class="aviso">**hola**</div>`, los asteriscos salen tal cual.

> **Laboratorio interactivo: Editor de Markdown con la vista de kramdown al lado**
>
> Escribe Markdown a la izquierda y mira, a la derecha, la vista y el HTML que sale. Hay textos de ejemplo con lo básico, las extensiones y lo que kramdown no hace. Recuerda que es un **subconjunto** escrito para este curso, no kramdown: lo que no esté en las tablas de arriba puede salir distinto.
>
> Un **subconjunto** de kramdown escrito en JavaScript para este curso: cubre los títulos con `id`, párrafos, énfasis, listas, citas, tablas, código, imágenes, enlaces, notas al pie, listas de definiciones, `{: .clase}`, `markdown="1"` y las comillas inteligentes. Lo que no esté aquí puede salir distinto en Jekyll. La vista corre en un marco sin scripts.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-lab-2

Una regla de estilo que sostiene todo el capítulo: **el Markdown no lleva presentación.** Un artículo con `<font color="red">` o `<div style="margin:20px">` adentro ata el contenido a un diseño. Si necesitas una clase, usa `{: .destacado}` y define la clase en tu hoja de estilos (capítulo 8). Si cambias el diseño, el contenido sigue igual.

*Diagrama: **Del texto al HTML.** De izquierda a derecha, cuatro pasos para un artículo. Uno: el archivo `.md` con su ficha (front matter) y su texto. Dos: Jekyll lee la ficha y deja el texto en `content`. Tres: Liquid resuelve las llaves del texto, por ejemplo `{{ "/assets/img/x.webp" | relative_url }}`. Cuatro: kramdown convierte el Markdown a HTML. Después el layout `articulo` envuelve ese HTML y el layout `base` hace lo mismo. Debajo de cada paso, un ejemplo de cómo se ve el texto en ese momento. Una nota marca el orden: Liquid va antes que Markdown.* ([ver el diagrama](https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-diagrama-1))

Una consecuencia de ese orden, que ya viste en el [capítulo 3](https://aaramirez.github.io/jekyll/03-estructura-de-un-sitio.html): primero se procesa Liquid y después Markdown. Por eso puedes escribir `{{ site.title }}` o `{% include nota.html %}` en medio de un artículo y funciona; y por eso el Liquid de un texto de este capítulo que quieras **mostrar** (no ejecutar) va dentro de un bloque de código, no en un párrafo.

### Práctica (en la terminal): Convierte un texto y mira el HTML que sale

Vas a escribir un artículo corto y ver, en la carpeta `_site`, el HTML en que lo convirtió Jekyll. Necesitas el proyecto `portafolio` del capítulo 2 y la carpeta `cap06_contenido/`.

```
# Windows (PowerShell)
Copy-Item -Recurse cap06_contenido mi-blog
cd mi-blog

# macOS y Linux
cp -r cap06_contenido mi-blog
cd mi-blog
```

1. Crea el archivo `_posts/2025-11-05-prueba-de-markdown.md` con este contenido (la fecha del nombre puede ser cualquiera pasada):

```
---
layout: articulo
title: "Prueba de Markdown"
categories: [procesos]
tags: [prueba]
---

## Una lista y una tabla

- primero
- segundo

| Proyecto | Año |
|---|---|
| Cuentos del río | 2024 |

Un párrafo con clase.
{: .destacado}
```

```
bundle install
bundle exec jekyll build
```

2. Abre `_site/blog/2025/prueba-de-markdown/index.html` con el editor y busca la etiqueta `<h2`, el `<ul>`, el `<table>` y el párrafo con la clase.

**Qué observar:** el título tiene un `id` («una-lista-y-una-tabla»), la lista y la tabla son HTML limpio, y el párrafo dice `class="destacado"`. Notarás también que el artículo ya tiene la fecha y las categorías, aunque no las escribiste en el texto: las puso el layout `articulo` con los datos del front matter y del nombre del archivo.

## Páginas y artículos (`_posts`): el nombre del archivo con fecha

En Jekyll hay dos clases de contenido, y se distinguen por dónde viven:

- Una **página** (*page*) es cualquier archivo con front matter fuera de las carpetas especiales: `index.md`, `proyectos.html`, `contacto.md`. Se publica en la dirección que dice su ruta. No tiene fecha.
- Un **artículo** (*post*) es un archivo dentro de `_posts/` cuyo **nombre empieza con la fecha**: `AAAA-MM-DD-titulo.md`. Jekyll lo trata como una entrada de blog: tiene fecha, vive en una lista ordenada (`site.posts`, del más nuevo al más viejo) y puede tener categorías y etiquetas.

Los tres artículos de Rocío:

```
_posts/
  2025-03-14-como-ilustre-cuentos-del-rio.md
  2025-06-02-bocetos-para-mercado-de-flores.md
  2025-10-20-una-identidad-para-el-cafe-de-la-esquina.md
```

Cada nombre se parte en tres: la fecha (`2025-03-14`), el título del archivo (`como-ilustre-cuentos-del-rio`) y la extensión (`.md`). Jekyll saca de ahí la fecha del artículo, y de ahí también sale una parte de su dirección. El título del archivo va en minúsculas, sin tildes ni espacios y con guiones, porque entra en una dirección web. El título que ve el lector, con mayúsculas y tildes, va en el front matter:

```
---
layout: articulo
title: "Cómo ilustré Cuentos del río"
categories: [procesos]
tags: [acuarela, libro-infantil]
---
```

La primera línea elige el layout `articulo` del capítulo anterior. Repetirla en cada artículo es un descuido en espera: el [capítulo 7](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html) la quita con `defaults`.

Tres detalles del nombre de archivo que ahorran tiempo:

- **Una fecha en otro orden** (por ejemplo `14-03-2025-…` o `2025_03_14-…`) hace que Jekyll no lo reconozca como artículo, y no sale en la lista. Lo probé: el orden es año, mes y día, separados por guiones. (Jekyll sí acepta el mes y el día con un solo dígito, `2025-3-4-…`, pero conviene escribir siempre dos para que los nombres se ordenen bien en la carpeta.)
- **Una fecha futura** no se publica. Jekyll usa por defecto `future: false`: un artículo con fecha de mañana no aparece hasta que llegue ese día, y mientras tanto lo verías con `bundle exec jekyll serve --future`. Ojo: en un sitio estático, «hasta que llegue» significa **hasta la próxima vez que se construya el sitio**; Jekyll no se despierta solo.
- **La zona horaria importa.** Con `timezone: America/Bogota` en `_config.yml`, la fecha de un artículo se interpreta en la hora de Bogotá. En la salida de esta máquina, el artículo del 20 de octubre de 2025 llevó `datetime="2025-10-20T00:00:00-05:00"`. Sin esa línea, se usa la zona del computador que construye, y la fecha de un artículo puede cambiar de un día según dónde se construya.

También puedes escribir la fecha en el front matter (`date: 2025-03-14 09:30:00 -0500`), con hora y todo. Si el front matter y el nombre dicen cosas distintas, gana el front matter.

*Diagrama: **El nombre del archivo, pieza por pieza.** Arriba, el nombre `2025-03-14-como-ilustre-cuentos-del-rio.md` partido en tres bloques de color: la fecha `2025-03-14`, el título del archivo `como-ilustre-cuentos-del-rio` y la extensión `.md`. De la fecha salen flechas hacia `page.date` («14/03/2025») y hacia las piezas `:year`, `:month` y `:day` de la dirección. Del título del archivo sale una flecha hacia `:title`. Abajo, la dirección que resulta con el permalink global `/blog/:year/:title/`: `/blog/2025/como-ilustre-cuentos-del-rio/`. Al lado, `title` del front matter («Cómo ilustré Cuentos del río») aparece en gris y dice «es lo que ve el lector, no entra en la dirección».* ([ver el diagrama](https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-diagrama-2))

## Enlaces permanentes (`permalink`) y direcciones limpias

El **enlace permanente** (*permalink*) es la dirección definitiva de una página. Jekyll tiene tres formas de decidirla, de la más amplia a la más específica:

1. **Un valor global** en `_config.yml`, que rige para los artículos: en el sitio de Rocío, `permalink: /blog/:year/:title/`.
2. **Un valor en el front matter** de una página o artículo, que gana sobre el global: `permalink: /contacto/`.
3. **Si no hay ninguno**, Jekyll usa el valor por defecto de los artículos, `date`, que da `/:categories/:year/:month/:day/:title.html` (para el artículo de Rocío, `/procesos/2025/03/14/como-ilustre-cuentos-del-rio.html`), y para las páginas, su ruta (`/contacto.html`).

Las piezas con dos puntos son marcadores (*placeholders*) que Jekyll rellena con datos del artículo:

| Marcador | Qué es | Para el artículo de Rocío del 14 de marzo de 2025 |
|---|---|---|
| `:year` | el año de la fecha | `2025` |
| `:month` y `:day` | el mes y el día, con dos dígitos | `03` y `14` |
| `:title` | el título **del nombre del archivo**, con su misma forma | `como-ilustre-cuentos-del-rio` |
| `:slug` | el **slug** (*slug*, la parte de la dirección que nombra la página): el título del archivo «limpio», con solo letras, números y guiones | `como-ilustre-cuentos-del-rio` |
| `:categories` | las categorías, una carpeta por categoría | `procesos` |
| `:output_ext` | la extensión de salida | `.html` |

Con `/blog/:year/:title/` sale `/blog/2025/como-ilustre-cuentos-del-rio/`. Jekyll crea para eso la carpeta `_site/blog/2025/como-ilustre-cuentos-del-rio/` con un `index.html` adentro. Así el servidor entrega esa página sin la extensión, y la dirección termina en `/`. A eso se le llama **dirección limpia** (*pretty URL*): sin `.html`, y legible. Si el título del archivo lleva mayúsculas, `:title` las conserva y `:slug` las pasa a minúsculas.

Para las **páginas**, el global no tiene nada que rellenar: no tienen año ni título de archivo. Pero algo sí les hace, y lo medí en esta máquina (Jekyll 4.4.1). Como `/blog/:year/:title/` **termina en barra**, Jekyll escribe también las páginas como carpeta con `index.html`. Quitando la línea `permalink:` de `contacto.md` y de `proyectos.html`, salieron `_site/contacto/index.html` y `_site/proyectos/index.html`, y un `otra.md` de prueba, sin ninguna línea, salió en `_site/otra/index.html`. Con un global que no termina en barra (probé `/blog/:year/:title` y `/:categories/:title.html`) o con `permalink: date`, esas mismas páginas salieron como `contacto.html` y `otra.html`. Es decir: la dirección limpia de una página depende, sin que se note, de cómo termina el permalink global de los artículos.

Por eso, aunque hoy funcionaría sin ella, el sitio de Rocío escribe en `proyectos.html` la línea `permalink: /proyectos/` y en `contacto.md`, `permalink: /contacto/`. Fijar la dirección en la propia página evita que cambie si alguien toca el `_config.yml` un día. Es una línea por página, y en un sitio con cien páginas es fácil olvidarla. Y hay páginas que **necesitan** su nombre exacto: la página de error `404.html` de la carpeta del capítulo 11 lleva `permalink: /404.html`, porque GitHub Pages busca un archivo con ese nombre, y sin la línea el global la dejaría en `/404/`.

Hay también estilos con nombre, solo para el valor **global** (no sirven en un front matter): `date`, `pretty` (`/:categories/:year/:month/:day/:title/`), `ordinal`, `weekdate` y `none`. Para este sitio, `/blog/:year/:title/` es más corto que `pretty`: sin mes ni día.

**Cambiar una dirección tiene un costo.** Quien guardó el enlace al artículo con la dirección vieja encuentra un **404** (el código de error que un servidor web devuelve cuando no encuentra la página); también se rompe el enlace de otra página tuya que lo escribiste a mano. Hay dos defensas:

- **No cambiarla.** Elige bien el permalink al principio y déjalo.
- **Enlazar con etiquetas de Jekyll**, no con rutas escritas a mano. `{% post_url 2025-03-14-como-ilustre-cuentos-del-rio %}` devuelve la dirección vigente del artículo, aunque después la cambies, y `{% link contacto.md %}` hace lo mismo con una página. En esta máquina, con el permalink del artículo cambiado a `/cuentos-del-rio/`, el enlace con `post_url` pasó a apuntar a `/cuentos-del-rio/`, y el enlace con la ruta vieja escrita a mano siguió apuntando a una dirección que ya no existe.

Si la dirección vieja ya circuló, queda la tercera defensa: dejar un aviso en la dirección vieja que lleve a la nueva. Un **complemento** (*plugin*, pieza que le agrega funciones a Jekyll) llamado `jekyll-redirect-from` lo hace, y es de los que GitHub Pages permite en su construcción clásica; el [capítulo 9](https://aaramirez.github.io/jekyll/09-github-pages.html) explica qué complementos admite.

> **Laboratorio interactivo: Cambia el `permalink` de un artículo y mira la dirección final y qué enlaces se rompen**
>
> Elige un artículo y escribe un permalink (o elige uno de los estilos). Verás la dirección que resulta y la carpeta que Jekyll escribe en `_site`. Después elige cómo están escritos los enlaces al artículo en otras páginas del sitio: a mano o con `post_url`, y mira cuáles se rompen.
>
> Simulado: el laboratorio calcula la dirección con las reglas de la documentación de Jekyll (los marcadores `:year`, `:month`, `:day`, `:title`, `:slug`, `:categories`, `:output_ext` y los estilos `date`, `pretty`, `none` y `ordinal`). El permalink original del sitio es `/blog/:year/:title/`.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-lab-1

*Diagrama: **Tres maneras de decidir una dirección.** Una tabla de tres columnas. En «Global (`_config.yml`)», `permalink: /blog/:year/:title/`, vale para todos los artículos y da `/blog/2025/como-ilustre-cuentos-del-rio/`; a las páginas no les rellena marcadores, pero, como termina en barra, las escribe como carpeta con `index.html`. En «Front matter», `permalink: /contacto/`, vale para esa página y gana sobre el global. En «Por defecto», no se escribe nada y los artículos salen como `/procesos/2025/03/14/como-ilustre-cuentos-del-rio.html`; las páginas, como su ruta. Debajo de cada columna, la carpeta que se escribe en `_site`.* ([ver el diagrama](https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-diagrama-3))

### Práctica (en la terminal): Cambia el `permalink` de un artículo y mira qué enlaces se rompen

Vas a cambiar la dirección de un artículo y a ver, en `_site`, que la vieja desaparece. En la carpeta `mi-blog` de la primera práctica: el artículo de prueba que creaste allí no estorba.

1. En `_posts/2025-06-02-bocetos-para-mercado-de-flores.md`, al final del texto, agrega dos enlaces al primer artículo: uno con la ruta escrita a mano y otro con `post_url`:

```
Antes pasé por [el libro](/blog/2025/como-ilustre-cuentos-del-rio/), y por [el mismo libro con post_url]({% post_url 2025-03-14-como-ilustre-cuentos-del-rio %}).
```

2. En el front matter de `_posts/2025-03-14-como-ilustre-cuentos-del-rio.md`, agrega la línea `permalink: /cuentos-del-rio/`.

```
bundle exec jekyll build
```

3. Mira dónde quedó el artículo y a dónde apuntan los dos enlaces:

```
# Windows (PowerShell)
Get-ChildItem -Recurse -Filter index.html _site | ForEach-Object { $_.FullName }
Select-String -Path "_site\blog\2025\bocetos-para-mercado-de-flores\index.html" -Pattern "el libro"

# macOS y Linux
find _site -name index.html
grep "el libro" _site/blog/2025/bocetos-para-mercado-de-flores/index.html
```

**Qué observar:** el artículo ahora está en `_site/cuentos-del-rio/index.html` y ya no existe `_site/blog/2025/como-ilustre-cuentos-del-rio/`. De los dos enlaces, el de `post_url` apunta a `/cuentos-del-rio/` (siguió al artículo) y el escrito a mano sigue en la dirección vieja, que ahora da 404. Quita el `permalink` para volver al estado inicial.

## Borradores, categorías y etiquetas

Un **borrador** (*draft*) es un artículo que todavía no quieres publicar. Va en la carpeta `_drafts/`, y su nombre **no lleva fecha**: `_drafts/mi-mesa-de-trabajo.md`. Mientras sea un borrador, Jekyll lo ignora al construir el sitio. Para verlo en tu computador, agrega `--drafts`:

```
bundle exec jekyll serve --drafts
```

Con ese interruptor, Jekyll lo trata como un artículo y le pone **la fecha de modificación del archivo**: en la medición de esta máquina, el borrador de Rocío apareció en `/blog/2026/mi-mesa-de-trabajo/`, con el año en que se modificó el archivo (2026 en la medición), y como el artículo más nuevo de la lista. Para publicarlo, lo mueves a `_posts/` y le pones la fecha al nombre: `_posts/2025-11-12-mi-mesa-de-trabajo.md`. En la construcción de GitHub Pages **no** se usa `--drafts`: un borrador nunca se publica por accidente.

Una **categoría** (*category*) agrupa artículos por tema amplio: `procesos`, `marca`. Una **etiqueta** (*tag*) los marca por detalles: `acuarela`, `cartel`, `tipografia`. Las dos van en el front matter, como lista:

```
categories: [procesos]
tags: [acuarela, libro-infantil]
```

Las diferencias que importan:

|  | Categorías | Etiquetas |
|---|---|---|
| Cuántas por artículo | pocas (una o dos) | las que haga falta |
| ¿Entran en la dirección? | solo si el permalink lleva `:categories` | nunca |
| Dónde se recogen en Liquid | `site.categories` | `site.tags` |
| Un ejemplo | `procesos` | `acuarela` |

Con los tres artículos de Rocío, `site.categories` tiene dos categorías: `procesos` con 2 artículos y `marca` con 1. Así las muestra `blog/index.html`:

```
<ul class="etiquetas" aria-label="Categorías">
  {%- for categoria in site.categories %}
  <li>{{ categoria[0] }} ({{ categoria[1].size }})</li>
  {%- endfor %}
</ul>
```

`site.categories` es una lista de pares: `categoria[0]` es el nombre y `categoria[1]`, la lista de artículos. Por eso `categoria[1].size` es cuántos hay.

Hay un límite que conviene saber: Jekyll **no crea una página por cada categoría o etiqueta**. Si quieres `/blog/categoria/procesos/`, tienes dos caminos. Uno es escribir esa página a mano, con un filtro (`site.posts | where_exp: "p", "p.categories contains 'procesos'"`). El otro es un complemento como `jekyll-archives`, que GitHub Pages no admite en la construcción clásica. En la práctica, para un blog de tres o diez artículos, no hace falta.

*Diagrama: **Qué se publica y qué no.** Una tabla con tres carpetas a la izquierda y tres modos de construir arriba. Filas: `_posts/2025-03-14-como-ilustre-cuentos-del-rio.md` (publicado siempre), `_posts/2027-01-10-un-articulo-del-futuro.md` (solo con `--future`, o cuando llegue la fecha y se construya otra vez) y `_drafts/mi-mesa-de-trabajo.md` (solo con `--drafts`). Columnas: `jekyll build`, `jekyll serve --drafts`, `jekyll serve --future`. Casillas marcadas muestran qué aparece en cada modo. Al pie, una nota: «la construcción de GitHub Pages usa el modo de la primera columna».* ([ver el diagrama](https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-diagrama-4))

*Diagrama: **Categorías y etiquetas.** Tres artículos en una columna: «Cómo ilustré Cuentos del río», «Bocetos para Mercado de flores» y «Una identidad para El café de la esquina». A la izquierda, dos categorías (`procesos` con dos flechas, `marca` con una). A la derecha, seis etiquetas (`acuarela`, `libro-infantil`, `cartel`, `boceto`, `identidad`, `tipografia`), cada una unida con su artículo. Una nota sobre cada lado: «categorías: pocas, amplias; pueden entrar en la dirección» y «etiquetas: muchas, específicas; nunca entran en la dirección».* ([ver el diagrama](https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-diagrama-5))

## Extractos, paginación y lista de artículos

La página `blog/index.html` muestra los artículos más recientes con un **extracto** (*excerpt*): el principio de cada uno. Jekyll lo calcula solo: por defecto, **el primer párrafo** del artículo, y está en `post.excerpt`. Es lo que sale en la lista de Rocío bajo cada título:

```
<ul class="lista-articulos">
  {%- for post in paginator.posts %}
  <li>
    <article>
      <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
      <p class="fechas"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%d/%m/%Y" }}</time></p>
      {{ post.excerpt }}
    </article>
  </li>
  {%- endfor %}
</ul>
```

Si el primer párrafo no es buen resumen, defines tú dónde corta, con un marcador. Pones en `_config.yml` la línea `excerpt_separator: ` y, en el artículo, escribes `` justo después de lo que quieres mostrar: el extracto llega hasta ahí. El marcador es un comentario HTML, así que no se ve en el artículo.

Y la **paginación** (*pagination*) parte la lista en tramos. Con la gema `jekyll-paginate`, que está en el `Gemfile` y en la lista de `plugins` del `_config.yml`, bastan dos líneas:

```
paginate: 2
paginate_path: "/blog/pagina:num/"
```

`paginate: 2` pone dos artículos por página. Con tres artículos salen dos páginas: `/blog/` con dos y `/blog/pagina2/` con uno. En `blog/index.html`, `paginator.posts` trae los artículos de la página actual, y `paginator.page`, `paginator.total_pages`, `paginator.previous_page_path` y `paginator.next_page_path` arman la navegación («Más recientes», «Página 1 de 2», «Anteriores»).

Tres reglas del complemento, de la documentación de Jekyll, que causan casi todos los errores:

- **Solo funciona desde un `index.html`**, no desde un `index.md`. Por eso `blog/index.html` es HTML con Liquid, no Markdown.
- **La página de la lista no lleva `permalink`** en su front matter: si lo pones, la paginación se rompe.
- **Solo pagina artículos**, no categorías ni colecciones. Para eso existe `jekyll-paginate-v2`, que GitHub Pages no admite en la construcción clásica.

*Diagrama: **La paginación con dos artículos por página.** A la izquierda, los tres artículos ordenados del más nuevo al más viejo: identidad del café (octubre de 2025), bocetos del mercado (junio) y cuentos del río (marzo). En el medio, `paginate: 2` los reparte. A la derecha, dos páginas: `/blog/` con los dos más nuevos y el enlace «Anteriores», y `/blog/pagina2/` con el más viejo y el enlace «Más recientes». Debajo de cada página, los valores de `paginator`: `page` 1 y 2, `total_pages` 2, `next_page_path` y `previous_page_path`.* ([ver el diagrama](https://aaramirez.github.io/jekyll/06-contenido-y-markdown.html#06-diagrama-6))

### Práctica (en la terminal): Cambia cuántos artículos van por página y cuenta las páginas

Vas a ver cómo `paginate` reparte los artículos y cómo aparece un borrador con `--drafts`. Hazla en una copia limpia de `cap06_contenido`, no en `mi-blog`: allí ya está el artículo de la primera práctica y cambiaría las cuentas.

```
# Windows (PowerShell)
Copy-Item -Recurse cap06_contenido mi-paginas
cd mi-paginas

# macOS y Linux
cp -r cap06_contenido mi-paginas
cd mi-paginas
```

1. Construye con borradores y mira qué páginas salen:

```
# Windows (PowerShell)
bundle install
bundle exec jekyll build --drafts
Get-ChildItem -Recurse -Filter index.html _site\blog | ForEach-Object { $_.FullName }

# macOS y Linux
bundle install
bundle exec jekyll build --drafts
find _site/blog -name index.html
```

2. Abre `_config.yml` y cambia `paginate: 2` por `paginate: 1`. Borra la carpeta `_site` y construye otra vez, ahora sin `--drafts`.

```
bundle exec jekyll build
```

3. Vuelve a listar los `index.html` de `_site/blog`. Luego cambia `paginate` a `5`, borra `_site`, vuelve a construir y lista de nuevo.

**Qué observar:** con `--drafts` hay cuatro artículos y dos páginas de lista: el borrador de Rocío aparece con el año en que se modificó el archivo en su dirección (`/blog/2026/…` en la medición de esta máquina). Sin `--drafts` y con `paginate: 1`, salen tres páginas (`/blog/`, `/blog/pagina2/` y `/blog/pagina3/`), y cada una dice «Página N de 3». Con `paginate: 5`, todo cabe en `/blog/` y no se escribe ninguna página `pagina2`. Si usas `jekyll serve` en vez de `build`, recuerda que `_config.yml` no se recarga solo: hay que detenerlo y volver a iniciarlo.

## Imágenes y archivos dentro del contenido

Una imagen dentro de un artículo se escribe en Markdown, con su texto alternativo entre corchetes, y la ruta **con el filtro `relative_url`**, que viste en el capítulo 4 y que es la defensa contra el error de las rutas (el [capítulo 9](https://aaramirez.github.io/jekyll/09-github-pages.html) lo explica a fondo con `baseurl`). Así lo hace el artículo de Rocío:

```
![Portada de «Cuentos del río»: formas azules y verdes que sugieren agua y piedras]({{ "/assets/img/cuentos-del-rio-600.webp" | relative_url }})
```

Observa que Liquid trabaja **dentro** del Markdown: primero resuelve las llaves, después kramdown convierte la imagen. Una imagen escrita como `![…](/assets/img/x.webp)` funciona en un sitio de usuario, y se rompe en cuanto el sitio vive bajo una subcarpeta.

Para dar medidas, cargar perezosa o una clase a la imagen, kramdown deja agregar atributos con llaves, sin escribir el HTML a mano:

```
![Cartel del mercado de flores]({{ "/assets/img/mercado-de-flores-600.webp" | relative_url }}){: width="600" height="400" loading="lazy"}
```

En el HTML sale `<img src="…" alt="…" width="600" height="400" loading="lazy" />`. Verificado en esta máquina. Cómo achicar las imágenes y por qué conviene escribir `width` y `height` está en el capítulo [Texto, color e imágenes de «Páginas web»](https://aaramirez.github.io/paginas-web/05-texto-color-e-imagenes.html).

¿Dónde guardar los archivos? Tres reglas que se sostienen en sitios grandes:

- **Todo lo que no es texto va en `assets/`**: `assets/img/` para imágenes y `assets/files/` para documentos descargables (un PDF de portafolio, por ejemplo). Jekyll copia tal cual, a `_site/assets/…`, los archivos que **no** tienen front matter.
- **Los nombres, en minúsculas, sin espacios y sin tildes**: `cuentos-del-rio-600.webp`. En tu computador `Foto.jpg` y `foto.jpg` pueden ser el mismo archivo; en el servidor, no.
- **Enlaza a un documento con `relative_url`** o con la etiqueta `link`: `[descargar el portafolio]({{ "/assets/files/portafolio.pdf" | relative_url }})`. Con `{% link assets/files/portafolio.pdf %}`, Jekyll además comprueba que el archivo existe: si lo escribes mal, la construcción falla en vez de dejar un enlace roto.

Y un cuidado con las imágenes de un blog: cada una pesa, y todas se descargan. Con `loading="lazy"` el navegador baja solo las que ve.

> **En la práctica.** Este mismo sitio, aaramirez.github.io, se construye con Jekyll desde 2015 y usa justo esta mecánica con una variante: `permalink: none` en su configuración, que deja los artículos con direcciones del estilo `/categoría/título.html`, y `future: true`, que publica los artículos aunque su fecha sea posterior. Es una decisión de ese sitio, y su propia configuración la explica en un comentario: las direcciones de los artículos no cambian. Es la regla del capítulo, aplicada: la dirección de una página se elige una vez y se deja.

## Lo que te llevas

**El contenido en Markdown, sin HTML de presentación adentro.** Jekyll convierte con kramdown (modo GFM por defecto) el texto de una página o artículo y lo escribe en el layout. Los artículos viven en `_posts/` con el nombre `AAAA-MM-DD-titulo.md`; los borradores, en `_drafts/` sin fecha y con `--drafts`; las categorías son pocas y amplias; las etiquetas, muchas y específicas. El permalink se decide en un solo lugar (el global para los artículos; para las páginas, conviene fijarlo en su front matter) y cambiarlo rompe los enlaces escritos a mano, así que se enlaza con `post_url` o `link`. El extracto es el primer párrafo, y la paginación, de `jekyll-paginate`, solo funciona desde un `index.html`. Las imágenes van en `assets/` y se enlazan con `relative_url`. En el capítulo siguiente, los datos que no son un artículo: el catálogo de proyectos, el menú y los talleres.

## Pruébate

### Pruébate

- **¿Qué tiene que cumplir el nombre de un archivo para que Jekyll lo trate como artículo?**
  Respuesta: Estar dentro de `_posts/` y empezar con la fecha `AAAA-MM-DD-` seguida del título del archivo y la extensión, por ejemplo `2025-03-14-como-ilustre-cuentos-del-rio.md`.
- **¿De dónde sale el `2025` y el `como-ilustre-cuentos-del-rio` en la dirección `/blog/2025/como-ilustre-cuentos-del-rio/`?**
  Respuesta: De los marcadores `:year` (la fecha del nombre del archivo) y `:title` (el título del nombre del archivo) del permalink global `/blog/:year/:title/`.
- **Pones `permalink: /contacto/` en `contacto.md`. ¿En qué carpeta de `_site` queda y por qué no lleva `.html`?**
  Respuesta: En `_site/contacto/index.html`. El servidor entrega `index.html` cuando la dirección termina en `/`, así que la dirección se ve sin extensión.
- **Cambiaste la dirección de un artículo y un enlace tuyo a él, escrito a mano, da 404. ¿Cómo se evita en adelante?**
  Respuesta: Enlazando con `{% post_url … %}` o `{% link … %}`, que devuelven la dirección vigente, o no cambiando nunca la dirección (y, si hace falta, dejando un aviso con `jekyll-redirect-from`).
- **¿Qué fecha tiene un borrador de `_drafts/` cuando lo ves con `--drafts`?**
  Respuesta: La fecha de modificación del archivo, porque su nombre no lleva fecha.
- **Pusiste `permalink` en el front matter de `blog/index.html` y la paginación dejó de funcionar. ¿Por qué?**
  Respuesta: Porque `jekyll-paginate` necesita que la página de la lista no tenga permalink propio: la dirección de las páginas siguientes la calcula con `paginate_path`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es YAML y por qué las listas del front matter se pueden escribir como `[a, b]` o una por línea con guion?
   Pista: busca «YAML flow sequence» y «YAML block sequence».
2. ¿Qué es CommonMark y en qué se diferencia de GFM y de kramdown?
   Pista: busca «CommonMark spec» y «GitHub Flavored Markdown spec».
3. ¿Qué es una dirección canónica (`rel="canonical"`) y por qué importa si una misma página se puede abrir con dos direcciones?
   Pista: busca «canonical URL» en la documentación de Google Search Central.
4. ¿Qué es WebP y por qué los navegadores lo aceptan hoy?
   Pista: busca «WebP image format» y «Can I use WebP».
5. ¿Qué es un **código de estado HTTP** como el 404 o el 301, y qué diferencia hay entre una redirección permanente y una temporal?
   Pista: busca «HTTP status codes MDN» y «301 vs 302».
6. ¿Qué es una fecha en formato ISO 8601, como `2025-10-20T00:00:00-05:00`, y qué es el `-05:00` del final?
   Pista: busca «ISO 8601 offset».

## Para saber más

### Para saber más

- [Posts](https://jekyllrb.com/docs/posts/) · artículos, borradores, extractos y categorías en la documentación de Jekyll, en inglés
- [Permalinks](https://jekyllrb.com/docs/permalinks/) · todos los marcadores y los estilos con nombre, en inglés
- [Pagination](https://jekyllrb.com/docs/pagination/) · cómo se configura jekyll-paginate y sus límites, en inglés
- [Syntax de kramdown](https://kramdown.gettalong.org/syntax.html) · la referencia completa de la sintaxis, en inglés
- [Guía de Markdown de GitHub](https://docs.github.com/es/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) · la sintaxis básica de GFM, en español

---

# Datos y colecciones

*Un portafolio tiene listas: los proyectos, el menú, los enlaces a redes, los talleres. Si cada lista está escrita dentro de una página, cambiar un dato es buscarlo en varios archivos. Este capítulo mueve esas listas a archivos de datos que Jekyll lee y recorre, y a colecciones para lo que necesita su propia página, como un taller. Termina con una regla para elegir y con un caso real: el índice de cursos de este mismo sitio sale de un solo archivo que escribe un programa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html.

En el capítulo 4, la lista de proyectos de Rocío vivía en el front matter de `proyectos.html`. Funcionaba, pero esa lista era un secreto de una sola página. El inicio quiere mostrar un proyecto destacado y repite su título a mano. La introducción de `proyectos.html` quiere decir cuántos proyectos hay. Si mañana Rocío agrega uno, tendría que acordarse de tres lugares.

La solución es sacar la lista a un archivo propio, que todas las páginas leen. Es lo que hace una base de datos en una aplicación: un solo lugar donde vive cada dato. Y para lo que **no es un dato sino un texto con su propia página** (un taller, con su descripción, su fecha y sus cupos), Jekyll ofrece las colecciones.

> **Imagínalo así.** Piensa en la recepción de un hotel. Hay una lista de habitaciones con su número, su piso y su precio: una tabla que se consulta desde el mostrador, desde la web y desde el cartel del ascensor, y que se actualiza en un solo lugar. Eso es un archivo de datos. Y hay también una carpeta con la ficha completa de cada salón de eventos, con fotos, planos y condiciones: cada ficha es un documento con su propia página. Eso es una colección.

La carpeta de este capítulo es `cap07_datos_y_colecciones/`. Respecto de `cap06_contenido/`, agrega `_data/` con `proyectos.yml`, `menu.yml` y `redes.yml`; la colección `talleres` con su layout `taller` y dos talleres; y `defaults` en `_config.yml`.

## `_data`: YAML, JSON y CSV como fuente única

Todo archivo que pongas en la carpeta `_data/` queda disponible en Liquid dentro de `site.data`, con el nombre del archivo (sin la extensión). Jekyll lee cuatro formatos: **YAML** (*YAML Ain't Markup Language*, formato de datos legible para personas; `.yml` o `.yaml`), **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript: llaves, comillas y comas), **CSV** (*Comma-Separated Values*, valores separados por comas: una tabla en texto) y **TSV** (*Tab-Separated Values*, lo mismo, separado por tabuladores). Los CSV y TSV deben tener una primera fila con los nombres de las columnas.

Dos de los archivos de Rocío:

```
# _data/menu.yml: el menú del sitio. Es la única fuente: la cabecera lo recorre y nadie más lo escribe.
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

```
# _data/redes.yml: enlaces a redes. El pie los recorre.
- nombre: GitHub
  url: https://github.com/rocio-andrade-ejemplo
- nombre: Instagram
  url: https://www.instagram.com/rocio.andrade.ejemplo/
```

Un archivo así se lee como `site.data.menu` y `site.data.redes`. Y si pones los archivos en una subcarpeta, cada nivel entra en el nombre: `_data/rocio/redes.yml` se lee como `site.data.rocio.redes`.

El formato **YAML**, el que usa Rocío, tiene tres piezas:

- **Una lista**: cada elemento empieza con un guion y un espacio (`- `).
- **Un registro**, con claves y valores: `titulo: Cuentos del río`. Una clave, dos puntos y un espacio.
- **La indentación**: los campos de un mismo elemento se alinean con dos espacios; es lo que dice qué pertenece a qué. **Nunca con tabuladores**: YAML no los acepta.

Un texto que lleve dos puntos, comillas, un guion al inicio o caracteres como `#` o `:`, va entre comillas dobles: `resumen: "Doce ilustraciones: un libro sobre un río"`. Y los años o cifras no llevan comillas, porque así son números. Un cuidado: en YAML 1.1, que es el que lee Ruby, las palabras `yes`, `no`, `on` y `off` sin comillas se leen como verdadero y falso, y `no` como código de país en un archivo se convierte en `false`. Si un dato puede ser una de esas palabras, va entre comillas.

Una convención útil para los archivos que escribes tú: un comentario en la primera línea que diga para qué sirve y quién lo lee. Dentro de seis meses lo agradecerás.

*Diagrama: **Una fuente, varios lectores.** Al centro, el archivo `_data/proyectos.yml` con sus tres proyectos. A la derecha, tres lugares que lo leen: `proyectos.html` (el catálogo, con las tarjetas), `index.md` (el proyecto destacado, filtrado por `slug`) y el texto «N proyectos» de la introducción (`site.data.proyectos.size`). A la izquierda, las flechas hacia el archivo desde una sola mano: «aquí se edita». Una nota dice: «agregar o cambiar un proyecto es tocar una línea de un archivo; las tres páginas se actualizan solas».* ([ver el diagrama](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html#07-diagrama-1))

### Práctica (en la terminal): Agrega un proyecto al archivo de datos y rómpelo a propósito

Vas a ver que una línea en `_data/proyectos.yml` cambia el catálogo y la cuenta, y a leer el mensaje que da Jekyll cuando el YAML está mal. Necesitas la carpeta `cap07_datos_y_colecciones/` del proyecto `portafolio`.

```
# Windows (PowerShell)
Copy-Item -Recurse cap07_datos_y_colecciones mi-catalogo
cd mi-catalogo

# macOS y Linux
cp -r cap07_datos_y_colecciones mi-catalogo
cd mi-catalogo
```

1. Abre `_data/proyectos.yml` y agrega al final este proyecto de prueba (mantén la indentación: dos espacios, sin tabuladores):

```
- titulo: "Taller de prueba"
  slug: taller-de-prueba
  tipo: "Prueba"
  anio: 2026
  estado: publicado
  imagen: cuentos-del-rio-600.webp
  alt: "Imagen de prueba"
  resumen: "Una entrada nueva solo para ver crecer el catálogo."
```

```
bundle install
bundle exec jekyll build
```

2. Cuenta las tarjetas y busca la cuenta de la introducción:

```
# Windows (PowerShell)
(Select-String -Path _site\proyectos\index.html -Pattern 'class="tarjeta"').Count
Select-String -Path _site\proyectos\index.html -Pattern "proyectos, con"

# macOS y Linux
grep -c 'class="tarjeta"' _site/proyectos/index.html
grep "proyectos, con" _site/proyectos/index.html
```

3. Ahora rompe el YAML: en el proyecto que agregaste, borra las comillas de cierre de la línea `tipo: "Prueba"` (déjala como `tipo: "Prueba`) y vuelve a construir. Después arréglala.

**Qué observar:** con el cuarto proyecto, hay cuatro tarjetas y la introducción dice «4 proyectos»: no tocaste `proyectos.html`. Con las comillas rotas, Jekyll se detiene y escribe un error de YAML del estilo `did not find expected key while parsing a block mapping at line 26 column 3 (Psych::SyntaxError)` (así salió en esta máquina). Fíjate en que la línea que señala no es la del error: es donde empieza el elemento que no pudo leer. La pista está **arriba** de la línea que dice. Los errores de YAML son los más comunes al editar datos: comillas sin cerrar, una indentación de más o un tabulador.

## Generar una sección completa desde un archivo de datos: el catálogo de proyectos

Con el archivo en su lugar, la página del catálogo se reduce a un recorrido. Esto es `proyectos.html` en esta carpeta, después de sacar los datos:

```
---
layout: pagina
title: Proyectos · Rocío Andrade
permalink: /proyectos/
---

<h1>Proyectos</h1>
<p>{{ site.data.proyectos.size }} proyectos, con lo que pedía el cliente y lo que entregué.</p>

<ul class="proyectos">
  {%- assign ordenados = site.data.proyectos | sort: "anio" | reverse %}
  {%- for p in ordenados %}
    {% include tarjeta-proyecto.html proyecto=p %}
  {%- endfor %}
</ul>
```

Es el mismo código del capítulo 5: cambió una sola línea, el origen de la lista (`site.data.proyectos` en vez de `page.proyectos`). Y todo el trabajo de diseño sigue en `tarjeta-proyecto.html`. La separación es total:

| Pieza | Se edita para… |
|---|---|
| `_data/proyectos.yml` | agregar, quitar o corregir un proyecto |
| `_includes/tarjeta-proyecto.html` | cambiar cómo se ve una tarjeta |
| `proyectos.html` | cambiar el orden o el texto de la página |

Los filtros de Liquid que viste en el [capítulo 4](https://aaramirez.github.io/jekyll/04-liquid.html) sirven aquí para todo lo demás. Por ejemplo, el proyecto destacado del inicio sale de `index.md` con una sola línea:

```
{%- assign destacado = site.data.proyectos | where: "slug", "cuentos-del-rio" | first %}
```

Y de ahí el pie de foto toma `{{ destacado.titulo }}` y `{{ destacado.anio }}`. Otra variante, que usarás el día que haya proyectos en curso: `where: "estado", "publicado"` deja solo los terminados.

Una advertencia de la medición de esta máquina: `sort: "anio"` ordena por año, pero **entre dos proyectos del mismo año, el orden no está garantizado**. Con los tres proyectos de Rocío, los dos de 2025 salieron como «Mercado de flores» y después «El café de la esquina». Si el orden entre iguales te importa, agrega un campo (`orden: 1`) y ordena por él.

*Diagrama: **De una fila del archivo a una tarjeta.** A la izquierda, una entrada de `_data/proyectos.yml` con sus ocho campos: `titulo`, `slug`, `tipo`, `anio`, `estado`, `imagen`, `alt` y `resumen`. A la derecha, la tarjeta con cada parte señalada por su campo: la imagen (`imagen` y `alt`), la insignia «En curso» (`estado`), el `h2` con su `id` (`titulo` y `slug`), «2025 · Cartel» (`anio` y `tipo`) y el párrafo (`resumen`). Las flechas van del campo a la parte de la tarjeta.* ([ver el diagrama](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html#07-diagrama-2))

> **Laboratorio interactivo: Edita el archivo de datos y mira cómo el catálogo se redibuja: agrega, cambia el estado y ordena**
>
> Edita el YAML de la izquierda, o usa los botones para agregar un proyecto o cambiar el estado del último. A la derecha, el catálogo se redibuja con el mismo include del capítulo 5. Cambia cómo se ordena y si muestras solo los publicados, y mira la línea de Liquid que corresponde. Prueba también romper el YAML.
>
> Simulado: un lector de YAML mínimo, escrito para este laboratorio, lee una lista de proyectos con campos de una línea (el formato de `_data/proyectos.yml`) y las tarjetas repiten el include `tarjeta-proyecto.html`. El mensaje de error real de Jekyll es otro (viene de Ruby); aquí solo se marca la línea.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html#07-lab-1

## Colecciones: proyectos, cursos o recetas con su propia carpeta

Un archivo de datos sirve para filas cortas. ¿Y un taller, con una descripción de varios párrafos, una fecha, un lugar y una página propia donde la gente lo lea? Escribirlo dentro de un YAML sería incómodo, y Markdown es justo para eso. Para esto existe una **colección** (*collection*): un grupo de documentos del mismo tipo, cada uno en su archivo, en una carpeta con guion bajo y el nombre de la colección.

Los pasos para la colección `talleres` son tres.

**1. Declararla en `_config.yml`:**

```
collections:
  talleres:
    output: true
    permalink: /talleres/:name/
```

`output: true` le dice a Jekyll que escriba una página por cada documento (sin eso, los documentos solo existen como datos y no tienen dirección). `permalink` define la dirección, con los marcadores de las colecciones: `:name` es el nombre del archivo en minúsculas y con guiones, y `:path` incluye subcarpetas.

**2. Un archivo por documento**, en `_talleres/`, con su ficha. Este es `_talleres/acuarela-para-principiantes.md`:

```
---
title: "Acuarela para principiantes"
fecha: 2027-02-06
duracion_horas: 8
cupos: 12
lugar: "Medellín"
---

Un taller de un día para perderle el miedo al agua y al papel. Aprenderás a mezclar colores…
```

**3. Un layout** para mostrar cada taller, `_layouts/taller.html`, que hereda de `base` como los demás y muestra la ficha: título, fecha, duración, cupos y lugar, y después el texto (`{{ content }}`). La lista de todos vive en `talleres.html`, que recorre `site.talleres`:

```
<ul class="lista-articulos">
  {%- assign talleres = site.talleres | sort: "fecha" %}
  {%- for taller in talleres %}
  <li>
    <h2><a href="{{ taller.url | relative_url }}">{{ taller.title }}</a></h2>
    <p class="fechas">{{ taller.fecha | date: "%d/%m/%Y" }} · {{ taller.duracion_horas }} horas · {{ taller.lugar }}</p>
    {{ taller.excerpt }}
  </li>
  {%- endfor %}
</ul>
```

Dos nombres de campos conviene entender. Los campos de la ficha (`fecha`, `cupos`) llegan al layout como `page.fecha` y `page.cupos`, y a la lista como `taller.fecha`. Y el campo se llama **`fecha`, no `date`, a propósito**: `date` en un documento de una colección es un campo que Jekyll entiende, y si está en el futuro, el documento **no se publica** (la documentación de colecciones tiene la opción `future` para cambiarlo). Lo comprobé en esta máquina: con `date: 2027-02-06` en el taller de acuarela, la construcción solo escribió el otro taller; con `--future` aparecieron los dos. Los talleres son del futuro por definición, así que Rocío usa un nombre propio.

¿En qué se diferencian las colecciones de los artículos? Los artículos son la colección `posts`, que Jekyll trae lista, con fecha en el nombre del archivo, ordenados del más nuevo al más viejo y con categorías y etiquetas. Tus colecciones son lo mismo en general: una carpeta, un layout, una lista; pero sin la fecha obligatoria en el nombre ni el orden por fecha.

Una regla para elegir entre las tres formas de guardar contenido:

| Si lo que tienes es… | Úsalo como | Ejemplo en el sitio de Rocío |
|---|---|---|
| Filas cortas que se muestran en varios lugares | **Datos** (`_data/`) | el menú, las redes, los proyectos |
| Textos con su propia página, sin fecha de publicación | **Colección** | los talleres |
| Textos con fecha, que se ordenan en el tiempo | **Artículos** (`_posts/`) | el blog |
| Un texto único con su dirección | **Página** | el contacto, la privacidad |

*Diagrama: **Datos, colección o artículos.** Tres columnas con la carpeta y un ejemplo del sitio de Rocío. Datos: carpeta `_data/`, un archivo YAML, filas cortas, sin página propia, ejemplo `proyectos.yml` leído como `site.data.proyectos`. Colección: carpeta `_talleres/`, un archivo Markdown por documento con su página en `/talleres/:name/`, ejemplo `site.talleres`. Artículos: carpeta `_posts/`, nombre con fecha, ordenados por fecha, con categorías y etiquetas, ejemplo `site.posts`. Debajo de cada columna, la pregunta que lo decide: «¿es una fila?», «¿tiene su propia página?» y «¿tiene fecha?».* ([ver el diagrama](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html#07-diagrama-3))

> **Laboratorio interactivo: Datos o colección: clasifica diez contenidos y mira la estructura de carpetas que resulta**
>
> Para cada contenido del sitio de Rocío, elige dónde vive: datos, colección, artículos o página. A la derecha crece el árbol de carpetas con tus decisiones, y cada elección se comenta con la regla que la sostiene.
>
> Cada contenido tiene una respuesta recomendada, la del sitio de Rocío. Hay casos donde dos respuestas son razonables: la nota de cada fila lo dice.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html#07-lab-2

### Práctica (en la terminal): Agrega un taller a la colección y mira por qué desaparece

Vas a agregar un documento a la colección, verlo en la lista y descubrir qué pasa con una fecha futura. En la carpeta `mi-catalogo` de la práctica anterior.

1. Crea `_talleres/mi-taller.md` con este contenido:

```
---
title: "Taller de prueba"
fecha: 2027-04-10
duracion_horas: 4
cupos: 8
lugar: "Medellín"
---

Un taller de prueba para ver cómo crece la colección.
```

```
bundle exec jekyll build
```

2. Mira qué páginas de taller se escribieron:

```
# Windows (PowerShell)
Get-ChildItem _site\talleres -Name

# macOS y Linux
ls _site/talleres
```

3. En `_talleres/mi-taller.md`, cambia `fecha:` por `date:` (con la misma fecha futura), vuelve a construir y lista otra vez. Después construye con `bundle exec jekyll build --future` y lista una última vez. Vuelve a poner `fecha:`.

**Qué observar:** con `fecha:` hay tres carpetas de talleres (más el `index.html` de la lista), y el taller nuevo aparece en `/talleres/`. Con `date:` en el futuro, la construcción normal no escribe `mi-taller`: Jekyll lo trata como un documento que todavía no toca publicar. Con `--future`, vuelve. Es la misma regla de los artículos con fecha futura del capítulo 6, y por eso el campo del sitio de Rocío no se llama `date`.

## `defaults` en `_config.yml`: el front matter que no hay que repetir

Mira el front matter de un artículo en el capítulo anterior: tenía `layout: articulo`. Y el de los talleres, ahora, no lo tiene. ¿Quién les dice qué layout usar? Esto, en `_config.yml`:

```
defaults:
  - scope:
      path: ""
      type: posts
    values:
      layout: articulo
  - scope:
      path: ""
      type: talleres
    values:
      layout: taller
```

La clave **`defaults`** (*front matter defaults*, valores por defecto del front matter) es una lista de reglas, cada una con dos partes:

- **`scope`** (*alcance*): a qué archivos se aplica. `path: ""` significa «en todo el proyecto», y `type` lo reduce a un tipo: `posts`, `pages`, `drafts` o el nombre de una colección (`talleres`). La documentación pide `path`, aunque esté vacío.
- **`values`** (*valores*): las variables que se agregan al front matter de esos archivos, como si estuvieran escritas ahí.

Con eso, los tres artículos y los dos talleres dejaron de decir `layout:`. Es lo que dice el comentario de la carpeta: «los posts y los talleres ya no repiten `layout:`». Agregar un artículo número cuarenta es crear un archivo con título y texto, nada más.

Tres reglas de precedencia, de la documentación de Jekyll:

1. **El front matter del archivo gana** sobre los valores por defecto. Si un artículo dice `layout: pagina`, usa `pagina` aunque el default diga `articulo`.
2. **Una regla con un `path` más específico gana** sobre una más general. Si una regla dice `path: ""` y otra `path: "blog"`, los archivos de `blog/` usan los valores de la segunda donde coincidan.
3. **Los cambios de `defaults` pide reiniciar** `jekyll serve`, porque `_config.yml` se lee una sola vez al arrancar. Los archivos de `_data/`, en cambio, se recargan solos.

También sirve para cualquier variable, no solo `layout`: un autor por defecto, una imagen para compartir, una categoría. Dos cuidados:

- `defaults` solo funciona para archivos que **Jekyll procesa**, es decir, que tienen front matter (aunque sea vacío, `---` y `---`).
- **No pongas un `permalink` en `defaults` para las páginas.** La documentación de permalinks dice que se ignora, pero lo probé en Jekyll 4.4.1 y no es así: con `type: pages` y `permalink: /x/:basename/`, y sin permalink propio en las páginas, todas las del alcance se movieron (`_site/x/proyectos/`, `_site/x/contacto/`), incluso el inicio, que salió en `_site/x/index/` y dejó un aviso de error al construir. Por eso cada página lleva el suyo en su propio front matter, y `proyectos.html` y `contacto.md` lo conservan.

*Diagrama: **Antes y después de `defaults`.** Dos columnas. Antes: tres artículos y dos talleres, cada uno con su front matter que repite `layout: articulo` o `layout: taller`: cinco líneas repetidas. Después: los mismos cinco archivos sin la línea, y en `_config.yml` una regla por tipo que la pone: `type: posts` → `layout: articulo`, `type: talleres` → `layout: taller`. Una flecha desde cada regla hacia sus archivos. Una nota debajo: «si un archivo dice su propio layout, gana el del archivo».* ([ver el diagrama](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html#07-diagrama-4))

## Datos que vienen de otro repositorio o de un script

Hasta ahora, un humano escribió los datos. Pero a veces el dato **ya existe en otra parte**: una hoja de cálculo, una lista de lanzamientos, el resultado de un programa que revisa algo cada noche. Copiarlo a mano es el error de siempre. Hay tres maneras de que llegue a `_data/`:

1. **Un script** (*script*, un archivo de texto con instrucciones que un programa ejecuta) **que escribe el archivo.** Un programa (en Python, en lo que quieras) lee la fuente y escribe `_data/algo.yml` en el repositorio del sitio. Después, un **commit** (*commit*, guardar un cambio en el historial de Git) y un **push** (*push*, enviarlo al repositorio en GitHub), y Pages lo publica. Es la más simple y la más usada.
2. **Un paso de GitHub Actions** (*GitHub Actions*, el servicio de GitHub que ejecuta pasos automáticos cuando llega un cambio) **que lo baja antes de construir.** El flujo del [capítulo 9](https://aaramirez.github.io/jekyll/09-github-pages.html) puede descargar un archivo con `curl` y dejarlo en `_data/` justo antes de `jekyll build`. Esto solo funciona con la construcción por Actions: la clásica no deja ejecutar pasos propios.
3. **Un submódulo de Git** (*submodule*, un repositorio que se incrusta dentro de otro) que trae el contenido de otro repositorio. Funciona, pero es más pesado de mantener.

Lo que **no** puedes hacer es que Jekyll pida datos a un servicio por internet mientras construye: no trae una etiqueta para eso, y en la construcción clásica de GitHub Pages los complementos (*plugins*) propios están prohibidos. Los datos tienen que estar en el repositorio cuando comienza la construcción.

Tres hábitos que protegen cuando un programa escribe tus datos:

- **Un aviso en la primera línea** del archivo generado: «Generado por tal script. No editar a mano». Si alguien lo edita, el siguiente script se lleva el cambio por delante.
- **Un contrato de campos.** Si el script cambia el nombre de un campo (`titulo` a `nombre`), las plantillas dejan de mostrarlo **sin dar error**: Liquid muestra un hueco. Quien escribe el script y quien escribe la plantilla acuerdan los nombres, y se revisan cuando uno cambia.
- **Una revisión automática** que avise del hueco, que es el tema del [capítulo 11](https://aaramirez.github.io/jekyll/11-mantener-y-verificar.html).

## El caso de este sitio: el índice de cursos sale de un solo archivo

El sitio donde lees este curso, `aaramirez.github.io`, es un ejemplo real de todo lo anterior. Su [repositorio es público](https://github.com/aaramirez/aaramirez.github.io), y puedes leer todo lo que sigue allí. La página de inicio muestra un índice con **más de cien tarjetas de cursos agrupadas por área**, y ninguna está escrita a mano. Todo sale de **un archivo de datos**: `_data/catalogo.yml`.

Así está armado (lo describo con la estructura, no con el contenido):

- **El archivo** tiene dos listas: `categorias` (las áreas: un nombre, una descripción y dos contadores) y `cursos` (uno por curso: un identificador, su nombre, el área, el grupo, el estado, una descripción y la dirección).
- **El estado** de cada curso es `disponible`, `en-preparacion` o `proximamente`. Con eso, el mismo archivo dice qué se puede abrir hoy y qué viene después.
- **La primera línea** del archivo dice «Generado por … No editar a mano». Lo escribe **un script de Python que vive en otro repositorio, privado**: ahí está el plan de todos los cursos, y el script lo traduce al archivo y lo copia al repositorio del sitio. El sitio no sabe nada del plan; solo lee el resultado.
- **La página de inicio** recorre `site.data.catalogo` con los filtros que ya conoces: `where` para quedarse con los disponibles, `where_exp` para los destacados, `sort` para ordenarlos y `group_by` para agruparlos por área y por grupo.
- **Una tarjeta, un include.** `_includes/tarjeta-curso.html` pinta cada curso y decide, según su estado, entre tres formas: una tarjeta que lleva al curso, una que lleva a su tabla de contenido y una sin enlace.

Esta es la forma de ese include, simplificada (el original es más largo y tiene más campos):

```
{%- assign c = include.c -%}
{%- if c.estado == "disponible" -%}
  <a class="mod" href="{{ c.url | relative_url }}">…{{ c.nombre }}…</a>
{%- elsif c.url -%}
  <a class="mod pronto" href="{{ c.url | relative_url }}">…{{ c.nombre }}…</a>
{%- else -%}
  <div class="mod pronto">…{{ c.nombre }}…</div>
{%- endif -%}
```

Es el mismo patrón de las tarjetas de Rocío, con un `if` más. Y el resultado es el que defiende el capítulo: **agregar un curso más es agregar una entrada al archivo**, y la portada, los contadores y los grupos se arman solos. Hoy el archivo tiene más de un centenar de cursos, entre disponibles, en preparación y próximos, y esa cifra cambia cada semana. Ningún número está escrito en una plantilla: salen de contar. Tú los cuentas en la práctica de abajo.

*Diagrama: **De un programa a la portada.** De izquierda a derecha. Uno: un repositorio privado, que no se nombra, con el plan de todos los cursos. Dos: un script de Python, de otro repositorio y sin nombre, lo lee y escribe `_data/catalogo.yml` en el repositorio del sitio, con la primera línea «Generado… No editar a mano». Tres: un commit y un push, y GitHub Pages construye. Cuatro: la portada recorre `site.data.catalogo` con `where`, `sort` y `group_by` y llama a `_includes/tarjeta-curso.html` una vez por curso. Cinco: la tarjeta toma una de tres formas según el `estado` (`disponible`, `en-preparacion`, `proximamente`). Debajo, los contadores («N cursos en total · A disponibles · B en preparación · C próximamente») salen de contar el archivo, sin cifras escritas en la figura.* ([ver el diagrama](https://aaramirez.github.io/jekyll/07-datos-y-colecciones.html#07-diagrama-5))

### Práctica (en el navegador): Abre el archivo de datos del sitio y compáralo con la portada

Vas a leer el archivo de datos real, sin instalar nada, y a comprobar que la portada sale de él.

1. Abre `https://raw.githubusercontent.com/aaramirez/aaramirez.github.io/master/_data/catalogo.yml`. Lee el aviso «No editar a mano» de la primera línea (sin copiarlo) y las primeras entradas de `categorias` y de `cursos`.
2. Con `Ctrl+F` (o `Cmd+F`), busca `estado: disponible` y anota cuántas coincidencias da el navegador. Busca después `estado: en-preparacion` y `estado: proximamente`.
3. Abre `https://aaramirez.github.io/` y lee, bajo el título «Cursos y libros», la frase «N disponibles y M en preparación o próximamente».
4. Abre `https://github.com/aaramirez/aaramirez.github.io/blob/master/_includes/tarjeta-curso.html` y busca las tres ramas de `if`.

**Qué observar:** el número de coincidencias de `estado: disponible` es el «N disponibles» de la portada, y la suma de las otras dos es el «M»: la portada cuenta el archivo, no tiene un número escrito. (Si se publican cursos entre una lectura y otra, los números cambian, pero siguen coincidiendo entre sí.) También verás que el archivo trae la advertencia de no editarlo a mano, y que la tarjeta tiene tres formas según el `estado`.

> **Un caso real.** Un sitio con más de cien tarjetas de cursos se mantiene editando un archivo que escribe un programa: ni el include de la tarjeta ni la portada que recorre la lista tienen un solo curso escrito a mano. Lo que crece es el archivo de datos, y lo que protege al sitio es lo que protege a cualquier dato generado: un aviso de «no editar a mano» y nombres de campos que el programa y las plantillas respetan.

## Lo que te llevas

**Una fuente de datos única; las páginas se generan de ella.** Lo que se repite en varios lugares (el menú, los enlaces a redes, la lista de proyectos) vive en `_data/` como YAML, JSON o CSV y se lee como `site.data.nombre`. Un recorrido con un include convierte las filas en tarjetas, y agregar un proyecto es una entrada nueva en el archivo. Lo que necesita su propia página, sin fecha de publicación (un taller), es una colección: se declara en `_config.yml` con `output: true`, vive en una carpeta con guion bajo y se muestra con un layout. `defaults` pone el layout por tipo para no repetirlo en cada archivo. Y cuando los datos los escribe un programa, el archivo lleva el aviso «no editar a mano» y un contrato de campos que se vigila. En el capítulo siguiente, la apariencia: Sass, recursos estáticos y temas.

## Pruébate

### Pruébate

- **Tienes un archivo `_data/redes.yml`. ¿Cómo lo lees en Liquid?**
  Respuesta: Como `site.data.redes`: el nombre del archivo sin la extensión. Si estuviera en `_data/rocio/redes.yml`, sería `site.data.rocio.redes`.
- **Un archivo YAML da un error en una línea que parece correcta. ¿Dónde mirar?**
  Respuesta: En las líneas de arriba: comillas sin cerrar, una indentación de más o un tabulador. YAML marca dónde dejó de poder leer, no siempre dónde está el error.
- **¿Qué diferencia hay entre un archivo de datos y una colección?**
  Respuesta: Un archivo de datos tiene filas cortas, no genera páginas y se lee como `site.data.nombre`. Una colección tiene un documento por archivo, con su ficha y su texto, y con `output: true` genera una página por cada uno.
- **El taller de Rocío usa `fecha:` y no `date:`. ¿Por qué?**
  Respuesta: Porque `date` es un campo que Jekyll entiende, y un documento con `date` futuro no se publica; los talleres son del futuro, así que usan un nombre propio.
- **¿Qué hace `defaults` con `type: posts` y `values: layout: articulo`?**
  Respuesta: Agrega `layout: articulo` al front matter de todos los artículos que no digan otra cosa. El front matter del archivo gana sobre el default.
- **Un programa escribe `_data/catalogo.yml` cada noche. ¿Qué dos protecciones ayudan?**
  Respuesta: Un aviso en la primera línea («no editar a mano») para que nadie cambie lo que el programa va a pisar, y un contrato de campos con una revisión automática, porque un campo renombrado deja huecos sin dar error.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **normalización** de datos y qué diferencia hay entre repetir el nombre de un autor en cada artículo y guardarlo una vez en un archivo?
   Pista: busca «normalización de bases de datos» y «DRY don't repeat yourself».
2. ¿Qué diferencias hay entre YAML, JSON y CSV, y cuándo conviene cada uno?
   Pista: busca «YAML vs JSON vs CSV».
3. ¿Por qué una fecha escrita sin comillas en YAML, como `2027-02-06`, se lee como fecha y no como texto, y cuándo importa esa diferencia?
   Pista: busca «YAML timestamp» y «YAML quoted string».
4. ¿Qué es un **CMS sin cabeza** (*headless CMS*) y cómo se parece a mantener datos en un archivo del repositorio?
   Pista: busca «headless CMS static site».
5. ¿Qué es una **API web** (*Application Programming Interface*, interfaz de programación) y cómo podría una página estática, ya abierta en el navegador, pedirle datos con JavaScript?
   Pista: busca «fetch API MDN».
6. ¿Qué es un **contrato** entre un productor de datos y quien los consume, y cómo se comprueba automáticamente?
   Pista: busca «schema validation JSON Schema».

## Para saber más

### Para saber más

- [Data files](https://jekyllrb.com/docs/datafiles/) · la carpeta _data, los formatos y las subcarpetas, en inglés
- [Collections](https://jekyllrb.com/docs/collections/) · cómo declarar y usar colecciones, con output, permalink y sort_by, en inglés
- [Front matter defaults](https://jekyllrb.com/docs/configuration/front-matter-defaults/) · la clave defaults y su precedencia, en inglés
- [Liquid: filtros de Jekyll](https://jekyllrb.com/docs/liquid/filters/) · where, where_exp, sort, group_by y demás, en inglés
- [Sitio de este curso, catalogo.yml](https://github.com/aaramirez/aaramirez.github.io/blob/master/_data/catalogo.yml) · el archivo de datos del caso real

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

---

# Prompts para cambiar y revisar

*Crear una página con un asistente es la parte fácil. Lo difícil llega después: ordenar lo que ya existe sin romperlo, cambiar el diseño sin tocar el contenido y revisar lo que el asistente hizo antes de publicar. Este capítulo trae cinco pedidos más para la biblioteca de prompts del sitio (quitar duplicados, pasar contenido a datos, cambiar el diseño, auditar y revisar un cambio) y explica cómo se lee un diff, qué ve cada revisión automática y qué no. Un laboratorio simulado deja revisar un cambio con errores sembrados.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/jekyll/15-prompts-para-cambiar.html.

## Prompt para encontrar y quitar duplicados

Los prompts del capítulo 14 **crean**. Los de este capítulo **cambian** algo que ya funciona, y por eso piden más cuidado: lo que ya funciona tiene que seguir funcionando igual. Cambiar es más riesgoso que crear porque el resultado correcto, casi siempre, es *que no se note*. La página se ve igual, pero por dentro hay menos copias.

> **Imagínalo así.** Es como pedirle a un ayudante que ordene tu estudio. Si le dices «ordena», puede tirar papeles que necesitabas, mover tus herramientas y dejar todo muy bonito, pero irreconocible. Si le dices «junta las copias de la misma factura en una carpeta, no tires nada, no muevas mis herramientas y muéstrame primero la lista de lo que vas a juntar», el estudio sale más ordenado y es el mismo. Los prompts de cambiar son de este segundo tipo.

Todos los prompts de cambiar comparten una regla: **«sin cambiar lo que ve la persona que visita el sitio»**, y una comprobación que la hace verificable. Para una refactorización (*refactoring*: cambiar la estructura interna sin cambiar el resultado) esa comprobación es un `diff` (*diferencias*, lo que cambió entre dos versiones) de la carpeta `_site` antes y después: si solo cambian espacios en blanco, el aspecto y el contenido no cambiaron.

El primero busca las copias. En el capítulo 12 viste el detector de olores: el menú pegado en una página, tarjetas escritas a mano, el mismo bloque en dos lugares. Este prompt pone al asistente a buscarlas y, antes de cambiar nada, a mostrarte la lista:

### Prompt para la IA: Prompt para encontrar y quitar duplicados

```
## Contexto

Este sitio es el portafolio de Rocío Andrade (Jekyll 4.4). Lee `AGENTS.md`. Con el tiempo se pueden colar copias: el menú pegado en una página, tarjetas escritas a mano o el mismo bloque de HTML en dos lugares.

## Qué crear o cambiar

Busca duplicados en el sitio y quita los que encuentres sin cambiar lo que ve la persona que visita. Primero lista lo que encontraste (archivo y líneas) y qué pieza existente debería reemplazarlo; después haz los cambios.

## Dónde va

Los cambios van en las páginas donde está la copia; la pieza única ya existe en `_includes/`, `_layouts/` o `_data/`. Si falta una pieza, créala ahí.

## Restricciones

- No cambies el texto ni el aspecto de ninguna página.
- No agregues dependencias.
- Un cambio por duplicado, para poder revisarlos de a uno en el diff.

## Cómo se verifica

- Compara el `_site` de antes y después: `diff -r` solo debe mostrar espacios en blanco.
- `bundle exec jekyll build` sin errores ni advertencias.
- `bundle exec htmlproofer ./_site --disable-external=true` pasa.
- Busca en el código: no queda ningún `<header` con `class="cabecera"` (aunque lleve otros atributos) fuera de `_includes/cabecera.html`.
```

Tres detalles que lo hacen seguro. **«Primero lista lo que encontraste y después haz los cambios»** te da un momento para corregir al asistente antes de que toque archivos. **«Un cambio por duplicado»** permite revisar cada cambio por separado en el diff, y descartar uno sin perder los otros. Y **la verificación mide**: el `diff` de `_site` y una búsqueda concreta (la clase `cabecera` fuera de `_includes/cabecera.html`). Esa búsqueda se puede correr tú mismo en un segundo; no dependes de lo que el asistente cuente. Se busca la clase y no la etiqueta exacta a propósito: una copia con un atributo más (por ejemplo, `<header class="cabecera" style="…">`, como en la carpeta desordenada del capítulo 12) escaparía de una búsqueda literal de `<header class="cabecera">`, y con la clase no escapa.

*Diagrama: **El ciclo de pedir, mirar el diff, construir y revisar.** Cinco pasos en círculo. Uno: pedir, con un prompt de la biblioteca. Dos: el asistente cambia archivos y dice «listo». Tres: mirar el diff con `git diff --stat` y `git diff`. Cuatro: construir con `jekyll build` y revisar con `htmlproofer`. Cinco: decidir, aceptar y hacer commit, o pedir una corrección citando el archivo y la línea. Una flecha vuelve del cinco al uno. En el centro: el asistente propone; el diff, la construcción y las revisiones deciden.* ([ver el diagrama](https://aaramirez.github.io/jekyll/15-prompts-para-cambiar.html#15-diagrama-1))

## Prompt para pasar contenido repetido a un archivo de datos

La página de inicio de Rocío tiene su experiencia escrita como lista de HTML dentro de `index.md`. Si cambia de trabajo, hay que editar HTML. Pasarla a un archivo de datos la convierte en tres líneas de YAML por empleo. Es un **refactor hacia datos** (*refactoring to data*), y el prompt lo pide con las dos condiciones de siempre: el resultado se ve igual y el cambio se comprueba.

### Prompt para la IA: Prompt para pasar contenido a un archivo de datos

```
## Contexto

Este sitio es el portafolio de Rocío Andrade (Jekyll 4.4). Lee `AGENTS.md`. La experiencia laboral de Rocío está escrita como lista de HTML dentro de `index.md`. Si cambia, hay que editar HTML; quiero que sea un dato.

## Qué crear o cambiar

Pasa los tres trabajos de la línea de tiempo de `index.md` a un archivo de datos y haz que la página los genere con un `for`. Conserva el HTML resultante: las mismas clases, las fechas con `<time>`.

## Dónde va

- Los datos: `_data/experiencia.yml`, con `puesto`, `desde`, `hasta` (vacío significa «a hoy») y `descripcion`.
- La página: la sección «Experiencia» de `index.md`.

## Restricciones

- No cambies el texto ni el orden de los trabajos.
- Sin estilos en línea; las clases CSS ya existen.
- No toques otras secciones de la página.

## Cómo se verifica

- `diff` del `_site/index.html` antes y después: solo diferencias de espacios.
- `bundle exec jekyll build` sin errores ni advertencias.
- Agregar un trabajo nuevo en `_data/experiencia.yml` lo agrega a la línea de tiempo sin tocar `index.md`.
```

Mira la frase «`hasta` (vacío significa “a hoy”)». Es una decisión de diseño que el asistente no puede adivinar: cómo se escribe «sigue en este trabajo» en el dato. Sin esa línea, cada asistente inventaría la suya (`hasta: null`, `hasta: actual`, `hasta: presente`) y la plantilla tendría que adivinar cuál. Cada vez que un dato tiene un caso especial, el prompt lo dice.

La verificación tiene dos partes distintas. La primera compara lo generado antes y después, para probar que **nada cambió**. La segunda prueba que **algo mejoró**: agregar un trabajo nuevo en `_data/experiencia.yml` lo agrega a la línea de tiempo sin tocar `index.md`. Sin la segunda, el asistente podría dejar el HTML igual y entregar un archivo de datos que nadie lee.

## Prompt para cambiar el diseño sin tocar el contenido

Cambiar el color de acento o la tipografía debería ser editar unas líneas. Este es el pedido que más se estropea sin instrucciones, porque «cambia el diseño» invita al asistente a tocar de todo. El prompt lo ata a un solo archivo:

### Prompt para la IA: Prompt para cambiar el diseño

```
## Contexto

Este sitio es el portafolio de Rocío Andrade (Jekyll 4.4). Lee `AGENTS.md`. Los estilos viven en `_sass/` y los colores y tamaños, en `_sass/_variables.scss`.

## Qué crear o cambiar

Cambia el acento del sitio del terracota actual (`#b4472f`) a un verde oscuro con contraste suficiente sobre el fondo claro y sobre el fondo oscuro, y usa una tipografía de titulares sin serifas del sistema. Conserva el modo oscuro.

## Dónde va

Solo en `_sass/_variables.scss`. Si un color está repetido en otro parcial, reemplázalo por la variable.

## Restricciones

- No toques `_layouts/`, `_includes/`, `_data/` ni el contenido de las páginas.
- Sin estilos en línea ni colores escritos a pelo fuera de `_variables.scss`.
- El contraste de texto y botones debe ser de al menos 4,5:1.

## Cómo se verifica

- `git diff --stat` muestra archivos solo dentro de `_sass/`.
- `bundle exec jekyll build` sin errores ni advertencias.
- Mira el sitio con `bundle exec jekyll serve`, en modo claro y en modo oscuro del sistema.
- Los colores nuevos tienen contraste de 4,5:1 o más (comprueba al menos el botón y el enlace del menú actual).
```

La restricción central, «solo en `_sass/_variables.scss`», es la que el capítulo 8 hizo posible: si los colores y las tipografías viven en variables, cambiarlos es editar un archivo. Si el asistente toca algo más, el `git diff --stat` te lo dice enseguida. Mira cómo debería verse:

*Diagrama: **Qué archivos debería tocar el cambio.** Dos columnas con el resultado de `git diff --stat` para el prompt de diseño, que pide cambiar el acento y la tipografía solo en `_sass/_variables.scss`. A la izquierda, un diff esperado: solo ese archivo. A la derecha, uno sospechoso: ese archivo más `_sass/_cabecera.scss` (un color escrito a mano), `_layouts/base.html` (un estilo en línea), `index.md` (un texto cambiado) y `Gemfile.lock` (versiones de gemas). Cada archivo fuera de `_sass/` es una pregunta para el asistente. Las cifras son de ejemplo: lo que importa es qué archivos aparecen.* ([ver el diagrama](https://aaramirez.github.io/jekyll/15-prompts-para-cambiar.html#15-diagrama-2))

El prompt también exige un **contraste** de al menos 4,5:1 para el texto y los botones. Es la cifra mínima que piden las pautas de accesibilidad WCAG (*Web Content Accessibility Guidelines*) para texto normal, y se mide con una fórmula sobre la luminosidad de los dos colores (el laboratorio de este capítulo la calcula). Un asistente que cambia «el acento a verde» sin esa línea suele elegir un verde que se ve bien y se lee mal. Y el prompt dice «comprueba al menos el botón y el enlace del menú actual»: da una lista corta y concreta en lugar de «revisa los contrastes».

## Prompt para auditar enlaces, accesibilidad y analítica

El cuarto prompt es distinto: **no cambia nada**. Pide un informe. Es el pedido más seguro del capítulo, y por eso conviene empezar por él con un sitio que no conoces:

### Prompt para la IA: Prompt para auditar el sitio (solo lectura)

```
## Contexto

Este sitio es el portafolio de Rocío Andrade (Jekyll 4.4). Lee `AGENTS.md`. Quiero saber el estado del sitio antes de publicar, sin cambiar nada todavía.

## Qué crear o cambiar

No cambies archivos. Entrega un informe con tres secciones:

1. **Enlaces**: enlaces internos rotos, imágenes que no cargan y rutas sin `relative_url`.
2. **Accesibilidad**: imágenes sin `alt` (el texto alternativo que describe la imagen), controles de formulario sin `label`, jerarquía de títulos (un solo `h1` por página) y página sin `lang`.
3. **Analítica**: páginas del `_site` construido con `JEKYLL_ENV=production` que no tengan el contenedor de analítica, y comprobar que sin `production` no aparece.

## Dónde va

El informe va en tu respuesta, no en un archivo del repositorio. Para cada hallazgo: archivo, línea y cómo se corrige.

## Restricciones

- Solo lectura: no modifiques el código.
- Distingue lo que comprobaste con un comando de lo que supones.
- No inventes problemas: si algo está bien, dilo.

## Cómo se verifica

- Corre `bundle exec jekyll build` y `bundle exec htmlproofer ./_site --disable-external=true` y pega el resultado.
- Para la analítica: `JEKYLL_ENV=production bundle exec jekyll build` y busca `GTM-XXXXXXX` en cada HTML de `_site`.
- `git status` queda limpio al terminar.
```

Las dos restricciones que lo hacen útil. **«Solo lectura»** quita el riesgo: el peor resultado es un informe malo. Y **«distingue lo que comprobaste con un comando de lo que supones»** obliga al asistente a separar evidencia de opinión. Un informe que dice «las imágenes parecen tener `alt`» no sirve; uno que dice «`grep` no encontró ninguna `<img>` sin `alt` en `_site/`, comando y salida adjuntos» sí. Y la última línea de la verificación, «`git status` queda limpio», prueba que no tocó nada.

La parte de analítica comprueba lo que se vio en el capítulo 10: sin `JEKYLL_ENV=production` no debe aparecer ningún script de seguimiento, y con él debe aparecer en **todas** las páginas. Un sitio puede pasar la primera prueba y fallar la segunda, como la página de contacto de la carpeta desordenada.

> **Laboratorio interactivo: Revisa el diff de un cambio generado: marca lo que aceptas y lo que pides corregir**
>
> Un asistente «entregó» el cambio de diseño con ocho trozos (hunks) en seis archivos, y `jekyll build` y `htmlproofer` dieron verde. Elige para cada trozo «Acepto» o «Pido corrección» y mira el resultado: el contraste se calcula con la fórmula de WCAG y cada respuesta se explica contra `AGENTS.md` y contra el prompt. Simulado: el diff está escrito a mano con errores típicos, no salió de un modelo.
>
> Simulado: el diff es un cambio precalculado que un asistente «entregó» para el prompt `cambiar-diseno.md` (acento verde, tipografía sin serifas, solo en `_sass/_variables.scss`). No salió de un modelo real: se escribió con errores típicos. Para cada trozo (hunk) elige «Acepto» o «Pido corrección»; el laboratorio te dice si acertaste. El contraste se calcula de verdad con la fórmula de WCAG.
>
> Se usa en la página: https://aaramirez.github.io/jekyll/15-prompts-para-cambiar.html#15-lab-1

## Revisar lo que hizo el asistente: el diff, la construcción local y las revisiones automáticas

Un asistente dice «listo» con la misma seguridad cuando acertó y cuando no. No es mentira: no tiene forma de saber si el resultado es el que querías. Por eso la regla de oro del capítulo es que **el asistente propone y las comprobaciones deciden**. Hay cinco, de la más barata a la más lenta, y cada una ve algo que las otras no.

*Diagrama: **Cinco revisiones, cada una ve algo distinto.** De arriba abajo. `git diff --stat` mira el alcance: qué archivos tocó. `jekyll build` mira que el sitio se construya: errores de Liquid y de YAML. `htmlproofer` (en tu computador, en el push y en cada pull request) mira el resultado: enlaces internos rotos, imágenes que faltan o sin `alt` (texto alternativo). Lighthouse CI, en cada pull request, mide accesibilidad, SEO (*search engine optimization*: que los buscadores entiendan el sitio), rendimiento y prácticas con umbrales. La lectura del diff por una persona mira lo que ningún comando ve: el menú escrito a mano, tarjetas copiadas, un estilo en línea o un texto que cambió sin pedirlo. Un cambio entra solo si pasa todas.* ([ver el diagrama](https://aaramirez.github.io/jekyll/15-prompts-para-cambiar.html#15-diagrama-3))

**1. El diff (`git diff`)** es la primera, y la que más se salta. `git diff --stat` lista los archivos y cuántas líneas cambiaron; lee esa lista **antes** que el código, y compárala con la sección «Dónde va» del prompt. Un archivo que no esperabas es una pregunta. Después, `git diff` muestra cada línea: las que empiezan con `-` se quitaron y las que empiezan con `+` se agregaron. Lo que buscas en un sitio Jekyll es lo que las reglas de `AGENTS.md` prohíben: `style="` nuevos, rutas con `/` pegadas, un `<li>` escrito dentro de `cabecera.html`, texto cambiado, archivos de `_layouts/` que no debían tocarse.

**2. La construcción local (`jekyll build`)** dice si el sitio se arma. Atrapa errores de Liquid, plantillas que no existen y YAML roto en `_config.yml`. Pero hay una trampa que conviene conocer: **Jekyll no falla por un front matter mal escrito**. Un texto con dos puntos y sin comillas produce un aviso (`YAML Exception reading …`), la página sale sin su layout y el comando termina con código de salida 0 (*exit code*: 0 significa «sin errores»), como si todo hubiera ido bien. La opción `--strict_front_matter` lo convierte en un error: con ella, el comando termina con código 1. Es un buen candidato para la regla 7 de `AGENTS.md`: «`bundle exec jekyll build --strict_front_matter`».

**3 y 4. Las revisiones automáticas** (`htmlproofer` y Lighthouse CI) son las del capítulo 11, y tienen una ventaja sobre las anteriores: corren sin que nadie se acuerde. `htmlproofer` ve enlaces internos y recursos rotos; en el portafolio es un paso de la acción de Pages, corre también en cada pull request y detiene la publicación si falla. **Lighthouse CI** corre en cada *pull request* (la propuesta de cambio de GitHub): construye el sitio y mide cuatro páginas con umbrales, que en el portafolio son un mínimo de 0,9 en accesibilidad y SEO como error, y de 0,9 en prácticas y 0,8 en rendimiento como aviso. Así un cambio de diseño con un contraste bajo se ve en rojo en el pull request antes de aceptarlo (Lighthouse CI no impide la fusión salvo que la rama exija ese chequeo).

### Práctica (en la terminal): Un build «verde» que dejó una página rota

Vas a reproducir con una página de prueba el error de front matter que el `build` normal no detecta. Necesitas Ruby y Jekyll como en el capítulo 2 y el proyecto de ejemplo, que descargas de [portafolio.zip](https://aaramirez.github.io/jekyll/portafolio.zip). Los comandos corren en `cap15_prompts_para_cambiar/`.

1. Crea un archivo `prueba.md` en la raíz de la carpeta con este contenido (el texto de `description` lleva dos puntos y no tiene comillas):

```
---
layout: pagina
title: Prueba
description: Una prueba: con dos puntos
---

Hola, esta es una página de prueba.
```

2. Construye con el comando de siempre y mira la salida y el código de salida.

```
# Windows (PowerShell)
bundle exec jekyll build
$LASTEXITCODE

# macOS y Linux
bundle exec jekyll build
echo $?
```

3. Abre `_site/prueba/index.html` y busca la etiqueta `html` en él.
4. Construye otra vez con la opción estricta y mira el código de salida.

```
# Windows (PowerShell)
bundle exec jekyll build --strict_front_matter
$LASTEXITCODE

# macOS y Linux
bundle exec jekyll build --strict_front_matter
echo $?
```

5. Pon la descripción entre comillas (`description: "Una prueba: con dos puntos"`), guarda y construye de nuevo. Después borra `prueba.md`.

**Qué observar:** en el paso 2 hay un mensaje `YAML Exception reading …/prueba.md: mapping values are not allowed in this context`, la salida termina con «done» y el código es 0. En el paso 3, `_site/prueba/index.html` tiene solo `<p>Hola, esta es una página de prueba.</p>`, sin `<html>`, sin cabecera y sin pie: es lo que ve el lector. En el paso 4, el comando termina con un error y código 1. Con comillas, el paso 5 construye bien y la página tiene su layout. Medido en esta máquina con Jekyll 4.4.1. Moraleja: un «sin errores» no basta, y por eso el prompt de revisión le pide al asistente pegar la salida, no resumirla.

**5. La persona** es la última y la que no se reemplaza. Hay reglas que ningún comando comprueba: que el menú no se haya copiado, que una tarjeta no se haya escrito a mano, que el cambio sea el mínimo. Esa lectura se puede preparar con el quinto prompt del capítulo: pedirle a **otro** asistente (o a una sesión nueva del mismo) una segunda lectura del cambio contra las reglas, sin modificar nada.

### Prompt para la IA: Prompt para revisar un cambio que hizo el asistente

```
## Contexto

Este sitio es el portafolio de Rocío Andrade (Jekyll 4.4). Lee `AGENTS.md`. Un asistente hizo un cambio y está sin confirmar en el repositorio. Quiero una segunda lectura antes de aceptarlo.

## Qué crear o cambiar

Revisa el cambio (`git diff` y archivos nuevos) contra las reglas de `AGENTS.md`. No lo arregles: dime qué aceptarías, qué pedirías corregir y qué falta.

## Dónde va

El resultado va en tu respuesta, como lista por archivo, con una de tres etiquetas por punto: «acepto», «corregir» o «falta».

## Restricciones

- No modifiques archivos.
- Revisa cada regla de `AGENTS.md`: `relative_url`, menú en `_data/menu.yml`, sin estilos en línea, layouts que heredan de `base`, datos en `_data/`.
- Señala cambios que no se pidieron (archivos tocados de más).

## Cómo se verifica

- Corre `bundle exec jekyll build` y `bundle exec htmlproofer ./_site --disable-external=true` sobre el cambio y pega el resultado.
- Cada punto «corregir» cita el archivo y la línea.
```

Es una ayuda, no un árbitro: un asistente que revisa a otro hereda sus mismos puntos ciegos. Úsalo como una primera lectura que te ahorra tiempo, y quédate con la decisión. Fíjate en que el prompt exige que cada «corregir» cite archivo y línea, y que pega la salida de los comandos: sin eso, la revisión sería una opinión.

### Práctica (en el navegador): Lee el diff de un sitio real, commit por commit

Vas a leer cómo se ven los cambios de un sitio Jekyll de verdad. Usarás el repositorio público de `aaramirez.github.io`, el sitio donde está este curso, que se construye con la construcción clásica de GitHub Pages. No necesitas cuenta.

1. Abre [la lista de commits del repositorio](https://github.com/aaramirez/aaramirez.github.io/commits/master).
2. Elige uno cuyo mensaje empiece por «Catálogo:» y ábrelo.
3. Mira cuántos archivos cambió (GitHub lo dice arriba del diff) y cuántas líneas se agregaron y quitaron.
4. Cambia la vista entre «Unified» y «Split» con el botón de ajustes del diff, y lee cada línea con `-` y con `+`.
5. Abre otro commit de la lista y haz lo mismo. Pregúntate: ¿qué reglas de `AGENTS.md` cumple este cambio? ¿Cuál tocaría una plantilla?

**Qué observar:** los tres commits «Catálogo:» más recientes cuando lo miré para este capítulo (12 de diciembre de 2026) cambiaban un solo archivo, `_data/catalogo.yml`, con 3 a 9 líneas agregadas y de 1 a 4 quitadas. Un cambio así se revisa en un minuto: ninguno toca una plantilla, y el índice de cursos se actualiza solo. Es la misma clase de diff que debe dar «agregar un proyecto» en el portafolio de Rocío. Los commits de hoy serán otros; si el que abriste toca más de un archivo, lee primero la lista de archivos y pregúntate por qué.

## Una biblioteca de prompts del sitio, versionada en el repositorio

Los diez prompts de los capítulos 14 y 15 viven juntos en la carpeta `prompts/` del proyecto, con un `README.md` que los lista y dice cómo usarlos. No es un detalle de orden: es la idea del capítulo 13 aplicada a los pedidos.

*Diagrama: **La biblioteca de prompts del sitio.** A la izquierda, la carpeta `prompts/` con un `README.md` y diez archivos: cinco para crear (capítulo 14) y cinco para cambiar y revisar (este capítulo), todos con las mismas secciones. A la derecha, el ciclo de mejora: un asistente olvida algo, alguien mejora el prompt en un commit, se revisa como código y todos usan la versión nueva. Abajo, una nota: `prompts/` está en `exclude` de `_config.yml`, así que no se publica en el sitio.* ([ver el diagrama](https://aaramirez.github.io/jekyll/15-prompts-para-cambiar.html#15-diagrama-4))

Tres razones para tenerla. **Repetir un pedido es barato**: la próxima vez que Rocío quiera una colección, abre el archivo, cambia el nombre y lo pega. **Se mejora con evidencia**: cuando un asistente olvida algo (una ruta sin `relative_url`, un archivo de más), el arreglo no es corregir esa vez sino agregar la restricción o la comprobación al prompt, y la siguiente persona ya no cae. Y **se revisa como código**: un cambio a un prompt pasa por una *pull request*, con diff, igual que un cambio al sitio. El `README.md` de la carpeta es el índice y la forma de usarlos: elige el prompt, cambia lo específico, pégalo con el repositorio abierto, revisa el `git diff`, construye y pasa `htmlproofer`.

La biblioteca es del sitio, no de un asistente: los archivos son Markdown, se leen igual en cualquiera. Y no se publican, porque `prompts/` está en `exclude`. Si un prompt falla de manera nueva, la mejor señal de que tu `AGENTS.md` necesita una regla es que la restricción que agregarías a ese prompt vale para todos.

> **En la práctica.** En un equipo, los prompts y las instrucciones se tratan como una parte más del sitio: tienen dueño, pasan por revisión y tienen historia en Git. Cuando un cambio sale mal, la pregunta útil no es «¿qué asistente fue?» sino «¿qué regla o qué comprobación faltaba?», y la respuesta se agrega al `AGENTS.md`, al prompt o a la acción de revisión. Con el tiempo, cada error que se cometió una vez queda cubierto.

## Lo que te llevas

**El asistente propone; el diff, la construcción y las revisiones deciden.** Los prompts de cambiar piden lo mismo que los de crear (contexto, qué, dónde, restricciones, verificación) más una condición: que el sitio se vea igual y que se pueda comprobar. Cinco pedidos cubren lo habitual: quitar duplicados, pasar contenido a datos, cambiar el diseño, auditar sin tocar y revisar un cambio. Para revisar, mira primero la lista de archivos del diff, construye (mejor con `--strict_front_matter`), deja que las revisiones automáticas corran y lee lo que ningún comando ve. Y guarda los prompts en el repositorio, versionados, para que cada error se corrija una sola vez.

## Pruébate

### Pruébate

- **¿Por qué un prompt para cambiar lo existente pide una comprobación de «el sitio se ve igual»?**
  Respuesta: Porque en una refactorización el resultado correcto es que no se note: se compara `_site` antes y después y solo deben cambiar espacios en blanco. Sin esa comprobación, no hay forma de saber que el asistente no cambió algo.
- **¿Para qué sirve que el prompt de duplicados pida «primero lista lo que encontraste y después haz los cambios»?**
  Respuesta: Para que corrijas al asistente antes de que toque archivos: ves qué consideró duplicado y qué pieza propone para reemplazarlo.
- **En el prompt de pasar contenido a datos aparece «`hasta` vacío significa “a hoy”». ¿Por qué esa línea?**
  Respuesta: Porque es una decisión de diseño que el asistente no puede adivinar: cómo se escribe «sigue en este trabajo» en el dato. Sin ella, cada asistente inventaría un valor distinto.
- **El `jekyll build` terminó sin errores, pero una página salió sin cabecera ni pie. ¿Qué pudo pasar y cómo se evita?**
  Respuesta: El front matter tenía un error de YAML (por ejemplo, dos puntos en un texto sin comillas): Jekyll avisó pero terminó con código 0. Se evita construyendo con `--strict_front_matter` y leyendo la salida completa.
- **Un diff de «cambiar el color de acento» muestra cambios en `_layouts/base.html` y en `Gemfile.lock`. ¿Qué haces?**
  Respuesta: Pides corrección: el prompt limitaba el cambio a `_sass/_variables.scss`. Un archivo fuera de la carpeta pedida es una pregunta, y `Gemfile.lock` está en «qué no tocar».
- **¿Por qué `htmlproofer` en verde no basta para aceptar un cambio?**
  Respuesta: Porque revisa enlaces y recursos, no estilos en línea, menús copiados, contrastes ni textos que cambiaron. Esas reglas las ve un `grep` o quien lee el diff.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué fórmula usan las pautas WCAG para calcular el contraste entre dos colores y de dónde sale el 4,5:1?
   Pista: busca «WCAG contrast ratio formula relative luminance».
2. ¿Qué es un *pull request* y por qué una revisión humana en uno es distinta de la que hace una acción automática?
   Pista: busca «GitHub pull request review».
3. ¿Qué es la integración continua y cómo se relaciona con `htmlproofer` y Lighthouse CI?
   Pista: busca «continuous integration static site checks».
4. ¿Qué es `git diff --word-diff` y cuándo ayuda a revisar un texto en lugar de código?
   Pista: busca «git diff word-diff».
5. ¿Qué hace `git add -p` y cómo ayuda a aceptar solo parte de un cambio del asistente?
   Pista: busca «git add patch interactive».

## Para saber más

### Para saber más

- [Git: git diff](https://git-scm.com/docs/git-diff) · todas las formas de ver un cambio, en inglés
- [html-proofer](https://github.com/gjtorikian/html-proofer) · el revisor de enlaces y HTML del capítulo 11, en inglés
- [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci) · medir el sitio en cada pull request, en inglés
- [WCAG: contraste mínimo](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) · de dónde sale el 4,5:1, en inglés
- [DevOps, capítulo 3: integración continua](https://aaramirez.github.io/devops/03-integracion-continua.html) · las revisiones automáticas por debajo
- [Ingeniería de software, capítulo 11: programar con asistentes y agentes de IA](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html) · cómo revisar el código generado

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
