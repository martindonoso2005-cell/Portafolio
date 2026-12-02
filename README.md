# Portafolio Martín — Retro Arcade
**Estudiante:** Martín Donoso · Universidad Adolfo Ibáñez  
**Sitio web:** [Ver portafolio](https://martindonoso2005-cell.github.io/Portafolio/)

---

## Descripción
Portafolio web con estética arcade retro (pixel art y fuente *Press Start 2P*) que reúne mis proyectos de diseño de interfaces: interfaces físicas, sonoras, de realidad aumentada y virtual, y visión por computador. Cada proyecto es una "ventana" que abre su página.

## Proyectos por unidad
El portafolio muestra todos los trabajos en una sola grilla, ordenados por unidad y por entrega. Los botones **U1 Sonoras** (cian), **U2 Físicas** (rosado) y **U3 Gráficas** (verde) resaltan con su color los trabajos de esa unidad y atenúan el resto; al tocarlo de nuevo se quita el resaltado. Un enlace como `#unidad-2` abre el portafolio con esa unidad ya resaltada.

### Unidad 1 · Interfaces Sonoras
| Entrega | Proyecto |
|---|---|
| Entrega 1 | [Interfaz Electrodoméstico](https://martindonoso2005-cell.github.io/Interfaz-electrodomestico/) |
| Ejercicio de voz | [Juego de Salto por Voz](https://martindonoso2005-cell.github.io/juego/) |
| Entrega 2 | [Adivinar Sonido](https://martindonoso2005-cell.github.io/Juego-Adivinar-Sonido/) |
| Entrega 3 | [Sintetizador en Max/MSP](https://martindonoso2005-cell.github.io/sintetizador/) |
| Entrega 4 · Datos | [Sonificador de Datos](https://martindonoso2005-cell.github.io/Sonficador-de-datos/) |
| Entrega 4 · Imagen | [Sonificador de Imágenes](https://martindonoso2005-cell.github.io/Sonificador-imagenes/) |
| Proyecto Unidad 1 | [Cofre Sonoro Minecraft](https://martindonoso2005-cell.github.io/Cofre-Sonoro-Minecraft/) |

### Unidad 2 · Interfaces Físicas
| Entrega | Proyecto |
|---|---|
| Entrega 1 | [CTRL-02 Controlador MIDI](https://martindonoso2005-cell.github.io/Interfaz-Midi/) |
| Entrega 2 | [Robot Face](https://martindonoso2005-cell.github.io/Portafolio/robotface/) |

### Unidad 3 · Interfaces Gráficas
| Entrega | Proyecto |
|---|---|
| Módulo 01 · MediaPipe | [Anime Emotion & Hand Music](https://martindonoso2005-cell.github.io/mediapipe-anime-emotion/) |
| Módulo 02 · AR.js | [Botella UAI en Realidad Aumentada](https://martindonoso2005-cell.github.io/Portafolio/realidad-aumentada/) |
| Módulo 03 · A-Frame | [Sendero de Unicornios VR](https://martindonoso2005-cell.github.io/vr-sendero-unicornios/) |
| Proyecto final | [66 millones de años: el último vuelo](https://martindonoso2005-cell.github.io/el-ultimo-vuelo/) |

## Estructura
- `index.html`: la página principal. Los proyectos que ven los visitantes están en la lista `DEFAULT_PROJECTS`.
- `img/`: portadas de las tarjetas.
- `robotface/`: página del proyecto Robot Face (ojos interactivos y panel para conversar con el robot).
- `realidad-aumentada/`: experiencia AR de la botella UAI.
- `experimentos/`: apps experimentales, como Anime Emotion & Hand Music.
- `servidor/worker.js`: intermediario de Cloudflare que guarda la clave de Claude para Robot Face (no contiene secretos).

## Cómo agregar un proyecto
Agrega una entrada a `DEFAULT_PROJECTS` en `index.html` con un `id` nuevo, el título, el enlace, la portada (en `img/`), una descripción corta y la categoría. Luego agrega su `id` a la lista `UBICACION` con su unidad y etapa: el orden de esa lista es el orden en que aparece dentro de la unidad.

El **modo gestor** (se abre con **Alt + A**) solo guarda cambios en tu propio navegador; para que todos los vean hay que editar `index.html` y subirlo a GitHub.
