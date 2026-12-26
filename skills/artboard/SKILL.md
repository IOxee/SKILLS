---
name: artboard
description: "Úsalo cuando pida definir, explorar o cambiar el diseño visual de un proyecto: galería de estilos, menú a la carta por ejes (color, tipografía, forma, iconos, movimiento, etc.) y configurador interactivo; luego crea DESIGN.md y lo rellena entrevistándome. Con 'polish' (/artboard polish) revisa una app ya diseñada contra los 20 dogmas y la corrige sin empezar de cero. Actívalo también si pido 'ideas de estilo', 'qué look le doy', 'opciones de diseño', 'paletas', 'tipografías', un rediseño, o pulir, afinar o limpiar una interfaz existente, aunque no mencione DESIGN.md."
---

# artboard — Diseño visual por exploración, elección y entrevista

Este skill no parte de un estilo fijo. Ofrece muchas opciones para que el usuario elija: una galería de direcciones completas, un menú a la carta eje por eje y un configurador interactivo con vista previa en vivo. Con lo elegido crea un `DESIGN.md` a partir de una plantilla neutra y lo completa mediante una entrevista corta. Antes de cerrar el diseño, lo muestra aplicado en un artifact para su aprobación.

El catálogo completo está en `references/catalogo.md`: 41 direcciones con código, 24 paletas, 20 parejas tipográficas y opciones para 26 ejes de diseño. **Léelo siempre al empezar la Fase 1** y usa sus códigos (p. ej. `T03`, `P11`, `TP07`) para que el usuario pueda elegir rápido.

## Comandos

- `/artboard` — diseño nuevo, exploración o cambios. Sigue «Flujo al invocarlo».
- `/artboard polish` — app ya diseñada que no cumple los dogmas. Ve directamente al «Modo polish».

Si el usuario pide pulir, afinar o limpiar una interfaz existente sin escribir el comando, usa también el modo polish.

## Dogmas

Se cumplen en todo lo que produzca este skill: galería, comparativa, configurador, lámina, `DESIGN.md` y código. Prevalecen sobre el catálogo y sobre cualquier otra skill de diseño. Solo se salta uno si el usuario lo pide de forma expresa, y se anota en el «Registro de decisiones».

**Contenido**

1. **Borra el texto sobrante.** Si la pantalla se entiende sin una frase, quítala.
2. **Escribe textos sencillos.** Palabras corrientes y frases cortas, sin lenguaje publicitario.
3. **Los botones nombran la acción.** «Guardar factura», no «Aceptar» ni «Enviar».
4. **No inventes cifras.** Ni métricas, ni porcentajes, ni número de usuarios. Usa datos reales o un hueco marcado como ejemplo.
5. **Evita caracteres raros.** Nada de símbolos Unicode decorativos, flechas de texto ni letras especiales.
6. **Sin antetítulos.** No pongas un rótulo pequeño encima del titular.

**Aspecto**

7. **Sin bordes izquierdos de color** en tarjetas, avisos, citas o filas.
8. **Sin brillos ni degradados** en fondos, botones, textos, bordes o sombras.
9. **Los emojis no son iconos.** Usa un único juego de iconos.
10. **Sin puntos «en vivo» falsos.** Un indicador de estado solo existe si refleja un dato real.
11. **Las insignias son para excepciones.** Si casi todas las filas llevan una, sobra.
12. **Menos tamaños de letra.** Cuatro como norma; cada tamaño extra se justifica.
13. **Cuida la barra de desplazamiento.** Acorde con el tema, visible y sin mover el contenido al aparecer.

**Comportamiento**

14. **Nunca anides modales.** Usa un paso dentro del mismo modal, un panel o una página.
15. **Sin saltos de diseño.** Reserva el espacio de imágenes, fuentes, errores y contenido que carga.
16. **Toda la fila es pulsable** si lleva a un detalle, con foco de teclado y sin bloquear sus botones internos.
17. **Un solo esqueleto de carga.** Un único componente, con la misma geometría que el contenido final.
18. **Reutiliza componentes.** Antes de crear uno, busca si existe o si basta con una variante.

**Proceso**

19. **Estudia aplicaciones reales.** Mira cómo resuelven el mismo problema antes de proponer.
20. **Critícalo y borra más.** Tras cada diseño, revísalo con ojo crítico y elimina otra ronda de elementos.

