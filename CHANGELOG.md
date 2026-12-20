# Changelog

What each version of eVNC brought, newest first. Not every version is released on its own: the
notes of a [release](https://github.com/ericgur/eVNC-Releases/releases) list all versions since the previous release.

## 1.5.1 - 2026-12-21

- **Smoother video from standard VNC servers that wait for each request** (UltraVNC, for one): eVNC asks for the
  next update as soon as one starts to arrive, so the server prepares the next frame while eVNC decodes this one.
  Measured against UltraVNC playing a 60 fps video at 2560x1440: 16 updates a second instead of 13.
- JPEG pictures from standard servers decode with libjpeg-turbo instead of Windows' decoder, about 10% faster.
- UltraVNC tip: with **Desktop Duplication** on and its FPS slider (`MaxFPS`) at 60, the same video went from 16 to
  20-30 updates a second; with screen polling UltraVNC never sends more than 20.

## 1.5.0 - 2026-12-17

- **Any text on the clipboard with standard VNC servers** (the extended clipboard of TigerVNC, UltraVNC and
  RealVNC): UTF-8 instead of Latin-1, so accents beyond Western European, Greek, Cyrillic, Hebrew, Chinese and emoji
  arrive intact in both directions. **Images** go both ways too where the server takes them. Servers without the
  extended clipboard get Latin-1 text as before.
- **The server's keyboard layout decides the characters** on servers that take scan codes (QEMU, TigerVNC,
  x11vnc, wayvnc): keys go with their position on the keyboard as well as their character, as TigerVNC's own viewer
  sends them.
- **Caps Lock and Num Lock stay in step** with servers that report them (QEMU, TigerVNC): the lock keys are sent
  along, and when the session window gets the keyboard back the server's are set to match Windows'.
- **Cursors with real transparency** (TigerVNC), instead of the 1-bit mask, and the window title follows a
  rename of the remote desktop.

## 1.4.0 - 2026-12-16

- **Encrypted sessions with standard VNC servers (VeNCrypt with TLS)**: a server with a certificate that offers
  X509Vnc, X509Plain or X509None (TigerVNC with `-X509Cert`, `-X509Key` and `-SecurityTypes X509Vnc`; QEMU and
  x11vnc with TLS) gets TLS 1.3 or 1.2 through Windows' own TLS (SChannel). The status bar says "Encrypted (TLS
  1.3)" instead of "Not encrypted".
- **The server's certificate is checked like a Mac's identity key**: one that Windows trusts passes; any other is
  remembered on first use, and a different one later stops the sign-in before the password is sent, with a dialog
  that offers to trust the new certificate.
- TigerVNC's default (anonymous TLS, which Windows does not offer, and the VNC password) still signs in with the
  VNC password, unencrypted as before. A server that offers only anonymous TLS gets a message that says how to give
  it a certificate. X509Plain sends the computer's account name and password, inside TLS only.
- Text that applies to any server now says "remote computer" instead of "Mac" (system keys, the clipboard,
  the computer dialogs, "The remote computer closed the connection"). Mac-only features still say Mac.
- Preferences: the Ctrl/Windows/Alt mappings moved to their own "Modifier keys (Mac only)" section, since other
  servers always get a PC keyboard.
- After an automatic reconnect, the status bar says "Connected to ..." instead of "Reconnecting: Connected to ...".

## 1.3.0 - 2026-12-16

- **Standard VNC servers push their updates** (continuous updates, with the fences they need): TigerVNC sends each
  change as it happens, as a Mac does, instead of waiting for eVNC to ask for the next one. That saves a network
  round trip per update, which shows most off the LAN. Servers without them are asked for each update, as before.
- **Scale to fit resizes the remote desktop** to the window on servers that can (ExtendedDesktopSize: TigerVNC's
  Xvnc, x11vnc with Xvfb, QEMU, wayvnc), so the picture stays sharp at 1:1. A server that refuses is scaled by the
  graphics card as before, and eVNC stops asking. A desktop with several screens is never resized.
- **View → Display for standard servers with several screens**: show one screen, or all of them. The choice is
  remembered per computer.
- `tools/fakevnc/fakevnc.py` sends fences and continuous updates, reports its screen and resizes on request.

## 1.2.1 - 2026-12-14

