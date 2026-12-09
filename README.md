**English** | [Español](README.es.md)

# Bito-TATE-Arcade

An EmulationStation theme for **Batocera**, made for arcade cabinets with a **vertical (portrait / TATE) screen**.

## Why?

I built an arcade machine specifically to play old 80's arcade games that had:
- Vertical screen
- 4-way joystick (or 2-way, just no diagonals)
- 2 buttons maximum

Basically, games like Pac-Man, Donkey Kong, Dig Dug, Frogger, Qix, Galaga, Space Invaders, etc. I used a Raspberry Pi5 (yes, I know it's overkill, but it's what I had at the time), Sanwa joystick and buttons, and an old Dell LCD monitor I had lying around. I chose Batocera because it's great. It's awesome. Except for the ES theme. I searched and searched and tested a ton and couldn't find one that was built for vertical/TATE screen orientation. The few ones that did have that, I didn't like because they kept the list of games on the left and box art on the right. It just felt too skinny and didn't look good. So I decided to build it.

NOTE: I used Claude Code for some bug fixes, testing, and some changes I couldn't figure out. Full disclosure in case you don't like AI.

## Screenshots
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

## Scope (on purpose):

- **Portrait screens only.** It is not designed for landscape screens and will look wrong on them. I think. I didn't even bother to test that.
- **Arcade systems only.** It is meant for vertical arcade games only. I have them all in one system (FBNeo) and don't swap around systems. It's just start the machine, list of games with screenshot that turns into video, select game, play.
- **Desktop-size screens only.** No handheld or small-screen layouts obviously. It's only tested on 9:16 for now. If there's interest I may add 3:4 and 10:16. Make a FR.
- **Batocera first.** RetroBat, KNULLI and REG-Linux use Batocera's EmulationStation, so it may work there too (untested).

Screen: 16:9 monitor turned to portrait, for example 1080 x 1920. Other screen shapes are not supported yet.

## Installation

Before you start: your screen must already be rotated to portrait in Batocera (for example `display.rotate=1` or
`display.rotate=3` in `batocera.conf`, depending on which way your monitor is turned).