## Flujo al invocarlo

1. **Localizar `DESIGN.md`.** Busca `DESIGN.md` (o `design.md`) en la raíz del proyecto y en `docs/`.
   - Si **no existe**: créalo en la raíz con la plantilla de la sección «Plantilla», sin modificarla. Di dónde lo has creado. Continúa con la Fase 1.
   - Si **existe con `Estado: PLANTILLA`** y la tabla «Selección por ejes» vacía: empieza por la Fase 1.
   - Si **existe con `Estado: PLANTILLA`** y con selección hecha: continúa la Fase 2 desde la primera sección incompleta.
   - Si **existe y está cerrado** (sin aviso ni campos `<...>`): usa el modo «Cambios posteriores». Si no tiene la sección «Dogmas», avisa en una frase y ofrece antes el «Modo polish».
2. Ejecuta la fase que toque inmediatamente, sin esperar a que el usuario lo pida.

## Fase 1 · Exploración y elección

### 1.1 Leer el proyecto

Lee README, estilos existentes, tokens, componentes y textos de la interfaz. Resume en 3 líneas qué es el proyecto, para quién y qué se deduce ya (plataforma, librería de UI, estilo actual). No preguntes lo que puedas ver en el código.

Estudia después 2-3 aplicaciones reales que resuelvan el mismo problema, con búsqueda web si está disponible. Resume en una línea por aplicación qué patrón aprovechar. Aprende de su estructura y comportamiento; no copies su marca ni su aspecto. Si no has podido consultarlas, dilo.

### 1.2 Elegir cómo explorar

Pregunta con la herramienta de opciones (un solo turno):

- **Galería** — ver muchas direcciones completas y quedarse con favoritas. (Recomendada si no tiene una idea clara.)
- **A la carta** — elegir eje por eje: tema, paleta, tipografía, forma, iconos, fondo, movimiento…
- **Configurador** — una página interactiva con todos los ejes y vista previa en vivo.
- **Sorpréndeme** — 4 direcciones muy distintas elegidas por el agente.

Opcionalmente, en el mismo turno, hasta 2 preguntas de filtro: sensación buscada y densidad de información. Usa las respuestas para ordenar y filtrar, nunca para ocultar el resto del catálogo: el usuario siempre puede pedir «ver todo».

### 1.3 Modo galería

1. Publica `design-gallery.html` (ver «Artifacts»): todas las direcciones del catálogo como tarjetas con mini vista previa, agrupadas por familia, con filtros por familia, tema y sensación, y el código visible en cada tarjeta. Si el usuario filtró en 1.2, ordena primero las que encajan y márcalas como sugeridas, pero muestra todas.
2. Pide que responda con los códigos de sus favoritas (2-6), p. ej. «C01, T03, A04».
3. Publica `design-directions.html` en modo comparativa con las elegidas sobre la misma pantalla de ejemplo del proyecto.
4. Pregunta: elegir una, mezclar, descartar alguna y añadir otras, o pasar a ajustar ejes de una.

### 1.4 Modo a la carta

1. Recorre los ejes del catálogo en el orden de «Menú de ejes», en bloques de 3-4 ejes por turno.
2. Para cada eje:
   - Si tiene 4 opciones o menos, usa la herramienta de opciones.
   - Si tiene más, muestra la lista con códigos en texto (una línea por opción, con descripción de 5-10 palabras) y pide el código. Marca 1-2 como recomendadas según lo ya elegido y di por qué en una frase.
   - Permite siempre «otra cosa» y «decide tú».
3. Para paletas y tipografías, publica o actualiza `design-directions.html` con las candidatas en muestras reales antes de pedir la elección.
4. Cada 2-3 bloques, actualiza la vista previa con lo elegido hasta ahora para que vea cómo evoluciona.
5. Avisa de inmediato si dos elecciones chocan (p. ej. neumorfismo con AAA de contraste, pixel art con densidad ultra) y propone cómo resolverlo.

### 1.5 Modo configurador

