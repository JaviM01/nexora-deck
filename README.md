<img src="icono.png" width="96" alt="Nexora Deck logo">

# Nexora Deck

**English** | [Español](#español)

A key deck for your PC. Press a shortcut, hit a key, and your app, website or terminal opens. A tiny native app written in Rust that closes as soon as you use it.

**[Download nexora-deck-setup.exe](https://github.com/JaviM01/nexora-deck/releases/latest/download/nexora-deck-setup.exe)** (3 MB, for 64-bit Windows 10 and 11)

![Nexora Deck in the Color style](deck.png)

- **Open anything:** apps, websites in your default browser, folders, files and terminal commands.
- **Mute your mic with one key,** even without opening the deck if you give that key its own shortcut.
- **Soundboard through your mic:** pick from 90 built-in sounds (air horn, sad trombone, applause…) or add your own (MP3, WAV, OGG, even videos) and play them on Discord and in games along with your voice. Give each one a shortcut and it works with the deck closed. [How to set it up](#sounds-through-your-mic).
- **Use it from your phone:** scan a QR code and your keys appear on your phone. Tap one and it plays or opens on your PC. No app to install and no account. [How it works](#from-your-phone).
- **Home Assistant lights:** turn your lights and switches on and off with a key. It lights up while the light is on, and works from your phone and in games too. [How to connect it](#home-assistant).
- **Replay that:** keep the last 30 seconds of your Discord call at hand, trim the best moment and turn it into a sound key. [How it works](#replay-that).
- **Volume of each app:** turn down your music, your game or Discord separately, from the deck or from your phone.
- **Type to talk:** write something and it's spoken through your mic with the voices that come with Windows. Works offline, with one-tap phrases.
- **Share your sounds:** copy a whole section, paste it on Discord with Ctrl+V, and your friend drags the file onto their deck.
- **Sections:** keep your apps in one tab and your sounds in another, on your PC and on your phone.
- **Sound:** mute it or switch between speakers and headphones.
- **Logos included:** almost 200 well-known apps and sites get their logo and color automatically.
- **No duplicates:** if the app is already open, it comes to the front.
- **Groups and combos:** keep several keys inside one, or open several things at once.
- **Claude Code projects:** open each one in its folder, with the option to continue the last conversation.
- **Keyboard friendly:** each key shows the letter that triggers it.
- Two styles (Color and Glass), 6, 15 or 32 keys per page, English and Spanish.
- Updates itself.

![Nexora Deck in the Glass style](glass.png)

### Sounds through your mic

Windows only lets sounds into your mic through a virtual one, so you need [VB-CABLE](https://vb-audio.com/Cable/), free and made by VB-Audio. You install it once:

1. In Nexora Deck, go to **Settings > Play through your mic** and press **Install VB-CABLE**. It is downloaded from the official website and its signature is checked before opening it.
2. Allow it when Windows asks, press **Install Driver** and restart your PC. It turns itself on when you're back, and your voice keeps going through your usual mic.
3. On Discord, choose **Default** or **CABLE Output** as input device and turn off noise suppression, echo cancellation and automatic input sensitivity, with the sensitivity bar at the minimum. Otherwise Discord removes the sounds or only lets them through while you talk.

Without VB-CABLE, sounds play only for you. With it on, a small process waits in the background and only opens your mic while an app is using it. Your voice is never recorded or sent anywhere by Nexora Deck.

### From your phone

<img src="phone.png" width="480" alt="Nexora Deck on a phone">

1. In Nexora Deck, go to **Settings > Use from your phone** and turn it on. If Windows asks about the firewall, allow access.
2. With your phone on the same network as your PC, scan the QR code with the camera and open the link.
3. Add it to your home screen from the browser menu, and it's there like any other app.

Your own PC serves the page over your home network: nothing goes through the internet. Each code works once, only the phones you connect can get in (up to 4) and you can remove them at any time. A phone can press your keys, change the volume, type to talk and create sound keys. It can't create or change keys that open apps, websites or commands. The connection isn't encrypted, so use it only on networks you trust. It's off by default.

### Home Assistant

You need your own [Home Assistant](https://www.home-assistant.io) already running.

1. In Nexora Deck, press an empty key, type **home** and choose **Home Assistant**.
2. Press **Open my profile**. On the Security tab, at the very bottom, create a long-lived access token and copy it.
3. Paste it in Nexora Deck, press **Connect** and choose a light from the list.

It works with lights, switches, fans, scenes and scripts. The deck stays open when you press one, and it shows the change even if someone uses the wall switch, as long as Home Assistant knows about it. The token is stored encrypted on your PC and is only sent to the address you enter. If that address starts with http, as most home setups do, the connection isn't encrypted, so use it only on networks you trust.

### Replay that

<img src="replay.png" width="480" alt="Trimming a saved moment in Nexora Deck">

Turn it on in **Settings > Replay that**. While you're in a Discord call, the last 30 seconds stay in your PC's memory. Nothing is written to disk until you press the key, and up to 5 moments are kept. Your own voice isn't included. It's off by default and needs Windows 10 version 2004 or later.

It records other people's voices, so tell your friends you use it and ask before sharing a clip. Depending on where you live, their permission may be required.

### Light on resources

| | |
|---|---|
| **Closed** | About 2 MB of RAM and 0% CPU: a tiny windowless process that only waits for your shortcuts. You can turn it off in Settings and let Windows handle them |
| **Sounds through your mic, if turned on** | Another small process: about 2 MB of its own memory, 0.1% of one core while waiting and 0.5% during a call |
| **Replay that, if turned on** | In that same process: about 6 MB more and 0.3% of one core during a call |
| **Use from your phone, if turned on** | Another process: about 16 MB of RAM and 0% CPU while no phone is using it |
| **Open and idle** | 31 MB of RAM (14 MB of its own) and 0% CPU |
| **While animating** | Up to about 3% of the processor, with the mouse constantly moving across the keys |
| **Opening it** | About 0.06 seconds |
| **Size** | 3 MB |

Measured on a Ryzen 5 5600X with version 0.2.0 and 15 keys on screen. Your numbers may vary slightly.

If you close the deck while it is downloading an update, it finishes in the background (20 seconds at most) and then exits.

### Games and anti-cheat

Nexora Deck is designed to stay away from your games. It doesn't read or touch other programs' memory, inject anything, simulate key presses, record your keyboard, draw over games or ask for administrator rights (only the VB-CABLE installer does, if you choose to install it). By default, the deck doesn't open over full-screen games.

No app can guarantee how every anti-cheat will behave, but it doesn't use any of the techniques they look for.

### If Windows shows a warning when installing

You may see "Windows protected your PC", because the app does not have a paid certificate. Click **More info**, then **Run anyway**.

### What data it sends

No accounts and no statistics. It goes online to check for a new version (GitHub) and, when you add a website, to download its icon. If you ask it to install VB-CABLE, it also downloads it from vb-audio.com. If you connect Home Assistant, it only talks to the address you enter.

### Uninstalling

In Windows, go to **Settings > Apps > Installed apps > Nexora Deck > Uninstall**.

The logos belong to their owners. Most come from [Simple Icons](https://simpleicons.org). Nexora Deck is not affiliated with those brands. The built-in sounds come from [Freesound](https://freesound.org) and are in the public domain (CC0). The QR codes are made with [Project Nayuki's generator](https://www.nayuki.io/page/qr-code-generator-library) (MIT license).

---

## Español

Un panel de teclas para tu PC. Pulsas un atajo, tocas una tecla y se abre tu programa, web o terminal. Es un programa diminuto hecho en Rust que se cierra en cuanto lo usas.

**[Descargar nexora-deck-setup.exe](https://github.com/JaviM01/nexora-deck/releases/latest/download/nexora-deck-setup.exe)** (3 MB, para Windows 10 y 11 de 64 bits)

- **Abre lo que quieras:** programas, webs en tu navegador predeterminado, carpetas, archivos y comandos de terminal.
- **Silencia el micro con una tecla,** incluso sin abrir el panel si le pones un atajo propio.
- **Sonidos por el micro:** elige entre 90 que ya vienen (bocina, trombón triste, aplausos…) o añade los tuyos (MP3, WAV, OGG y hasta vídeos) y que se oigan en Discord y en los juegos junto a tu voz. Con un atajo propio funcionan con el panel cerrado. [Cómo activarlo](#sonidos-por-el-micro).
- **Úsalo desde el móvil:** escanea un código QR y tus teclas salen en el móvil. Tocas una y suena o se abre en tu PC. Sin instalar nada en el móvil y sin cuentas. [Cómo funciona](#desde-el-móvil).
- **Luces de Home Assistant:** enciende y apaga tus luces y enchufes con una tecla. Se ilumina mientras la luz está encendida, y funciona también desde el móvil y dentro de los juegos. [Cómo conectarlo](#conectar-home-assistant).
- **Repite eso:** ten a mano los últimos 30 segundos de tu llamada de Discord, recorta el mejor momento y conviértelo en una tecla de sonido. [Cómo funciona](#repite-eso).
- **Volumen de cada programa:** baja la música, el juego o Discord por separado, desde el panel o desde el móvil.
- **Escribe y que hable:** escribes algo y se oye por tu micro con las voces que trae Windows. Funciona sin internet y tiene frases a un toque.
- **Comparte tus sonidos:** copia un apartado entero, pégalo en Discord con Ctrl+V y tu amigo arrastra el archivo a su panel.
- **Apartados:** tus programas en una pestaña y tus sonidos en otra, en el PC y en el móvil.
- **Sonido:** siléncialo o cambia entre altavoces y cascos.
- **Logos incluidos:** casi 200 programas y webs conocidos salen solos con su logo y su color.
- **Sin duplicados:** si el programa ya está abierto, lo trae al frente.
- **Grupos y combinaciones:** guarda varias teclas dentro de una o abre varias cosas a la vez.
- **Proyectos de Claude Code:** abre cada uno en su carpeta, con la opción de continuar la última conversación.
- **Pensado para el teclado:** cada tecla enseña la letra que la activa.
- Dos estilos (Color y Cristal), 6, 15 o 32 teclas por página, español e inglés.
- Se actualiza solo.

### Sonidos por el micro

Windows solo deja meter sonidos en el micro a través de uno virtual, así que hace falta [VB-CABLE](https://vb-audio.com/Cable/), gratuito y de la empresa VB-Audio. Se instala una vez:

1. En Nexora Deck, entra en **Ajustes > Que se oigan por el micro** y pulsa **Instalar VB-CABLE**. Se descarga de la web oficial y se comprueba su firma antes de abrirlo.
2. Dale permiso cuando Windows lo pida, pulsa **Install Driver** y reinicia el PC. Al volver se activa solo, y tu voz sigue entrando por tu micro de siempre.
3. En Discord, elige **Default** o **CABLE Output** como dispositivo de entrada y apaga la supresión de ruido, la cancelación de eco y la sensibilidad de entrada automática, con la barra al mínimo. Si no, Discord borra los sonidos o solo los deja pasar mientras hablas.

Sin VB-CABLE, los sonidos los oyes solo tú. Con él activado, un pequeño proceso espera en segundo plano y solo abre tu micro mientras algún programa lo está usando. Nexora Deck no graba tu voz ni la envía a ningún sitio.

### Desde el móvil

<img src="phone.png" width="480" alt="Nexora Deck en un móvil">

1. En Nexora Deck, entra en **Ajustes > Usar desde el móvil** y actívalo. Si Windows pregunta por el firewall, permite el acceso.
2. Con el móvil en la misma red que el PC, apunta al código QR con la cámara y abre el enlace.
3. Añádelo a la pantalla de inicio desde el menú del navegador y lo tendrás como una app más.

La página la sirve tu propio PC por la red de casa: nada pasa por internet. Cada código vale una sola vez, solo entran los móviles que tú conectes (hasta 4) y puedes quitarlos cuando quieras. El móvil puede pulsar tus teclas, cambiar el volumen, escribir para que hable y crear teclas de sonido. No puede crear ni cambiar teclas que abran programas, webs o comandos. La conexión no va cifrada, así que úsalo solo en redes de confianza. Viene apagado de serie.

### Conectar Home Assistant

Necesitas tener ya tu propio [Home Assistant](https://www.home-assistant.io) funcionando.

1. En Nexora Deck, pulsa una casilla vacía, escribe **home** y elige **Home Assistant**.
2. Pulsa **Abrir mi perfil**. En la pestaña Seguridad, abajo del todo, crea un token de acceso de larga duración y cópialo.
3. Pégalo en Nexora Deck, pulsa **Conectar** y elige una luz de la lista.

Funciona con luces, enchufes, ventiladores, escenas y guiones. El panel sigue abierto al pulsar, y enseña el cambio aunque alguien use el interruptor de la pared, siempre que Home Assistant se entere. La clave se guarda cifrada en tu PC y solo se envía a la dirección que pongas. Si esa dirección empieza por http, como en casi todas las casas, la conexión no va cifrada: úsalo solo en redes de confianza.

### Repite eso

<img src="replay.png" width="480" alt="Recortando un momento guardado en Nexora Deck">

Actívalo en **Ajustes > Repite eso**. Mientras estás en una llamada de Discord, los últimos 30 segundos se quedan en la memoria del PC. No se escribe nada en el disco hasta que pulsas la tecla, y se guardan como mucho 5 momentos. Tu voz no se incluye. Viene apagado de serie y necesita Windows 10 versión 2004 o posterior.

Graba la voz de otras personas: avisa a tus amigos de que lo usas y pídeles permiso antes de compartir un recorte. Según dónde vivas, puede ser obligatorio.

### Gasta muy poco

| | |
|---|---|
| **Cerrado** | Unos 2 MB de RAM y 0 % de CPU: un proceso diminuto y sin ventana que solo espera tus atajos. Se puede quitar en Ajustes y dejárselos a Windows |
| **Sonidos por el micro, si los activas** | Otro proceso pequeño: unos 2 MB de memoria propia, un 0,1 % de un núcleo en espera y un 0,5 % en una llamada |
| **Repite eso, si lo activas** | En ese mismo proceso: unos 6 MB más y un 0,3 % de un núcleo en una llamada |
| **Usarlo desde el móvil, si lo activas** | Otro proceso: unos 16 MB de RAM y 0 % de CPU mientras ningún móvil lo usa |
| **Abierto y quieto** | 31 MB de RAM (14 MB propios) y 0 % de CPU |
| **Mientras se anima** | Hasta un 3 % del procesador, moviendo el ratón sin parar por las teclas |
| **Al abrirlo** | Unos 0,06 segundos |
| **Tamaño** | 3 MB |

Medido en un Ryzen 5 5600X con la versión 0.2.0 y 15 teclas a la vista. En el tuyo puede variar un poco.

Si cierras el panel mientras descarga una actualización, la termina en segundo plano (20 segundos como mucho) y sale.

### Juegos y anticheat

Nexora Deck está pensado para no acercarse a tus juegos. No lee ni toca la memoria de otros programas, no inyecta nada, no simula pulsaciones, no registra el teclado, no dibuja encima de los juegos ni pide permisos de administrador (solo los pide el instalador de VB-CABLE, si decides instalarlo). De serie, el panel no se abre sobre juegos a pantalla completa.

Ningún programa puede garantizar cómo se comportará cada anticheat, pero no usa ninguna de las técnicas que buscan.

### Si Windows avisa al instalar

Puede salir «Windows protegió su PC», porque el programa no lleva un certificado de pago. Pulsa **Más información** y después **Ejecutar de todas formas**.

### Qué datos envía

No hay cuentas ni estadísticas. Se conecta a internet para mirar si hay una versión nueva (GitHub) y, al añadir una web, para descargar su icono. Si le pides que instale VB-CABLE, también lo descarga de vb-audio.com. Si conectas Home Assistant, habla solo con la dirección que tú pongas.

### Quitarlo

En Windows, **Configuración > Aplicaciones > Aplicaciones instaladas > Nexora Deck > Desinstalar**.

Los logos son de sus dueños. La mayoría vienen de [Simple Icons](https://simpleicons.org). Nexora Deck no tiene relación con esas marcas. Los sonidos que vienen de serie son de [Freesound](https://freesound.org) y de dominio público (CC0). Los códigos QR se hacen con el [generador de Project Nayuki](https://www.nayuki.io/page/qr-code-generator-library) (licencia MIT).
