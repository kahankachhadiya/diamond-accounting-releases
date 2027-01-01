# Carbon — Official Desktop Releases

Official Windows and macOS installer distribution repository for **Carbon** (Diamond Accounting Desktop).

> Source code is maintained in a private repository. Only signed, compiled release installers and auto-updater manifests (`latest.json`) are published here.

## Download

Download the latest release from the **[Releases](https://github.com/kahankachhadiya/diamond-accounting-releases/releases/latest)** page:

| Platform | Architecture | Installer |
| --- | --- | --- |
| **Windows 10 / 11** | x64 (`x86_64`) | `Carbon_*_x64-setup.exe` (NSIS Setup) or `*.msi` |
| **macOS** | Apple Silicon (M1–M4) | `Carbon_*_aarch64.dmg` |
| **macOS** | Intel (`x86_64`) | `Carbon_*_x64.dmg` |

## First-Time Setup

1. Install and launch **Carbon**.
2. On first launch, you will be prompted once for your **Supabase Service Role Key** (the project URL is built in).
3. Your key is verified against Supabase and stored securely inside your operating system's password manager:
   - **Windows:** Windows Credential Manager
   - **macOS:** macOS Keychain
4. Choose **Light** or **Dark** appearance anytime in **Settings** (defaults automatically to your OS theme on first run).

## Automatic Updates

Carbon checks `releases/latest/download/latest.json` on every launch and prompts you when a newer signed version is available. Updates are cryptographically verified before installation.

## Notes

- **Windows SmartScreen / macOS Gatekeeper:** Until OS code-signing certificates are added, your OS may show an "Unknown Publisher" prompt on first launch:
  - *Windows:* Click **More info → Run anyway**.
  - *macOS:* Right-click **Carbon.app → Open** (or allow under **System Settings → Privacy & Security**).
- **Exports:** CSV and Excel (`.xlsx`) exports are saved directly into your `Downloads` folder.