1. Publica `design-configurator.html` (ver «Artifacts»): un panel con un selector por cada eje del catálogo y una vista previa en vivo de una pantalla de ejemplo del proyecto. Incluye botones para cargar cualquier dirección del catálogo como punto de partida y para aleatorizar ejes no bloqueados.
2. La página genera un bloque de texto con la selección, en este formato exacto, y lo muestra en un `<textarea>` con botón «Copiar»:
   ```
   artboard-config v1
   base: <código de dirección o ninguna>
   tema: <...>
   paleta: <código o hex>
   ...
   ```
3. Pide al usuario que pegue el bloque en el chat. Al recibirlo, valídalo (ejes conocidos, valores existentes, contraste) y pasa a 1.7.

### 1.6 Modo sorpréndeme

Elige 4 direcciones de familias distintas que difieran en al menos tres ejes, publica la comparativa y sigue como en el paso 4 de la galería.

### 1.7 Mezcla y cierre de la elección

- **Mezclar:** pregunta qué eje toma de cada dirección (p. ej. «paleta de A04, tipografía de E02, forma de C01»), comprueba coherencia y contraste, avisa si chirría y añade la mezcla como nueva columna en la comparativa.
- **Ajustar una dirección:** toma sus valores como base y ofrece cambiar ejes concretos con el menú a la carta.
- **Ver más:** propone direcciones nuevas que no repitan los ejes descartados; pregunta brevemente qué no gustó.
- Repite hasta que haya una selección completa de ejes.

### 1.8 Registrar

En `DESIGN.md`: rellena la tabla «Selección por ejes», el nombre del estilo en el título, `Dirección base` y la sección «Idea». Adapta la plantilla a la elección (añade tokens propios como `blur` si hacen falta, quita `shadow` si no hay elevación) y di qué cambias. Añade al «Registro de decisiones» la elección, las direcciones descartadas y su motivo.

## Fase 2 · Concreción sección a sección

1. Recorre las secciones de `DESIGN.md` en orden. Lo ya elegido en la Fase 1 se confirma en una línea; solo se pregunta lo que falte (valores exactos, estados, casos límite). Máximo 3-4 preguntas por turno.
2. **Las opciones deben ser alternativas reales.** Incluye la coherente con la selección (recomendada, con motivo) y al menos una que cambie el resultado. Admite siempre «otra cosa». Si duda entre dos opciones visuales, ofrece verlas lado a lado.
3. Tras cada sección confirmada, **edita `DESIGN.md`**:
   - Sustituye los campos `<...>` por valores concretos (hex, px, em, ms, nombres de token).
   - Añade o quita filas de tablas según haga falta.
   - Añade una línea al «Registro de decisiones»: fecha · sección · decisión → motivo.
   - Muestra el diff o el bloque resultante en pocas líneas.
   - No toques secciones aún no tratadas, salvo para corregir incoherencias (avisa antes).
4. Reglas de calidad:
   - Todo valor concreto; nada de «un azul suave».
   - Contraste: texto normal ≥ 4,5:1, texto grande e iconos ≥ 3:1 (o AAA si se eligió: 7:1 y 4,5:1). Si falla, ajusta lo mínimo y di qué cambió.
   - Avisa en cuanto detectes contradicciones entre secciones o con la selección por ejes.
   - Si una sección no aplica, propón eliminarla.
   - Ninguna opción ni valor incumple los dogmas. Si el usuario elige algo que choca, dilo en una frase y ofrece la alternativa más cercana.
5. **No escribas código de la aplicación** hasta que el usuario diga que se cierra el diseño.
6. **Vista previa intermedia (opcional):** tras cerrar Tema, Color y Tipografía, ofrece actualizar la lámina.
7. **Antes de confirmar el diseño** (antes de quitar `Estado: PLANTILLA`), es obligatorio mostrarlo:
   1. Prepara la lámina completa `design-preview.html`, critícala contra los 20 dogmas, borra lo que sobre y publícala. Di en una línea qué has quitado.
   2. Pregunta si lo aprueba o qué quiere cambiar (aprobar, ajustar color, ajustar tipografía, ajustar forma o componentes, otra cosa).
   3. Si pide cambios: edita `DESIGN.md`, registra la decisión, **republica el mismo artifact** y vuelve a preguntar. Repite hasta que apruebe.
   4. Solo tras la aprobación explícita: quita el aviso `Estado: PLANTILLA`, pasa esta lista y márcala:
      - Contraste de cada par texto/fondo en cada tema definido.
      - Todo token mencionado está definido en la tabla.
      - Cada estado se distingue sin depender solo del color.
      - Hay regla de movimiento reducido.
      - La tabla de migración cubre las clases antiguas más usadas (si hay estilo anterior).
      - La lámina coincide con los valores de `DESIGN.md`.
      - Se cumplen los 20 dogmas, revisados uno a uno; toda excepción pedida por el usuario está registrada.
   5. Propón un plan de implementación: tokens y tema, tipografía, componentes base, elemento principal, migración de pantallas, limpieza, pruebas.

