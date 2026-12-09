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

## Capturas de pantalla
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/3de509b0-4a0b-48d8-bda8-fb4de6a04a6a" width="200" alt="Screenshot 1"></td>
    <td><img src="https://github.com/user-attachments/assets/bb360039-be04-4a5c-b84d-664c280c11c7" width="200" alt="Bito-TATE-Arcade-EN-Main"></td>
    <td><img src="https://github.com/user-attachments/assets/9fe3d434-67b7-4e2c-b4af-d4bbd796479c" width="200" alt="Screenshot 2"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/b64e8d7c-f789-4d66-9bb7-c6174dc2acac" width="200" alt="Bito-TATE-Arcade-EN-System"></td>
    <td><img src="https://github.com/user-attachments/assets/17820a64-b40f-418e-8ff0-2bca8c8f797b" width="200" alt="Bito-TATE-Arcade-EN-NoSignal"></td>
  </tr>
</table>

## Alcance (a propósito):

- **Solo pantallas verticales.** No está diseñado para pantallas horizontales y se verá mal en ellas. Creo. Ni siquiera lo probé.
- **Solo sistemas arcade.** Está pensado solo para juegos arcade verticales. Yo los tengo todos en un solo sistema (FBNeo) y no cambio de sistema. Es simplemente encender la máquina, lista de juegos con una captura que se convierte en video, elegir juego, jugar.
- **Solo para monitores de escritorio.** Obviamente, no sirve en portátiles ni en pantallas pequeñas. Por ahora solo está probado en 9:16. Si hay interés, puede que agregue 3:4 y 10:16. Abre una FR.
- **Hecho para Batocera.** RetroBat, KNULLI y REG-Linux usan el EmulationStation de Batocera, así que puede que también funcione ahí, pero no estoy seguro.

Pantalla: monitor 16:9 girado en vertical, por ejemplo 1080 x 1920. Otras proporciones de pantalla todavía no están soportadas.

## Instalación

Antes de empezar: tu pantalla ya tiene que estar girada en vertical en Batocera (por ejemplo `display.rotate=1` o
`display.rotate=3` en `batocera.conf`, según hacia qué lado esté girado tu monitor).