1. **Download the theme** from the latest [GitHub Release](https://github.com/retrobito/Bito-TATE-Arcade/releases/latest)
   or directly from [here](https://github.com/retrobito/Bito-TATE-Arcade/releases/latest/download/Bito-TATE-Arcade.zip).
   Use `Bito-TATE-Arcade.zip`, not GitHub's "Source code" downloads: those extract to a folder with the wrong name.
2. **Extract the ZIP file** on your computer.
3. **Transfer the theme** to your Batocera machine and place it inside `/userdata/themes/`. Your directory structure
   should look like this:

   ```text
   /userdata/themes/Bito-TATE-Arcade/theme.xml
   ```

   Some unzip tools (like Windows' *Extract All*) put it inside an extra folder, so you get
   `Bito-TATE-Arcade/Bito-TATE-Arcade/theme.xml`. Copy the folder that has `theme.xml` directly inside it.
4. **Restart Batocera**: **Main Menu → Quit → Restart System**.
5. **Select the theme**: **Main Menu → User Interface Settings → Theme Set → Bito-TATE-Arcade**.

### Transferring the theme

You can use either Batocera's network share (Samba) or SSH/SFTP. Choose whichever method is more convenient for you.
For SSH/SFTP, Batocera's default login is user `root`, password `linux`.

#### Windows

**Option 1: Network Share**

1. Make sure your computer and Batocera are connected to the same network.
2. Open File Explorer.
3. Enter the following address in the address bar:

   ```text
   \\BATOCERA\share
   ```

   Alternatively, use your Batocera machine's IP address:

   ```text
   \\192.168.X.X\share
   ```

4. Open the `themes` folder.
5. Copy your extracted theme folder into it.

If Windows refuses to open the share (newer Windows 11 versions block guest access to network shares), use Option 2.

**Option 2: SSH/SFTP**

1. Download an SFTP client such as [WinSCP](https://winscp.net/).
2. Connect to your Batocera machine using its IP address.
3. Use protocol SFTP, port `22`, and your Batocera SSH credentials.
4. Navigate to `/userdata/themes/`.
5. Upload your extracted theme folder.

#### macOS

**Option 1: Network Share (the easiest in my opinion)**

1. Open Finder.
2. Press `Cmd + K` to open Connect to Server.
3. Enter:

   ```text
   smb://BATOCERA/share
   ```

   Alternatively, replace `BATOCERA` with your machine's IP address:

   ```text
   smb://192.168.X.X/share
   ```

4. Open the `themes` folder.
5. Copy your extracted theme folder into it.

**Option 2: SSH/SFTP**

1. Open Terminal and go to the folder that contains the extracted `Bito-TATE-Arcade` folder.
2. Upload the theme using:

   ```bash
   scp -r Bito-TATE-Arcade root@batocera.local:/userdata/themes/
   ```

   If `batocera.local` isn't found, use your machine's IP address instead (for example `root@192.168.X.X`).

#### Linux

**Option 1: Network Share**

1. Open your file manager.
2. Connect to the following network location:

   ```text
   smb://BATOCERA/share
   ```

   Alternatively, use your Batocera machine's IP address:

   ```text
   smb://192.168.X.X/share
   ```

3. Open the `themes` folder.
4. Copy your extracted theme folder into it.

**Option 2: SSH/SFTP**

1. Open a terminal and go to the folder that contains the extracted `Bito-TATE-Arcade` folder.
2. Upload the theme using:

   ```bash
   scp -r Bito-TATE-Arcade root@batocera.local:/userdata/themes/
   ```

   If `batocera.local` isn't found, use your machine's IP address instead (for example `root@192.168.X.X`).

## Game list

Every game list uses one layout: a screenshot and/or gameplay video inside the CRT window, with the game list below it.
The theme sets `defaultView="detailed"` and defines no other game list views, so Batocera always uses this layout,
whatever **Gamelist View Style** is set to.

Video and screenshot are fitted inside the CRT window with their aspect ratio kept, so nothing is cut off. Spare room
stays black. To fill the whole window instead (stretched, with the bezel hiding the edges), replace `<maxSize>` with `<size>`
in the `md_video` block of `theme.xml`, and enlarge the box. (The video element shows both the screenshot and the video.)

Games without a screenshot show a **NO SIGNAL** screen (`art/nosignal.png`, or **SIN SEÑAL** in Spanish) in the CRT
window. If the game has a video, it replaces the NO SIGNAL screen after the delay, the same way it replaces a screenshot.

The artwork has no place for the game logo (marquee) or the description, so they are not shown.

## System screen

The system screen uses the same cabinet frame. The CRT window shows the selected system's full name (for example
FINAL BURN NEO) and its game count. The systems are listed in the lower panel, styled like the game list.
No logo images are used: everything is text in the Bitcount font. Requires Batocera 39 or later.

I assume most cabinets that would use this theme only have one or two systems (for example FBNeo plus Favorites), so this screen is kept simple.

The frame stays still while you move through the list, as long as **UI Settings → List Transition** is on **Auto**
(the default). On **Slide**, Batocera slides the whole frame each time the selection changes.

## Language

The theme comes in English and Spanish. In Spanish the frame title says **JUEGOS** instead of **GAME LIST**, and games
without a screenshot show **SIN SEÑAL** instead of **NO SIGNAL**. The game count on the system screen says, for
example, **48 JUEGOS** instead of **48 GAMES**, even if Batocera's own menus are in another language.

To choose: **Main Menu → User Interface Settings → Theme Configuration → Language / Idioma**.

- **Auto** (the default) follows Batocera's language (**Main Menu → System Settings → Language**): Spanish if it is
  set to any Spanish, English otherwise.
- **English** or **Español** always use that language, whatever Batocera's language is.

## Status

- [x] Game list: one consistent layout for every arcade system
- [x] NO SIGNAL screen for games without a screenshot
- [x] System screen in the same frame, text only
- [x] Theme licence
- [x] English and Spanish artwork

First release supports 16:9 portrait screens only (1080 x 1920 and other 9:16 resolutions).

## Licence

The theme (`theme.xml` and everything in `art/` and `lang/`) is licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): you may share and adapt it with credit,
not for commercial use, and adaptations must use the same licence. See `LICENSE`.

The Bitcount font is not covered by that licence: it is under the SIL Open Font License 1.1 (`fonts/OFL-Bitcount.txt`).
