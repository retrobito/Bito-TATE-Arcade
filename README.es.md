[English](README.md) | **Español**

# Bito-TATE-Arcade

Un tema de EmulationStation para **Batocera**, hecho para máquinas arcade con **pantalla vertical (retrato / TATE)**.

## ¿Por qué?

Construí una máquina arcade específicamente para jugar juegos arcade de los 80's que tenían:
- Pantalla vertical
- Joystick de 4 direcciones (o de 2, la restricción es que no hay diagonales)
- 2 botones como máximo

Básicamente, juegos como Pac-Man, Donkey Kong, Dig Dug, Frogger, Qix, Galaga, Space Invaders, etc. Usé una Raspberry Pi 5 (sí, ya sé que es demasiado para estos juegos, pero es lo que tenía en ese momento), joystick y botones Sanwa, y un monitor LCD bastante viejo que tenía por ahí. Elegí Batocera porque me encanta. Mi arcade también me encanta. Lo que no encontré fue un buen tema (theme) para EmulationStation. Busqué por todos lados, probé un montón y no encontré ninguno hecho para pantalla en orientación vertical/TATE en particular. Los pocos que sí lo tenían no me gustaron, porque dejaban la lista de juegos a la izquierda y la carátula a la derecha. Tenían dos columnas flacas y se veía feo. Así que decidí hacer uno.

NOTA: Usé Claude Code para corregir algunos bugs, para hacer pruebas y para algunos cambios que que me estaba tardando mucho en hacer. Si no te gusta la IA, no hay problema.

## Captura de pantalla
<img width="1080" height="1920" alt="Bito-TATE-Arcade-screenshot" src="https://github.com/user-attachments/assets/3de509b0-4a0b-48d8-bda8-fb4de6a04a6a" />

## Alcance (a propósito):

- **Solo pantallas verticales.** No está diseñado para pantallas horizontales y se verá mal en ellas. Creo. Ni siquiera lo probé.
- **Solo sistemas arcade.** Está pensado solo para juegos arcade verticales. Yo los tengo todos en un solo sistema (FBNeo) y no cambio de sistema. Es simplemente encender la máquina, lista de juegos con una captura que se convierte en video, elegir juego, jugar.
- **Solo para monitores de escritorio.** Obviamente, no sirve en portátiles ni en pantallas pequeñas. Por ahora solo está probado en 9:16. Si hay interés, puede que agregue 3:4 y 10:16. Abre una FR.
- **Hecho para Batocera.** RetroBat, KNULLI y REG-Linux usan el EmulationStation de Batocera, así que puede que también funcione ahí, pero no estoy seguro.

Pantalla: monitor 16:9 girado en vertical, por ejemplo 1080 x 1920. Otras proporciones de pantalla todavía no están soportadas.


> En desarrollo. Consulta las notas de estado más abajo.


## Instalación

Copia (o haz `git clone` de) esta carpeta en `/userdata/themes/`, de modo que quede `/userdata/themes/Bito-TATE-Arcade/theme.xml`.
Luego elígelo en **Configuración de la interfaz de usuario → Tema activo** (España: **Ajustes de interfaz de usuario → Tema activo**).

Tu pantalla ya tiene que estar girada en vertical en Batocera (por ejemplo `display.rotate=1` o `display.rotate=3`
en `batocera.conf`, según hacia qué lado esté girado tu monitor).

Batocera tiene dos traducciones al español, una de México y otra de España, y algunos menús se llaman distinto en
cada una. En este documento va primero el nombre en español de México y, entre paréntesis, el de España cuando es distinto.

## Lista de juegos

Todas las listas de juegos usan un mismo diseño: una captura y/o un video del juego dentro de la ventana del CRT, con la
lista de juegos debajo. El tema define `defaultView="detailed"` y ninguna otra vista de lista, así que Batocera siempre usa
este diseño, sin importar lo que diga **Estilo de vista de la lista de juegos** (España: **Estilo de visualización**).

