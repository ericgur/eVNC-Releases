# eVNC

> This repository publishes the eVNC downloads ([releases](https://github.com/ericgur/eVNC-Releases/releases)) and this guide.
> The source code and the development documents are in a separate, private repository.

Eric's take on a VNC client: high-performance screen sharing from **Windows (x64)** to **macOS**.

Most VNC clients answer the Mac as a generic RFB 3.8 viewer, so the Mac's `screensharingd` runs them in a legacy
mode: stop-and-wait updates, no cursor channel, lossless encodings only. That is where the 1-second keystroke lag
comes from. eVNC speaks Apple's own **RFB 003.889** dialect, as Apple's Screen Sharing (Standard) does:

- Apple account sign-in: **RSA** (security type 33; the credentials travel under a random AES key wrapped with
  the Mac's RSA-2048 key). eVNC remembers each Mac's identity key on first use and refuses to send the password
  if it ever changes, as SSH does. Diffie-Hellman (type 30, 4096-bit group) remains available in Preferences.
- Apple's encrypted record layer (AES-128-CBC with a SHA-1 trailer).
- **Server push** (`AutoFrameBufferUpdate`, interval 0): no request round trip per update.
- The cursor shape comes separately from the picture and is shown as the **native Windows cursor**, with zero lag.
- **Scale to fit** (the default): the Mac renders at the window's size (`SetServerScaling`), so the picture
  stays pixel-sharp at 1:1 and uses less bandwidth. The GPU covers the moments in between, with bicubic
  upscaling and mipmapped trilinear downscaling. **Actual size** shows 1:1, panning across larger screens, and
  can density-match Retina Macs.
- **Full screen** with **Ctrl+Alt+Enter**, a combination eVNC keeps for itself.
- A Direct3D 11 renderer on its own thread: flip-model swapchain, at most one queued frame, dirty-rectangle
  uploads.
- A low-level keyboard hook, so Win, Alt+Tab and the rest reach the Mac (optional). **Configurable modifier
  mapping** in Preferences, with presets: *Mac key positions* (Ctrl→Control, Win→Option, Alt→Command; the
  default) and *Windows shortcuts* (Ctrl→Command, so Ctrl+C copies on the Mac).
- **Adaptive quality** (Apple's encoding 1011, DCT-coded 8x8 tiles that sharpen to near-lossless while the
  picture is still), the default: about a tenth of the bandwidth of Full quality. *View → Full Quality* switches
  the current session to lossless and is remembered for that computer (also in its Edit dialog); the status bar
  shows the codec in use.
- **Shared clipboard**, both directions: text (UTF-8) and images (PNG; Mac TIFF/JPEG decoded with Windows
  WIC). It uses Apple's own pasteboard protocol (AutoPasteboard, fetch, archive), not RFB cut-text, and
  suppresses echoes so the two clipboards never ping-pong.
- **Display selection** (View → Display) on Macs with several screens: one display, or all of them combined.
  The choice is remembered per Mac.
- **Automatic reconnect** after a dropped connection (network loss, Mac sleep, logout), noticed after 5 seconds
  without data (the Mac heartbeats every 2 s even on a still screen). The last picture stays, dimmed, while eVNC
  retries after 1, 2, 4, 8, 15, then every 30 seconds (Session → Reconnect retries at once).
- **eVNC Control Center**, the computer list: saved connections in *All computers*, plus your own lists that
  reference them (a Mac can be in several lists). **+** and **-** add and remove computers in the selected list
  (in *All computers*, **-** deletes); drag computers from *All computers* onto a list, or use the right-click
  menu. Each Mac opens in its own window, so several can be used at once. Saved in
  `%APPDATA%\eVNC\eVNC\connections.json`. **Help → About eVNC** shows the version.
- Passwords are stored in the Windows Credential Manager (DPAPI, per Windows user), or asked for when connecting.
- **High Performance** (macOS 14+ on Apple silicon): the Mac streams a **virtual display the size of the
  window** as HEVC 4:4:4 video over SRTP/UDP, and eVNC decodes it on the graphics card with its own HEVC front end
  and Direct3D 11 video (no codec library), straight into the renderer. Needs a GPU with HEVC 4:4:4 decoding
  (NVIDIA GTX 16 and newer, Intel 11th generation and newer). The Mac's **sound** (AAC-ELD) plays on this PC's
  default output device (eVNC adds about 50 ms) and follows a change of output device; **View → Mute Sound** turns it
  off per computer. **Two virtual displays** (per computer, or View → Two Displays) put the Mac's second display
  in a second window, for example on another monitor; each display follows its own window's size.
- **Standard VNC servers** too (TightVNC, TigerVNC, UltraVNC, RealVNC, x11vnc, QEMU and others): RFB 3.3, 3.7
  and 3.8, VNC password or no sign-in (leave the account name empty), **encrypted with TLS** where the server
  has a certificate (VeNCrypt X509Vnc, X509Plain or X509None; the certificate is checked like a Mac's identity
  key), Tight with JPEG (View → Adaptive Quality)
  or lossless (Full Quality), ZRLE, zlib, Hextile, CopyRect and Raw, the server's cursor as the native Windows
  cursor (with transparency where the server has it), the clipboard (UTF-8 text and images with the extended
  clipboard of TigerVNC, UltraVNC and RealVNC; Latin-1 text elsewhere), and a PC keyboard (Ctrl, Alt and Win send
  Control, Alt and Super; scan codes where the server takes them, so its own layout decides the characters, with
  Caps Lock and Num Lock kept in step). Servers
  that can push their updates without a request each (TigerVNC) do so, Scale to fit resizes the remote desktop to
  the window where the server allows it, and View → Display shows one of several screens. The Mac-only features
  are turned off for these servers.
- **eVNC Setup** installs eVNC with one double-click and no administrator prompt. **Automatic updates** download
  in the background, install when you quit eVNC (or at once with *Restart Now*) and end with a Windows
  notification that says whether the update worked.

## Status

**v1.5.0** brings the extended clipboard (UTF-8 text and images) to standard VNC servers, sends scan codes to
servers that take them, keeps Caps Lock and Num Lock in step, and shows cursors with transparency. Earlier
versions: v1.4.0 encrypted sessions with standard VNC servers (VeNCrypt with TLS); v1.3.0 let standard VNC servers
push their updates, resized the remote desktop to the window in Scale to fit and showed one of several screens
with View → Display; v1.2.1 published the downloads, this guide and the changelog in the public
repository [eVNC-Releases](https://github.com/ericgur/eVNC-Releases), where automatic updates find them (copies up
to 1.2.0 need one manual install of 1.2.1); v1.2.0 Tight with JPEG for standard VNC servers and
Help → Check for Updates; v1.1.0 standard VNC servers as well as Macs; v1.0.0 decodes Adaptive quality 2.3
times faster and Full quality about 20% faster, adds evnc-bench, and documents the code; v0.11.0 two
virtual displays in High Performance, each in its own window; v0.10.0 the Mac's sound in High Performance; v0.9.0
the mouse's Back and Forward buttons and a lowercase e on the icon; v0.8.1 the icon, eVNC Control Center and Help →
About eVNC; v0.8.0 High Performance mode; v0.7.1 renamed eVnc to eVNC; v0.7.0 brought eVNC Setup and automatic
updates; v0.6.0 Adaptive quality (Apple's encoding 1011) for Wi-Fi and remote links; v0.5.0 the computer list with
user lists and several sessions at once; v0.4.0 RSA sign-in, display selection and automatic reconnect; v0.3.0 the
shared clipboard; v0.2.0 hardware-accelerated scaling, full screen and Preferences; v0.1.0 the connection itself.
Each version's changes are in [CHANGELOG.md](CHANGELOG.md).

## Download

[Releases](https://github.com/ericgur/eVNC-Releases/releases) has two downloads:

- **`eVNC-Setup-<version>-win-x64.exe`** (recommended). Open it and eVNC installs and starts. It installs for your
  Windows account only, in `%LOCALAPPDATA%\Programs\eVNC`, so no administrator rights are needed. It adds a Start
  menu shortcut and an *Installed apps* entry. The setup is not code-signed yet, so SmartScreen may say "Windows
  protected your PC": choose *More info* → *Run anyway*.
- `eVNC-<version>-win-x64.zip`, the portable copy: extract it anywhere and run `eVNC.exe`. It does not update
  itself.

Both include the licenses of eVNC, Qt and the code inside Qt, FDK-AAC (with where its source is) and
libjpeg-turbo, in `LICENSE.txt` and `licenses\`.

### Updates

An installed eVNC checks the latest GitHub release 10 seconds after it starts and then twice a day. A newer
version downloads in the background into `%LOCALAPPDATA%\eVNC\eVNC\updates`. It is used only if it matches the
SHA-256 digest GitHub lists for the file. The Control Center then says the update is ready: it installs when you
quit eVNC, or right away with **Restart Now**. Open sessions are never interrupted without asking. A Windows
notification reports the result. A failed update leaves the current version working, and eVNC tries again the
next time it quits (three times per version). *Preferences → Updates* turns this off. Setup logs to
`%LOCALAPPDATA%\eVNC\eVNC\setup.log`.

**Help → Check for Updates** checks right away, even with automatic updates off, and also retries a version that
failed to install. The update bar shows the check and the download; then eVNC says it is up to date, or offers
**Restart Now** for the new version. A copy not installed by eVNC Setup (the zip, or a build) only says that a
newer version exists and opens its release page.

### Uninstall

*Settings → Apps → Installed apps → eVNC → Uninstall* (or `Uninstall.exe` in the install folder). Your computer
list, preferences and saved passwords stay, unless you tick *Also delete my computers, preferences and saved
passwords*.

## Mac setup

System Settings → General → Sharing → **Screen Sharing** on (or Remote Management). Allow the account you will
sign in with. The legacy "VNC viewers may control screen with password" option is not needed.

## License

MIT, see [LICENSE](LICENSE).
