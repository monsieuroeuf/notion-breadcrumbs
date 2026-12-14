# Notion Breadcrumb Navigator

A lightweight browser extension that adds keyboard-driven navigation to Notion. Press **F1** to open a command palette that lets you jump between parent pages, headings on the current page, and subpages — without touching the mouse.

Works in Chrome, Brave, Edge, Safari, and any Chromium-based browser.

## About this fork

This is a fork of [felixbrock/notion-breadcrumbs](https://github.com/felixbrock/notion-breadcrumbs). It differs from upstream in these ways:

- **F1 opens the navigator** instead of `Ctrl+B`.
- **More link types under Subpages.** Upstream only lists child pages. This fork also lists full-page and inline databases, "link to page" aliases and inline @-mentions of pages.
- **Clean database row titles.** Rows show just the page name instead of every column's text run together.
- **Works on Notion's newer domains.** It runs on `app.notion.com` and `app.notion.so` as well as `www.notion.so`, and database rows open correctly on `app.notion.com`, where upstream's links lead to a 404.
- **Callouts and toggle lists under "On this page".** They are listed alongside headings, and text and list blocks nested inside toggle headings are left out.
- **Toggles behave like an accordion.** Jumping to a toggle heading or toggle list opens it and closes the other open toggles beside it.
- **Instant jumps.** Headings snap to the top of the window instead of smooth-scrolling somewhere into view.
- **Fuzzy filtering.** The letters you type only need to appear in order, not side by side, so `44` matches "4.4 Website" and "2.4.4 Concise".
- **Keystrokes stay in the navigator.** While it's open, Notion doesn't receive any key presses, so you can't accidentally edit the page.
- **The overlay closes after you navigate** instead of reopening on the destination page. Press F1 again to keep going.
- **Has an icon** on the extensions page and in browser menus (PNGs in `icons/`, drawn from `icons/icon.svg`).

## Demo

<img src="images/image.png" alt="Notion Breadcrumb Navigator" width="50%">

[▶  View Demo on Loom](https://www.loom.com/share/72f065c862374d3ba101119751f3f266)

## Features

- **Parent pages** — navigate up the page hierarchy
- **On this page** — jump to any heading or callout in the current document
- **Subpages** — navigate into child pages, databases, aliases and @-mentioned pages
- **Search/filter** — type to instantly filter the list (fuzzy: `44` matches "4.4")
- **Focused overlay** — closes after navigation so it never lingers on the next page
- **Dark mode** — automatically matches Notion's theme

## Installation

### Chrome / Brave / Edge (any Chromium browser)

This is an unpacked extension — no store download required. You load it directly from a folder on your computer.

#### 1. Download the extension

**Option A — Clone with Git:**

```
git clone https://github.com/monsieuroeuf/notion-breadcrumbs.git
```

**Option B — Download ZIP:**

Click the green **Code** button on GitHub, then **Download ZIP**. Extract the ZIP to a folder on your computer.

#### 2. Load in your browser

1. Open your browser's extension page:
   - **Chrome:** `chrome://extensions`
   - **Brave:** `brave://extensions`
   - **Edge:** `edge://extensions`
2. Turn on **Developer mode** (toggle in the top-right corner)
3. Click **Load unpacked**
4. Select the `notion-breadcrumbs` folder (the one containing `manifest.json`)

The extension is now active. Navigate to any [Notion](https://www.notion.so) page and press **F1** to try it.

#### Updating

If you cloned with Git, pull the latest changes and reload:

```
cd notion-breadcrumbs
git pull
```

Then go back to the extensions page and click the reload icon on the extension card. If you downloaded the ZIP, re-download and replace the folder, then reload.

---

### Safari (macOS)

Safari requires extensions to be wrapped in a native macOS app. Apple provides a one-command converter that does this for you. You will need:

- A Mac
- **Xcode** (free from the [Mac App Store](https://apps.apple.com/app/xcode/id497799835))

#### 1. Download the extension

Same as above — clone the repo or download and extract the ZIP.

#### 2. Convert to a Safari extension

Open **Terminal** and run:

```
xcrun safari-web-extension-converter /path/to/notion-breadcrumbs \
  --app-name "Notion Breadcrumb Navigator" \
  --bundle-identifier com.notion-breadcrumb-nav.extension \
  --swift
```

Replace `/path/to/notion-breadcrumbs` with the actual path to the folder. For example, if you downloaded it to your home directory:

```
xcrun safari-web-extension-converter ~/notion-breadcrumbs \
  --app-name "Notion Breadcrumb Navigator" \
  --bundle-identifier com.notion-breadcrumb-nav.extension \
  --swift
```

This generates an Xcode project and opens it automatically.

#### 3. Build the app

1. In Xcode, click the **Play button** (triangle icon in the top-left) to build and run
2. If Xcode asks you to select a team, you can select your personal team (no paid developer account needed for personal use)
3. The app will launch — you can close it; the extension is now installed

#### 4. Enable the extension in Safari

1. Open **Safari** > **Settings** > **Advanced**
2. Check **Show features for web developers**
3. Go to **Safari** > **Settings** > **Developer**
4. Check **Allow unsigned extensions**
5. Go to **Safari** > **Settings** > **Extensions**
6. Enable **Notion Breadcrumb Navigator**

> **Note:** Safari resets the "Allow unsigned extensions" setting every time you quit Safari. You will need to re-enable it each session (step 4). This limitation only applies to locally built extensions — it does not apply if the extension is distributed through the App Store.

#### Updating

Pull the latest changes (or re-download the ZIP), then rebuild in Xcode by clicking the Play button again. No need to re-run the converter unless `manifest.json` changed.

---

## Usage

Press **F1** on any Notion page to open the navigator.

### Keyboard shortcuts

| Key                   | Action                                 |
| --------------------- | -------------------------------------- |
| `F1`                  | Open / close the navigator             |
| `↑` `↓`               | Move selection up / down               |
| `Enter`               | Open the selected item                 |
| `←`                   | Navigate to selected parent page       |
| `→`                   | Navigate into selected subpage         |
| `Page Up` `Page Down` | Jump between sections                  |
| `Tab` / `Shift+Tab`   | Move selection down / up (alternative) |
| `Esc`                 | Close the navigator                    |

Start typing to filter the list. Matching is fuzzy: the typed characters must appear in the title in order but needn't be adjacent, and spaces are ignored. The search bar is focused automatically when the navigator opens.

### Sections

The navigator shows up to three sections depending on what's available on the current page:

- **Parent pages** — ancestors in the page hierarchy (the breadcrumb trail). Use `←` or `Enter` to go up.
- **On this page** — headings (H1, H2, H3, including toggle headings) and callouts in the current document. Selecting one scrolls to it. Indentation reflects the heading level; callouts sit under the heading they follow. Text and list blocks, including ones nested in toggle headings, aren't listed.
- **Subpages** — child pages, databases (full-page and inline), aliases and @-mentions (links to other pages) on the current page. Use `→` or `Enter` to go in.

When you navigate to a parent or subpage, the navigator closes immediately. Press **F1** again on the destination page to continue navigating.

## How it works

The extension is three files:

| File            | Purpose                                                                                                    |
| --------------- | ---------------------------------------------------------------------------------------------------------- |
| `manifest.json` | Tells the browser to inject the script on Notion pages                                                    |
| `content.js`    | Reads the page DOM for breadcrumbs, headings, and subpages; handles keyboard input and renders the overlay |
| `styles.css`    | Styles the overlay to match Notion's look and feel                                                         |

No data leaves your browser. The extension only reads the DOM of the Notion page you're on and has no network permissions.

## Troubleshooting

**The navigator doesn't open:**
Make sure you're on `www.notion.so`, `app.notion.so` or `app.notion.com` (not a custom domain or the desktop app). Check that the extension is enabled on the extensions page. On Safari, make sure "Allow unsigned extensions" is enabled (it resets when Safari quits).

**F1 opens browser help instead:**
Some browsers or keyboards map F1 to help, or require `Fn` to be held for function keys. Hold `Fn` (or enable "Use F1, F2, etc. keys as standard function keys" in your OS keyboard settings).

**Parent pages don't show up:**
Parent pages are read from Notion's breadcrumb bar. If you're on a top-level page (no parents), the section won't appear. If it's missing on a nested page, Notion may have changed its DOM structure — please open an issue.

**Subpages are missing or wrong items appear:**
The extension reads Notion's page DOM, which Notion changes without notice. Inline databases with their title hidden are not listed. If incorrect items appear, please open an issue with a screenshot.

**Safari: "Allow unsigned extensions" keeps turning off:**
This is a Safari limitation for locally built extensions. You need to re-enable it each time you restart Safari. The only way to avoid this is to distribute the extension through the Mac App Store, which requires an Apple Developer Program membership ($99/year).

**Safari: Xcode build fails:**
Make sure you have the latest version of Xcode. If the build fails with a signing error, go to the project settings in Xcode, select your personal team under "Signing & Capabilities", and try again.

## License

MIT