## Artifacts

Objetivo: que el usuario vea las opciones aplicadas, no solo tablas de valores.

**General.** Usa la herramienta Artifact. Antes de escribir cualquier página, lee la skill `frontend-design`. Cada página es un único HTML autocontenido en `/mnt/user-data/outputs/`. Usa un archivo por tipo para conservar cada URL y republica la misma ruta al actualizar. En la primera publicación pasa `favicon` 🎨 y mantenlo.

| Archivo | Uso |
| --- | --- |
| `design-gallery.html` | Galería de todas las direcciones |
| `design-directions.html` | Comparativa de finalistas, paletas o tipografías candidatas |
| `design-configurator.html` | Configurador interactivo por ejes |
| `design-preview.html` | Lámina de estilo final |
| `design-polish.html` | Antes y después del modo polish |

**Fuentes.** Solo desde Google Fonts. En galería y configurador, carga las familias de forma perezosa (solo las visibles o seleccionadas) para no cargar 40 fuentes a la vez. Si una fuente no existe allí, usa una alternativa del mismo estilo y dilo. Todo el CSS y JS va inline; sin otros CDN ni scripts externos.

**Galería.** Rejilla responsive de tarjetas; cada una con código, nombre, frase de carácter, paleta en muestras, titular y texto en sus fuentes, un botón y una tarjeta en miniatura con su forma y elevación. Filtros por familia, tema (claro/oscuro) y sensación. Al pulsar una tarjeta se amplía con una pantalla de ejemplo. Botón para marcar favoritas que va componiendo la lista de códigos en un `<textarea>` copiable.

**Comparativa.** Pestañas o columnas (pestañas en móvil), una por opción, con la misma pantalla de ejemplo del proyecto y una fila de muestras: paleta con hex, titular y texto, botones, tarjeta, campo. Indicador de la recomendada.

**Configurador.** Panel lateral con un control por eje (selects, radios, deslizadores para radios, densidad, saturación y escala), candado por eje, botones «cargar dirección» y «aleatorizar no bloqueados», conmutador claro/oscuro, ratios de contraste en vivo con aviso si fallan, y el bloque `artboard-config v1` actualizado en un `<textarea>` con botón «Copiar» (con `try/catch`; si el portapapeles falla, el usuario copia del textarea). Guarda la selección en `localStorage` con `try/catch` para no perderla al recargar.

**Lámina final.** Generada **solo con los valores de `DESIGN.md`**; tokens como variables CSS en `:root` por tema, con `@media (prefers-color-scheme: dark)` y conmutador manual. Lo no decidido se muestra con valor neutro marcado «sin decidir». Contenido mínimo:
- Conmutador de tema si aplica.
- Tabla de tokens con muestras, hex y ratio de contraste de los pares principales.
- Acento o color por entidad con texto e icono encima.
- Tipografía por rol con textos reales del proyecto.
- Forma: tarjeta, botones, campo, chip, avatar o píldora, menú o diálogo flotante.
- Estados funcionando con CSS: hover, pulsado, foco, deshabilitado, error, éxito.
- Elemento principal o componentes clave en todos sus estados.
- Iconografía, fondo o textura e ilustración elegidos, si aplican.
- Movimiento: demo de las animaciones, detenida con `prefers-reduced-motion`.
- Una pantalla de ejemplo compuesta.

**Antes y después (polish).** Las pantallas principales de la app, cada una con conmutador «Antes / Después» y la lista de dogmas corregidos en ella. «Antes» reproduce el estado real, con sus fallos; es la única excepción a los dogmas.

**Dogmas.** Las propias páginas también los cumplen, incluidos sus controles, tarjetas, textos y barra de desplazamiento. Repásalos antes de cada publicación.

