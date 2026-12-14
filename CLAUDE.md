# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A Manifest V3 browser extension (Chrome/Brave/Edge, Safari via `xcrun safari-web-extension-converter`) that opens a keyboard-driven command palette on Notion pages for jumping to parent pages, headings, and subpages. There is no build step, package manager, linter, or test suite: the three files (`manifest.json`, `content.js`, `styles.css`) are loaded as-is. Icons live in `icons/`: `icon.svg` is the source; regenerate the PNGs with `for s in 16 32 48 128; do rsvg-convert -w $s -h $s icons/icon.svg -o icons/icon-$s.png; done`.

## Development workflow

- Load the repo folder via `chrome://extensions` (or `brave://extensions`) → Developer mode → Load unpacked.
- After editing, click the reload icon on the extension card, then refresh the Notion tab (content scripts only inject on page load).
- Testing is manual on a live Notion page. Matches are `www.notion.so`, `app.notion.so`, `app.notion.com` (see `manifest.json`).
- Changing `manifest.json` means Safari users must re-run the converter; JS/CSS changes only need an Xcode rebuild.

## Architecture (`content.js`)

Everything lives in one IIFE with module-level state (`overlay`, `selectedIndex`, `allItems`, `sectionRanges`, `rawSections`). Flow:

1. A capture-phase `keydown` listener on `window` (`onKeyDown`) toggles the overlay and, while open, handles all navigation keys. While open it calls `stopImmediatePropagation` on every `keydown`/`keypress`/`keyup` (default actions still run, so typing reaches the search box) and a `focusin` guard (`keepFocus`) pulls focus back to the search box if Notion grabs it, so keystrokes can't edit the page. Left/Right arrows only intercept when the selected item is a parent/subpage respectively; otherwise they pass through to the search input.
2. `open()` scrapes Notion's DOM into three sections (`scrapeParentPages`, `scrapeHeaders`, `scrapeSubpages`), stores them in `rawSections`, and builds the overlay (`#nbn-overlay`, all classes prefixed `nbn-`).
3. `renderList(filter)` filters with `fuzzyMatch` (in-order subsequence, whitespace in the filter ignored) and rebuilds the flat `allItems` list from `rawSections` on every keystroke and recomputes `sectionRanges` (used by PageUp/PageDown). With no filter, the default selection is the last parent (the closest ancestor).
4. `navigate(item)` always closes the overlay first, then: headers → `focusToggle` + `jumpTo` (instant, top of viewport); `<a>` elements → `.click()` (lets Notion's SPA router handle it); items with only an `href` → `window.location.href` (full reload; used for database rows, where the href is built from `data-block-id`); fallback → synthetic mouse events.

### Notion DOM coupling

The scrapers depend on Notion's undocumented DOM, which is the most likely thing to break:

- Breadcrumbs: `.shadow-cursor-breadcrumb` (fallback `[class*="breadcrumb"]`). Items with an `svg` child are treated as controls and skipped; the last item is dropped as the current page.
- Content root: `.notion-page-content`.
- Subpages section: `.notion-page-block` (subpages), `.notion-collection_view_page-block` (full-page databases), `.notion-collection_view-block` (inline databases), `.notion-alias-block` (aliases), `a.notion-page-mention-token` (inline @-mentions of pages, shown as aliases; ones inside `.notion-collection_view-block` are skipped as row data), skipping any whose class contains "header". Aliases never use the block-ID URL fallback, since that would point at the alias itself.
- Database rows (`.notion-page-block.notion-collection-item`): the title comes from `collectionItemTitle` (`[data-content-editable-leaf]` in list/board views, else the `.notion-table-view-cell` holding `.notion-record-icon` in table views). Only a link wrapping the title is used; other row links belong to properties, so table rows navigate via the block-ID URL. That URL is `/p/<id>` when the current path starts with `/p/` (app.notion.com, where bare `/<id>` 404s) and `/<id>` otherwise.
- Inline databases with "hide title" on have no title element, so `inlineDbTitle` returns "" and they are skipped.
- Headings, callouts and toggle lists ("On this page"): `scrapeHeaders` walks text leaves (`h1`–`h4`, `[contenteditable]`, `[data-content-editable-leaf]`) and keeps a leaf only if its nearest `[data-block-id]` ancestor has "header" (headings, toggle headings), "callout" or "toggle" (toggle lists) in its class, one item per block. This nearest-block check matters: toggle headings and callouts render their children inside themselves, so a descendant selector would list every nested paragraph and list item. Heading levels are offset (`H2`→1, `H3`→2, `H4`→3, else class-name hints, see `headingLevel`); callouts and toggle lists get `kind: "callout"`/`"toggle"` and sit one level under the preceding heading.
- Toggles (accordion): `focusToggle` (called by `navigate` for header items) opens the target and collapses the open toggles that share its parent. `toggleButton` finds a block's own `[role="button"][aria-expanded]` triangle (label "Open"/"Close") and only for header/toggle blocks, because database controls such as Filter also carry `aria-expanded`. A plain `.click()` is enough. Each block is wrapped in several layout divs, so siblings are found by `parentBlock` (nearest ancestor `[data-block-id]` or `.notion-page-content`), not `parentElement`.
- Jumping: `jumpTo` calls `scrollIntoView({ behavior: "instant", block: "start" })` now, after a frame and after 100 ms, because Notion re-renders toggles asynchronously and the target moves when siblings above it collapse.

## Gotchas

- The trigger key is a bare **F1** (`onKeyDown`, top of `content.js`). The README, manifest `description` and troubleshooting section mention it too, so keep them consistent when changing it.
- `README.md` has an "About this fork" section listing differences from upstream (felixbrock/notion-breadcrumbs); keep it current when adding fork-only behaviour.
