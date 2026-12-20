# RLSBB Search+ 🔎🟧

[![RLSBB_Search+.png](https://i.postimg.cc/2y6c0xvP/RLSBB_Search+.png)](https://postimg.cc/ygMydcLP)

A userscript that upgrades RLSBB with instant filtering, fast parallel page scanning, smart search, sorting and a modern light / dark interface.

Built for people who want to find releases faster without fighting the default layout.

[![](https://img.shields.io/static/v1?label=Sponsor&message=%E2%9D%A4&logo=GitHub&color=%23fe8e86)](https://buymeacoffee.com/SinZZzz)

[![Release](https://img.shields.io/github/v/release/xXSalamanderXx/RLSBB-Search-Plus?style=for-the-badge)](https://github.com/xXSalamanderXx/RLSBB-Search-Plus/releases) [![Top language](https://img.shields.io/github/languages/top/xXSalamanderXx/RLSBB-Search-Plus?style=for-the-badge)](https://github.com/xXSalamanderXx/RLSBB-Search-Plus) [![License](https://img.shields.io/github/license/xXSalamanderXx/RLSBB-Search-Plus?style=for-the-badge)](./LICENSE)

---

## Highlights ✨

- ⚡ **Fast parallel scanning**: **Search** loads every page of a listing several at a time, in order, with duplicates removed
- 🔎 **Instant live filtering**: type and the loaded releases filter immediately, even with hundreds of results
- 🎛️ **Filters**: Dolby Vision, HDR, resolution, minimum rating, size range and release group
- ↕️ **Sorting**: highest rated, largest, smallest or title A–Z
- 🎨 **Light / dark / auto themes** with 8 accent colours, or any colour you pick
- ⚙️ **Settings panel**, a 🧭 **Go to** menu, and a bar that **collapses down to its logo**
- 🔗 **Host word highlighting** (Rapidgator, Nitroflare, Torrent, or your own list)
- ⌨️ **Keyboard shortcuts**, and **settings shared** across every RLSBB mirror and open tab

---

## Features 🧩

### 🔎 Search & Scanning
- **Live filtering:** typing in the search box filters the releases already on the page straight away.
- **Search button / Enter:** scans **every page** of the current listing. Pages load in parallel (3 at a time by default, adjustable from 1 to 6) and are added in order. Duplicates are skipped, and the scan stops at the last page.
- **Progress bar and status** show how many pages and releases have been scanned. **Stop** ends a scan at any time.
- **Scan limit:** optionally cap how many pages a scan covers.

### 🔤 Smart Search
| You type | It finds |
| --- | --- |
| `spider man 2160p` | Words in that order, ignoring dots, dashes and spaces (finds `Spider-Man.2160p`) |
| `"web-dl"` | An exact phrase that must also appear |
| `-cam` | Hides releases containing that word |

Matching ignores case and accents.

### 🎛️ Filters
- **Dolby Vision** and **HDR** (HDR, HDR10, HDR10+, HLG) toggle chips
- **Resolution:** 2160p / 4K, 1440p, 1080p, 720p, 576p, 480p, 360p. Releases listing several resolutions match each of them.
- **Minimum IMDb rating**
- **Min / max size** in GB
- **Release group**, with a count beside each group that updates with your other filters
- **Sort:** site order, highest rated, largest first, smallest first, title A–Z
- A **live count** in the header ("12 of 240") and a friendly **empty state** with a one-click **Clear filters**

### 🧭 Go To Menu
A quick-jump menu in the top right takes you to **Home**, **Movies** or **TV Shows**, with the page you're on marked *You're here*. The entries are real links, so middle-click opens them in a new tab.

### 🪄 Collapse to Logo
The ⌃ button shrinks the whole bar down to just its logo, and the site's own pagination comes back. A small dot on the logo shows when filters are hiding releases. Click the logo to bring the bar back.

### ⚙️ Settings
Open settings with the ⚙️ cog in the top right, from your userscript manager's menu (Tampermonkey / Violentmonkey), or with <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd>. Changes apply instantly and save automatically. The current version is shown as a pill in the header.

| Section | Options |
| --- | --- |
| **Appearance** | Theme (Auto / Dark / Light) · Accent colour (8 presets or custom) · Animations · Glow effects · Compact layout |
| **Behaviour** | Remember filters · Open releases in a new tab · Show the tip banner · Hide unrated releases · Hide releases with no size |
| **Page scanning** | Pages to scan (0 = every page) · Parallel requests (1–6) |
| **Highlighting** | Highlight host words on / off · Edit the list of words |
| **Reset** | Restore all defaults |

Settings are shared by every RLSBB mirror and stay in step across open tabs. Your system's reduced-motion setting is respected.

### ❤️ Support Panel
The heart next to the cog opens the support panel, with Buy Me a Coffee, Star on GitHub and Report an Issue buttons.

### 💡 Tip Banner
A short tip explains the recommended workflow. Close it with the × and a notice tells you it can be turned back on in **Settings → Behaviour** (with an **Undo** button).

### ⌨️ Keyboard Shortcuts
| Key | Action |
| --- | --- |
| <kbd>/</kbd> | Jump to the search box |
| <kbd>Enter</kbd> | Scan every page of the listing |
| <kbd>Esc</kbd> | Clear the search box, or close a panel / menu |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> | Open or close settings |

### 🚀 Performance
- Each release is read once and cached, so filtering never makes the browser re-lay-out the page.
- Cover images on scanned pages load lazily, so dozens of pages don't download every image at once.
- Saving filters and rebuilding the group list only happen when something actually changed.

---

## Supported Domains 🌍

Works on these domains and their subdomains (including `search.`):

- `rlsbb.ru`
- `rlsbb.to`
- `rlsbb.com`
- `rlsbb.cc`
- `rlsbb.in`

## Browser Support 🧭

Works in current versions of Chrome, Edge, Brave, Opera, Firefox (121+) and LibreWolf with **Tampermonkey** or **Violentmonkey**.

---

## Fast Install ⚡

1. Install a userscript extension first:
   - [Tampermonkey](https://www.tampermonkey.net/)
   - [Violentmonkey](https://violentmonkey.github.io/get-it/)

2. After the extension is installed, click the userscript link:
   - [Install RLSBB Search+](https://github.com/xXSalamanderXx/RLSBB-Search-Plus/raw/refs/heads/main/rlsbb-search-plus.user.js)

3. Your extension should open an install prompt automatically.

4. Confirm the install, then open any supported RLSBB domain and start using it.

### Permissions
| Permission | Why |
| --- | --- |
| `GM_getValue` / `GM_setValue` | Save your settings and filters (shared across mirrors) |
| `GM_registerMenuCommand` | Adds **Settings** and **Support** to your userscript manager's menu |
| `GM_addValueChangeListener` | Keeps settings in step across open tabs |

Upgrading from v1? Your saved filters carry over automatically.

## Usage 📌

1. Search on the main site first, or open a category with **Go to**.
2. Type in the search box to filter the loaded releases instantly.
3. Narrow down with DV / HDR, resolution, rating, size or group, and pick a sort order.
4. Press **Search** (or <kbd>Enter</kbd>) to scan every page of the listing. Press **Stop** to end early.
5. Press **Clear** to reset all filters.
6. Click ⚙️ for settings, ❤️ to support development, or ⌃ to collapse the bar to its logo.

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
