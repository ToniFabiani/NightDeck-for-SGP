<img src="nightdeck.png" alt="NightDeck" width="128">

# NightDeck for SGP

**[English](#english) · [Español](#español)**

Read-only web dashboard for observatories running Sequence Generator Pro.
Panel web de solo lectura para observatorios con Sequence Generator Pro.

**© 2026 Toni Fabiani** · Free of charge / Gratuito · **[Download / Descargar](../../releases)**

> 🧪 **Test version / Versión de prueba.** Try it during the day first. · Pruébala primero de día.

> ⚠️ **LAN or VPN only. Never expose it to the internet.** · **Solo en red local o VPN. Nunca abierto a internet.**

![NightDeck for SGP](screenshot.png)

*Simulated data, computer-generated images. · Datos simulados, imágenes generadas por ordenador.*

---

## English

See your whole observatory on a phone, tablet or PC: SGP rigs, last FITS frame, PHD2 guiding, power,
all-sky camera, CloudWatcher, seeing monitor and IP cameras. It only reads. It never sends commands to
SGP, the mount or any device.

This is an unofficial project, not affiliated with the makers of Sequence Generator Pro.
The interface and installer are in English and Spanish. Both follow your browser or Windows language, and you can
switch them with the *ES EN* button on the page or the link at the top of the installer.

### What you can show

Everything starts switched off, and you enable only what you own.

| Item | Needs |
|---|---|
| Rigs (none, one or several, 1–4 telescopes each) | The agent on each capture PC |
| Camera, mount, filter wheel, focuser and plate-solving status | SGP and its API (port 59590) |
| Time to the meridian | The above, plus the longitude in the settings. Accurate to 1–2 minutes |
| Last frame, target, filter, exposure, temperature | The folder where SGP saves its FITS files, uncompressed. Subfolders are included |
| Guiding graph, RMS and lost-star alarm | PHD2 with its server enabled |
| Power and sensors | An ASCOM Switch or ObservingConditions driver |
| Roof or dome shutter: open, closed or moving | The roof connected in SGP (nothing to set up), or its ASCOM Dome driver. It is only read, never moved. For information only, not a safety system |
| All-sky, seeing monitor, two IP cameras | An image URL, MJPEG, RTSP (needs FFmpeg) or a file |
| CloudWatcher and unsafe-sky alarm | AAG CloudWatcher Solo, or a Boltwood, key=value or JSON file |

When several SGP instances run on one PC, only one of them has the API. Set the others to *FITS only*.

### Where each part goes

- **Panel:** on one PC only, one that stays on all night. It can be the same PC that runs SGP.
- **Agent:** on every PC that runs SGP, including the panel PC if SGP runs there too.
- **Phone, tablet or home PC:** you only need a browser. The Android app is optional.

### Install

You need 64-bit Windows 10 or 11.

1. Download **`NightDeck-Setup`** from *Releases* to the PC that will host the panel. It includes everything, Python too.
   It is not digitally signed, so Windows SmartScreen may warn you: *More info → Run anyway*.
2. Open it and choose **Install the panel**. It asks for a settings password and starts the panel at every logon.
3. Open `http://localhost:8090/setup` and enter the password.
4. Fill in your observatory name, rigs and sources, then press **Save settings**.
5. On each capture PC, open the same file and choose **Install the agent**. It asks for the panel address,
   the password and which rig that PC is. FITS folders are paths on the capture PC.
   Enter only the main folder: subfolders are searched too, so you never change it for a new target or night.
   Use a different folder for each telescope.
6. In PHD2, enable **Tools → Enable Server**.
7. From another device on your network, open `http://<panel-PC-IP>:8090/`.

If other devices cannot connect, allow the port in an administrator PowerShell:

```powershell
New-NetFirewallRule -DisplayName "NightDeck" -Direction Inbound -Protocol TCP -LocalPort 8090 -Profile Private -Action Allow
```

If your VPN adapter uses the *Public* profile, change it to *Private* in Windows, or the rule will not apply.

**Update:** open the new `NightDeck-Setup` on every PC. Your settings are kept.
**Remove:** *NightDeck* folder in the Start menu, *Remove the panel* or *Remove the agent*. Then delete the folder it was installed in.

### Forgot the settings password?

It cannot be recovered, but you can set a new one. Your settings and agents are kept. On the panel PC, open PowerShell
and run these two lines. Nothing shows while you type the password.

```powershell
& "$env:LOCALAPPDATA\NightDeck\.venv\Scripts\python.exe" "$env:LOCALAPPDATA\NightDeck\run.py" --password-only
Stop-ScheduledTask "NightDeck Panel"; Start-Sleep 5; Start-ScheduledTask "NightDeck Panel"
```

### View it from a phone, tablet or another PC

**On the same network as the observatory:** open `http://<panel-PC-IP>:8090/`. The installer shows the address when it finishes.

**From home or anywhere else,** use a VPN. For example, with ZeroTier:

1. Create a free account and a private network on the ZeroTier website. You get a network ID.
2. Install ZeroTier on the panel PC and on your phone, tablet or home PC, and join them all to that network ID.
3. Authorize each device on the ZeroTier website.
4. Note the IP that ZeroTier gives the panel PC, and open `http://<that-IP>:8090/` on your device.
5. Optional: use the browser's *Add to Home screen* to open it like an app.

**Android app (optional):** `NightDeck-Android-X.Y.Z.apk` only displays the panel. It asks for the panel's address once, opens full screen, can keep the screen on and, while it is open, sounds the alarm if the bell is on. It does not replace the panel, which must be running on a PC, nor the VPN away from home. The Back gesture opens its menu.

### Help and license

- **Problems or ideas?** Open an *Issue* on the project's GitHub page. Say which version you have and what you see, and
  hide any address or password in your screenshots. It is maintained in spare time, so there is no guaranteed response time.
- **License:** free to use and to share unchanged. Selling it, modifying it or removing the author's name is not allowed.
  See [LICENSE](LICENSE).

This repository holds the documentation and the downloads, not the source code.

### Security and privacy

- **Do not forward the port on your router.** Away from home, use a VPN such as ZeroTier, Tailscale or WireGuard.
- Anyone on your network can view the panel, including camera images, without a password. Only the settings need it.
- Coordinates, addresses, folders and PC names are visible only after logging in.
- The connection is plain HTTP by default. You can add your own HTTPS certificate in the settings.
- Your settings stay on your PCs, in `config.json`, `auth.json`, `agents.json` and `agente.json`.
  **Do not share them:** `config.json` holds camera passwords in plain text, and the agent files hold an access token.
- NightDeck sends no telemetry and contacts only the addresses you enter.

---

## Español

Ve todo tu observatorio desde el móvil, la tablet o el PC: equipos con SGP, última foto, guiado de PHD2,
alimentación, allsky, CloudWatcher, medidor de seeing y cámaras IP. Solo lee: nunca envía órdenes a SGP,
a la montura ni a ningún aparato.

Es un proyecto no oficial, sin relación con los creadores de Sequence Generator Pro.
La web y el instalador están en español e inglés. Siguen el idioma de tu navegador o de Windows, y se cambian
con el botón *ES EN* de la página o el enlace de arriba en el instalador.

### Qué puedes ver

Todo empieza apagado, y activas solo lo que tengas.

| Elemento | Qué necesita |
|---|---|
| Equipos (ninguno, uno o varios, con 1 a 4 telescopios) | El agente en cada PC de captura |
| Estado de cámara, montura, rueda de filtros, enfocador y resolución de placas | SGP y su API (puerto 59590) |
| Tiempo hasta el meridiano | Lo anterior y la longitud en la configuración. Precisión de 1 a 2 minutos |
| Última foto, objeto, filtro, exposición y temperatura | La carpeta donde SGP guarda las FITS, sin comprimir. Incluye las subcarpetas |
| Gráfica de guiado, RMS y alarma de estrella perdida | PHD2 con el servidor activado |
| Alimentación y sensores | Un controlador ASCOM Switch u ObservingConditions |
| Techo o cúpula: abierto, cerrado o moviéndose | El techo conectado en SGP (no hay que configurar nada) o su controlador ASCOM Dome. Solo se lee, nunca se mueve. Es informativo, no un sistema de seguridad |
| Allsky, medidor de seeing y dos cámaras IP | La dirección de una imagen, MJPEG, RTSP (con FFmpeg) o un fichero |
| CloudWatcher y alarma de cielo inseguro | AAG CloudWatcher Solo, o un fichero Boltwood, clave=valor o JSON |

Si usas varias instancias de SGP en un PC, solo una tiene API. En las demás elige *Solo FITS*.

### Dónde va cada parte

- **Panel:** en un solo PC, que esté encendido toda la noche. Puede ser el mismo donde corre SGP.
- **Agente:** en cada PC que tenga SGP, también en el del panel si SGP corre ahí.
- **Móvil, tablet o PC de casa:** basta con el navegador. La app de Android es opcional.

### Instalación

Hace falta Windows 10 u 11 de 64 bits.

1. Descarga **`NightDeck-Setup`** de *Releases* en el PC donde correrá el panel. Lo lleva todo dentro, también Python.
   No tiene firma digital, así que Windows puede avisar: *Más información → Ejecutar de todas formas*.
2. Ábrelo y elige **Instalar el panel**. Te pide una contraseña para la configuración y deja el panel
   arrancando solo al iniciar sesión.
3. Abre `http://localhost:8090/setup` y entra con la contraseña.
4. Pon el nombre de tu observatorio, tus equipos y tus fuentes, y pulsa **Guardar configuración**.
5. En cada PC de captura, abre el mismo archivo y elige **Instalar el agente**. Te pide la dirección
   del panel, la contraseña y qué equipo es ese PC. Las carpetas de FITS son rutas del PC de captura.
   Pon solo la carpeta principal: busca también en las subcarpetas, así que no hay que cambiarla con cada objeto o noche.
   Usa una carpeta distinta para cada telescopio.
6. En PHD2, activa **Herramientas → Activar servidor**.
7. Desde otro aparato de tu red, abre `http://<IP-del-PC-del-panel>:8090/`.

Si los demás aparatos no conectan, permite el puerto en un PowerShell de administrador:

```powershell
New-NetFirewallRule -DisplayName "NightDeck" -Direction Inbound -Protocol TCP -LocalPort 8090 -Profile Private -Action Allow
```

Si el adaptador de tu VPN usa el perfil *Público*, cámbialo a *Privado* en Windows o la regla no se aplicará.

**Actualizar:** abre el `NightDeck-Setup` nuevo en cada PC. Tu configuración se conserva.
**Quitar:** en el menú Inicio, carpeta *NightDeck*, *Quitar el panel* o *Quitar el agente*. Después borra la carpeta donde se instaló.

### ¿Has olvidado la contraseña de la configuración?

No se puede recuperar, pero sí poner una nueva. La configuración y los agentes se conservan. En el PC del panel, abre
PowerShell y ejecuta estas dos líneas. Al escribir la contraseña no se ve nada.

```powershell
& "$env:LOCALAPPDATA\NightDeck\.venv\Scripts\python.exe" "$env:LOCALAPPDATA\NightDeck\run.py" --password-only
Stop-ScheduledTask "NightDeck Panel"; Start-Sleep 5; Start-ScheduledTask "NightDeck Panel"
```

### Verlo desde el móvil, la tablet u otro PC

**En la misma red que el observatorio:** abre `http://<IP-del-PC-del-panel>:8090/`. El instalador muestra la dirección al terminar.

**Desde casa o cualquier otro sitio,** usa una VPN. Por ejemplo, con ZeroTier:

1. Crea una cuenta gratuita y una red privada en la web de ZeroTier. Te da un identificador de red.
2. Instala ZeroTier en el PC del panel y en tu móvil, tablet o PC de casa, y únelos todos a ese identificador.
3. Autoriza cada aparato en la web de ZeroTier.
4. Apunta la IP que ZeroTier da al PC del panel y abre `http://<esa-IP>:8090/` en tu aparato.
5. Opcional: con *Añadir a pantalla de inicio* del navegador lo abres como si fuera una aplicación.

**App para Android (opcional):** `NightDeck-Android-X.Y.Z.apk` solo muestra el panel. Pide su dirección una vez, se abre a pantalla completa, puede mantener la pantalla encendida y, mientras está abierta, hace sonar la alarma si la campana está activada. No sustituye al panel, que tiene que estar en marcha en un PC, ni a la VPN fuera de casa. El gesto Atrás abre su menú.

### Ayuda y licencia

- **¿Problemas o ideas?** Abre un *Issue* en la página del proyecto en GitHub. Di qué versión tienes y qué ves, y tapa
  las direcciones y contraseñas en las capturas. Se mantiene en ratos libres, así que no hay un plazo de respuesta.
- **Licencia:** se puede usar gratis y compartir sin cambios. No se puede vender, modificar ni quitar el nombre del autor.
  Está en [LICENSE](LICENSE).

Este repositorio contiene la documentación y las descargas, no el código fuente.

### Seguridad y privacidad

- **No abras el puerto en el router.** Fuera de casa, usa una VPN como ZeroTier, Tailscale o WireGuard.
- Cualquiera que esté en tu red puede ver el panel, incluidas las cámaras, sin contraseña. Solo la configuración la pide.
- Las coordenadas, direcciones, carpetas y nombres de PC solo se ven tras entrar con la contraseña.
- La conexión es HTTP sin cifrar. En la configuración puedes añadir tu propio certificado HTTPS.
- Tu configuración se queda en tus PC, en `config.json`, `auth.json`, `agents.json` y `agente.json`.
  **No los compartas:** `config.json` guarda las contraseñas de las cámaras sin cifrar, y los de los agentes, una clave de acceso.
- NightDeck no envía estadísticas a nadie y solo conecta con las direcciones que tú pongas.

---

© 2026 Toni Fabiani · [License / Licencia](LICENSE) · [Third-party software](THIRD_PARTY.md)
