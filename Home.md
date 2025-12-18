# ASS Timer (UI + WebSocket Server) — Wiki

ASS Timer is a small Windows app that sends the current **minute-of-hour** or **second-of-minute** to **OBS Studio’s Advanced Scene Switcher (ASS)** via a **generic WebSocket** connection (**not** the OBS WebSocket protocol).
![UI](https://github.com/user-attachments/assets/8621477f-52e3-41c8-ad41-55864b055252)


This enables ASS macros to react to *where you are within the current hour* (for example: run a macro at minute 15 of every hour, or trigger actions every 5 seconds).

---

## What it sends (to OBS / Advanced Scene Switcher)

ASS Timer sends **plain-text numbers only** (no JSON) so it works well with ASS **“Generic websocket message”**:

- **Minutes:** `0..59` (example: `34`)
- **Seconds:** `0..59` (example: `25`)

---

## Components

The project ships as two executables:

- **ASS Timer UI** (`ASS_Timer_UI.exe`)  
  Settings, start/stop, status display, tray integration.
- **WebSocket Server** (`ASS_WS_Server.exe`)  
  The server ASS connects to.

### Settings & logs location

ASS Timer stores settings and logs in:

- `%LOCALAPPDATA%\ASS_Timer\`

---

## Quick start (end users)

### 1) Install

Go to the repository **Releases** page and download the latest Windows installer (`.exe`).  
Run the installer and launch **ASS Timer UI**.

### 2) Start the server in ASS Timer UI

1. Open **ASS Timer UI**
2. Choose whether you want to send **minutes** or **seconds**
3. Click **Start**

### 3) Connect OBS Advanced Scene Switcher (ASS)

In OBS:

1. Open **Advanced Scene Switcher**
2. Find the **Generic WebSocket** feature (the connection used for “Generic websocket message”)
3. Add a connection to:

   - `ws://<your-ip>:5678`

4. Make sure the option **“Use the obs-websocket protocol” is OFF**

> The app uses a standard WebSocket server and **does not** speak the OBS WebSocket protocol.

### 4) Use the value in macros

In your ASS macros, use the incoming message value as a condition. Examples:

- “If message equals `00` → switch to Scene A”
- “If message equals `30` → play a stinger / show overlay”
- “If message mod 5 == 0 → run every 5 seconds” *(depends on your macro logic)*

---

## Protocol (Generic WebSocket)

### Connection

Clients connect to:

- `ws://<host>:<port>`

Default:

- `ws://127.0.0.1:5678`

### Messages sent to normal clients (OBS/ASS)

- Plain-text numeric string: `0..59`
- No JSON required for ASS

### UI monitoring connection

The UI may connect as a **monitor client** and receive **JSON status events** for display only.  
These JSON events are **not required** for the OBS/ASS workflow.

---

## Troubleshooting

### ASS does not connect

- Confirm the server is **Started** in ASS Timer UI
- Confirm the URL matches your machine and port, e.g. `ws://127.0.0.1:5678`
- Confirm **“Use the obs-websocket protocol” is OFF**
- If connecting from another PC, ensure Windows Firewall allows inbound TCP on the chosen port

### No messages in ASS

- Ensure you enabled **sending minutes** or **sending seconds** in the UI
- Check logs under `%LOCALAPPDATA%\ASS_Timer\` (especially `ASS_WS_Server.log`)

### Port already in use

- Stop other apps using the port
- Change the port in the UI (if available) and reconnect ASS using the new address

---

## Building on Windows (developers)

### Prerequisites

- Windows 10/11
- Python 3.11
- PowerShell 7 (recommended)
- Inno Setup 6 (optional; for the installer)

### Install Python dependencies

```powershell
py -3.11 -m pip install --upgrade pip
py -3.11 -m pip install -r requirements.txt
```

### Build the EXEs (PyInstaller)

From the project root:

```powershell
Remove-Item -Recurse -Force .\build, .\dist -ErrorAction SilentlyContinue
py -3.11 -m PyInstaller --noconfirm ASS_WS_Server.spec
py -3.11 -m PyInstaller --noconfirm ASS_Timer_UI.spec
```

Outputs:

- `dist\ASS_WS_Server\ASS_WS_Server.exe`
- `dist\ASS_Timer_UI\ASS_Timer_UI.exe`

### Build the installer (Inno Setup)

Open `installer\ASS_Timer_Setup.iss` in **Inno Setup Compiler** and build.

The installer expects the EXEs to exist in `dist\...` as listed above.

---

## Changelog

See `CHANGELOG.md` in the repository.

---

## Contributing

See `CONTRIBUTING.md`.

When reporting bugs, include:

- Windows version
- OBS version
- Advanced Scene Switcher version
- Logs (remove sensitive info if needed):
  - `%LOCALAPPDATA%\ASS_Timer\ASS_WS_Server.log`
  - UI log from the app window

---

## Security

See `SECURITY.md`.  
If you believe you found a security issue, **do not** open a public issue — contact the maintainer privately.

---

## License

See `LICENSE` in the repository (GPL-3.0).

---

## Suggested screenshots for the Wiki

To help people searching “Advanced Scene Switcher” and “OBS”, add clear screenshots with short captions:

1. **ASS Timer UI (main window)**  
   Show Start/Stop, the selected mode (minutes or seconds), the port, and status.

2. **ASS connection screen in Advanced Scene Switcher**  
   Show `ws://<ip>:5678` and the **obs-websocket protocol OFF** setting.

3. **An example ASS macro using the received value**  
   A simple “when message == 30” macro is enough for understanding.

4. **System tray integration**  
   Show tray icon + tooltip/status.

5. **Log location / example log entry** *(optional)*  
   Show where to find `%LOCALAPPDATA%\ASS_Timer\` and what a healthy log looks like.

---

## Repo language policy (recommended)

If you want the entire repository to be English-only, consider:

- README, docs, installer strings, UI text: English
- Issues/PR templates: English
- Comments/commit messages: English (or at least English summaries)