**Límites.** No imites marcas, logos ni productos reales de terceros. No publiques datos sensibles: usa textos de ejemplo genéricos.

**Entrega.** Tras publicar, di en una frase qué muestra la página. No pegues la URL salvo que la pida.

## Secciones y preguntas guía (Fase 2)

- **Contexto y encargo:** qué es, quién lo usa, plataformas; si es rediseño, qué falla y qué se conserva (estructura, animaciones, textos, pruebas e2e).
- **Idea:** se rellena desde la selección; confirma tres adjetivos, lo prohibido y quién pone el color.
- **Tema:** modos, sigue al sistema, selector manual y dónde se guarda, cómo evitar parpadeo inicial, técnica de tokens, valores por rol.
- **Color:** estrategia, acento, color encima del acento, color por entidad, firma visual.
- **Tipografía:** familias y rol, ejes variables, escala, interletraje, mayúsculas en rótulos, tamaño mínimo, capitalización.
- **Forma:** contorno, radios, elevación, densidad, estados, superficies flotantes, separadores.
- **Componentes:** navegación, botones, campos, tablas, tarjetas, elemento principal con estados.
- **Iconografía e imagen:** estilo de iconos, grosor, tamaño; ilustración, fotografía, fondo y textura.
- **Movimiento:** qué se anima, duraciones, curvas, micro-interacciones, `prefers-reduced-motion`.
- **Texto y tono:** textos intocables, tono, persona, exclamaciones, emojis, errores y estados vacíos.
- **Migración (si hay estilo anterior):** clases antiguas más usadas, equivalencias, eliminaciones.
- **Referencia y proceso:** rutas de componentes y tokens, artifacts publicados, documento de decisiones.

## Modo «Cambios posteriores» (diseño ya cerrado)

1. Di qué secciones, tokens y componentes afecta.
2. Si el cambio es amplio («quiero otro aire», «se ve anticuado»), ofrece volver a la Fase 1 en cualquiera de sus modos, bloqueando lo que el usuario quiera conservar.
3. Si es puntual, ofrece las opciones del eje afectado desde el catálogo (con códigos) y una recomendada.
4. Propón el cambio con valores concretos y comprueba contraste si toca color.
5. **Si el cambio es visual:** actualiza la lámina con la propuesta y pide aprobación antes de editar `DESIGN.md`.
6. Tras la confirmación: edita `DESIGN.md` (incluida la tabla «Selección por ejes»), registra la decisión y lista los archivos de código a actualizar, sin tocarlos hasta que lo pida.

## Modo polish (`/artboard polish`)

Para apps ya diseñadas, con o sin `DESIGN.md`. Se conserva la identidad: paleta, tipografía, forma, estructura y funciones. Solo cambia lo que incumple un dogma.

1. **Inventario.** Lee `DESIGN.md` si existe, los tokens, los componentes y las pantallas principales. Si puedes ejecutar la app, captura las pantallas; si no, trabaja desde el código y dilo.
2. **Revisión.** Comprueba los dogmas 1 a 18 uno a uno y entrega una tabla: dogma · dónde falla (archivo y línea o pantalla) · corrección · alcance (token, componente o pantalla). Agrupa los repetidos. Los que se cumplen van juntos en una línea. Lo que no hayas podido comprobar se marca «sin comprobar», nunca como cumplido.
3. **Estudio y poda.** Mira 1-2 aplicaciones reales del mismo tipo (dogma 19) y propón una ronda extra de cosas que borrar (dogma 20), separada de los fallos.
4. **Conflictos con la identidad.** Si un rasgo reconocible de la app incumple un dogma (por ejemplo, un degradado de marca o un brillo), no lo cambies por tu cuenta: ofrece la versión plana más cercana y dejarlo como excepción.
5. **Antes y después.** Publica `design-polish.html` y pregunta: aplicar todo, elegir por dogma o ajustar algo. No toques el código hasta tener respuesta.
6. **`DESIGN.md`.** Si existe, añade la sección «Dogmas», corrige los valores que choquen y registra las decisiones. Si usa un código que ya no está en el catálogo, conserva sus valores válidos y escribe «propio» en la columna de código. Si no existe, créalo con la plantilla y rellénalo con lo que ya hay en el código, sin entrevista; pregunta solo lo que no se pueda deducir.
7. **Aplicar.** De lo más general a lo más concreto: tokens, componentes compartidos, pantallas, textos. Sigue el modo «Aplicar al código». No cambies lógica ni datos, y respeta los textos intocables.
8. **Cierre.** Repite la revisión y di en pocas líneas qué se ha corregido, qué queda como excepción y qué está sin comprobar.

