# RLSBB Search+ 🔎🟧

[![RLSBB_Search+.png](https://i.postimg.cc/2y6c0xvP/RLSBB_Search+.png)](https://postimg.cc/ygMydcLP)

A userscript that upgrades the RLSBB browsing experience with smarter filtering, category switching, custom search behavior, and a bright neon-orange UI.

Built for people who want to find releases faster without fighting the default layout.

[![](https://img.shields.io/static/v1?label=Sponsor&message=%E2%9D%A4&logo=GitHub&color=%23fe8e86)](https://buymeacoffee.com/SinZZzz)

[![Release](https://img.shields.io/github/v/release/xXSalamanderXx/RLSBB-Search-Plus?style=for-the-badge)](https://github.com/xXSalamanderXx/RLSBB-Search-Plus/releases) [![Top language](https://img.shields.io/github/languages/top/xXSalamanderXx/RLSBB-Search-Plus?style=for-the-badge)](https://github.com/xXSalamanderXx/RLSBB-Search-Plus) [![License](https://img.shields.io/github/license/xXSalamanderXx/RLSBB-Search-Plus?style=for-the-badge)](./LICENSE)

---

## Highlights ✨

- **Modern light / dark UI** with 8 accent colours (or pick your own), animations and glow you can switch off, and a compact layout
- **Settings panel**: open it with the ⚙️ cog in the top right, the Tampermonkey / Violentmonkey menu, or <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd>
- **Fast parallel page scanning**: **Search** loads every page of the listing in parallel (1–6 requests at a time), in order, with duplicates removed
- **Instant live filtering**: each release is read once and cached, so typing and filtering stay quick even with hundreds of results
- **Smart search**: plain words match loosely (dots, dashes and spaces are ignored), `"quotes"` match an exact phrase, `-word` hides releases
- **Filters**: Dolby Vision, HDR (HDR10 / HDR10+ / HLG), resolution, minimum rating, min / max size, and release group (with counts)
- **Sorting**: site order, highest rated, largest, smallest, title A–Z
- **Host keyword highlighting**: `Rapidgator`, `Nitroflare` and `Torrent` by default, and you can edit the list
- **Live result count**, an empty-state message with a one-click reset, and a progress bar while scanning
- **Optional "open releases in a new tab"**, so your scanned results stay put
- **Movies / TV Shows / Home category switcher**, plus custom pagination styling
- **Keyboard shortcuts**: <kbd>/</kbd> jumps to the search box, <kbd>Enter</kbd> scans, <kbd>Esc</kbd> clears the search
- **Settings sync** across every RLSBB mirror and every open tab

---

### ⚙️ Settings

| Section | Options |
| --- | --- |
| Appearance | Theme (Auto / Dark / Light), accent colour, animations, glow effects, compact layout |
| Behaviour | Remember filters, open releases in a new tab, tip banner, hide unrated releases, hide releases with no size |
| Page scanning | Pages to scan (0 = every page), parallel requests (1–6) |
| Highlighting | Turn it on or off, and edit the words to highlight |

The ❤️ heart next to the cog opens the support panel. The version is shown in both panels.

### 🔤 Smart Text Matching

- Case-insensitive matching with accent normalisation
- Dots, dashes, spaces and other separators are ignored: `spider man` finds `Spider-Man`
- `"exact phrase"` and `-exclude` operators

### 📕 Custom Pagination
- Native pagination is hidden
- A cleaner custom pagination with arrow buttons for previous and next

---

## Supported Domains 🌍

Works across these domains:

- `rlsbb.ru`
- `rlsbb.to`
- `rlsbb.com`
- `rlsbb.cc`
- `rlsbb.in`


## Why Use It 🚀

RLSBB Search+ adds a cleaner, faster, and more practical way to browse releases.

Instead of relying only on the default site flow, you get a focused interface for filtering, narrowing results, and moving between key categories quickly.

## Features 🧩

### Category Switching
Quickly jump between:

- **Movies**
- **TV Shows**

The selector automatically detects if you are already on one of those category pages. If you are on the main domain or another page, it shows **Select Category** and redirects once you choose one.

### Better Filtering
Narrow results using:

- Dolby Vision
- HDR
- Resolution
- Minimum rating
- Minimum size
- Maximum size
- Release group
- Custom text search

This makes large result pages much easier to work with.

### Smarter Search Flow
The homepage notice encourages a simple workflow:

1. Search on the main site first
2. Use this script to narrow down your results
3. Scan more pages only when needed

### Cleaner Pagination
Pagination is easier to use with:

- Styled page buttons
- Arrow symbols for previous and next
- Better visual consistency with the orange theme

### Visual Polish
The UI is improved without overdoing it:

- Neon orange accents
- Rounded buttons and panels
- Clearer spacing
- Highlighted keywords for important link terms

---

## Fast Install ⚡

1. Install a userscript extension first:
   - [Tampermonkey](https://www.tampermonkey.net/)
   - [Violentmonkey](https://violentmonkey.github.io/get-it/)

2. After the extension is installed, click the userscript link:
   - [Install RLSBB Search+](https://github.com/xXSalamanderXx/RLSBB-Search-Plus/raw/refs/heads/main/rlsbb-search-plus.user.js)

3. Your extension should open an install prompt automatically.

4. Confirm the install, then open any supported RLSBB domain and start using it.

## Usage 📌

- Use the category selector to switch between Home, Movies and TV Shows
- Type in the search box to filter the loaded releases instantly
- Apply filters like resolution, HDR, DV, size, rating or group, and pick a sort order
- Press **Search** (or <kbd>Enter</kbd>) to scan every page of the listing
- Press **Stop** to stop scanning
- Press **Clear** to reset all filters
- Click the ⚙️ cog for settings, or the ❤️ heart to support development
  
---

<p align="center">
  <b>⭐ Star the repo • ☕ Support development • 🚀 Explore more projects</b>
</p>

## ⭐ Show Your Support

If this repo has helped you, please consider giving it a **star** on GitHub!  
It really helps show support, motivates future updates, and encourages continued development. 🚀

Every ⭐ makes a difference and means a lot. Thanks for helping this project grow! 🙌

## ☕ Support Development

If you'd like to support my work even more, you can **buy me a coffee** here:  
[☕ buymeacoffee.com/SinZZzz](https://buymeacoffee.com/SinZZzz)

Your support helps keep development active and appreciated. 💙

## 🔍 Check Out My Other Repos

You might also like these projects:

- [🦁 SlimBrave](https://github.com/xXSalamanderXx/SlimBrave)
- [🦎 salamander-trackers](https://github.com/xXSalamanderXx/salamander-trackers)
- [📜 Salamander-Userscripts](https://github.com/xXSalamanderXx/Salamander-Userscripts)
- [🎬 HDEncode-Search-Plus](https://github.com/xXSalamanderXx/HDEncode-Search-Plus)
- [📷️ Caesium Image Compressor - Linux](https://github.com/xXSalamanderXx/caesium-image-compressor-linux)
- [📚 Arvio-Catalogs](https://github.com/xXSalamanderXx/Arvio-Catalogs)
- [🐺 librewolf-one](https://github.com/xXSalamanderXx/librewolf-one)

---

## Disclaimer

This repository is provided for general educational and informational use only.

By accessing, using, modifying, or distributing this repository, you agree that:

- **Use at Your Own Risk:** You are solely responsible for how you use anything provided in this repository.
- **No Guarantees:** The software, documentation, and related materials are provided **"as is"**, without warranty of any kind, express or implied.
- **No Liability:** The authors, maintainers, and contributors are not liable for any claims, damages, losses, or other liabilities arising from the use of this project.
- **Legal Compliance:** You are responsible for making sure your use of this project complies with any laws, rules, or policies that apply to you.
- **Not Legal Advice:** Nothing in this repository or its documentation should be considered legal advice.

---

## License 📄

Licensed under the [MIT License](LICENSE)
