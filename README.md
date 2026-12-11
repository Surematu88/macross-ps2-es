# Chou Jikuu Yousai Macross (PS2) — Traducción al español

🇪🇸 Español | 🇬🇧 [English](#english)

Traducción al español latino neutro de **Chou Jikuu Yousai Macross** (超時空要塞マクロス), el juego de PlayStation 2 de 2003 basado en *La Fortaleza Superdimensional Macross*.

Traducción de **Surematu88**, con apoyo de IA (Claude).

![Pantalla de título](capturas/titulo_start.png)

**Sobre este proyecto:** Hice esta traducción porque me encanta la saga Macross, y este juego salió únicamente en Japón. Desde Chile me tomé el tiempo de traducirlo para que la comunidad hispanohablante también pueda disfrutarlo. ¡Espero que les guste!

## Novedades de la v2

- Esquemas de controles (Tipo A, B y C, en modo Fighter, Gerwalk y Battroid) traducidos al español.
- Rótulo del modo Fighter con la misma letra que Gerwalk y Battroid.
- Pantalla de partida: "○×: Detalles" traducido.
- Corregidos textos que se cortaban en el borde de la pantalla.

## Qué incluye

- Diálogos de la historia, sesiones informativas y radio en vuelo (con subtítulos).
- Menús, opciones, sonido, esquemas de controles, registros y colección de cartas.
- HUD en vuelo: PILOTO AUTOMATICO, TOMA EL CONTROL, VUELVE AL AREA, MISIL, MISION.
- Pantalla de resultados: RESULTADOS, RANGO, TIEMPO, DERRIBOS, PRECISION, DAÑO, PUNTAJE TOTAL.
- Avisos de la memory card y pantallas de guardado.
- Pantalla de título y 20 pantallas de carga rediseñadas.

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

Descarga `Macross_PS2_Espanol_v2.xdelta` desde la sección **Releases** de este repositorio.

### Windows (Delta Patcher)

1. Abre [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher).
2. En **Original file** elige la ISO japonesa.
3. En **XDelta patch** elige `Macross_PS2_Espanol_v2.xdelta`.
4. Pulsa **Apply patch**.

### Linux, macOS o Windows (xdelta3)

```bash
xdelta3 -d -s "Chou Jikuu Yousai Macross (Japan).iso" Macross_PS2_Espanol_v2.xdelta "Macross (Espanol).iso"
```

La ISO resultante pesa 1.502.758.912 bytes y su MD5 es `a71e8be6c70f437b2c78607d4d9eeedc`.

## Trabajo realizado

- Traducción del japonés al español, revisada durante las pruebas en consola para corregir errores e incongruencias.
- Pantalla de título nueva: logo en español **La Fortaleza Superdimensional SDF-1 Macross**, fondo nuevo (video del título rehecho con una imagen propia) y menú del título en español (NUEVO JUEGO, CARGAR, JUGAR...).
- Imágenes del juego con texto reeditadas al español (menús, pantallas de carga).
- Se localizó y reactivó una función del juego que estaba desactivada para mostrar los diálogos de radio en vuelo como subtítulos; además se ajustó su posición y se mejoró la franja de fondo para una mejor visualización, sin chocar con la interfaz.
- Ejecutable (ELF) modificado para insertar el texto.

**Disco interno y USB:** probado en PS2 real con Neutrino v1.9.0-beta3-19-g603b9ba, que permite arrancar correctamente tanto por disco interno como por USB ([referencia](https://github.com/ps2max32/neutrino/issues/142#issuecomment-7600422100)).

## Arte

Las imágenes se rediseñaron a partir de las originales del juego, manteniéndose fieles a ellas.

<img src="arte/pantallas_carga/LOAD_10.png" width="320" alt="Pantalla de carga">
<img src="arte/pantallas_carga/LOAD_12.png" width="320" alt="Pantalla de carga">
<img src="arte/pantallas_carga/LOAD_13.png" width="320" alt="Pantalla de carga">
<img src="arte/pantallas_carga/LOAD_14.png" width="320" alt="Pantalla de carga">

Todas las imágenes están en la carpeta [arte](arte/). Las 20 pantallas de carga finales están en [arte/pantallas_carga](arte/pantallas_carga/), en alta resolución (1448x1086). Sirven de base editable, por ejemplo para traducir "Cargando..." a otro idioma. Para volver a meterlas en el juego usa [herramientas/cargas.py](herramientas/cargas.py) (detalles en [FORMATO.md](herramientas/FORMATO.md)).

**Portada 256x256 para PSBBN/OPL:** [arte/portada/SLPM_654.05.png](arte/portada/SLPM_654.05.png). En el instalador de PSBBN Definitive Project, cópiala a `icons/art/SLPM_654.05.png` dentro de la carpeta del proyecto antes de instalar o sincronizar los juegos; el instalador la usa como portada del juego en PSBBN y no descarga otra.

## Estado

- Probado en **PCSX2 2.8.2**.
- Probado en **PS2 real** con **PSBBN v5** (disco interno, exFAT) y por **USB**, con **Neutrino v1.9.0-beta3-19-g603b9ba**.

¿Quieres traducirlo a otro idioma? Mira las [herramientas y la guía](herramientas/FORMATO.md).

## Créditos

- Traducción y pruebas: **@Surematu88**
- Juego original: © 1982, 1984, 1987 BIG WEST · © BANDAI 2003 · © SEGA / SEGA-AM2 2003

Este es un proyecto de fans sin fines de lucro. No se distribuye ninguna ISO ni archivo del juego: solo el parche.

---

## English

Spanish (neutral Latin American) translation of **Chou Jikuu Yousai Macross** (超時空要塞マクロス), the 2003 PlayStation 2 game based on *The Super Dimension Fortress Macross*.

Translation by **Surematu88**, with AI assistance (Claude).

![Title screen](capturas/titulo_start.png)

**About this project:** I made this translation because I love the Macross saga, and this game was only released in Japan. From Chile, I took the time to translate it so the Spanish-speaking community can enjoy it too. I hope you like it!

### What's new in v2

- Controller layouts (Type A, B and C, in Fighter, Gerwalk and Battroid modes) translated into Spanish.
- Fighter mode label now uses the same lettering as Gerwalk and Battroid.
- Game options screen: "○×: Detalles" (details) translated.
- Fixed text that was cut off at the edge of the screen.

### What's included

- Story dialogue, briefings and in-flight radio (with subtitles).
- Menus, options, sound, controller layouts, records and the card collection.
- In-flight HUD: PILOTO AUTOMATICO, TOMA EL CONTROL, VUELVE AL AREA, MISIL, MISION.
- Results screen: RESULTADOS, RANGO, TIEMPO, DERRIBOS, PRECISION, DAÑO, PUNTAJE TOTAL.
- Memory card messages and save screens.
- Redesigned title screen and 20 loading screens.

| | |
|---|---|
| ![Tutorial](capturas/tutorial_piloto_automatico.png) | ![Dialogue](capturas/dialogo_destinos.png) |
| ![Global report](capturas/informe_global.png) | ![Loading screen](capturas/pantalla_de_carga.png) |

### What you need

This patch **does not include the game**. You need your own copy of the Japanese ISO:

| | |
|---|---|
| Game | Chou Jikuu Yousai Macross (Japan) |
| Serial | SLPM-654.05 |
| Size | 1,230,897,152 bytes |
| CRC32 | `F26325E2` |
| MD5 | `026bd41c9f3b0d55346ad634251eed51` |
| SHA-1 | `6b05ceb347cf16d687c3a247c7164dd9ce844227` |

If your ISO doesn't match these values, the patch won't apply.

### How to apply the patch

Download `Macross_PS2_Espanol_v2.xdelta` from the **Releases** section of this repository.

#### Windows (Delta Patcher)

1. Open [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher).
2. Under **Original file**, select the Japanese ISO.
3. Under **XDelta patch**, select `Macross_PS2_Espanol_v2.xdelta`.
4. Click **Apply patch**.

#### Linux, macOS or Windows (xdelta3)

```bash
xdelta3 -d -s "Chou Jikuu Yousai Macross (Japan).iso" Macross_PS2_Espanol_v2.xdelta "Macross (Espanol).iso"
```

The resulting ISO is 1,502,758,912 bytes and its MD5 is `a71e8be6c70f437b2c78607d4d9eeedc`.

### Work done

- Translation from Japanese to Spanish, reviewed during console testing to fix errors and inconsistencies.
- New title screen: Spanish logo **La Fortaleza Superdimensional SDF-1 Macross** (*The Super Dimension Fortress SDF-1 Macross*), a new background (the title video rebuilt from an original image) and the title menu in Spanish (NUEVO JUEGO, CARGAR, JUGAR...).
- In-game images containing text re-edited into Spanish (menus, loading screens).
- A disabled game feature was found and re-enabled to show the in-flight radio dialogue as subtitles; their position was also adjusted and the background strip improved for better readability, without clashing with the HUD.
- Executable (ELF) modified to insert the text.

**Internal HDD and USB:** tested on real PS2 with Neutrino v1.9.0-beta3-19-g603b9ba, which boots correctly from both the internal HDD and USB ([reference](https://github.com/ps2max32/neutrino/issues/142#issuecomment-7600422100)).

### Artwork

The images were redesigned from the game's originals, staying faithful to them.

<img src="arte/pantallas_carga/LOAD_10.png" width="320" alt="Loading screen">
<img src="arte/pantallas_carga/LOAD_12.png" width="320" alt="Loading screen">
<img src="arte/pantallas_carga/LOAD_13.png" width="320" alt="Loading screen">
<img src="arte/pantallas_carga/LOAD_14.png" width="320" alt="Loading screen">

All images are in the [arte](arte/) folder. The 20 final loading screens are in [arte/pantallas_carga](arte/pantallas_carga/) in high resolution (1448x1086). Use them as an editable base, for example to translate "Cargando..." ("Loading...") into another language. To put them back into the game use [herramientas/cargas.py](herramientas/cargas.py) (details in [FORMATO.md](herramientas/FORMATO.md)).

**256x256 cover for PSBBN/OPL:** [arte/portada/SLPM_654.05.png](arte/portada/SLPM_654.05.png). With the PSBBN Definitive Project installer, copy it to `icons/art/SLPM_654.05.png` inside the project folder before installing or syncing games; the installer uses it as the game's cover in PSBBN and does not download another one.

### Status

- Tested on **PCSX2 2.8.2**.
- Tested on a **real PS2** with **PSBBN v5** (internal drive, exFAT) and over **USB**, using **Neutrino v1.9.0-beta3-19-g603b9ba**.

Want to translate it into another language? See the [tools and guide](herramientas/FORMATO.md).

### Credits

- Translation and testing: **@Surematu88**
- Original game: © 1982, 1984, 1987 BIG WEST · © BANDAI 2003 · © SEGA / SEGA-AM2 2003

This is a non-profit fan project. No ISO or game files are distributed: only the patch.
