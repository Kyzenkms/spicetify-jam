<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:14833b,50:1db954,100:1ed760&height=130&section=header&animation=fadeIn" width="100%" alt="header wave" />

  <br />

  <img src="https://raw.githubusercontent.com/Kyzenkms/spicetify-jam/main/assets/logo.png" alt="Spicetify Jam" width="190" />

  <br /><br />

  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=20&duration=3000&pause=1000&color=1ED760&center=true&vCenter=true&repeat=true&width=580&height=38&lines=Listen+to+Spotify+together+in+real+time;Perfect+playback+sync+%C2%B7+Shared+queue+%C2%B7+Guest+controls;Host+listening+parties+right+inside+Spotify+Desktop!" alt="Spicetify Jam Tagline" />

  <br /><br />

  <a href="https://github.com/Kyzenkms/spicetify-jam/releases">
    <img src="https://img.shields.io/badge/version-1.4.3-1db954?style=for-the-badge&logo=spotify&logoColor=white" alt="Version 1.4.3" />
  </a>
  <a href="https://spicetify.app">
    <img src="https://img.shields.io/badge/built%20for-Spicetify-191414?style=for-the-badge" alt="Built for Spicetify" />
  </a>
  <a href="https://github.com/Kyzenkms/spicetify-jam/stargazers">
    <img src="https://img.shields.io/github/stars/Kyzenkms/spicetify-jam?style=for-the-badge&logo=github&color=1db954" alt="GitHub Stars" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-30363d?style=for-the-badge" alt="MIT License" />
  </a>

  <br /><br />

  <a href="#features">Features</a> &nbsp;•&nbsp;
  <a href="#installation">Installation</a> &nbsp;•&nbsp;
  <a href="#updating">Updating</a> &nbsp;•&nbsp;
  <a href="#how-to-use">How to Use</a> &nbsp;•&nbsp;
  <a href="#troubleshooting">Troubleshooting</a> &nbsp;•&nbsp;
  <a href="#uninstalling">Uninstalling</a>

  <br /><br />
</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:14833b,50:1db954,100:1ed760&height=2&width=100%" width="100%" alt="divider" />

## What's New in v1.4.3

- **Guest Song Requests Fixed** — Guest **Add to Jam** requests now queue reliably via Spotify's `PlayerAPI`, preserve guest attribution, broadcast properly on early joins, and confirm back to the guest (or show the exact error if Spotify rejects the add).
- **Queue Protection** — Playing a song outside the queue no longer clears your queued tracks.
- **Spicetify Marketplace Support** — Listed directly in **Marketplace → Extensions** with proper `main` entrypoint metadata.
- **Direct Invite Links & QR Codes** — One-click HTTPS invites launch Spotify Desktop and join without disrupting your current page, plus automatic update alerts.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:14833b,50:1db954,100:1ed760&height=2&width=100%" width="100%" alt="divider" />

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>🔄 Seamless Auto-Sync</strong><br />
      Keeps host and guests locked to the same millisecond across play, pause, seek, and skips without interrupting playback.
    </td>
    <td width="50%" valign="top">
      <strong>🎶 Shared Party Queue</strong><br />
      Anyone in the session can add tracks, remove songs, or drag-and-drop to reorder live with per-user avatars.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>🎙️ Pass the Aux</strong><br />
      Toggle <strong>Guest Controls</strong> so friends can control playback, scrub, skip, and manage the queue with you.
    </td>
    <td width="50%" valign="top">
      <strong>👥 Live Presence & Avatars</strong><br />
      See everyone listening in real time with Spotify profile pictures, latency indicators, and host kick controls.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>📌 Floating Mini Player</strong><br />
      Collapse the full sidebar into a compact floating widget while keeping track info and live status in view.
    </td>
    <td width="50%" valign="top">
      <strong>⚡ Zero-Friction Invites</strong><br />
      Connect directly over WebRTC P2P (with automatic TURN relay fallback) using a 6-character code, link, or QR code.
    </td>
  </tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:14833b,50:1db954,100:1ed760&height=2&width=100%" width="100%" alt="divider" />

## Installation

### Quick Install (Recommended)

