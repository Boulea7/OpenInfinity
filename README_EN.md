<div align="center">

<img src="icons/icon128.png" alt="OpenInfinity" width="96" />

# OpenInfinity

[简体中文](README.md) · [繁體中文](README_ZH-TW.md) · [English](README_EN.md) · [日本語](README_JA.md) · [Русский](README_RU.md)

</div>

OpenInfinity is a Chrome new tab extension for people who like the layout of Infinity New Tab Pro. Group shortcuts into folders, search with a custom engine, and keep tasks and Markdown notes on the same page.

## Install from source

With Node.js and npm installed, run the following commands.

```bash
git clone https://github.com/Boulea7/OpenInfinity.git
cd OpenInfinity
npm ci
npm run build
```

1. Open `chrome://extensions`, enable **Developer mode**, click **Load unpacked** and select the generated `dist/` directory.
2. Open a new tab and click ∞. The interface starts in Simplified Chinese. Choose **设置 → 通用设置 → 语言 → English** to switch languages.
3. Visit an HTTP or HTTPS page. Click OpenInfinity in the toolbar and allow tab access if prompted. Check the title, choose text, a favicon or a local image, then add the shortcut. Open a fresh tab and check that the shortcut takes you back to the page.

You can also try `Ctrl+Shift+A` (`Command+Shift+A` on macOS). If another command takes precedence, check the binding at `chrome://extensions/shortcuts`.

<details>
<summary>Example layout</summary>

```text
┌────────────────────────────────────────────────────────┐
│                     ∞     Search …                     │
│                                                        │
│  [GitHub]    [Gmail]    [YouTube]    [Notion]    [+]   │
│                                                        │
│   Tasks    Notes    Bookmarks    History    Settings   │
└────────────────────────────────────────────────────────┘
```

</details>

## Make the page your own

| Task | Options |
| --- | --- |
| Organize sites | Add sites from the catalog, drag to reorder, and adjust grid columns and spacing. |
| Find a page | Switch between Google, Baidu, Bing and DuckDuckGo, or browse bookmarks and history. |
| Change the look | Pick a light or dark theme, a clock style and a local wallpaper. Online sources include Unsplash, Pexels and Wallhaven. |
| Check the forecast | Choose Open-Meteo, QWeather or OpenWeatherMap. |

## Permissions and backups

The [Manifest V3 file](manifest.json) requires `storage` and `alarms`. Access to tabs, bookmarks, history, extension management and listed hosts is optional. Searches send queries to the selected engine. Online wallpapers, favicons and weather may also contact third parties. Some providers require configuration as shown in [.env.example](.env.example). Anyone can read `VITE_*` values bundled into the client. Keep private keys out of these variables and sensitive settings out of distributed builds.

OpenInfinity stores shortcuts, notes and preferences across IndexedDB, localStorage and Chrome extension storage. Cloud sync is still in development. Before switching profiles, export a JSON file under **Settings → Backup** and keep it private. **Importing replaces existing data.** Back up the destination profile first.

## Get involved

See the [contribution guide](CONTRIBUTING.md) for development and verification steps. You can [report a bug](https://github.com/Boulea7/OpenInfinity/issues), [suggest a feature](https://github.com/Boulea7/OpenInfinity/issues/new) or [star the project](https://github.com/Boulea7/OpenInfinity/stargazers).

The code is licensed under the [MIT License](LICENSE). Documentation is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
