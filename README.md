<p align="center">
  <img src="docs/assets/banner.png" alt="FlowDeck — control your Windows PC from your Android phone over your own Wi-Fi" width="100%">
</p>

<p align="center">
  <a href="https://github.com/AyushPandey218/FlowDeck/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/AyushPandey218/FlowDeck?style=for-the-badge&color=a78bfa&labelColor=09081a&label=release"></a>
  <a href="https://github.com/AyushPandey218/FlowDeck/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/AyushPandey218/FlowDeck/total?style=for-the-badge&color=c9a6ff&labelColor=09081a&label=downloads"></a>
  <img alt="Windows + Android" src="https://img.shields.io/badge/Windows-%2B_Android-7ee0b0?style=for-the-badge&logo=android&logoColor=white&labelColor=09081a">
  <img alt="Rust + Tauri" src="https://img.shields.io/badge/Rust-Tauri_2-ffb36b?style=for-the-badge&logo=rust&logoColor=white&labelColor=09081a">
  <img alt="Licence" src="https://img.shields.io/badge/licence-MIT-ffc861?style=for-the-badge&labelColor=09081a">
</p>

<p align="center">
  <b>Your PC, from your phone.</b><br>
  Pair once with a QR code, then launch apps, watch live stats, send files and share your clipboard — all over your own network.
</p>

<p align="center">
  <a href="https://github.com/AyushPandey218/FlowDeck/releases/latest"><b>⬇ Download for Windows + Android</b></a>
  &nbsp;·&nbsp;
  <a href="docs/architecture.md">Architecture</a>
  &nbsp;·&nbsp;
  <a href="docs/protocol.md">Protocol</a>
  &nbsp;·&nbsp;
  <a href="docs/roadmap.md">Roadmap</a>
</p>

<table>
  <tr>
    <td width="58%" valign="middle">
      <img src="docs/assets/preview.webp" alt="FlowDeck's desktop Dashboard Builder next to the Android app's Monitor and Home screens" width="100%">
    </td>
    <td width="42%" valign="middle">
      <h2>Your desk,<br>in your pocket.</h2>
      <p>📱 One tap to launch, lock or mute<br>📊 Live CPU, RAM and network stats<br>🔒 Local network only — no cloud</p>
    </td>
  </tr>
</table>

---

## ✨ Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎛️ Your own control deck</h3>
      Build pages and categories of actions on the PC: open apps or websites, send hotkeys, change volume, mute, lock, show the desktop or switch virtual desktops. They appear on your phone instantly.
    </td>
    <td width="50%" valign="top">
      <h3>📊 Live PC monitor</h3>
      CPU, RAM, GPU, disk, upload and download speed, uptime and latency, streamed to the desktop and your phone about once a second.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>📁 File transfers</h3>
      Send files either way, up to 100 MB each, with live speed and a SHA-256 check that the file arrived intact.
    </td>
    <td valign="top">
      <h3>📋 Clipboard sync</h3>
      Copy on one device and paste on the other, with a searchable history and protection against copy loops.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🔗 QR pairing</h3>
      Scan a short-lived QR code from the desktop app to pair. Trusted devices are remembered, and you can remove them any time.
    </td>
    <td valign="top">
      <h3>🔒 Local-first</h3>
      Everything travels over a WebSocket on your own network. There's no account, no cloud server and nothing to sign up for.
    </td>
  </tr>
</table>

## 🖥️ Screens

<p align="center">
  <img src="docs/assets/screen-actions.webp" width="49%" alt="Dashboard Builder with Apps and System actions">
  <img src="docs/assets/screen-monitor.webp" width="49%" alt="System Monitor with live CPU, RAM and network graphs">
</p>
<p align="center">
  <img src="docs/assets/screen-transfers.webp" width="49%" alt="File Transfers with verified transfer history">
  <img src="docs/assets/screen-clipboard.webp" width="49%" alt="Clipboard Sync history">
</p>
<p align="center">
  <img src="docs/assets/phone-home.webp" width="24%" alt="Phone: Home with the Work page of actions">
  <img src="docs/assets/phone-monitor.webp" width="24%" alt="Phone: PC Monitor with live stats">
</p>
<p align="center"><sub>Desktop: Actions · Monitor · Transfers · Clipboard &nbsp;·&nbsp; Android: Home · PC Monitor</sub></p>

## 🔄 How it works

| Step | What happens |
|---|---|
| **Pair** | The desktop app shows a QR code with a temporary token. The phone scans it, and the desktop saves it as a trusted device. |
| **Connect** | The phone opens a WebSocket to the desktop on your network. Every message is a JSON envelope checked with Zod (TypeScript) and typed structs (Rust). |
| **Stay alive** | A heartbeat every 5 seconds; a device that goes quiet for 15 seconds is marked disconnected. |
| **Act** | Tapping a button sends the action to the desktop, which runs it through the Win32 API or PowerShell and reports back. |
| **Sync** | Layout changes, system stats and clipboard entries are pushed to the phone as they happen. |

More detail: [architecture](docs/architecture.md) · [protocol](docs/protocol.md) · [database](docs/database.md).

## 📦 Install

1. From [Releases](https://github.com/AyushPandey218/FlowDeck/releases/latest), download **`FlowDeck_x.y.z_x64-setup.exe`** for your PC and **`FlowDeck.apk`** for your phone.
2. Install both (allow installing from your browser if Android asks).
3. Open FlowDeck on the PC, choose **Pair New Device**, and scan the QR code from the phone.

Both devices need to be on the same network. The desktop app runs on Windows.

## 🛠️ Built with (all free)

| Part | Tool |
|---|---|
| Desktop | Tauri 2 (Rust) with a React 19 + TypeScript + Tailwind CSS 4 interface |
| Desktop core | Tokio WebSocket server, SQLite, Win32 API / PowerShell actions, system metrics |
| Phone | Expo + React Native, NativeWind, React Navigation, Zustand |
| Shared | `@flowdeck/shared`: Zod-validated protocol types and constants for both apps |
| Releases | GitHub Actions builds the installer and APK from version tags |

## 👩‍💻 Develop

Needs Node.js 20+, Rust, the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) (WebView2 + MSVC) and the Android SDK for the phone app.

```bash
git clone https://github.com/AyushPandey218/FlowDeck.git
cd FlowDeck
npm install
(cd shared && npm install) && (cd desktop && npm install) && (cd mobile && npm install)

npm run desktop    # Tauri + Vite desktop app
npm run mobile     # Expo dev server for the phone
```

<details>
<summary><b>Building</b></summary>

```bash
# Desktop installer
cd desktop && npm run tauri build

# Android APK
cd mobile && npx expo prebuild --platform android
cd android && ./gradlew assembleRelease
```

Pushing a tag such as `v1.2.0` runs the **Release** workflow, which builds both and publishes them to GitHub Releases.
</details>

<details>
<summary><b>Project layout</b></summary>

```text
desktop/   Tauri app: Rust core (src-tauri/) and React interface (src/)
mobile/    Expo / React Native phone app
shared/    Protocol types, validators and constants used by both
docs/      Architecture, protocol, database and roadmap
```
</details>

## 📄 Licence

[MIT](LICENSE). Contributions and ideas are welcome — open an issue or a pull request.

<p align="center"><sub>FlowDeck · YOUR PC, FROM YOUR PHONE · built by <a href="https://github.com/AyushPandey218">Ayush Pandey</a></sub></p>
