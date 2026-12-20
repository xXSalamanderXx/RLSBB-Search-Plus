# RLSBB Search+ 🔎🟧

[![RLSBB-Search-Plus.png](https://i.postimg.cc/PxgQjK29/RLSBB-Search-Plus.png)](https://postimg.cc/ftv9774f)

A userscript that upgrades RLSBB with instant filtering, fast parallel page scanning, smart search, sorting, filter presets, quick release tools and a modern light / dark interface.

Built for people who want to find releases faster without fighting the default layout.

[![](https://img.shields.io/static/v1?label=Sponsor&message=%E2%9D%A4&logo=GitHub&color=%23fe8e86)](https://buymeacoffee.com/SinZZzz)

[![Release](https://img.shields.io/github/v/release/xXSalamanderXx/RLSBB-Search-Plus?style=for-the-badge)](https://github.com/xXSalamanderXx/RLSBB-Search-Plus/releases) [![Top language](https://img.shields.io/github/languages/top/xXSalamanderXx/RLSBB-Search-Plus?style=for-the-badge)](https://github.com/xXSalamanderXx/RLSBB-Search-Plus) [![License](https://img.shields.io/github/license/xXSalamanderXx/RLSBB-Search-Plus?style=for-the-badge)](./LICENSE)

---

## Highlights ✨

- ⚡ **Fast parallel scanning**: **Search** loads the pages of a listing several at a time, in order, with duplicates removed
- 🔎 **Instant live filtering**: type and the loaded releases filter immediately, even with hundreds of results
- 🎛️ **Filters**: Dolby Vision, HDR, resolution, minimum rating, size range and release group
- ↕️ **Sorting**: name A–Z / Z–A, highest rated, newest year, largest or smallest
- 🔖 **Filter presets**: save your favourite filter combinations and apply them in one click
- 🧰 **Release tools**: **IMDb** and **Trailer** buttons on every release
- 🎨 **Light / dark / auto themes** with 8 accent colours, or any colour you pick
- 📌 **Sticky bar** that stays on screen while you scroll
- ⚙️ **Settings panel**, a 🧭 **Go to** menu, and a bar that **minimises to a floating, draggable logo**
- 🔔 **Notifications** when a search finishes, stops or fails, with handy actions like **Undo** and **Try again**
- 📥 **Download link pills** in each host's colour for RAPiDGATOR, NiTROFLARE, UPLOADY and Torrent (or your own list), with a **one-click copy** circle at the end
- ⌨️ **Keyboard shortcuts**, and **settings shared** across all RLSBB domains and open tabs

---

## Features 🧩

### 🔎 Search & Scanning
- **Live filtering:** typing in the search box filters the releases already on the page straight away.
- **Search button / Enter:** scans the pages of the current listing. Pages load in parallel (3 at a time by default, adjustable from 1 to 6) and are added in order. Duplicates are skipped, and the scan stops at the last page.
- **Safety cap:** RLSBB's home and category listings run to tens of thousands of pages (the home page alone has over 100,000), so a scan stops after **100 pages**. Change it in **Settings → Page scanning**.
- **Pages to scan:** optionally scan only the first few pages instead (**Settings → Page scanning**).
- **Progress bar and status** show how many pages and releases have been scanned. **Stop** ends a scan at any time.
- **Custom pagination:** the site's page numbers are replaced with cleaner buttons that match the bar, with permanent **First** and **Last** buttons, and when the sticky bar has shrunk while scrolling it grows back to full size in the last 5% of the scroll through the releases, so the page buttons are there without scrolling up, and a **Top** button sits right after **Last**, always there, to jump back to the top of the page. (If the bar isn't on screen, for example with the sticky bar turned off, a back to top button appears in the bottom right corner instead.)

### 🔤 Smart Search
Click **Search tips** under the search box for a quick reminder of everything below.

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
- **Sort:** site order, name A–Z, name Z–A, highest rated, newest year, largest first, smallest first
- A **live count** in the header ("12 of 240") and a friendly **empty state** with a one-click **Clear filters**

### 🔖 Filter Presets
Open **Presets** at the end of the filter row, give your current filters a name and press **Save**. Each preset shows a short summary (for example `HDR · 2160p · Largest first`). Click one to apply it, or delete it, with **Undo** for both if you change your mind. Presets are shared between all RLSBB domains and stay in step across open tabs.

### 🧰 Release Tools
Every release gets an **IMDb** button (the post's own IMDb page, or an IMDb search when it has none) and a **Trailer** button that searches YouTube. Turn them off in **Settings → Behaviour**.

### 📥 Download Links
Download links in each post (**RAPiDGATOR**, **NiTROFLARE**, **UPLOADY** and **Torrent** by default) become accent pills with a download symbol at the end, ringed in the host's colour.
- **Click the symbol** to copy the download link to your clipboard. It turns into a green check and a notification confirms the copy. Keyboard users can press <kbd>Enter</kbd> on it.
- **Click the name** to open the link as normal.
- Only real download links inside a release post are highlighted. Provider names in plain text or sentences, post titles, tags, comments and sidebars are ignored, and so are links like `Torrent Search`. Labels such as `RAPiDGATOR Backup` still count.
- Change the provider list in **Settings → Highlighting**.

### 🧭 Go To Menu
A quick-jump menu in the top right takes you to **Home**, **Movies** or **TV Shows**, with the page you're on marked *You're here*. The entries are real links, so middle-click opens them in a new tab.

### 📌 Sticky Bar
As you scroll, the bar stays pinned to the top of the screen and trims itself down to the filters and search box. Turn it off in **Settings → Behaviour**.

### 🪄 Minimise to a Floating Logo
The ⌃ button (or clicking the bar's logo) hides the bar and leaves a small floating square in the top right: the logo with a little expand arrow. **Drag it anywhere** on the screen (arrow keys work too) and it remembers the spot. The site's own pagination comes back while minimised, and a dot on the logo shows when filters are hiding releases. Click the logo to bring the bar back.

### 🔔 Notifications
Toasts at the top of the page keep you posted:
- **Search complete**: pages scanned, releases found and matches (with **Try again** if any pages failed)
- **Safety cap reached**: with a shortcut to **Settings**
- **Search stopped**: how far it got, with **Search again**
- **Search failed**: with **Try again**
- **Filters cleared**: with **Undo**
- **Preset applied / deleted**: with **Undo**
- **Link copied**: which host's link went to your clipboard
- **Tip hidden**: with a shortcut to **Settings** and **Undo**

### ⚙️ Settings
Open settings with the ⚙️ cog in the top right, from your userscript manager's menu (Tampermonkey / Violentmonkey), or with <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd>. Changes apply instantly and save automatically. The installed version is shown as a pill in the main bar and in the settings header.

| Section | Options |
| --- | --- |
| **Appearance** | Theme (Auto / Dark / Light) · Accent colour (8 presets or custom) · Animations · Glow effects · Compact layout |
| **Behaviour** | Remember filters (and choose which ones) · Sticky bar · Release tools · Open releases in a new tab · Show the tip banner · Hide unrated releases · Hide releases with no size |
| **Page scanning** | Pages to scan (0 = every page) · Safety cap (default 100) · Parallel requests (1–6) |
| **Highlighting** | Highlight download links on / off · Edit the list of providers |
| **Reset** | Restore all defaults |

Settings are shared between all RLSBB domains and stay in step across open tabs. Your system's reduced-motion setting is respected.

### ❤️ Support Panel
The heart next to the cog opens the support panel, with Buy Me a Coffee, Star on GitHub and Report an Issue buttons.

### 💡 Tip Banner
A short tip explains the recommended workflow. Close it with the × and a notice tells you it can be turned back on in **Settings → Behaviour** (with an **Undo** button).

### ⌨️ Keyboard Shortcuts
| Key | Action |
| --- | --- |
| <kbd>/</kbd> | Jump to the search box |
| <kbd>Enter</kbd> | Scan the pages of the listing |
| <kbd>Esc</kbd> | Clear the search box, or close a panel / menu |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> | Open or close settings |
| Arrow keys | Move the floating logo (hold <kbd>Shift</kbd> for bigger steps) |

### 🚀 Performance
- Each release is read once and cached, so filtering never makes the browser re-lay-out the page.
- Cover images on scanned pages load lazily, so dozens of pages don't download every image at once.
- Search, filters and saving are debounced, and saving filters or rebuilding the group list only happens when something actually changed.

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
| `GM_getValue` / `GM_setValue` | Save your settings, filters and presets (shared between all RLSBB domains) |
| `GM_registerMenuCommand` | Adds **Settings** and **Support** to your userscript manager's menu |
| `GM_addValueChangeListener` | Keeps settings and presets in step across open tabs |

Everything is stored locally by your userscript manager. Nothing is uploaded or shared.

Upgrading from v1? Your saved filters carry over automatically.

## Usage 📌

1. Search on the main site first, or open a category with **Go to**.
2. Type in the search box to filter the loaded releases instantly.
3. Narrow down with DV / HDR, resolution, rating, size or group, and pick a sort order. Save combinations you use often as a **preset**.
4. Press **Search** (or <kbd>Enter</kbd>) to scan the pages of the listing. Press **Stop** to end early.
5. Use **IMDb** and **Trailer** on any release, and click a download pill's circle to copy its link.
6. Press **Clear** to reset all filters.
7. Click ⚙️ for settings, ❤️ to support development, or ⌃ to minimise the bar to a floating logo you can drag anywhere.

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
