# PTZ Control Web

**Control gratuito de cámaras PTZ desde el navegador.** Hecho por [Culto em Off](https://www.cultoemoff.com.br) para iglesias, transmisiones y producciones en vivo.

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

**[⬇️ Descargar para Windows y macOS](https://github.com/CultoemOff/PTZ-Control-Web-Releases/releases/latest)**

![PTZ Control Web en diseño horizontal: cámaras, controles PTZ y presets](https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/horizontal-es.webp)

## Dónde usarlo

- **OBS Studio** — como panel acoplable (*Docks → Custom Browser Docks*) con la dirección `http://127.0.0.1:8765/obs`.
- **Directamente en el navegador** — abre la misma dirección.
- **Otros programas** compatibles con fuente de navegador.

## Funciones

- **Pan, Tilt, Zoom, Enfoque y Home**, con velocidad ajustable y enfoque automático activado por defecto.
- **Presets con nombre** — clic para llamar, clic derecho para guardar, teclas 1–0 como atajo; el último llamado queda resaltado hasta que la cámara se mueva.
- **Hasta 8 cámaras**, con indicador de cámara en línea.
- **Protocolos:** VISCA over IP (UDP/TCP), VISCA Serie, ONVIF y **USB (UVC)** — OBSBOT Tiny 2 y otras webcams PTZ.
- **Búsqueda de cámaras** en la red (ONVIF).
- **Seguimiento automático (beta):** el programa encuentra a la persona en la imagen de OBS y mueve la cámara para mantenerla en el encuadre, con cualquier cámara. Un clic en la persona elige a quién seguir; la tecla T o L3 del control lo activa y desactiva.
- **Control de videojuegos USB** para mover, hacer zoom, enfocar, llamar presets y cambiar de cámara; un icono arriba indica cuando está conectado.
- **OBS Studio:** atajos de teclado con el nombre de cada cámara y de cada preset, cambio automático de cámara según la escena (en el Modo Estudio, la cámara de la Vista previa, aunque esté al aire) e indicación PGM/PVW.
- **Plugins para Elgato Stream Deck y Ulanzi Deck (D200)**, instalados con un clic en Configuración: presets con nombre, movimiento, zoom, enfoque, home y cambio de cámara.
- **Control desde el móvil**, en la misma red: lee el código QR en Configuración → General → Acceso desde el móvil y usa el joystick, el zoom, los presets y el cambio de cámara. Contraseña opcional; desactivado por defecto.
- **Bitfocus Companion** por HTTP.
- **Copia de seguridad** de cámaras, presets y configuración en un archivo guardado donde elijas, y restauración de la misma forma.
- **Actualización desde el propio programa** (Acerca de → Buscar actualizaciones).
- Portugués, inglés, español, francés y alemán · tema claro y oscuro · diseño horizontal o vertical · modo compacto automático dentro de OBS.

<p align="center">
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/gamepad-obsbot.webp" width="330" alt="Control de videojuegos USB moviendo una OBSBOT Tiny 2">
  &nbsp;
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/vertical-es.webp" width="290" alt="Diseño vertical, tema claro">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/cameras-es.webp" width="640" alt="Registro de cámaras con búsqueda en la red">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/tracking-panel-es.webp" width="420" alt="Panel de seguimiento: el marco verde muestra a la persona que la cámara está siguiendo">
  &nbsp;
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/remote-phone-frame-es.webp" width="210" alt="Control desde el móvil: joystick, zoom, presets y cambio de cámara">
</p>

## Compatibilidad

| | |
|---|---|
| **Windows** | 10 y 11 (64 bits) |
| **macOS** | 13.5 o posterior, Apple silicon e Intel |
| **OBS Studio** | 33 o superior (panel y plugin de atajos) |
| **Elgato Stream Deck** | app 6.5 o superior; todos los modelos con teclas (Mini, MK.2, XL, Neo, +) |
| **Ulanzi Deck** | D200, con Ulanzi Studio 3.0.11 o superior |
| **Cámaras** | VISCA over IP (UDP/TCP), VISCA Serie (RS-232/RS-422 o adaptador USB, hasta 7 cámaras en cadena), ONVIF y USB (UVC) |

Los plugins de Stream Deck y Ulanzi se instalan desde **Configuración → Stream Deck y Ulanzi** y usan las cámaras configuradas en PTZ Control Web.

## Instalación en Windows

1. Descarga y ejecuta `PTZ-Control-Web-Setup.exe` desde la [página de descargas](https://github.com/CultoemOff/PTZ-Control-Web-Releases/releases/latest). Windows pide permiso de administrador.
2. Confirma la carpeta de plugins de OBS (la sugerida sirve para la mayoría de las instalaciones).
3. Listo: PTZ Control Web se inicia con Windows y el acceso directo del escritorio abre el panel.

El programa queda en `C:\Program Files\Culto em Off\PTZ Control Web`. Cada usuario de Windows tiene sus propias cámaras, presets y ajustes: uno no cambia lo del otro.

## Instalación en macOS

1. Descarga `PTZ-Control-Web-macOS.pkg` de la [página de descargas](https://github.com/CultoemOff/PTZ-Control-Web-Releases/releases/latest) (el mismo archivo sirve para Mac con Apple silicon o Intel).
2. Ábrelo. La primera vez, macOS avisa que no pudo verificar al desarrollador: abre **Ajustes del Sistema → Privacidad y seguridad**, haz clic en **Abrir igualmente** y vuelve a abrir el archivo.
3. Sigue el instalador (pide la contraseña de administrador). PTZ Control Web se inicia con el Mac, y la app **PTZ Control Web** de la carpeta Aplicaciones abre el panel. Reinicia OBS para cargar los atajos.

Para quitarlo: `sudo "/Applications/PTZ Control Web.app/Contents/Resources/uninstall.sh"` en Terminal. Las cámaras y los presets quedan en `~/Library/Application Support/PTZ Control Web`.

Todo funciona en tu propia computadora: no se necesita internet para controlar cámaras de la red local.

## Bitfocus Companion (HTTP)

```text
POST http://127.0.0.1:8765/api/companion/camera/1/preset/1/recall
POST http://127.0.0.1:8765/api/companion/camera/1/move/up?speed=8
POST http://127.0.0.1:8765/api/companion/camera/1/move/stop
```

La cámara se puede indicar por número, nombre, ID o `active` (la cámara seleccionada).

## Desarrollo

Requiere Node.js 22 o más reciente.

```bash
npm install
npm run dev     # http://127.0.0.1:8765/obs
npm test
npm run build:integrations   # plugins do Stream Deck e da Ulanzi
```

## Licencia

PTZ Control Web es software libre: puede redistribuirse y modificarse bajo los términos de la [GNU General Public License](LICENSE), versión 2 o (a su elección) cualquier versión posterior. Copyright © 2026 Jonas Silva y Daniel Frizzatti. Los componentes de terceros conservan sus propias licencias (vea `models/NOTICE.txt`).

PTZ Control Web es un proyecto independiente, sin vínculo con el OBS Project.

## Acerca de

Un proyecto de **Culto em Off**, creado por **Jonas Silva** (creador de Culto em Off) y **Daniel Frizzatti** (diseño y desarrollo) para compartir herramientas de audio, video y transmisión para iglesias.

[cultoemoff.com.br](https://www.cultoemoff.com.br) · [Curso de OBS Studio](https://cultoemoff.com.br/formacoes/culto-ao-vivo-com-excelencia) · [YouTube](https://www.youtube.com/@CultoemOff) · [Instagram](https://www.instagram.com/cultoemoff/)
