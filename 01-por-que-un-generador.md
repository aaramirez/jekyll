---
titulo: "Por qué un generador de sitios estáticos"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 01 de 16"
url: https://aaramirez.github.io/jekyll/01-por-que-un-generador.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
