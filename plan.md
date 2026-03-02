# Project Plan: youtest-clone

This document explains in detail everything in the **youtest-clone** folder: its structure, files, folders, and how the YouTube Clone project works.

---

## 1. Folder structure overview

```
youtest-clone/
├── YouTube-Clone/          ← Main project (front-end YouTube clone)
│   ├── index.html         ← Single-page HTML
│   ├── style.css          ← Main styles
│   ├── responsive.css     ← Breakpoints for different screen sizes
│   ├── README.md          ← Short project title only
│   ├── LICENSE            ← MIT License (2026 Alyessa357)
│   ├── plan.md            ← This file
│   ├── resources/         ← Icons and logos (SVGs)
│   └── .git/              ← Git repository (version control)
```

The **youtest-clone** folder is the root. It contains only one main project: **YouTube-Clone**. There are no other sibling folders or standalone files at the root.

---

## 2. YouTube-Clone project summary

- **Type:** Static front-end clone of YouTube’s layout and UI.
- **Tech:** HTML5, CSS3 (no JavaScript frameworks, no backend).
- **Purpose:** Demonstrate layout, styling, responsiveness, and a manual dark mode using only HTML and CSS.

The app is a single HTML page that looks like YouTube’s home: top bar, sidebar, category chips, and a grid of video cards (including Shorts). Thumbnails and channel avatars use external URLs (e.g. `i.ytimg.com`, `yt3.ggpht.com`). Video preview on hover uses embedded YouTube iframes.

---

## 3. Files and folders in detail

### 3.1 Root: `youtest-clone`

- **Contents:** One folder, `YouTube-Clone`. No files directly in youtest-clone.
- **Note:** The name is “youtest-clone” (likely a typo of “YouTube”); the actual project lives inside `YouTube-Clone`.

---

### 3.2 `YouTube-Clone/` (main project)

#### **index.html** (779 lines)

The only HTML file. It defines:

- **Document setup**
  - `lang="en"`, UTF-8, viewport meta.
  - Title: “YouTube Clone”.
  - Favicon from YouTube’s CDN.
  - Google Material Icons and two local stylesheets: `style.css`, `responsive.css`.

- **Dark mode control**
  - A hidden checkbox: `<input type="checkbox" id="dark-toggle" hidden>`.
  - A label “Dark Mode” in the sidebar that toggles this checkbox. All dark-mode styling is done in CSS using `#dark-toggle:checked` and `body:has(#dark-toggle:checked)`.

- **Top navigation (`<nav>`)**
  - **Logo section:** Hamburger icon (`menu.svg`), YouTube-style logo (`logo.svg`), and “ZA” text (e.g. region/locale).
  - **Search section:** Text input, search button (magnifier icon), and voice-search icon (`mic.svg`).
  - **Action area:** “Create” button (with `add.svg`), notifications (`notify.svg`), and profile image.  
  - **Note:** Profile uses `resources/profile.png`, which is **not** present in `resources/` (only SVGs exist). You may need to add a `profile.png` or change the reference to an existing image or URL.

- **Main content (`<main>`)**
  - **Sidebar (`#side-nav`):**
    - **Category 1:** Home (highlighted), Shorts, Subscriptions, and the “Dark Mode” toggle label.
    - **Category 2 – “You”:** History, Playlists, Watch later, Liked videos, Your videos, Downloads (each with an icon).
    - **Category 3 – “Explore”:** Music, Gaming, News, Show more.
    - **Category 4 – “More from YouTube”:** YouTube Premium, Studio, Music, Kids (with product icons).
    - **Category 5:** Settings, Report history, Help, Send feedback.
    - **Footer:** Text links (About, Press, Copyright, Contact, Creator, Advertise, Developers, Terms, Privacy, etc.) and “© 2026 Zaio Youtube Clone”.

  - **Video section (`#video-section`):**
    - **Category chips:** Horizontal row of buttons: All, Smooth Jazz, Music, AI, Neuroscience, Podcasts, Computer Programming, Deep House, Visual Arts, Live, Architecture, Motivation, plus an arrow icon for scrolling.
    - **Video grid:**
      - **Regular videos:** Multiple `.video` cards. Each has:
        - A `.thumbnail` div: static image (from `i.ytimg.com`) + an `<iframe>` (YouTube embed) with class `preview` that appears on hover (CSS opacity transition).
        - `.details`: channel avatar (from `yt3.ggpht.com`), title, channel name, view count and time (e.g. “2.2M Views · 7 month ago”), and a “more” button (`more.svg`).
      - **Shorts block:** A “Shorts” heading (with `yt-icon.svg`) and a row of Shorts cards. Each Short has a vertical thumbnail (e.g. 232×348px), optional preview iframe, title, and view count. No channel avatar in the Shorts layout.

