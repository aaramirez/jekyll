---
titulo: "Prompts para cambiar y revisar"
curso: "Sitios con Jekyll y GitHub Pages"
posicion: "Capítulo 15 de 16"
url: https://aaramirez.github.io/jekyll/15-prompts-para-cambiar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
