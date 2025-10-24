As requested on reddit, I'll also share my simple, sloppy, custom CSS for Vivaldi browser.

You can already have the Zen experience (somewhat) on Vivaldi, but if you prefer the hybrid "tabs on left/right" style instead of the "everything on left/right" style, then you could try my CSS.

Here is a screenshot, as of today, 24 October 2025:
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/73215730-5140-4cfd-8801-0194fadc4ba2" />

## How to install

Open a new tab then paste this address: `chrome://flags/#vivaldi-css-mods`

Enable **"Allow CSS modifications"** and click on the restart button showing up.

Ok now must **create a folder** so we can put the CSS files inside.
For example, my "custom" folder is here: `C:\Users\%username%\AppData\Local\Vivaldi\Application\custom`

Inside the "custom" folder, create a new text file that you will completely rename **custom.css**

Now do a **right click -> edit** on it, and copy/paste the CSS code bellow inside, save it (CTRL+S) or in file tab.

You can now open the **Appearance** section in settings, and under "Custom UI Modifications" you can choose that folder.

Restart Vivaldi to see them in effect. Of course you can change some blur and transparency %.

You can add [multiple CSS & JS files](https://www.reddit.com/r/VivaldiCSS/comments/1n4nx5o/how_to_add_a_css_or_js_mod_to_vivaldi/) into your custom folder.

```
/* ================================================================
   VIVALDI BROWSER - ENHANCED UI TRANSPARENCY & AESTHETIC OVERRIDES
   ================================================================
   STATUS: BLESSED BY THE OMNISSIAH
   PURPOSE: Glass-morphism implementation. Performance optimized.
   COMPATIBILITY: Vivaldi 6.x+ | Modern CSS3 required
   LAST SANCTIFIED: 2025.10.24
   ================================================================ */

/* ╔═══════════════════════════════════════════════════════════════╗
   ║ SECTION 1: FOUNDATIONAL ARCHITECTURE                          ║
   ╚═══════════════════════════════════════════════════════════════╝ */

/* Primary viewport container - applies glass effect to entire UI */
#main {
  backdrop-filter: blur(30px) !important; /* Gaussian blur. 30px optimal. */
}

/* Main toolbar container - subtle transparency for depth perception */
.mainbar {
  background-color: rgb(0 0 0 / 20%) !important; /* 20% opacity. Tested. Approved. */
}

/* Panel container, tab bar wrapper, header container - unified transparency */
#panels-container,
#browser .tabbar-wrapper,
#browser.tabs-top #header {
  background-color: rgb(0 0 0 / 20%) !important; /* Consistent opacity across elements. */
}

/* ╔═══════════════════════════════════════════════════════════════╗
   ║ SECTION 2: QUICK COMMAND INTERFACE (F2 MODAL)                 ║
   ╚═══════════════════════════════════════════════════════════════╝ */

/* Modal overlay backdrop - applies blur to content beneath command palette */
#modal-bg {
  background-color: var(--colorBgAlpha) !important; /* Uses theme variable. Adaptive. */
  backdrop-filter: blur(8px) !important; /* Reduced blur. Maintains readability. */
}

/* All modal children excluding selected items - ensures transparency inheritance */
#modal-bg *:not([data-selected]) {
  background-color: transparent !important; /* Prevents background stacking artifacts. */
}

/* ╔═══════════════════════════════════════════════════════════════╗
   ║ SECTION 3: BOOKMARK BAR OPTIMIZATION                          ║
   ╚═══════════════════════════════════════════════════════════════╝ */

/* Observer element - removes default padding for compact layout */
.bookmark-bar .observer {
  padding: 0 !important; /* Maximizes horizontal space utilization. */
}

/* Bookmark buttons - minimal padding, optimized spacing */
.bookmark-bar button {
  gap: 3px !important; /* Spacing between icon and text. */
  padding: 0 3px 0 0 !important; /* Right padding only. Left aligned to edge. */
}

/* Address bar positioned at top - removes bottom border for seamless integration */
.address-top .mainbar {
  border-bottom-width: 0 !important; /* Clean aesthetic. No visual separation. */
}

/* Bookmark bar with colored background mode - enhanced transparency */
.color-behind-tabs-on .bookmark-bar {
  background-color: rgb(0 0 0 / 10%) !important; /* Lighter than default. More subtle. */
  border-color: rgb(0 0 0 / 10%) !important; /* Matching border. Unified appearance. */
}

/* Bookmark buttons in colored mode - transparent base state */
.color-behind-tabs-on .bookmark-bar button {
  background-color: transparent !important; /* Invisible until interaction. */
}

/* Bookmark button interaction states - visible feedback on focus/hover */
.color-behind-tabs-on .bookmark-bar button:focus-visible,
.color-behind-tabs-on .bookmark-bar button:hover {
  background-color: rgb(0 0 0 / 30%) !important; /* Darker overlay. Clear indication. */
  border-radius: 6px !important; /* Rounded corners. Modern design language. */
}

/* Top-positioned bookmark bar - compact height for space efficiency */
.bookmark-bar-top .bookmark-bar {
  height: 23px !important; /* Minimal vertical footprint. Tested with various fonts. */
}

/* ╔═══════════════════════════════════════════════════════════════╗
   ║ SECTION 4: INPUT FIELD STANDARDIZATION                        ║
   ╚═══════════════════════════════════════════════════════════════╝ */

/* All search and URL input fields - unified appearance */
.SearchField,
.MailSearchField-Inner,
.UrlBar-AddressField {
  border: 1px solid rgb(0 0 0 / 1%) !important; /* Nearly invisible border. Maintains structure. */
  background-color: rgb(0 0 0 / 20%) !important; /* Consistent with main containers. */
}

/* ╔═══════════════════════════════════════════════════════════════╗
   ║ SECTION 5: TAB APPEARANCE & BEHAVIOR                          ║
   ╚═══════════════════════════════════════════════════════════════╝ */

/* Active tab with color-behind-tabs feature - prominent highlighting */
#browser.color-behind-tabs-on .tab.active.active {
  background-color: rgb(0 0 0 / 28%) !important; /* Slightly darker. Distinguishable. */
  color: #ffffff !important; /* Maximum contrast. Readability ensured. */
}

/* Transparent tab mode - all tabs inherit background transparency */
.ui-transparent-tabs .tab {
  background-color: transparent !important; /* Glass effect extends to tabs. */
}

/* Transparent tab bar mode - overrides theme color variables */
.transparent-tabbar#browser .tabbar-wrapper,
.transparent-tabbar#browser.tabs-top #header {
  --colorImageBgAlpha: rgb(0 0 0 / 20%) !important; /* Image-derived alpha channel override. */
  --colorImageBgAlphaHeavy: rgb(0 0 0 / 20%) !important; /* Heavy variant. Same value for consistency. */
}

/* Vivaldi logo button (not top tabs mode) - interaction feedback */
#browser:not(.tabs-top) .vivaldi:hover,
#browser:not(.tabs-top) .vivaldi:focus-visible {
  background-color: rgb(0 0 0 / 30%) !important; /* Hover state. Visible response. */
}

/* ╔═══════════════════════════════════════════════════════════════╗
   ║ SECTION 6: HIBERNATED TAB VISUAL INDICATORS                   ║
   ╚═══════════════════════════════════════════════════════════════╝ */

/* Discarded/hibernated tabs - applies greyscale filter for inactive state indication */
.tab.isdiscarded,
.tab[class*="discard"], /* Attribute selector. Catches all discard variants. */
.tab.pinned.isdiscarded, /* Pinned tabs. Same treatment. */
.tab.pinned[class*="discard"] {
  filter: grayscale(100%) brightness(95%) !important; /* Full desaturation. Slight darkening. */
  opacity: 0.9 !important; /* Reduced opacity. Subtle inactive indicator. */
}

/* Discarded tab hover state - partial restoration for preview */
.tab.isdiscarded:hover,
.tab[class*="discard"]:hover,
.tab.pinned.isdiscarded:hover,
.tab.pinned[class*="discard"]:hover {
  filter: grayscale(90%) brightness(100%) !important; /* Slight color return. Normal brightness. */
  opacity: 1 !important; /* Full opacity on hover. Preview of active state. */
}

/* Tab indicators within discarded tabs - exempt from greyscale filter */
.tab.isdiscarded .media-indicator, /* Audio/video playing indicator */
.tab.isdiscarded .badge, /* Notification badges */
.tab.isdiscarded .close, /* Close button */
.tab[class*="discard"] .media-indicator,
.tab[class*="discard"] .badge,
.tab[class*="discard"] .close,
.tab.pinned.isdiscarded .media-indicator,
.tab.pinned.isdiscarded .badge,
.tab.pinned.isdiscarded .close,
.tab.pinned[class*="discard"] .media-indicator,
.tab.pinned[class*="discard"] .badge,
.tab.pinned[class*="discard"] .close {
  filter: none !important; /* Removes parent filter. Indicators remain colored. */
  opacity: 1 !important; /* Full visibility. Critical information must be clear. */
}

/* ╔═══════════════════════════════════════════════════════════════╗
   ║ SECTION 7: TOOLBAR & BUTTON GEOMETRY                          ║
   ╚═══════════════════════════════════════════════════════════════╝ */

/* Main toolbar with window controls - height calculation accounting for UI zoom */
#browser.win.address-top .toolbar-mainbar:has(.window-buttongroup.on-mainbar),
#browser.linux.address-top .toolbar-mainbar:has(.window-buttongroup.on-mainbar) {
  min-height: calc(30px / var(--uiZoomLevel)) !important; /* Dynamic. Zoom-aware. Prevents clipping. */
}

/* Toolbar and window controls - fixed height specification */
.mainbar .toolbar-mainbar,
.disable-titlebar#browser.win .window-buttongroup {
  height: 30px !important; /* Compact. Standard for modern interfaces. */
}

/* All toolbar buttons - standardized minimum width for touch targets */
.toolbar-mainbar .toolbar-extensions > .button-toolbar > button, /* Extension buttons */
.toolbar-mainbar .page-zoom-controls > .button-toolbar > button, /* Zoom controls */
.toolbar-mainbar > .button-toolbar > button, /* Direct children */
.toolbar-mainbar .toolbar-extensions > .toolbar-group > .button-toolbar > button, /* Grouped extensions */
.toolbar-mainbar .page-zoom-controls > .toolbar-group > .button-toolbar > button, /* Grouped zoom */
.toolbar-mainbar > .toolbar-group > .button-toolbar > button { /* Grouped general buttons */
  min-width: 32px !important; /* Accessibility compliant. Adequate target size. */
}

/* Toolbar button interaction states - unified hover/active feedback */
.button-toolbar > button:hover,
.button-toolbar > button:active {
  background-color: rgb(0 0 0 / 30%) !important; /* Consistent with other hover states. */
}

/* ╔═══════════════════════════════════════════════════════════════╗
   ║ SECTION 8: PANEL AUTO-HIDE FUNCTIONALITY                      ║
   ╚═══════════════════════════════════════════════════════════════╝ */

/* Minimized left panel with icon view in overlay mode - complete removal */
div#panels-container.left.icons.overlay.minimized {
  display: none; /* Invisible. Reclaims screen space. Auto-hide behavior. */
}

/* Generic minimized overlay panel - positioned absolutely for slide-in effect */
div#panels-container.overlay.minimized {
  position: absolute; /* Floats over content. Does not affect layout flow. */
}

/* ================================================================
   END TRANSMISSION - MACHINE SPIRIT SATISFIED
   ================================================================ */
```