All video and channel data is hardcoded in HTML (no API or CMS). External images and embeds are used for realism.

---

#### **style.css** (686 lines)

Main stylesheet. It covers:

- **Base**
  - CSS reset–style rules (`*`, box-sizing, no margin/padding).
  - `body`: Roboto (Google Fonts), dark text color, vertical scroll.

- **Top bar**
  - `nav`: flex, sticky, 56px height, white background, high z-index.
  - `.logo`: menu icon, logo image, “ZA” text; hover on menu.
  - `.search` / `.search-bar`: search input and button (rounded, borders, hover).
  - `#mic`: voice search icon (circle, hover).
  - `.action-area`: Create, Notify, Profile buttons (sizes, borders, hover).

- **Layout**
  - `main`: flex row.
  - `#side-nav`: fixed left sidebar, 240px wide, full height below nav, scrollable (scrollbar hidden by default, visible on hover).
  - Categories: `.category`, `.category-items`, headings; `#home` highlighted (gray background).
  - Sidebar footer: `.side-nav-footer`, link groups, copyright.

- **Video area**
  - `#video-section`: left margin to clear sidebar, full remaining width.
  - `.button-menu`: sticky row of filter buttons; “All” is black, rest gray; scroll arrow on the right.
  - `.video-grid`: flex wrap, gap, padding.
  - `.video`: card layout; thumbnail size (e.g. 398×224); `.preview` iframe absolutely positioned, opacity 0 by default, 1 on `.video:hover`.
  - `.details`: channel avatar, title, channel name, view/date, more button.
  - Shorts: `.shorts-title-section`, `#shorts`, `#shorts-thumbnail`, `#shorts-preview`, `#shorts-details` (narrower vertical cards and text).

