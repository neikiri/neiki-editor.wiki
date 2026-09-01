# 📋 Changelog

> Version history and release notes for Neiki's Editor.

---

## [3.13.0]
- Added four new built-in themes: `catppuccin-latte`, `catppuccin-frappe`, `catppuccin-macchiato`, and `catppuccin-mocha` — the official [Catppuccin](https://catppuccin.com) palette; Latte is a pastel light flavor, while Frappé, Macchiato, and Mocha are progressively darker pastel flavors with mauve accents
- Added Catppuccin-specific HTML code view syntax highlighting for tags, attributes, strings, and comments in all four flavors
- Added `theme.catppuccinLatte`, `theme.catppuccinFrappe`, `theme.catppuccinMacchiato`, and `theme.catppuccinMocha` translation keys to all 8 built-in languages (en, cs, zh, es, de, fr, pt, ja)
- Updated README and wiki documentation to reflect all twelve built-in themes

---

## [3.12.0]
- Moved the built-in theme selector from the More menu to the default toolbar, immediately before the More button (⋯).
- Reorganized the More menu into file actions, editor settings, destructive action, and Help sections; Autosave now shows an aligned On/Off status.

---

## [3.11.0]
- Added the `baseUrl` option for rendering relative link, image, and video URLs against a deployment-specific base while preserving relative URLs in saved HTML.
- Fixed the `lineHeight` control so it consistently applies the chosen or typed value to the saved editor selection, and made its input, arrow, and dropdown text theme-compatible.
- Added the compact, editable `lineHeight` toolbar control with preset values and support for custom values from 0.1 to 10.
- Enabled direct custom, including decimal, values in the `fontSize` toolbar input.
- Fixed uneven desktop editor padding by reserving equal left and right gutters.
- Fixed Undo so its oldest state reliably restores the initial editor content.
- Fixed alignment after soft line breaks to retain paragraph blocks instead of browser-generated `<div>` elements.
- Fixed Enter in headings so the following block is a paragraph instead of a `<div>`.

---

## [3.10.0]
- Fixed the non-modal Find & Replace panel so it remains in place in the viewport while the page or editor content is scrolled.
- Fixed HTML source mode opening at the last line by no longer forcing focus into the built-in source textarea; source mode now preserves the editor scroll position.
- Added the `viewCodeEditor` configuration option for replacing the built-in HTML source textarea with a third-party editor adapter or factory.
- Fixed block drag-and-drop reordering when dragging a block upward.
- Added public `editor.createModal(content, options)` and `editor.closeModal()` APIs so plugins can open themed custom modals.

---

## [3.9.0]
- On touch context-menu interactions, menus now fall back to the browser's native UI, preserving smooth long-press text selection and editing controls.
- Added Edit actions to selected image and video toolbars. Existing media now opens a pre-filled dialog that can update its URL, alternative text or title, width, or file without reinserting the element.
- Added a dedicated desktop gutter for the block drag handle so it no longer overlaps the first character of editable content, and fixed the handle disappearing while the cursor crossed that gutter on the way to it.
- Reworked Find & Replace into a non-modal, draggable panel so searching and replacing no longer blocks interaction with editor content.
- Preserved supported top-level `<div>` elements and their safe attributes when switching between HTML source and visual mode, preventing custom classes from being stripped during later edits.

---

## [3.8.0]
- Added the `formatPainter` toolbar button, which copies the selected text's inline formatting and applies it once to the next selected or clicked text. It appears directly before `removeFormat` in the default toolbar.
- Added `toolbar.formatPainter` translations in all 8 built-in languages (en, cs, zh, es, de, fr, pt, ja).

---

## [3.7.0]
- Fixed mobile text selection controls overlapping the floating toolbar by leaving long-press selections to the browser's native controls on touch-first devices.
- Added the `floatingToolbar` configuration option for choosing Floating Toolbar buttons or disabling it entirely; `link` can now be omitted to match the main toolbar.

---

## [3.6.0]
- Fixed editing existing links: invoking Insert Link while the caret or selection is inside a link now pre-fills the dialog and updates that link instead of creating a new one.
- Fixed Arrow Up and Arrow Down after selecting an image or video so they place the caret before or after the selected media and restore normal keyboard navigation.
- Fixed image/video toolbar Move Block Up/Down actions not syncing the reordered content to the original form field.

---

## [3.5.0]
- Added `neiki-content-default-style` as the default content typography class. When `customClass` is set, the custom class replaces this default style class while the internal `neiki-content` class remains for editor behavior.
- Added autosave/localStorage cleanup APIs: `editor.clearAutosaveStorage()`, `editor.removeStorage(key)`, `editor.removeStorageByPrefix(prefix)`, `NeikiEditor.removeStorageKey(key)`, `NeikiEditor.removeStorageByPrefix(prefix)`, and `NeikiEditor.clearAutosaveStorage(prefix)`.
- Updated README and wiki documentation for custom content styling and autosave cleanup.

## [3.4.0]
- Added new built-in theme: `dracula` — the official [Dracula theme](https://draculatheme.com) palette, with a dark purple-blue background (`#282a36`) and pink/purple/green/yellow accents
- Added Dracula-specific HTML code view syntax highlighting for tags, attributes, and strings
- Added `theme.dracula` translation key to all 8 built-in languages (en, cs, zh, es, de, fr, pt, ja)
- Updated README documentation to reflect all eight built-in themes

## [3.3.0]
- Added new built-in theme: `autumn` — a warm retro theme inspired by the Gruvbox palette, with a brown background and orange accents (`#fe8019`)
- Added `theme.autumn` translation key to all 8 built-in languages (en, cs, zh, es, de, fr, pt, ja)
- Updated README and wiki documentation to reflect all seven built-in themes (previously several pages only listed the original four)

## [3.2.0]
- Added a general right-click context menu in the content area with Undo, Redo, Cut, Copy, Paste, **Paste as Plain Text**, Select All, and Remove Formatting — themed to match the active editor theme
- Added a `contextMenu: false` init option to disable the custom context menu (falls back to the browser's native menu)
- The existing table context menu is now theme-aware and fully translated (previously English-only and unthemed)
- Added new built-in theme: `void` — a dark purple cyberpunk theme with neon-purple accents and glow effects (`#b026ff`)
- Added `contextMenu.*`, `tableContextMenu.*`, and `theme.void` translation keys to all 8 built-in languages (en, cs, zh, es, de, fr, pt, ja)

## [3.1.0]
- Added new built-in theme: `midnight` — deep black editor background (`#0a0a10`), slightly lighter toolbar (`#111118`), and purple-pink accent color (`#c084fc`)
- Added `theme.midnight` translation key to all 8 built-in languages (en, cs, zh, es, de, fr, pt, ja)

---

## [3.0.3]
- Fixed empty editor submitting `<p><br></p>` instead of a blank value — `getContent()` now returns an empty string when the editor contains only the default empty block inserted by the browser

---

## [3.0.2]
- Hid the left-side block drag grip on touch and coarse-pointer devices, relying on the existing move up/down toolbar buttons for precise block repositioning
- Fixed blockquote toggling when the quote contains a nested `<p>` by unwrapping the active `<blockquote>` instead of formatting the inner paragraph
- Added missing i18n keys for the Insert Video toolbar item, dropdown item, modal labels, upload states, and validation messages across all built-in languages

---

## [3.0.1] — Security Fix

- Fixed a polynomial regular expression risk in the HTML code view formatter by replacing the regex tokenizer with a deterministic linear scan

---

## [3.0.0] — Major Release

### New Features
- Added two new built-in themes: **Blue** and **Dark Blue**
- Added **Insert → Video** with URL / file-upload modal, base64 embedding, and optional `videoUploadHandler`
- Added video resizing, repositioning, replacement, delete toolbar actions, and drag-and-drop video file insertion
- Added drag-and-drop moving for selected text inside the editor
- Added a shared caret-style drop indicator for dragged text, images, and videos
- Replaced the old Toggle Theme action with a translated **Change theme** select (Light, Dark, Blue, Dark Blue)
- Improved HTML code view: formatted multi-line HTML with **syntax highlighting**

### Fixes
- Fixed editor grip SVGs occasionally being inserted into the document — grip handles moved outside editable content
- Prevented native blue selection highlights on selected images/videos and their media toolbars
- Stripped editor UI from dragged fragments

---

## [2.10.1] — Security Patch

- Fixed a **cross-site scripting (XSS) vulnerability** in the HTML sanitizer's entity decoding — replaced `innerHTML`-based decoding with a safe regex approach that only resolves named and numeric HTML entities without ever parsing HTML

---

## [2.10.0]

- Added `code` toolbar button with smart behavior: single-line selection → inline `<code>`, multi-line → `<pre><code>` block. Works as a toggle (click again to unwrap). Included in default toolbar between `subscript` and `removeFormat`.
- Fixed text not being wrapped in `<p>` after toggling off Bullet List or Numbered List
- Fixed HTML entities being displayed as literal text instead of decoded
- Renamed `custom_class` config option to `customClass` (camelCase). Old name still works for backward compatibility.
- Added `toolbar.code` translation key to all 8 built-in languages

---

## [2.9.5]

- Added `custom_class` config option (now `customClass`)
- Fixed `display: inline-block` on `.neiki-content img` for compatibility with CSS resets

---

## [2.9.4] — Security + UX Improvements

- **Security:** Reworked autosave storage key normalization to avoid polynomial regex on uncontrolled input
- **Security:** Updated HTML sanitization parsing to avoid `DOMParser.parseFromString`
- Improved image insert dialog: prominent upload area, click-to-select, drag-and-drop support, selected-file feedback
- Added responsive upload-zone styling for mobile
- Removed selector-string URL escaping when applying `target="_blank"` to links
- Fixed floating selection toolbar positioning when page is scrolled and toolbar is sticky
- **Changed license from MIT to GNU AGPLv3**

---

## [2.9.3] — Security Hardening

- Fixed autosave storage collisions by scoping `localStorage` keys per page URL + editor identity
- Added `autosaveKey` config option and `data-neiki-autosave-key` attribute for custom draft scopes
- **Security:** Hardened HTML sanitization for autosave restoration, textarea/source HTML, and public HTML insertion
- **Security:** Fixed unsafe modal value interpolation for link/image dialogs
- **Security:** Guarded translation/config merging against prototype pollution (`__proto__`, `prototype`, `constructor`)
- Removed unused internal variables

---

## [2.9.2] — Image & Toolbar Enhancements

- Added **Drag to Reposition Images** — drag images to any position in the editor, including inline placement
- Added **Image-Specific Toolbar** — contextual toolbar with Drag handle, Move Block Up/Down, Replace, and Delete actions
- Added **Replace Image** action — quickly swap a selected image via file picker
- Fixed image toolbar positioning near the top of the editor
- Fixed **Blockquote Toggle** — clicking again now properly removes the blockquote
- Added **Sticky Toolbar** — when `maxHeight` is null, the toolbar uses `position: sticky`
- Fixed font size selection being lost after clicking +/− buttons or preset dropdown
- Fixed resized image dimensions not being preserved on form submission
- New translation keys for image toolbar in all 8 languages
- Added **Touch/Mobile Image Drag & Drop** support
- Improved modal responsiveness for mobile (max-height, scrollable body, stacked rows, iOS zoom prevention)

---

## [2.9.1]

- Fixed image URL insertion placing images at wrong cursor position
- Fixed selected image deletion after undo
- Added copy and cut support for selected images (including HTML clipboard data)
- Fixed Emoji picker and Insert dropdown positioning on narrow screens

---

## [2.9.0] — Multiple Image Upload & Upload Handler

- Added **Multiple Image Upload** — dialog accepts multiple files, all inserted sequentially
- Added `imageUploadHandler` config option — async `(file) => Promise<url>` for server/CDN uploads
- When `imageUploadHandler` is configured, drag & drop and clipboard paste also use the handler
- Added **clipboard image paste** support (`Ctrl+V`)
- Image dialog hint text dynamically reflects base64 vs handler mode

---

<div align="center">
  <sub><a href="Home">← Back to Home</a></sub>
</div>