1. **Descarga el tema** desde el último [Release de GitHub](https://github.com/retrobito/Bito-TATE-Arcade/releases/latest)
   o directamente desde [aquí](https://github.com/retrobito/Bito-TATE-Arcade/releases/latest/download/Bito-TATE-Arcade.zip).
   Usa `Bito-TATE-Arcade.zip`, no las descargas de "Source code" de GitHub: esas se descomprimen en una carpeta con el nombre equivocado.
2. **Descomprime el archivo ZIP** en tu computadora.
3. **Copia el tema** a tu máquina Batocera, dentro de `/userdata/themes/`. La estructura de carpetas debe quedar así:

   ```text
   /userdata/themes/Bito-TATE-Arcade/theme.xml
   ```

   Algunos programas para descomprimir (como *Extraer todo* de Windows) lo meten dentro de una carpeta extra, y queda
   `Bito-TATE-Arcade/Bito-TATE-Arcade/theme.xml`. Copia la carpeta que tiene `theme.xml` directamente adentro.
4. **Reinicia Batocera**: **Menú principal → Salir → Reiniciar el sistema**.
5. **Elige el tema**: **Menú principal → Configuración de la interfaz de usuario → Tema activo → Bito-TATE-Arcade**
   (O **Ajustes de interfaz de usuario → Tema activo**, depende de qué Español tengas).

### Cómo copiar el tema

Puedes usar la carpeta compartida de Batocera en la red (Samba) o SSH/SFTP. Usa el método que te sea más cómodo.
Para SSH/SFTP, el usuario por defecto de Batocera es `root` y la contraseña `linux`.

#### Windows

**Opción 1: Carpeta compartida en la red**

1. Asegúrate de que tu computadora y Batocera estén conectadas a la misma red.
2. Abre el Explorador de archivos.
3. Escribe esta dirección en la barra de direcciones:

   ```text
   \\BATOCERA\share
   ```

   O usa la dirección IP de tu máquina Batocera:

   ```text
   \\192.168.X.X\share
   ```

4. Abre la carpeta `themes`.
5. Copia ahí la carpeta del tema que descomprimiste.

Si Windows no te deja abrir la carpeta compartida (las versiones nuevas de Windows 11 bloquean el acceso de invitado a
carpetas compartidas), usa la Opción 2.

**Opción 2: SSH/SFTP**

1. Descarga un cliente SFTP como [WinSCP](https://winscp.net/).
2. Conéctate a tu máquina Batocera usando su dirección IP.
3. Usa el protocolo SFTP, el puerto `22` y tus credenciales SSH de Batocera.
4. Ve a `/userdata/themes/`.
5. Sube la carpeta del tema que descomprimiste.

#### macOS

**Opción 1: Carpeta compartida en la red (la más fácil, en mi opinión)**

1. Abre Finder.
2. Presiona `Cmd + K` para abrir Conectarse al servidor.
3. Escribe:

   ```text
   smb://BATOCERA/share
   ```

   O cambia `BATOCERA` por la dirección IP de tu máquina:

   ```text
   smb://192.168.X.X/share
   ```

4. Abre la carpeta `themes`.
5. Copia ahí la carpeta del tema que descomprimiste.

**Opción 2: SSH/SFTP**

1. Abre Terminal y ve a la carpeta donde está la carpeta `Bito-TATE-Arcade` que descomprimiste.
2. Sube el tema con:

   ```bash
   scp -r Bito-TATE-Arcade root@batocera.local:/userdata/themes/
   ```

   Si no encuentra `batocera.local`, usa la dirección IP de tu máquina (por ejemplo `root@192.168.X.X`).

#### Linux

**Opción 1: Carpeta compartida en la red**

1. Abre tu administrador de archivos.
2. Conéctate a esta ubicación de red:

   ```text
   smb://BATOCERA/share
   ```

   O usa la dirección IP de tu máquina Batocera:

   ```text
   smb://192.168.X.X/share
   ```

3. Abre la carpeta `themes`.
4. Copia ahí la carpeta del tema que descomprimiste.

**Opción 2: SSH/SFTP**

1. Abre una terminal y ve a la carpeta donde está la carpeta `Bito-TATE-Arcade` que descomprimiste.
2. Sube el tema con:

   ```bash
   scp -r Bito-TATE-Arcade root@batocera.local:/userdata/themes/
   ```

   Si no encuentra `batocera.local`, usa la dirección IP de tu máquina (por ejemplo `root@192.168.X.X`).

## Lista de juegos

Todas las listas de juegos usan un mismo diseño: una captura y/o un video del juego dentro de la ventana del CRT, con la
lista de juegos debajo. El tema define `defaultView="detailed"` y ninguna otra vista de lista, así que Batocera siempre usa
este diseño, sin importar lo que diga **Estilo de vista de la lista de juegos** (O **Estilo de visualización**).

El video y la captura se ajustan dentro de la ventana del CRT manteniendo su proporción, así que no se corta nada. El espacio
sobrante queda en negro. Para llenar toda la ventana (estirado, con el marco tapando los bordes), cambia `<maxSize>` por
`<size>` en el bloque `md_video` de `theme.xml` y agranda el recuadro. (El elemento de video muestra tanto la captura como el video.)

Los juegos sin captura muestran una pantalla de **SIN SEÑAL** (`art/nosignal-es.png`, o **NO SIGNAL** en inglés) en la
ventana del CRT. Si el juego tiene video, este reemplaza la pantalla de SIN SEÑAL después de la espera, igual que reemplaza
una captura.

El diseño no tiene lugar para el logo del juego (marquee) ni para la descripción, así que no se muestran.

## Pantalla de sistemas

La pantalla de sistemas usa el mismo marco del arcade. La ventana del CRT muestra el nombre completo del sistema seleccionado
(por ejemplo FINAL BURN NEO) y su cantidad de juegos. Los sistemas aparecen en el panel inferior, con el mismo estilo que la
lista de juegos. No se usan imágenes de logos: todo es texto con la fuente Bitcount. Requiere Batocera 39 o posterior.

Supongo que la mayoría de las máquinas que usarían este tema solo tienen uno o dos sistemas (por ejemplo FBNeo más Favoritos),
así que esta pantalla se mantiene simple.

El marco se queda quieto mientras te mueves por la lista, siempre que **Configuración de la interfaz de usuario → Transición de lista**
(O **Ajustes de interfaz de usuario → Transición en las listas**) esté en **automático** (O **auto**), que es el
valor por defecto. Con **deslizamiento** (O **deslizar**), Batocera desliza todo el marco cada vez que cambia la selección.

## Idioma

El tema viene en inglés y en español. En español el título del marco dice **JUEGOS** en lugar de **GAME LIST**, y los
juegos sin captura muestran **SIN SEÑAL** en lugar de **NO SIGNAL**. La cantidad de juegos en la pantalla de sistemas dice,
por ejemplo, **48 JUEGOS** en lugar de **48 GAMES**, aunque los menús de Batocera estén en otro idioma.

Para elegirlo: **Menú principal → Configuración de la interfaz de usuario → Configuración del tema → Language / Idioma**
(O **Ajustes de interfaz de usuario → Configuración del tema**).

- **Auto** (el valor por defecto) sigue el idioma de Batocera (**Menú principal → Configuración del sistema → Idioma**,
  O **Ajustes de sistema → Idioma**): español si está en cualquier español, inglés si no.
- **English** o **Español** usan siempre ese idioma, sin importar el idioma de Batocera.

## Estado

- [x] Lista de juegos: un mismo diseño para todos los sistemas arcade
- [x] Pantalla de SIN SEÑAL para juegos sin captura
- [x] Pantalla de sistemas con el mismo marco, solo texto
- [x] Licencia del tema
- [x] Arte en inglés y en español

La primera versión solo soporta pantallas 16:9 en vertical (1080 x 1920 y otras resoluciones 9:16).

## Licencia

El tema (`theme.xml` y todo lo que hay en `art/` y `lang/`) tiene licencia
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es): puedes compartirlo y adaptarlo dando crédito,
sin fines comerciales, y las adaptaciones deben usar la misma licencia. Ver `LICENSE`.

La fuente Bitcount no está cubierta por esa licencia: usa la SIL Open Font License 1.1 (`fonts/OFL-Bitcount.txt`).