El video y la captura se ajustan dentro de la ventana del CRT manteniendo su proporción, así que no se corta nada. El espacio
sobrante queda en negro. Para llenar toda la ventana (estirado, con el marco tapando los bordes), cambia `<maxSize>` por
`<size>` en el bloque `md_video` de `theme.xml` y agranda el recuadro. (El elemento de video muestra tanto la captura como el video.)

Los juegos sin captura muestran una pantalla de **NO SIGNAL** (`art/nosignal.png`) en la ventana del CRT. Si el juego tiene
video, este reemplaza la pantalla de NO SIGNAL después de la espera, igual que reemplaza una captura.

El diseño no tiene lugar para el logo del juego (marquee) ni para la descripción, así que no se muestran.

## Pantalla de sistemas

La pantalla de sistemas usa el mismo marco del mueble. La ventana del CRT muestra el nombre completo del sistema seleccionado
(por ejemplo FINAL BURN NEO) y su cantidad de juegos. Los sistemas aparecen en el panel inferior, con el mismo estilo que la
lista de juegos. No se usan imágenes de logos: todo es texto con la fuente Bitcount. Requiere Batocera 39 o posterior.

Supongo que la mayoría de las máquinas que usarían este tema solo tienen uno o dos sistemas (por ejemplo FBNeo más Favoritos),
así que esta pantalla se mantiene simple.

El marco se queda quieto mientras te mueves por la lista, siempre que **Configuración de la interfaz de usuario → Transición de lista**
(España: **Ajustes de interfaz de usuario → Transición en las listas**) esté en **automático** (España: **auto**), que es el
valor por defecto. Con **deslizamiento** (España: **deslizar**), Batocera desliza todo el marco cada vez que cambia la selección.

## Ajustes

El bloque `<variables>` al principio de `theme.xml`:

| Variable | Qué hace |
|---|---|
| `videoDelay` | Segundos que se muestra la captura antes de que empiece el video del juego |
| `listFontSize` | Tamaño de letra de la lista de juegos |
| `listLineSpacing` | Alto de cada fila = glifo más alto x este valor |
| `systemNameFontSize` | Tamaño del nombre del sistema en la ventana del CRT, en la pantalla de sistemas |
| `colText`, `colGold`, `colSelectedText`, `colDark` | Colores |

Batocera calcula el tamaño de las fuentes a partir del lado **más corto** de la pantalla (1080 en una pantalla de 1080 x 1920):
píxeles = `fontSize` x 1080.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `art/overlay.png` | Marco a pantalla completa, 1080 x 1920. La ventana del CRT (x155–927, y276–1161) es transparente, así que la captura/el video se ve a través de ella. |
| `art/selector.png` | Barra de selección de 800 x 64 con flecha. La zona del texto es transparente. |
| `art/bg.png` | Fondo liso detrás de todo |
| `art/nosignal.png` | Pantalla de "NO SIGNAL" de 715 x 819, que se muestra en la ventana del CRT cuando un juego no tiene captura |
| `fonts/Bitcount-Regular.ttf` | Copia estática de la fuente "Bitcount" Regular de Google Fonts, con licencia SIL Open Font License (ver `fonts/OFL-Bitcount.txt`) |

## Estado

- [x] Lista de juegos: un mismo diseño para todos los sistemas arcade
- [x] Pantalla de NO SIGNAL para juegos sin captura
- [x] Pantalla de sistemas con el mismo marco, solo texto
- [x] Licencia del tema

La primera versión solo soporta pantallas 16:9 en vertical (1080 x 1920 y otras resoluciones 9:16).

## Licencia

El tema (`theme.xml` y todo lo que hay en `art/`) tiene licencia
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es): puedes compartirlo y adaptarlo dando crédito,
sin fines comerciales, y las adaptaciones deben usar la misma licencia. Ver `LICENSE`.

La fuente Bitcount no está cubierta por esa licencia: usa la SIL Open Font License 1.1 (`fonts/OFL-Bitcount.txt`).
