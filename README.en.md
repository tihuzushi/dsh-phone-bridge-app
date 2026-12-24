English | [中文](README.md)

# DSH Phone Bridge — Android client

Open and operate the **DeepSeek Harness** running on your computer from your phone. The phone renders the screen and sends input; model calls, file access and shell commands run on the computer.

- **Connection**: the app embeds a `tsnet` userspace Tailscale node. Signing in to a Tailscale account once is enough, and the login is kept across restarts; the DSH plugin runs the matching node on the computer. The app creates no system VPN connection.
- **Remote use**: a phone on 4G/5G and a computer at home work as long as both are signed in to the same Tailscale account; the same Wi-Fi is not required. Within the tailnet a peer-to-peer path is preferred; when no direct path exists, Tailscale's DERP relay forwards the encrypted traffic.
- **Data location**: sessions, workspaces, plugins and keys stay on the computer; no copy is kept on the phone.
- **Offline UI**: while disconnected the app shows an offline interface built like the online DSH UI, and connection settings live in its settings sheet.
- **Direct LAN**: on the same Wi-Fi the app can connect directly to the computer's IP and port.

> The computer side lives in another repository: **[tihuzushi/dsh-phone-bridge](https://github.com/tihuzushi/dsh-phone-bridge)**. Install that plugin first so there is something to connect to.

## 📦 Download the APK

- **Short link (always the newest build)**: <https://www.hanhaichem.cn/dsh.apk>
- Direct link for the current version (2.4.7): <https://www.hanhaichem.cn/wp-content/uploads/2026/12/DSH-Phone-Bridge-2.4.7.apk>
- GitHub Releases: <https://github.com/tihuzushi/dsh-phone-bridge-app/releases/latest>

Verify the hash after downloading:

```powershell
Get-FileHash .\DSH-Phone-Bridge-2.4.7.apk -Algorithm SHA256
# expected B379D3228E9AFDB719E18AC6A110A097BF60BB0C06F8299F38054DBD2728C608
```

The short link follows the newest upload; the versioned direct link in this README is updated with each release.

🎬 Author's Bilibili page

<https://space.bilibili.com/157183587>

---

## Deployment

> UI labels are quoted in English below. DSH on the computer follows its own language setting; this app's offline UI can be switched under **General → Language**.

The project has two parts: the DSH plugin on the computer (bridge service and mobile UI) and this app on the phone. The two ends meet over a Tailscale tailnet.

### Step 0: Prerequisites

| Requirement | Notes |
|---|---|
| A Windows computer | DeepSeek Harness (DSH) installed and its UI opens normally |
| An Android phone | Android 8.0 (API 26) or later |
| A Tailscale account | The free plan is enough; sign up at <https://login.tailscale.com/start> |

### Step 1: Set up the computer side

1. In DSH open **Settings → Plugins → Add plugin** and enter:

   ```
   https://github.com/tihuzushi/dsh-phone-bridge
   ```

   **Restart DSH** after installing.
2. Open **Settings → DSH Phone Assistant** and check that the status reads **Running**.
3. On first use, click **Open sign-in link** in the **Built-in Tailscale** card and sign in to your Tailscale account in the browser; once the card reads **Connected** it shows the device name and tailnet address.
4. Note the 6-digit pairing code in the **Pairing** card.

The plugin carries its own tailnet node, so the computer needs no separate Tailscale installation. The login is stored on the computer and survives restarts.

### Step 2: Install this app on the phone

1. Download `DSH-Phone-Bridge-2.4.7.apk` from one of the links above.
2. Open the file on the phone and allow **Install unknown apps**. The APK is signed with the project's fixed key and is not published on an app store.

### Step 3: Sign the phone in to Tailscale

1. Open the app. While unconnected it shows the offline UI with a status line such as **Connecting to the computer…** or **Set the computer address and pairing code**.
2. Tap **Connection settings** on the offline home screen to open the settings sheet, then choose the **Connection settings** tab.
3. Tap **Sign in to Tailscale**, sign in to **the same** Tailscale account as the computer in the browser, then return to the app.
4. Wait for the **Tailscale status** to read **Connected**.

### Step 4: Pick the computer and pair

1. Select your computer in **Devices**; the list comes from the tailnet.
2. Enter the 6-digit pairing code from Step 1.
3. Tap **Save and connect**.

The app then opens the DSH page served by the computer, with the mobile layout injected by the plugin. Later launches connect automatically with the saved address and pairing code.

### Alternative: direct connection on the same LAN

1. In the **Connection settings** panel, switch the connection method to **Direct LAN**.
2. Tick **Enter IP manually (optional)** and enter `computer-IP:8765`.
3. Enter the pairing code and tap **Save and connect**.

This path needs an inbound rule for port 8765 on the computer (allow it for Private networks in the Windows firewall).

### Troubleshooting

| Symptom | Action |
|---|---|
| The status stays on **Reconnecting** | The app retries every 1.5–8 seconds and keeps the UI usable. Check that the computer's built-in node reads **Connected** and that the pairing code matches |
| A wrong pairing code was entered | The app keeps retrying and shows **Pairing code incorrect, retrying…** in the offline status line. Check the current code on the computer's settings page, or enter the correct one and tap **Save and connect** |
| The device list is empty | Tailscale is not signed in on the phone, or the computer's built-in node is not connected |
| The computer reports **Not running** | The plugin did not start: restart DSH and check whether port 8765 is taken |
| Switched computers or reinstalled the plugin | The computer generates a new pairing code; pair again with it |
| Connection settings need a change | While offline, tap **Connection settings** on the offline home screen and choose the **Connection settings** tab; while online, choose the **Connection settings** tab in the DSH settings sheet |

---

## UI

### Offline UI

While unconnected the app shows an offline interface with the same structure and colors as the online DSH UI: top bar, welcome area, composer placeholder and settings sheet. The settings sheet contains tabs named **Account and balance**, **General**, **Models**, **Built-in plugins**, **Agent presets** and **Connection settings**.

- **General**: language (Chinese / English), appearance (light / dark / follow system), font size, downloaded files, app version and **Check for updates**. Rows tied to the computer (permissions, work steps, performance and usage and so on) show placeholder values; they are changed in DSH's own settings sheet on the computer after connecting.
- **Connection settings**: Tailscale account (status, sign in / sign out), devices (built-in Tailscale / direct LAN, device list, manual IP, pairing code, save and connect), current connection (refresh page, re-pair).

### Online UI

Once connected the app shows the DSH page from the computer. The mobile layout is injected by the computer-side plugin: drawer navigation, top-bar menu, inline buttons in panel titles, file preview and download, and entries for appearance and font settings.

## Connection and retries

- On launch the app connects immediately with the saved address and pairing code, without waiting for the offline UI to finish loading.
- After a failed attempt it retries at 1.5 seconds, doubling up to a cap of 8 seconds; when the computer sends `Retry-After`, the app waits that long instead (up to 16 seconds).
- During retries the screen stays where it is: only the offline status line changes, and the settings sheet remains usable.
- A wrong pairing code does not stop the loop; once the computer issues a new code, entering it connects.
- The Tailscale login is stored in the app's private directory and restored when the app restarts, so no repeated sign-in is needed.

## Operation

1. Signs in to the tailnet with the embedded `tsnet` node and reads the device list from the account.
2. Opens a local loopback HTTP proxy for the selected computer and reaches port 8765 over the tailnet.
3. Exchanges the pairing code for the `dsh_phone` cookie and opens DSH in a WebView.
4. Handles file preview, download and "open with" through the app's own download folder and FileProvider.

## Version and updates

The settings sheet shows the current version under **General → App version**, next to **Check for updates**:

- It requests the latest release from the GitHub Releases API (`api.github.com/repos/tihuzushi/dsh-phone-bridge-app/releases/latest`) and compares it with the current version.
- When a newer version exists, a dialog shows the version tag and that release's changelog. The buttons are **Download now** (opens the download address in the system browser), **Copy download link** and **Later**.
- The download address prefers the mirror link in the release notes and falls back to the short link `https://www.hanhaichem.cn/dsh.apk`. The APK is downloaded by the browser; the app does not install it.

Current version: **2.4.7** (versionCode 75).

## Build it yourself

You need JDK 17, the Android SDK (`platforms/android-34` and `build-tools/34.0.0`), and `android/libs/tsnetmobile.aar` (not in this repository — see the next section).

```powershell
# 1) generate the tsnet binding (once)
#    gomobile bind -target=android/arm64,android/amd64 -androidapi 26 `
#        -o android/libs/tsnetmobile.aar ./tsnetmobile
#    the build script extracts classes.jar and jni/*.so from the aar

# 2) build; without a signing key the output is an unsigned APK
$env:HP_STORE_PASS = "<your keystore password>"
powershell -ExecutionPolicy Bypass -File android\build-apk.ps1 `
    -Version 2.4.7 -VersionCode 75 `
    -KeystorePath C:\path\to\your.jks
```

Output: `android/dist/DSH-Phone-Bridge-<version>.apk`. The pipeline is aapt2 → javac → d8 → zipalign → apksigner and does not use Gradle.

### Files that are not in this repository

| Path | Reason |
|---|---|
| `android/libs/tsnetmobile.aar` (~30 MB) | Tailscale `tsnet` (BSD-3-Clause) packaged by `gomobile`; a build artifact generated locally |
| `android/keystore/*.jks` | Signing key; never committed |
| `android/dist/*.apk` | Build artifact; official builds live only in Releases |

`tsnet` belongs to Tailscale Inc. and this project calls its public API under the BSD-3-Clause license. The `libgojni.so` inside the APK also statically links Tailscale's dependency modules; the full copyright notices and license texts are in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and are packed into the APK as `assets/licenses/THIRD-PARTY-NOTICES.txt`.

## Layout

```
android/
  build-apk.ps1                       # aapt2 + javac + d8 + zipalign + apksigner
  app/src/main/
    AndroidManifest.xml
    java/com/harness/phone/v2/
      MainActivity.java               # WebView, connection and retries, file bridge
      ConnectionSettingsActivity.java # Tailscale sign-in / device pick / pairing code / update check
      UpdateChecker.java              # update check and changelog dialog
      TsnetManager.java, TsnetService.java
      FileOpenService.java, HarnessFileProvider.java
    res/                              # icons, theme, strings
    assets/offline/                   # offline UI shown while disconnected
```

## License

The code written for this repository (Java, the offline UI's JavaScript/CSS, the build scripts) is released under **MITNC-1.0** (MIT + No Claude); see [LICENSE](LICENSE). MITNC-1.0 adds an exclusion for Anthropic, PBC and its affiliates to the MIT terms and is a source-available license, not OSI-approved; the text in [LICENSE](LICENSE) governs, and the upstream text is at <https://github.com/the-shop/mitnc>.

Commits and releases made before this license change remain under the MIT license.

The APK's `libgojni.so` (the embedded Tailscale userspace node) statically links 29 third-party Go modules: BSD-3-Clause × 16, BSD-2-Clause × 2, MIT × 5, Apache-2.0 × 6. Those third-party components remain under their own licenses; all of them are permissive and compatible with this project's MITNC-1.0. Binary redistribution requires keeping their copyright notices and license texts, and the complete inventory is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

That inventory is generated by reading the library inside the APK with `go version -m libgojni.so`.

## Related repositories

- **[tihuzushi/dsh-phone-bridge](https://github.com/tihuzushi/dsh-phone-bridge)** — the DSH plugin for the computer: bridge service, mobile UI, pairing code and port settings, built-in tailnet node
- **[tihuzushi/dsh-phone-bridge-app](https://github.com/tihuzushi/dsh-phone-bridge-app)** — this repository: the Android client

---

## Author

Bilibili page

<https://space.bilibili.com/157183587>