En plataformas que no son web (WPF, móvil, interfaces de juego), aplica la intención de cada dogma con los recursos propios de la plataforma, por ejemplo estilos y plantillas compartidos en XAML.

## Modo «Aplicar al código»

Sigue el plan de implementación, un paso por vez. En cada paso di qué archivos vas a tocar, hazlo, ejecuta lint/tests/build y reporta el resultado. No cambies textos ni etiquetas accesibles marcados como intocables. Antes de crear un componente, busca uno reutilizable en el proyecto. Al terminar cada paso, revisa lo hecho contra los dogmas y corrige lo que falle.

## Reglas generales

- No hagas commit salvo que el usuario lo pida. Si hubiera que hacerlo, no añadas al agente como coautor.
- Tono directo y conciso. Idioma: el del usuario (español o inglés; nunca catalán).
- Frases en tipo oración, sin exclamaciones.

## Plantilla

Crea `DESIGN.md` con exactamente este contenido cuando no exista. Los nombres de token son neutros; adáptalos a la selección.

````markdown
# Diseño visual de <Proyecto> — «<Nombre del estilo>»

> Estado: PLANTILLA. Las secciones con `<...>` están sin decidir. El agente las rellena durante la exploración
> y la entrevista, y elimina este aviso cuando todo esté confirmado.

**Dirección base:** <código y nombre, mezcla, o «a la carta»>
**Direcciones descartadas:** <códigos y motivo breve>

<Dónde se aplica (web, móvil, escritorio), qué sustituye y qué plataformas lo adoptarán después.>

## Selección por ejes

| Eje | Elección | Código |
| --- | --- | --- |
| Tema | <...> | <...> |
| Neutros | <...> | <...> |
| Estrategia de color | <...> | <...> |
| Paleta | <...> | <...> |
| Saturación | <...> | <...> |
| Tipografía | <...> | <...> |
| Escala tipográfica | <...> | <...> |
| Rótulos y capitalización | <...> | <...> |
| Cifras | <...> | <...> |
| Radios | <...> | <...> |
| Contorno | <...> | <...> |
| Elevación | <...> | <...> |
| Densidad | <...> | <...> |
| Layout | <...> | <...> |
| Navegación | <...> | <...> |
| Botones | <...> | <...> |
| Campos | <...> | <...> |
| Tablas y datos | <...> | <...> |
| Iconografía | <...> | <...> |
| Ilustración e imagen | <...> | <...> |
| Fondo y textura | <...> | <...> |
| Movimiento | <...> | <...> |
| Micro-interacciones | <...> | <...> |
| Tono del texto | <...> | <...> |
| Emojis | <...> | <...> |
| Accesibilidad | <...> | <...> |

## Dogmas

- **Contenido:** sin texto sobrante; textos sencillos; los botones nombran la acción; sin cifras inventadas; sin caracteres raros; sin antetítulos.
- **Aspecto:** sin bordes izquierdos de color; sin brillos ni degradados; los emojis no son iconos; sin puntos «en vivo» falsos; insignias solo para excepciones; pocos tamaños de letra; barra de desplazamiento cuidada.
- **Comportamiento:** sin modales anidados; sin saltos de diseño; fila entera pulsable; un solo esqueleto de carga; componentes reutilizados.
- **Proceso:** estudiar aplicaciones reales; criticar el resultado y borrar más.

Excepciones aprobadas: <ninguna, o dogma y motivo>

## Idea

<Metáfora o referencia, carácter en tres adjetivos y quién pone el color: la interfaz, la marca o el contenido.>

Queda fuera del nuevo estilo:

- <Superficies, efectos o recursos que se descartan>
- <...>

## Tema

<Modos, sigue al sistema o no, selector manual y dónde se guarda, cómo se aplica antes del primer pintado, técnica de tokens.>