- **Dark mode (manual)**
  - All driven by `#dark-toggle:checked` and `body:has(#dark-toggle:checked)`.
  - Nav and main background go dark (#131313); text/controls use `filter: invert(1)` or specific dark styles.
  - Logo switches from `logo.svg` to `logo-dark.svg` via CSS `content: url(...)`.
  - Sidebar “Home” highlight, category hovers, button menu, video titles, more button, and toggle label are adjusted for dark theme.
  - `.toggle-btn`: the “Dark Mode” label styled as a dark button.

No JavaScript is used; interaction is limited to hover and the checkbox toggle.

---

#### **responsive.css** (368 lines)

Media queries for different screen widths:

- **Max-width 1024px (laptop/tablet)**
  - Search bar and action area flex and shrink; sidebar collapses to 72px width; only icons visible (`.category-items` as column, text hidden via `#responsive-view { display: none }`).
  - Dark mode toggle becomes round/smaller; sidebar footer hidden.
  - Video section margin adjusted for narrow sidebar; video grid 2 columns (~47% width); Shorts section width set.

- **Max-width 768px (small tablet/mobile)**
  - Sidebar hidden (`#side-nav { display: none }`).
  - Video section full width; button menu horizontally scrollable (scrollbar hidden).
  - Videos ~47% width; Shorts ~30% width; font sizes reduced.

- **Max-width 480px (mobile)**
  - Search input hidden; only search icon and mic visible.
  - Video grid single column; full width.
  - Shorts and Shorts title section hidden.
  - Tighter padding and font sizes.

---

#### **README.md**

Contains only the line: `# YouTube-Clone`. No setup or run instructions.

---

#### **LICENSE**

MIT License. Copyright (c) 2026 Alyessa357. Standard MIT terms (use, copy, modify, distribute, no warranty).

---

#### **resources/** (31 files)

All are **SVG** assets used in `index.html`:

| File            | Use in UI |
|-----------------|-----------|
| `logo.svg`      | Main YouTube-style logo (light theme) |
| `logo-dark.svg` | Logo in dark mode (loaded via CSS) |
| `menu.svg`      | Hamburger menu (top left) |
| `search.svg`    | Search button icon |
| `mic.svg`       | Voice search |
| `add.svg`       | “Create” button |
| `notify.svg`    | Notifications |
| `arrow.svg`     | Scroll next to category chips |
| `home.svg`      | Home (sidebar) |
| `shorts.svg`    | Shorts (sidebar) |
| `subscriptions.svg` | Subscriptions (sidebar) |
| `history.svg`   | History |
| `playlists.svg` | Playlists |
| `watch.svg`     | Watch later |
| `like.svg`      | Liked videos |
| `videos.svg`    | Your videos |
| `downloads.svg` | Downloads |
| `music.svg`     | Music (Explore) |
| `gaming.svg`    | Gaming |
| `news.svg`      | News |
| `show.svg`      | Show more |
| `youpremium.svg`| YouTube Premium |
| `youstudio.svg` | YouTube Studio |
| `youmusic.svg`  | YouTube Music |
| `youkids.svg`   | YouTube Kids |
| `settings.svg`  | Settings |
| `report.svg`    | Report history |
| `help.svg`      | Help |
| `feedback.svg`  | Send feedback |
| `more.svg`      | “More” on each video card and Shorts header |
| `yt-icon.svg`   | Shorts section icon |

**Missing:** `index.html` references `resources/profile.png` for the top-right profile picture. This file is **not** in `resources/`. You should add a `profile.png` there or replace the `src` with an existing image or URL.

---

#### **.git/**

Standard Git repository (refs, objects, config, hooks, etc.). Used for version control of the YouTube-Clone project only; the parent `youtest-clone` folder is not necessarily a Git repo itself.

---

## 4. How the project “runs”

1. **Open the page:** Open `YouTube-Clone/index.html` in a browser (file protocol or via any static server).
2. **No build step:** No npm, no bundler; only HTML + CSS.
3. **External resources:**
   - Google Fonts (Roboto, Material Icons).
   - YouTube favicon.
   - Thumbnails and channel avatars from YouTube’s image CDNs.
   - Embedded YouTube iframes for hover preview and Shorts (they load when visible/hovered).
4. **Interactivity:**
   - **Hover:** Video preview (iframe) fades in on card hover; various buttons and sidebar items have hover styles.
   - **Click:** Only the “Dark Mode” label does something (toggles the checkbox and thus dark theme). No other clicks are wired (e.g. search, menu, or video links do not navigate).
5. **Responsiveness:** Layout and visibility change at 1024px, 768px, and 480px via `responsive.css`.

---

## 5. Summary table

| Item              | Description |
|-------------------|-------------|
| **Root folder**   | `youtest-clone` – contains only `YouTube-Clone`. |
| **Project type**  | Static HTML/CSS YouTube UI clone. |
| **Entry point**   | `YouTube-Clone/index.html`. |
| **Styling**       | `style.css` (layout + dark mode) + `responsive.css` (breakpoints). |
| **Assets**        | `resources/*.svg` (icons/logos). `profile.png` is referenced but missing. |
| **Data**          | Hardcoded in HTML; images/embeds from YouTube CDN. |
| **Features**      | Top bar, sidebar, category chips, video grid, Shorts row, hover preview, manual dark mode, responsive layout. |
| **Version control**| Git repo inside `YouTube-Clone` (`.git/`). |

---

## 6. Suggested next steps (optional)

- Add `resources/profile.png` (or fix the profile image `src` in `index.html`).
- Optionally add a short “How to run” section in `README.md` (e.g. open `index.html` or use a local server).
- If you want real search or navigation, add JavaScript and/or a backend later; the current plan describes the existing static, presentational clone only.

This document is the **plan** for the youtest-clone folder and its contents, saved in **YouTube-Clone** as requested.
