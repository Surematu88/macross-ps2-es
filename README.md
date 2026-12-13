# Chou Jikuu Yousai Macross (PS2) — (SLPM-654.05)  Traducción al español

🇬🇧 [English version](https://github.com/Surematu88/macross-ps2-en)

Traducción al español latino neutro de **Chou Jikuu Yousai Macross** (超時空要塞マクロス), el juego de PlayStation 2 de 2003 basado en *La Fortaleza Superdimensional Macross*.

Traducción de **Surematu88**, con apoyo de IA (Claude).

![Pantalla de título](capturas/titulo_start.png)

**Sobre este proyecto:** Hice esta traducción porque me encanta la saga Macross, y este juego salió únicamente en Japón. Desde Chile me tomé el tiempo de traducirlo para que la comunidad hispanohablante también pueda disfrutarlo. ¡Espero que les guste!

## 🚀 Próxima gran actualización: modo cooperativo para 2 jugadores

Estamos creando desde cero un modo cooperativo con pantalla dividida, algo que el juego original nunca tuvo: en sus archivos solo había menciones a los jugadores 3 y 4 y un modo de pantalla sin usar.

- **Pantalla dividida:** cada jugador con su cámara y su propio HUD.
- **Cada uno con su caza y su control**, con sus colores desde el despegue.
- **Enemigos más agresivos:** atacan a ambos jugadores.

| ![Menú del modo cooperativo](capturas/cooperativo/es_1_menu.png) | ![Elige tu caza J2](capturas/cooperativo/es_2_elige_tu_caza.png) |
|---|---|
| ![Despegue con pantalla dividida](capturas/cooperativo/es_3_despegue.png) | ![Combate con pantalla dividida](capturas/cooperativo/es_4_combate.png) |

**¿En qué estamos?** Seguimos con pruebas de jugabilidad y ajustes para el segundo jugador: su HUD, su lógica dentro del juego y cómo responde cada mitad de la pantalla. También estamos trabajando la radio, las interacciones entre jugadores y el audio, cuidando que la PS2 tenga recursos suficientes para todo. Cada avance se prueba en una PS2 real. ¡Pronto más novedades!

## Novedades de la v3

- Descripciones de las naves en la pantalla SELECT FIGHTER (Batalla libre) traducidas al español y ajustadas para que no se corten en pantalla. El título de esa pantalla ahora dice ELIGE TU CAZA. Las naves se desbloquean a medida que avanzas en el juego.
- Corregidas la p y la q de la letra del texto, que se veían con la cola cortada (por ejemplo, en la pantalla de la memory card).
- Se mejoró la compresión de las pantallas de carga, porque en consola real había cierta lentitud en las transiciones.

## Novedades de la v2

- Esquemas de controles (Tipo A, B y C, en modo Fighter, Gerwalk y Battroid) traducidos al español.
- Rótulo del modo Fighter con la misma letra que Gerwalk y Battroid.
- Pantalla de partida: "○×: Detalles" traducido.
- Corregidos textos que se cortaban en el borde de la pantalla.
- Pantalla de carga que faltaba (LOAD_40) rehecha con el logo en español: ahora son 21.
- Correcciones menores de traducción.

## Qué incluye

- Diálogos de la historia, sesiones informativas y radio en vuelo (con subtítulos).
- Menús, opciones, sonido, esquemas de controles, registros y colección de cartas.
- HUD en vuelo: PILOTO AUTOMATICO, TOMA EL CONTROL, VUELVE AL AREA, MISIL, MISION.
- Pantalla de resultados: RESULTADOS, RANGO, TIEMPO, DERRIBOS, PRECISION, DAÑO, PUNTAJE TOTAL.
- Avisos de la memory card y pantallas de guardado.
- Pantalla de título y 21 pantallas de carga rediseñadas.

| | |
|---|---|
| ![Tutorial](capturas/tutorial_piloto_automatico.png) | ![Diálogo](capturas/dialogo_destinos.png) |
| ![Informe global](capturas/informe_global.png) | ![Pantalla de carga](capturas/pantalla_de_carga.png) |

## Qué se necesita

Este parche **no incluye el juego**. Necesitas tu propia copia de la ISO japonesa:

| | |
|---|---|
| Juego | Chou Jikuu Yousai Macross (Japan) |
| Código | SLPM-654.05 |
| Tamaño | 1.230.897.152 bytes |
| CRC32 | `F26325E2` |
| MD5 | `026bd41c9f3b0d55346ad634251eed51` |
| SHA-1 | `6b05ceb347cf16d687c3a247c7164dd9ce844227` |

Si tu ISO no coincide con estos datos, el parche no se aplicará.

## Cómo aplicar el parche

Descarga `Macross_PS2_Espanol_v3.xdelta` desde la sección **Releases** de este repositorio.

### Windows (Delta Patcher)

1. Abre [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher).
2. En **Original file** elige la ISO japonesa.
3. En **XDelta patch** elige `Macross_PS2_Espanol_v3.xdelta`.
4. Pulsa **Apply patch**.

### Linux, macOS o Windows (xdelta3)

```bash
xdelta3 -d -s "Chou Jikuu Yousai Macross (Japan).iso" Macross_PS2_Espanol_v3.xdelta "Macross (Espanol).iso"
```

La ISO resultante pesa 1.260.845.056 bytes y su MD5 es `3f0a73f95b96fa67e0eececd9f5b12c2`.

## Trabajo realizado

- Traducción del japonés al español, revisada durante las pruebas en consola para corregir errores e incongruencias.
- Pantalla de título nueva: logo en español **La Fortaleza Superdimensional SDF-1 Macross**, fondo nuevo (video del título rehecho con una imagen propia) y menú del título en español (NUEVO JUEGO, CARGAR, JUGAR...).
- Imágenes del juego con texto reeditadas al español (menús, pantallas de carga).
- Se localizó y reactivó una función del juego que estaba desactivada para mostrar los diálogos de radio en vuelo como subtítulos; además se ajustó su posición y se mejoró la franja de fondo para una mejor visualización, sin chocar con la interfaz.
- Ejecutable (ELF) modificado para insertar el texto.

**Disco interno y USB:** por disco interno funciona con Neutrino de la rama **master** (v1.9.0-beta3-19-g603b9ba o posterior); por USB también funciona con las versiones estables desde la 1.8 ([referencia](https://github.com/ps2max32/neutrino/issues/142#issuecomment-7600422100)).

## Arte

Las imágenes se rediseñaron a partir de las originales del juego, manteniéndose fieles a ellas.

<img src="arte/pantallas_carga/LOAD_10.png" width="320" alt="Pantalla de carga">
<img src="arte/pantallas_carga/LOAD_12.png" width="320" alt="Pantalla de carga">
<img src="arte/pantallas_carga/LOAD_13.png" width="320" alt="Pantalla de carga">
<img src="arte/pantallas_carga/LOAD_14.png" width="320" alt="Pantalla de carga">

Todas las imágenes están en la carpeta [arte](arte/). Las 21 pantallas de carga finales están en [arte/pantallas_carga](arte/pantallas_carga/), en alta resolución (alrededor de 1448x1086). Sirven de base editable, por ejemplo para traducir "Cargando..." a otro idioma. Para volver a meterlas en el juego usa [herramientas/cargas.py](herramientas/cargas.py) (detalles en [FORMATO.md](herramientas/FORMATO.md)).

**Portada 256x256 para PSBBN/OPL:** [arte/portada/SLPM_654.05.png](arte/portada/SLPM_654.05.png). En el instalador de PSBBN Definitive Project, cópiala a `icons/art/SLPM_654.05.png` dentro de la carpeta del proyecto antes de instalar o sincronizar los juegos; el instalador la usa como portada del juego en PSBBN y no descarga otra.

## Estado

- Probado en **PCSX2 2.8.2**.
- Probado en **PS2 real** con **PSBBN v5** (disco interno, exFAT) y por **USB**, con **Neutrino de la rama master**.

¿Quieres traducirlo a otro idioma? Mira las [herramientas y la guía](herramientas/FORMATO.md).

## Créditos

- Traducción y pruebas: **@Surematu88**
- Juego original: © 1982, 1984, 1987 BIG WEST · © BANDAI 2003 · © SEGA / SEGA-AM2 2003

Este es un proyecto de fans gratuito. No se distribuye ninguna ISO ni archivo del juego: solo el parche.

## Apoya el proyecto

[![Apóyame en Ko-fi](https://img.shields.io/badge/Ko--fi-Ap%C3%B3yame-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/surematu88)

Este proyecto no incluye ni distribuye el juego; las donaciones apoyan el trabajo de traducción y las mejoras creadas desde cero.