| Token          | Claro    | Oscuro   | Uso                                  |
| -------------- | -------- | -------- | ------------------------------------ |
| `bg`           | `<#...>` | `<#...>` | Fondo de página                      |
| `surface`      | `<#...>` | `<#...>` | Tarjetas, paneles, campos, menús     |
| `surface-alt`  | `<#...>` | `<#...>` | Superficies elevadas o destacadas    |
| `text`         | `<#...>` | `<#...>` | Texto principal, iconos              |
| `text-muted`   | `<#...>` | `<#...>` | Texto secundario                     |
| `text-subtle`  | `<#...>` | `<#...>` | Metadatos, marcadores de posición    |
| `border`       | `<#...>` | `<#...>` | Contorno de componentes              |
| `divider`      | `<#...>` | `<#...>` | Separadores finos                    |
| `accent`       | `<#...>` | `<#...>` | Acción principal, foco, selección    |
| `on-accent`    | `<#...>` | `<#...>` | Texto e iconos sobre el acento       |
| `danger`       | `<#...>` | `<#...>` | Errores y acciones destructivas      |
| `warning`      | `<#...>` | `<#...>` | Avisos                               |
| `success`      | `<#...>` | `<#...>` | Confirmaciones                       |
| `<extra>`      | `<#...>` | `<#...>` | <Token propio: sombra, desenfoque> |

Contraste exigido: <AA: texto normal ≥ 4,5:1, texto grande e iconos ≥ 3:1 | AAA: 7:1 y 4,5:1>.

### Color de acento / por entidad

<Estrategia elegida. Se usa como relleno, texto, contorno o sombra. Qué color va encima.>

| <Entidad> | Clave   | Color    |
| --------- | ------- | -------- |
| <...>     | `<...>` | `<#...>` |

<Variable global del acento, valor por defecto y cómo se sobrescribe por sección.>

**Firma de la app:** <el detalle visual que hace reconocible el producto>.

## Tipografía

| Rol             | Familia | Peso y tamaño | Uso     |
| --------------- | ------- | ------------- | ------- |
| Titulares       | `<...>` | `<...>`       | `<...>` |
| Texto           | `<...>` | `<...>`       | `<...>` |
| Datos y rótulos | `<...>` | `<...>`       | `<...>` |

<Escala, interletraje, mayúsculas en rótulos, capitalización del texto de interfaz, tamaño mínimo.>

## Forma

- **Contorno:** <grosor, estilo y token, o sin contorno>
- **Esquinas:** <radios por tipo: controles, tarjetas, píldoras>
- **Elevación:** <tipo y valores>
- **Densidad:** <espaciado base y escala, altura de controles>
- **Interacción:** <hover, pulsado, foco, deshabilitado>
- **Superficies flotantes:** <menús, diálogos, toasts; fondo de diálogos>
- **Separadores internos:** <grosor y token>

## Componentes

- **Navegación:** <tipo y estados>
- **Botones:** <variantes y estados>
- **Campos:** <estilo, etiquetas, error>
- **Tablas y datos:** <estilo de filas, cifras, ordenación>
- **<Elemento principal>:** <aspecto y estados (activo, inactivo, bloqueado, seleccionado)>

## Iconografía e imagen

- **Iconos:** <estilo, grosor, tamaños, origen>
- **Ilustración y fotografía:** <estilo o ninguna>
- **Fondo y textura:** <tipo, opacidad, dónde se usa>

## Movimiento

<Qué se anima, duraciones y curvas por tipo, micro-interacciones. Comportamiento con `prefers-reduced-motion`.>

## Texto y tono

<Textos y etiquetas intocables (e2e, SEO, traducciones). Tono, persona gramatical, exclamaciones, emojis, errores y estados vacíos.>

## Tabla de migración

<Solo si hay estilo anterior. Eliminar la sección si no aplica.>

| Antes     | Ahora     |
| --------- | --------- |
| `<viejo>` | `<nuevo>` |

## Referencia

<Rutas de componentes y tokens, artifacts publicados (galería, comparativa, configurador, lámina, polish), documento de decisiones.>

## Registro de decisiones

<El agente añade una línea por decisión: fecha · sección · decisión → motivo.>

- <aaaa-mm-dd · Sección · decisión → motivo>
````