Downloads the latest build, sets up the direct-invite route, and applies Spicetify automatically.

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/Kyzenkms/spicetify-jam/main/install.ps1 | iex
```

**Linux / macOS:**
```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Kyzenkms/spicetify-jam/main/install.sh)
```

Restart Spotify and click the **Jam icon `((•))`** in the bottom-right player bar.

> [!TIP]
> **Spicetify Marketplace:** You can also install **Spicetify Jam** from **Marketplace → Extensions** inside Spotify. Note that Marketplace installs the extension only — run the one-liner above if you want one-click browser invite links (`spotify:app:spicetify-jam`) as well.

<details>
<summary><strong>Manual Install (Developers)</strong></summary>

**Requirements:** [Git](https://git-scm.com/downloads) · [Node.js v18+](https://nodejs.org/) · [Spicetify](https://spicetify.app/) *(Windows: restart PowerShell after installing Git/Node.js)*

```bash
git clone https://github.com/Kyzenkms/spicetify-jam
cd spicetify-jam
npm install
npm run build
spicetify config extensions spicetify-jam.js
spicetify config custom_apps spicetify-jam
spicetify apply
```

</details>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:14833b,50:1db954,100:1ed760&height=2&width=100%" width="100%" alt="divider" />

## Updating

Run the one-liner again, then restart Spotify. Both the host and guests should stay on the latest version.

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/Kyzenkms/spicetify-jam/main/install.ps1 | iex
```

**Linux / macOS:**
```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Kyzenkms/spicetify-jam/main/install.sh)
```

> [!NOTE]
> An **Update available** banner appears inside the Jam panel when a new release is out. Run the command above to install the update, then restart Spotify.

<details>
<summary><strong>Updating a Manual Installation</strong></summary>

From inside your `spicetify-jam` folder:

```bash
git pull
npm install
npm run build
spicetify config custom_apps spicetify-jam
spicetify apply
```

</details>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:14833b,50:1db954,100:1ed760&height=2&width=100%" width="100%" alt="divider" />

## How to Use

<table>
  <tr>
    <th width="50%" align="left">Host a Jam</th>
    <th width="50%" align="left">Join a Jam</th>
  </tr>
  <tr>
    <td valign="top">
      1. Click the <strong>Jam icon <code>((•))</code></strong> in the player bar.<br />
      2. Click <strong>Start a new Jam</strong>.<br />
      3. Share your <strong>Session ID</strong>, <strong>Invite Link</strong>, or <strong>QR Code</strong>.<br />
      4. Right-click any track → <strong>Add to Jam</strong>.
    </td>
    <td valign="top">
      1. Open the host's invite link <em>or</em> click the <strong>Jam icon</strong> in Spotify.<br />
      2. Paste the <strong>6-character Session ID</strong> or link.<br />
      3. Playback syncs automatically.<br />
      4. Use <strong>Sync to Host</strong> anytime to snap back to live position.
    </td>
  </tr>
</table>

> [!IMPORTANT]
> - Both host and guests need **Spotify Desktop with Spicetify Jam** installed (mobile devices cannot run Spicetify extensions).
> - Native Spotify Jam links (`spotify.link/...`) are separate from Spicetify Jam — always share codes or links created inside this extension's Jam panel.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:14833b,50:1db954,100:1ed760&height=2&width=100%" width="100%" alt="divider" />

## Troubleshooting

<details>
<summary><strong>"Connection timed out" when joining</strong></summary>

Spicetify Jam connects peers directly over WebRTC (with TURN relay fallback). Strict corporate, university, or carrier firewalls can still block P2P traffic.

- Try switching to a home network, mobile hotspot, or VPN
- Confirm both host and guests are on the latest version
- Have the host click **Start a new Jam** to generate a fresh session ID

</details>

<details>
<summary><strong>The Jam icon doesn't appear after installing</strong></summary>

Run `spicetify apply` again, or reset and re-apply:

```bash
spicetify restore apply
```

Then fully restart Spotify.

</details>

<details>
<summary><strong><code>npm</code> or <code>git</code> is not recognized (manual install)</strong></summary>

Install [Node.js](https://nodejs.org/) and [Git](https://git-scm.com/downloads), then restart your terminal before running the build commands.

</details>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:14833b,50:1db954,100:1ed760&height=2&width=100%" width="100%" alt="divider" />

## Uninstalling

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/Kyzenkms/spicetify-jam/main/uninstall.ps1 | iex
```

**Linux / macOS:**
```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Kyzenkms/spicetify-jam/main/uninstall.sh)
```

<details>
<summary><strong>Manual Uninstall</strong></summary>

```bash
spicetify config extensions spicetify-jam.js-
spicetify config custom_apps spicetify-jam-
spicetify apply
```

Then delete `spicetify-jam.js` from your Spicetify `Extensions` folder and `spicetify-jam` from `CustomApps`.

</details>

<br />

<div align="center">
  Found a bug or have a feature idea? <strong><a href="https://github.com/Kyzenkms/spicetify-jam/issues">Open an issue</a></strong> &nbsp;·&nbsp; Released under the <strong><a href="LICENSE">MIT License</a></strong>
  <br /><br />
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:14833b,50:1db954,100:1ed760&height=110&section=footer&animation=fadeIn" width="100%" alt="footer wave" />
</div>
