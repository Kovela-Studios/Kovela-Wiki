# Kovela Playback · 1.0.0

Minecraft Java 1.21.1 · Fabric · Java 21

[Español](#español) · [English](#english)

## Español

### Primeros pasos

Reproduce un video para todo el servidor, coloca un GIF en la pantalla de un jugador o convierte un cartel en una pantalla de cine. Para probarlo a solas, entra en un mundo con trucos activados.

#### Tu primer sticker

1. Completa la instalación y abre Minecraft una vez para crear la carpeta del mod.
2. Guarda un GIF animado como `prueba.gif` en `config/kovela_playback/` dentro de la instancia de Minecraft.
3. Abre el chat y ejecuta este comando. Verás el GIF en el centro durante cinco segundos.

```
/kpb sticker @s prueba.gif 5000 80 80 50 50
```

> Los siete comandos requieren nivel de permiso 2 o superior. Usa `@s` para ti, `@a` para todos o el nombre de un jugador. Desde la consola, usa un nombre o `@a`.

### Instalación

#### En cada computadora de juego

1. Usa **Minecraft Java 1.21.1**, Java 21 y [Fabric Loader](https://fabricmc.net/use/installer/) 0.16.0 o posterior. Esta edición es para Fabric.
2. Coloca el JAR de Kovela Playback 1.0.0 y [Fabric API](https://modrinth.com/mod/fabric-api) para 1.21.1 en `mods/`. Retira copias anteriores.
3. Para videos, añade [WaterMedia 3.0.4](https://modrinth.com/mod/watermedia) y [WaterMedia Binaries 3.0.4](https://modrinth.com/mod/watermedia-binaries). Las imágenes y los GIF se leen con Java.
4. Abre el juego, añade tus archivos multimedia y entra al mundo.

#### En un servidor multijugador

Instala Java 21 y Fabric para 1.21.1. Añade Fabric API y el mismo JAR de Kovela Playback a `mods/` y reinicia el servidor. WaterMedia solo se necesita en los clientes que reproducen video. No hace falta un plugin adicional.

> El servidor envía órdenes. Distribuye los archivos locales a cada jugador antes del evento. La reproducción puede empezar en momentos distintos según el tiempo de carga de cada equipo.

### Videos

#### 01 · Reproducir a pantalla completa

`/kpb video start <jugadores> <archivo>`

```
/kpb video start @a intro.mp4
```

Cada jugador puede tener un solo video a pantalla completa. Si ya está cargando o viendo uno, recibe un aviso y conserva el actual. Los demás pueden iniciar el nuevo. El video conserva sus proporciones y se recortan los bordes que sobresalen.

#### 02 · Detener un video

`/kpb video stop <jugadores>`

```
/kpb video stop @a
```

Para cambiar de video, detén el anterior y ejecuta `start` otra vez. El volumen sigue la barra **Volumen general** de cada jugador.

### Stickers

#### 03 · Mostrar una imagen o GIF

`/kpb sticker <jugadores> <archivo> <duración> <ancho> <alto> <x> <y>`

```
/kpb sticker @a logo.png 30000 96 54 50 20
```

El ejemplo muestra un logo de 96 × 54 durante 30 segundos en la parte superior central.

- **Duración** en milisegundos, de 1 a 86 400 000. Para cinco minutos usa `300000`.
- **Ancho y alto** de 1 a 4096 píxeles de interfaz. Mantén la proporción original para evitar deformaciones.
- **X e Y** sitúan el centro del sticker en porcentajes desde la izquierda y desde arriba. Usa `50 50` para centrarlo. En los extremos puede quedar recortado.

Cada sticker tiene su propio temporizador. Si se superponen, el último queda encima. Al desaparecer, verás los que sigan activos debajo. La memoria disponible limita cuántos se pueden cargar.

#### 04 · Quitar un archivo específico

`/kpb sticker stop <jugadores> <archivo>`

```
/kpb sticker stop @a logo.png
```

Quita todas las copias de ese archivo de la pantalla de los jugadores seleccionados. Escribe el nombre exacto con su extensión.

#### 05 · Quitar todos los stickers

`/kpb sticker clear <jugadores>`

```
/kpb sticker clear @a
```

También cancela las cargas pendientes. Los videos y los carteles siguen funcionando.

### Pantallas en el mundo

Coloca un cartel y apunta a su cara frontal desde menos de seis bloques. Ejecuta el comando en el juego. Un nuevo comando en el mismo cartel reemplaza su contenido.

#### 06 · Video en un cartel

`/kpb render-world video <archivo> <ancho> <alto> [pivote] [modo] [volumen]`

```
/kpb render-world video intro.mp4 128 72 center_center persist_on_hide 80
```

El video se repite en una pantalla de 8 × 4,5 bloques. Con el volumen del comando al 80 % y el volumen general al 50 %, el resultado es 40 %.

- `persist_on_hide` sigue reproduciendo el video fuera de la vista. Es el modo predeterminado.
- `pause_on_hide` pausa el video hasta que vuelvas a mirar.
- `restart_on_hide` vuelve a empezar al mirar de nuevo.

#### 07 · Imagen o GIF en un cartel

`/kpb render-world sticker <archivo> <duración> <ancho> <alto> [pivote]`

```
/kpb render-world sticker prueba.gif 10000 64 64 center_center
```

El GIF aparece durante diez segundos en una pantalla de 4 × 4 bloques. Cada bloque equivale a 16 unidades de tamaño.

#### Tamaño y anclaje

Los argumentos entre `< >` son obligatorios. Los que van entre `[ ]` son opcionales y se añaden en orden. El pivote indica qué punto de la pantalla queda unido al cartel.

- `center_bottom` centro inferior, predeterminado.
- `center_center` centro.
- `center_top` centro superior.
- `left_bottom` esquina inferior izquierda.
- `right_bottom` esquina inferior derecha.

> Rompe el cartel para quitar la pantalla. Las pantallas se pierden al reiniciar el servidor o volver a abrir el mundo. Cada cliente admite hasta 32 carteles y los muestra a una distancia máxima de 64 bloques.

### Archivos multimedia

Guarda tus archivos directamente en `config/kovela_playback/`. Usa nombres de hasta 80 caracteres antes del punto, con letras inglesas, números, guiones o guiones bajos. Evita espacios y escribe la extensión en minúsculas.

- **Videos** · `.mp4`
- **Stickers** · `.gif`, `.png`, `.jpg`, `.jpeg`
- **Por imagen** · Hasta 16 MiB, 4096 píxeles por lado, 600 fotogramas y 12 millones de píxeles sumados entre todos los fotogramas.

#### Enlaces HTTPS opcionales

Para permitir descargas, crea `hosts.txt` en la misma carpeta de cada cliente. Añade solo dominios exactos de confianza, uno por línea, sin protocolo ni ruta. Pon la URL directa entre comillas en el comando. No se siguen redirecciones. El límite para MP4 remotos es de 256 MiB.

> Cualquier servidor al que te conectes puede solicitar archivos de esos dominios. El sitio de descarga verá tu IP. Para usar archivos locales, deja la lista sin crear.

### Solución de problemas

#### El comando indica «Enviado», pero no veo nada

Comprueba la carpeta de la instancia que estás usando, el nombre exacto y la extensión. Prueba el primer comando con `@s`. El aviso de envío no garantiza que el archivo se haya abierto.

#### El GIF se queda quieto

Comprueba que el archivo tenga varios fotogramas. Cambiar la extensión de una imagen fija a `.gif` no crea una animación.

#### Me falta memoria para stickers

Reduce el tamaño original o los fotogramas del GIF. Cambiar solo el ancho del comando modifica el tamaño en pantalla, pero el cliente sigue leyendo el archivo completo.

#### El video no se reproduce

Comprueba las dependencias del cliente y prueba un MP4 local. Detén cualquier video anterior. Si el problema continúa, incluye el comando, la versión de WaterMedia y el mensaje de error en tu reporte.

[Discord de Kovela Studios](https://discord.gg/NhJHtxKtRe) · [Reportar un error](https://discord.gg/u7rMPJr4YG)

---

## English

### Quick start

Play a video for the entire server, put a GIF on one player’s screen or turn a sign into a movie screen. To test on your own, open a world with cheats enabled.

#### Your first sticker

1. Complete the installation and launch Minecraft once to create the mod folder.
2. Save an animated GIF as `prueba.gif` in your Minecraft instance’s `config/kovela_playback/` folder.
3. Open chat and run this command. The GIF will appear in the center for five seconds.

```
/kpb sticker @s prueba.gif 5000 80 80 50 50
```

> All seven commands require permission level 2 or higher. Use `@s` for yourself, `@a` for everyone or a player name. From the console, use a name or `@a`.

### Installation

#### On each player’s computer

1. Use **Minecraft Java 1.21.1**, Java 21 and [Fabric Loader](https://fabricmc.net/use/installer/) 0.16.0 or later. This build targets Fabric.
2. Put the Kovela Playback 1.0.0 JAR and [Fabric API](https://modrinth.com/mod/fabric-api) for 1.21.1 in `mods/`. Remove older copies.
3. For video, add [WaterMedia 3.0.4](https://modrinth.com/mod/watermedia) and [WaterMedia Binaries 3.0.4](https://modrinth.com/mod/watermedia-binaries). Images and GIFs use Java’s built-in decoder.
4. Launch the game, add your media files and join the world.

#### On a multiplayer server

Install Java 21 and Fabric for 1.21.1. Add Fabric API and the same Kovela Playback JAR to `mods/` and restart the server. Only clients playing video need WaterMedia. No additional plugin is required.

> The server sends commands. Distribute local files to each player before the event. Playback can start at slightly different times depending on each device’s load time.

### Videos

#### 01 · Play in full screen

`/kpb video start <players> <file>`

```
/kpb video start @a intro.mp4
```

Each player can have one full-screen video at a time. Anyone already loading or watching one gets a message and keeps the current video. Other players can start the new one. Playback preserves the aspect ratio and crops excess edges.

#### 02 · Stop a video

`/kpb video stop <players>`

```
/kpb video stop @a
```

To switch videos, stop the current one and run `start` again. Each player’s **Master Volume** slider controls the sound.

### Stickers

#### 03 · Display an image or GIF

`/kpb sticker <players> <file> <duration> <width> <height> <x> <y>`

```
/kpb sticker @a logo.png 30000 96 54 50 20
```

This displays a 96 × 54 logo near the top center for 30 seconds.

- **Duration** in milliseconds, from 1 to 86,400,000. For five minutes use `300000`.
- **Width and height** from 1 to 4096 GUI pixels. Preserve the original aspect ratio to avoid stretching.
- **X and Y** position the sticker’s center as percentages from the left and top. Use `50 50` to center it. At the edges, part of the sticker may be clipped.

Each sticker has its own timer. The latest one appears on top. When it expires, any active stickers underneath become visible. Available memory limits how many can load.

#### 04 · Remove a specific file

`/kpb sticker stop <players> <file>`

```
/kpb sticker stop @a logo.png
```

Removes every copy of that file from the selected players’ screens. Use the exact filename and extension.

#### 05 · Clear all stickers

`/kpb sticker clear <players>`

```
/kpb sticker clear @a
```

This also cancels pending sticker loads. Videos and signs keep playing.

### In-world screens

Place a sign and aim at its front from less than six blocks away. Run the command in game. Another command on the same sign replaces its content.

#### 06 · Play a video on a sign

`/kpb render-world video <file> <width> <height> [pivot] [mode] [volume]`

```
/kpb render-world video intro.mp4 128 72 center_center persist_on_hide 80
```

The video loops on an 8 × 4.5 block screen. With the command volume at 80% and master volume at 50%, the result is 40%.

- `persist_on_hide` keeps playing when out of view. This is the default.
- `pause_on_hide` pauses until the screen comes back into view.
- `restart_on_hide` starts over when the screen comes back into view.

#### 07 · Display an image or GIF on a sign

`/kpb render-world sticker <file> <duration> <width> <height> [pivot]`

```
/kpb render-world sticker prueba.gif 10000 64 64 center_center
```

The GIF appears for ten seconds on a 4 × 4 block screen. Each block equals 16 size units.

#### Size and placement

Arguments in `< >` are required. Arguments in `[ ]` are optional and must be added in order. The pivot determines which point of the screen attaches to the sign.

- `center_bottom` bottom center, the default.
- `center_center` center.
- `center_top` top center.
- `left_bottom` bottom left.
- `right_bottom` bottom right.

> Break the sign to remove its screen. Screens disappear when the server restarts or the world reopens. Each client supports up to 32 signs and displays them within 64 blocks.

### Media files

Put your files directly in `config/kovela_playback/`. Use up to 80 characters before the dot, with English letters, digits, hyphens or underscores. Avoid spaces and use lowercase extensions.

- **Videos** · `.mp4`
- **Stickers** · `.gif`, `.png`, `.jpg`, `.jpeg`
- **Per image** · Up to 16 MiB, 4096 pixels per side, 600 frames and 12 million total pixels across all frames.

#### Optional HTTPS links

To allow downloads, create `hosts.txt` in the same folder on each client. Add only trusted hostnames, one per line, without a protocol or path. Quote the direct URL in the command. Redirects are not followed. Remote MP4 files are limited to 256 MiB.

> Any server you join can request files from those domains. The download host sees your IP address. For local files, leave the list uncreated.

### Troubleshooting

#### The command says “Sent” but nothing appears

Check the folder of your active instance, the exact filename and the extension. Try the first sticker example with `@s`. A delivery message does not guarantee the file opened.

#### My GIF is still

Check that the file has multiple frames. Renaming a still image to `.gif` does not animate it.

#### Sticker memory warning

Reduce the GIF’s original resolution or frame count. Changing only the command width affects display size, but the client still reads the full file.

#### My video will not play

Check the client dependencies and try a local MP4. Stop any earlier video. If the problem persists, include the command, WaterMedia version and error message in your report.

[Kovela Studios Discord](https://discord.gg/NhJHtxKtRe) · [Report a bug](https://discord.gg/u7rMPJr4YG)

---

© 2026 Kovela Studios · @Aleczhy