- **Releases move to [eVNC-Releases](https://github.com/ericgur/eVNC-Releases/releases)**, a public repository with
  the downloads, the user guide and this changelog. Automatic updates and Help → Check for Updates now read it, so
  installed copies can update themselves at last. Copies from 1.2.0 and earlier look in the old place and never
  find an update: install 1.2.1 once by hand.
- Each release's notes list every version since the previous release, link to the download notes and the
  changelog, and come with `SHA256SUMS`, the checksums of both downloads.

## 1.2.0 - 2026-12-14

- **Help → Check for Updates**: checks GitHub for a newer eVNC now, even with automatic updates off. An installed
  eVNC downloads it, shows the progress in the update bar and offers Restart Now; the zip or a build opens the new
  version's release page instead. It also tells you when eVNC is up to date or why the check failed.
- **Tight encoding with JPEG for standard VNC servers**: View → Adaptive Quality asks TigerVNC, TightVNC,
  UltraVNC, x11vnc and the other Tight servers for JPEG (quality 6) where the screen shows photos or video, and for
  fills and palettes where it shows text and windows: far fewer bytes off the LAN. Full Quality asks for lossless
  Tight. View → Quality works with these servers now (it was turned off in 1.1.0), and the status bar names
  Tight when it is in use. JPEG is decoded by Windows (WIC): a whole 1920x1080 screen in about 5 ms.
- evnc-bench: `jpeg` times Tight's JPEG rectangles on a generated frame. `tools/fakevnc/fakevnc.py` sends Tight
  rectangles to a viewer that asks for them.
- **No more Sign In prompt for servers without a password**: once a standard VNC server has let eVNC in without
  a password, eVNC remembers it for that computer and connects straight away next time. If the server later asks
  for a password, the prompt comes back on the next connect.
- **"Not encrypted"** in the status bar of a session with a standard VNC server: its picture, keys and clipboard
  cross the network unencrypted, as with any VNC viewer (the tooltip says so). A Mac's sessions are always
  encrypted.
- Tests: `evnc_tests` now runs a session against a small VNC server inside the test, on 127.0.0.1. It covers the
  RFB 3.3, 3.7 and 3.8 sign-ins, a refused password, Raw, Hextile, CopyRect, the cursor, the clipboard both ways,
  keys and the mouse, the heartbeat on a still screen and a change of screen size.

## 1.1.0 - 2026-12-13

- **Standard VNC servers**: eVNC now connects to TightVNC, TigerVNC, UltraVNC, RealVNC, x11vnc, QEMU and other
  standard servers, as well as to Macs. It speaks RFB 3.3, 3.7 and 3.8 with VNC password sign-in or none (leave
  the account name empty), decodes ZRLE, zlib, Hextile, CopyRect and Raw, and shows the server's cursor as the
  native Windows cursor. Clipboard text is shared in Latin-1, the standard's character set. A still screen keeps
  the connection alive with a one-pixel request every 2 seconds.
- With these servers the keyboard is a PC's: Ctrl, Alt and Win send Control, Alt and Super, Insert sends Insert,
  and the mouse's Back/Forward buttons send Alt+Left/Right. Adaptive quality, High Performance and display
  selection are Mac features, so their menu items are turned off.
- A server that offers only sign-ins eVNC lacks (TigerVNC's VeNCrypt, RealVNC's RA2) gets a message that says
  which setting to change.
- Fixed: a session window that closed right after opening (a refused password, say) logged "Renderer stopped:
  CreateSwapChainForHwnd failed". The renderer now stops before its window is destroyed.
- evnc-probe: `--vnc` signs in to a standard server; `--verbose` logs each standard update and heartbeat. `tools/fakevnc/fakevnc.py` is a small fake server to test it with.
- The roadmap plans the rest of standard VNC through 1.5.0: Tight with JPEG, continuous updates and remote resize,
  VeNCrypt over TLS, and the UTF-8 clipboard (docs/research/standard-vnc.md §7).

## 1.0.0 - 2026-12-06

- **Adaptive quality decodes 2.3 times faster**: a recorded Adaptive session takes 17 ms instead of 38 ms to
  decode, with the same pixels. eVNC reads the bit stream a word at a time, decodes most codes with a lookup
  table, skips the empty rows of each tile's inverse DCT, and converts colours without a per-pixel rounding call.
- **Full quality decodes about 20% faster**: a rectangle as wide as the screen, the usual case, is inflated
  straight into the picture instead of going through a copy.
- High Performance: when the graphics card is still busy with a picture, eVNC waits about 1 ms before retrying,
  where it could wait a whole Windows timer tick (up to 15.6 ms) before. The encryption of both modes was measured
  too. It runs in Windows' own crypto (CNG), at about 830 MB/s for Standard mode and 2.3 µs a packet for High
  Performance, so it was left as it is.
- **evnc-bench**, a new tool, measures each decoding path offline on recordings made with evnc-probe: Adaptive,
  Full quality, the record layer, SRTP and the GPU's HEVC decoding. It prints the median time and a checksum of
  the decoded pixels. evnc-probe's `--dump` now also saves Full quality's zlib and ZRLE rectangles.
- **Developer documentation**: every class, function and member has its comment, `doxygen docs/Doxyfile` builds
  the API reference with no warnings, and docs/architecture.md maps the modules, threads
  and data paths.

## 0.11.0 - 2026-12-06

- **Two virtual displays in High Performance**: the Mac gets a second virtual display, right of the first, and eVNC
  shows it in a second window. The two windows open side by side, display 1 on the left as on the Mac, and both
  are scaled down when they do not fit one monitor, so both are fully visible. Move either window to another
  monitor, or make it full screen on its own (Ctrl+Alt+Enter works in either window) to see its display 1:1. Each
  display follows its own window's size and the density of the screen it is on. The keyboard goes to the Mac from
  whichever window is in front. Drag a Mac window out of one eVNC window into the other to move it to that display.
- Turn it on per computer with *Two virtual displays, a window for each* in its Edit dialog, or during a session
  with **View → Two Displays** (the session reconnects). Closing either window ends the session.
- A Mac that offers only one virtual display gets one, and eVNC says so.
- evnc-probe: `--hp-displays 2`, `--hp-size2` and `--hp-resize`; `--hevc` writes display 2's stream to
  `NAME.2.h265`, as `eVNC.exe --record-media` does.

## 0.10.0 - 2026-12-05

- **Sound in High Performance**: the Mac's sound plays on this PC, through Windows' default output device. It
  follows you when you switch the output (headphones, speakers), and only uses the device while sound arrives.
  eVNC adds about 50 ms of delay (a 30 ms jitter buffer and the sound card's own buffer).
- **View → Mute Sound** turns it off for a session and is remembered for that computer, as is *Play the Mac's
  sound on this PC* in its Edit dialog. The Mac keeps its own speakers muted during High Performance either way.
- A lost sound packet becomes a short fade instead of a click, and eVNC evens out the small speed difference
  between the Mac's sound clock and the PC's.
- Fixed: after a window resize, High Performance video could show **blocky artifacts** on moving parts of the
  screen until the next keyframe. Whether it happened depended on the picture count before the resize, so it seemed
  tied to particular window sizes.
- `eVNC.exe --record-media FOLDER` records each High Performance session's video and sound, for diagnosis.
- evnc-probe: `--sound` records the sound packets, `--sound-decode` decodes a recording (`--wav` writes it out).
- The downloads include the license of FDK-AAC, which decodes the sound (`licenses\FDK-AAC`).

## 0.9.0 - 2026-12-02

- The icon shows a lowercase **e** instead of the capital E, in the same colours.
- The mouse's **Back and Forward** side buttons work on the Mac: they send Command-[ and Command-], the Back and
  Forward shortcut in Safari, Finder, Chrome and most Mac apps. Before, eVNC ignored them.

## 0.8.1 - 2026-11-29

- eVNC has an **icon**: a white E on a light blue square with rounded corners. It is on the taskbar, in the Start
  menu, on every eVNC window and on eVNC Setup.
- The computer list is now the **eVNC Control Center**, and its title no longer shows the version. **Help → About
  eVNC** shows the version.
- `eVNC.exe` carries its version in its file properties.

## 0.8.0 - 2026-11-29

- **High Performance**, a third picture choice beside Adaptive and Full (in a computer's Edit dialog and the
  session's View menu). The Mac streams a virtual display as HEVC 4:4:4 video over encrypted UDP, which eVNC decodes
  on the graphics card. Text stays sharp, and ordinary work takes a few Mbit/s.
- The virtual display follows the session window, pixel for pixel: at 2x on a high-DPI screen, otherwise at 1x.
  The Mac moves its windows there while connected and puts them back afterwards.
- Needs a Mac with Apple silicon on macOS 14 or later, and a graphics card that decodes HEVC 4:4:4 (NVIDIA GTX 16 or
  newer, Intel 11th generation or newer). eVNC uses Standard when the Mac does not offer it.
- No sound yet: the Mac mutes its speakers during a High Performance session, and eVNC plays its sound in a later
  version.
- evnc-probe: `--high-performance`, `--hp-size`, `--hevc`, `--hevc-decode`.

## 0.7.1 - 2026-11-28

- eVnc is now **eVNC**: the window titles, the program (`eVNC.exe`), the downloads (`eVNC-Setup-…`, `eVNC-…zip`),
  the Start menu shortcut and the *Installed apps* entry. Your computers, preferences and saved passwords carry
  over unchanged.
- eVNC 0.7.0 does not find the renamed download, so it cannot update itself to this version. Install 0.7.1 once
  with eVNC Setup; it replaces 0.7.0 in place, and later updates are automatic again.

## 0.7.0 - 2026-11-28

- eVNC Setup: open `eVnc-Setup-0.7.0-win-x64.exe` and eVNC installs and starts. There are no questions and no
  administrator prompt. It installs for your Windows account in `%LOCALAPPDATA%\Programs\eVNC`, with a Start menu
  shortcut and an *Installed apps* entry.
- Automatic updates. An installed eVNC checks GitHub twice a day and downloads a new version in the background,
  checked against the SHA-256 digest GitHub publishes. The update installs when you quit eVNC, and a Windows
  notification says whether it worked. *Restart Now* in the computer list installs it right away. It can be turned
  off in Preferences.
- Uninstalling (from *Installed apps*) keeps your computers, preferences and saved passwords unless you choose to
  delete them.
- The portable zip is still available. It does not update itself.

## 0.6.0 - 2026-11-28

- Adaptive quality (Apple's encoding 1011): DCT-coded tiles that sharpen to near-lossless while the picture is
  still. About a tenth of Full quality's bandwidth (0.25 MB/s measured, against 3.5 MB/s for zlib).
- Adaptive is the default. *View → Full Quality* switches a session to lossless and is remembered per computer
  (also in its Edit dialog). The status bar shows the codec in use.
- evnc-probe: `--adaptive`, `--dump`, `--replay`, `--switch-quality`.

## 0.5.0 - 2026-11-28

- A computer list replaces the connect dialog: *All computers* plus your own lists. Add and remove with **+**/**-**,
  drag and drop, or the right-click menu.
- Several Macs at once, each in its own centered window. Keys go to the session in the foreground.
- Asks for the password when none is stored. Recent hosts are imported once.
- Closing the computer list ends every session.
- When the Mac refuses because a management app is open, eVNC says to quit Apple Remote Desktop or Screen Sharing
  on the Mac.

## 0.4.0 - 2026-11-28

- RSA sign-in (security type 33) is now the default. eVNC pins the Mac's identity key on first use and will not
  send the password if the key changes. Diffie-Hellman is still available in Preferences.
- Display selection (*View → Display*) on Macs with several screens, remembered per Mac.
- Automatic reconnect: a lost connection is noticed after 5 s without data. The last picture stays, dimmed, while
  eVNC retries after 1, 2, 4, 8, 15, then every 30 s.
- evnc-probe: `--auth`, `--pin`, `--display`, `--repeat`, `--no-push`.

## 0.3.0 - 2026-11-28

- Shared clipboard in both directions: text, and images (PNG; Mac TIFF/JPEG decoded with Windows WIC). It uses
  Apple's pasteboard protocol, and echo suppression stops the two clipboards from ping-ponging.
- *Share clipboard* toggle in the Session menu and in Preferences.
- evnc-probe: `--clipboard` round-trip test.

## 0.2.0 - 2026-11-27

- Scale to fit (the default): the Mac renders at the window's size, and GPU bicubic/trilinear scaling covers
  resizes.
- Actual size mode, with density matching for Retina Macs.
- Full screen with Ctrl+Alt+Enter.
- Preferences dialog with configurable modifier mapping (presets: *Mac key positions*, *Windows shortcuts*).
- Fixed: system-key capture, a black flash after resizing, reversed horizontal scrolling.

## 0.1.0 - 2026-11-27

- First version: connects to macOS Screen Sharing with Apple's RFB 003.889 dialect (Diffie-Hellman sign-in,
  encrypted record layer, server push), which avoids the lag of generic VNC viewers.
- zlib/ZRLE decoding, the native Windows cursor for the remote cursor, and a Direct3D 11 renderer.
- Keyboard capture with positional modifier mapping. Passwords are stored in the Windows Credential Manager.
- evnc-probe diagnostic tool, unit tests, CMake presets and a Visual Studio 2026 solution.
