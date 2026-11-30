# obs-loving-spies

*Gun-barrel intro, blood drip and silhouette titles for OBS.*

Shaders para **OBS Studio** inspirados en las intros clásicas de películas de espías: la toma a través del cañón de una pistola, la sangre que escurre desde arriba y los créditos con siluetas sobre tinta líquida.

*[English below](#english)*

<sub>Las animaciones de este README son simulaciones aproximadas de los shaders con una figura de ejemplo; en OBS algunos detalles varían. / The animations are approximate simulations of the shaders.</sub>

## Requisitos

- OBS Studio
- Plugin [obs-shaderfilter](https://github.com/exeldro/obs-shaderfilter)

## Shaders

| Archivo | Qué hace |
|---|---|
| `canon.shader` | La secuencia completa del cañón: un punto blanco cruza la pantalla dejando sombras, se abre y deja ver la fuente dentro del cañón estriado, que se desliza al centro, escurre sangre, la boca se cierra y al final se abre a pantalla completa. |
| `sangre.shader` | Solo la cortina de sangre: chorros que crecen cada uno a su ritmo con gota en la punta, orilla que ondula y gotas que caen. Sirve como transición sobre cualquier fuente; puede quedarse cubriendo o escurrir y salir por abajo. |
| `sangre-transicion.shader` | La misma sangre como **transición** de escena: cubre la escena actual, cambia a la nueva mientras todo está cubierto y escurre por abajo. |
| `titulos.shader` | Fondo de tinta líquida (negro, rojo y dorado) con la fuente convertida en silueta, resplandor en el contorno y caleidoscopio opcional. |

## Instalación

1. Descarga los archivos `.shader` (o clona el repo).
2. En OBS, clic derecho sobre la fuente o escena → **Filtros** → **+** → **User-defined shader**.
3. Activa **Load shader text from file** y elige el archivo `.shader`.
4. Ajusta los parámetros.

## Cañón (`canon.shader`)

![Puntos blancos, el cañón estriado sigue a la figura, escurre la sangre y la boca se abre a pantalla completa](images/canon.gif)

Aplícalo a la fuente que debe verse dentro del cañón (tu cámara o la escena completa). Si la fuente tiene transparencia, por ejemplo una cámara con quitado de fondo, dentro de la boca se ve sobre blanco como en el clásico; el color se cambia en **inner_bg**.

| Progreso | Qué pasa |
|---|---|
| 0–24 % | Un punto blanco, del tamaño de la boca cerrada, cruza la pantalla de izquierda a derecha. Va dejando sombras fijas iguales a él; cada una se apaga en 50 ms cuando deja la siguiente |
| 24–32 % | Al tocar la orilla derecha, la última sombra se apaga y el punto se ensancha hasta el Radio de la boca: adentro la fuente, afuera el cañón |
| 30–55 % | El cañón se desliza hasta el centro, como si siguiera a la fuente |
| 32–60 % | El cañón gira y se bambolea |
| 60–76 % | Escurre la sangre |
| 76–88 % | El cañón cae y tiembla; la boca se cierra |
| 88–97 % | El círculo se abre a pantalla completa (o funde a negro) |

| Parámetro | Efecto |
|---|---|
| Reproducir en bucle | Repite la secuencia sola. Apágalo para controlar el Progreso a mano o con el script |
| Duración | Segundos que dura la secuencia completa |
| Centro X/Y, Radio de la boca | A dónde llega la boca del cañón y qué tan grande es |
| Tamaño del punto y de la boca cerrada | Un solo control para los dos: el punto del inicio y el círculo al que se cierra la boca después de la sangre, en % del Radio de la boca (40 por defecto) |
| Punto blanco / Sombras del punto | El punto que cruza al inicio y cuántas sombras deja, repartidas a lo ancho (0 = ninguna) |
| Estrías / Torsión / Giro | Número de estrías, cuánto se tuercen en espiral y velocidad de giro |
| Profundidad | Contraste de los anillos de maquinado y oscurecimiento hacia la orilla |
| Bamboleo | Cuánto se mueve el cañón como si siguiera a alguien |
| Sangre / Opacidad / Largo / Ancho de los chorros | La cortina roja de la mitad de la secuencia. Con opacidad menor a 1 la fuente se transparenta a través de la sangre. El ancho cambia el grosor de los chorros y las gotas (y qué tan separados están) |
| Movimiento de la sangre | Qué tanto ondula, se arrastra y gotea (0 = quieta) |
| Fusión de la sangre | Cómo se mezcla la sangre con lo que hay debajo, como en Photoshop (ver abajo) |

## Sangre (`sangre.shader`)

![La sangre cubre la escena y escurre hacia abajo dejándola limpia](images/sangre.gif)

<sub>Con <b>Escurrir al final</b> activado.</sub>

| Parámetro | Efecto |
|---|---|
| Duración / Progreso | Igual que en el cañón |
| Opacidad | 1 tapa la fuente por completo; con menos, se transparenta |
| Largo / Ancho de los chorros | Qué tanto se adelantan los chorros al resto y qué tan gruesos son |
| Variación (semilla) | Cambia el dibujo de los chorros |
| Movimiento | Qué tanto ondula la orilla, se arrastran las puntas y caen gotas sueltas (0 = quieta). Sigue vivo aunque detengas el Progreso |
| Escurrir al final | La sangre sigue bajando y sale por abajo, dejando la fuente limpia |
| Dirección | Hacia dónde corre el líquido, en grados: 0 = cae, 90 = a la derecha, 180 = sube, 270 = a la izquierda; cualquier valor intermedio va en diagonal. Los chorros, las gotas que se desprenden y el escurrido siguen esa dirección, así que sirve para cualquier líquido (o para terror: sangre que sube) |
| Fusión de la sangre | Cómo se mezcla la sangre con la fuente (ver abajo) |

### Fusión de la sangre

Todos los shaders con sangre tienen los mismos métodos de fusión, con las fórmulas de Photoshop:

| Modo | Cómo se ve |
|---|---|
| Normal | Sangre sólida que tapa lo de abajo |
| Multiplicar | Mancha translúcida: lo claro se tiñe de rojo, lo oscuro casi no cambia |
| Oscurecer | Parecido a Multiplicar, pero solo oscurece donde la sangre es más oscura |
| Subexponer color | Muy contrastado: lo claro queda rojo intenso, el resto casi negro |
| Superponer / Luz suave | Tinte rojizo suave que respeta luces y sombras |
| Luz fuerte | Como Normal en las sombras, pero las zonas claras quedan rojo vivo |
| Color | Pinta de rojo conservando la luz de la fuente |
| Trama (Screen) | Solo aclara: un brillo rojizo que se nota en lo oscuro y desaparece en lo claro. Con un color de sangre más claro se ve más |

### Como transición de escena (`sangre-transicion.shader`)

Es la misma sangre, pero como **transición**, no como filtro: se dispara sola al cambiar de escena. Baja sobre la escena actual hasta cubrirla, cambia a la escena nueva mientras todo está cubierto y escurre por abajo dejando ver la nueva.

1. En el panel **Transiciones de escena** → **+** → **User-defined shader**.
2. **Load shader text from file** y elige `sangre-transicion.shader`.
3. Pon una duración de 2–4 s.

Tiene los mismos parámetros que `sangre.shader`, menos Progreso, Duración y Escurrir al final (como transición siempre escurre). Agrega **Tiempo cubierta a la mitad**: qué parte de la transición se queda la pantalla cubierta antes de escurrir (10 % por defecto). Con una fusión distinta de Normal u Opacidad menor a 1 se nota el cambio de escena debajo de la sangre; ahí conviene subir ese tiempo, porque el cambio se funde dentro de él.

## Títulos con siluetas (`titulos.shader`)

![Tinta líquida roja y dorada con la figura y el texto convertidos en silueta](images/titulos.gif)

La silueta sale de la **transparencia** de la fuente: funciona mejor con una cámara con quitado de fondo, chroma key o un PNG. Si tu fuente no tiene transparencia, activa **Silueta por brillo** y ajusta el umbral.

| Parámetro | Efecto |
|---|---|
| Colores (dark / gold / red) | Paleta de la tinta líquida |
| Escala / Velocidad del fondo | Tamaño y velocidad de los remolinos |
| Caleidoscopio | Número de gajos espejados (0 = apagado) y su giro |
| Relleno de silueta | 0 = color sólido; 1 = el fondo en negativo dentro de la figura |
| Resplandor del contorno | Brillo dorado alrededor de la silueta |
| Mezcla con la fuente original | Deja ver la imagen real por encima del efecto |

## Disparar la intro con un hotkey (script)

Por sí solo, el shader solo puede correr en bucle porque no sabe cuándo "empieza" la intro. `intro-control.lua` apaga el bucle y mueve el Progreso de 0 a 100 en la duración del filtro.

1. **Herramientas → Scripts → +** y elige `intro-control.lua`.
2. En **Filtro de intro** elige tu filtro de cañón o sangre (si no aparece, **Actualizar lista**).
3. Presiona **Reproducir**, o asigna un atajo en **Configuración → Atajos de teclado → Reproducir intro (obs-loving-spies)**.

No está afiliado ni respaldado por ninguna franquicia de cine.

## macOS y Linux

En macOS y Linux, OBS dibuja con OpenGL en lugar de Direct3D, y obs-shaderfilter traduce cada shader a GLSL al cargarlo. Algunas cosas que Direct3D acepta fallan en esa traducción, por ejemplo conversiones al estilo de C como `(float)x` o `pow` de un vector con un exponente que no es vector.

Por eso cada shader de este repo se revisó sin abrir OBS por los dos caminos: con el mismo analizador de efectos de libobs y la misma traducción a GLSL que hace OBS, compilando el resultado con glslang (el compilador de referencia de OpenGL), y con el compilador de Direct3D de Microsoft. Todos compilan en los dos. Además se cargaron en OBS 33 real, sin abrir su ventana: un programa pequeño usa la misma libobs que OBS, carga obs-shaderfilter y crea el filtro con cada shader. Se probó en OpenGL y en Direct3D en Windows (tarjeta NVIDIA) y en OpenGL con Mesa en Ubuntu 26.04 (WSL). Todos cargan sin errores en los tres. Como control, versiones con los errores de arriba (`(float)x`, `pow` de vector) fallan en los tres, así que la revisión sin OBS da el mismo resultado que OBS.

Falta probarlos en una Mac; si algo se ve distinto ahí, abre un issue.

---

## English

Shaders for **OBS Studio** inspired by classic spy-film intros: the gun-barrel shot, blood dripping down from the top, and silhouette title credits over liquid ink.

### Requirements

- OBS Studio
- [obs-shaderfilter](https://github.com/exeldro/obs-shaderfilter) plugin

### Shaders

English versions, with English labels and comments, are in the [`en/`](en) folder:

| File | What it does |
|---|---|
| `en/gun-barrel.shader` | Full gun-barrel sequence: a white dot crosses the black screen leaving shadows, opens into the rifled barrel with your source inside, glides to the center, blood drips down, the aperture closes and finally opens to full screen. |
| `en/blood.shader` | Blood curtain with irregular drips. Works as a transition over any source; it can stay covering or drain out the bottom. |
| `en/blood-transition.shader` | The same blood as a scene **transition**: it covers the current scene, switches to the new one while everything is covered, and drains out the bottom. |
| `en/silhouette-titles.shader` | Liquid-ink background (black, red and gold) with your source turned into a silhouette, edge glow and optional kaleidoscope. |

The Spanish originals are `canon.shader`, `sangre.shader`, `sangre-transicion.shader` and `titulos.shader` in the root; the code is the same.

The blood in all of them has Photoshop-style blend modes (*Blood blend mode*): normal, multiply, darken, color burn, overlay, soft light, hard light, color and screen.

Add the filter with **User-defined shader → Load shader text from file**. For the silhouette shader, the source needs transparency (background removal, chroma key or PNG), or enable *Silhouette by brightness* to key on brightness.

`blood-transition.shader` is a transition, not a filter: add it under **Scene Transitions → + → User-defined shader**, load the file and set 2–4 s. *Covered time in the middle* sets how long the screen stays covered before it drains (10 % by default); raise it if you use a blend mode other than Normal or opacity below 1, since the scene switch shows through the blood and is faded within that time.

To trigger the gun-barrel or blood sequence once with a hotkey, load `en/intro-control.lua` (**Tools → Scripts**), pick the filter and press *Play*, or bind *Play intro (obs-loving-spies)* under **Settings → Hotkeys**.

Not affiliated with or endorsed by any film franchise.

### macOS and Linux

On macOS and Linux, OBS draws with OpenGL instead of Direct3D, and obs-shaderfilter translates each shader to GLSL when it loads it. Some things Direct3D accepts fail in that translation, such as C-style casts like `(float)x` or `pow` of a vector with a non-vector exponent.

So every shader in this repo was checked without opening OBS, both ways: with the same libobs effect parser and the same GLSL translation OBS performs, compiling the result with glslang (the OpenGL reference compiler), and with Microsoft's Direct3D compiler. They all compile on both. They were also loaded in real OBS 33 without opening its window: a small program uses the same libobs as OBS, loads obs-shaderfilter and creates the filter with each shader. This ran on OpenGL and Direct3D on Windows (NVIDIA card) and on OpenGL with Mesa on Ubuntu 26.04 (WSL). All of them load without errors on all three. As a control, versions with the mistakes above (`(float)x`, vector `pow`) fail on all three, so the check without OBS gives the same result as OBS.

They still need a try on a Mac; if something looks different there, please open an issue.

## License

MIT
