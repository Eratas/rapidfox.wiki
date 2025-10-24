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

`/* ================================================================`
   `VIVALDI SLOPPY UI CUSTOMIZATION - TRANSPARENCY & STYLING`
   `================================================================ */`

`/* === CORE CONTAINERS === */`
`#main {`
  `backdrop-filter: blur(30px) !important;`
`}`

`.mainbar {`
  `background-color: rgb(0 0 0 / 20%) !important;`
`}`

`#panels-container,`
`#browser .tabbar-wrapper,`
`#browser.tabs-top #header {`
  `background-color: rgb(0 0 0 / 20%) !important;`
`}`

`/* === QUICK COMMAND MENU === */`
`#modal-bg {`
  `background-color: var(--colorBgAlpha) !important;`
  `backdrop-filter: blur(8px) !important;`
`}`

`#modal-bg *:not([data-selected]) {`
  `background-color: transparent !important;`
`}`

`/* === BOOKMARK BAR === */`
`.bookmark-bar .observer {`
  `padding: 0 !important;`
`}`

`.bookmark-bar button {`
  `gap: 3px !important;`
  `padding: 0 3px 0 0 !important;`
`}`

`.address-top .mainbar {`
  `border-bottom-width: 0 !important;`
`}`

`.color-behind-tabs-on .bookmark-bar {`
  `background-color: rgb(0 0 0 / 10%) !important;`
  `border-color: rgb(0 0 0 / 10%) !important;`
`}`

`.color-behind-tabs-on .bookmark-bar button {`
  `background-color: transparent !important;`
`}`

`.color-behind-tabs-on .bookmark-bar button:focus-visible,`
`.color-behind-tabs-on .bookmark-bar button:hover {`
  `background-color: rgb(0 0 0 / 30%) !important;`
  `border-radius: 6px !important;`
`}`

`.bookmark-bar-top .bookmark-bar {`
  `height: 23px !important;`
`}`

`/* === INPUT FIELDS === */`
`.SearchField,`
`.MailSearchField-Inner,`
`.UrlBar-AddressField {`
  `border: 1px solid rgb(0 0 0 / 1%) !important;`
  `background-color: rgb(0 0 0 / 20%) !important;`
`}`

`/* === TABS === */`
`#browser.color-behind-tabs-on .tab.active.active {`
  `background-color: rgb(0 0 0 / 28%) !important;`
  `color: #ffffff !important;`
`}`

`.ui-transparent-tabs .tab {`
  `background-color: transparent !important;`
`}`

`.transparent-tabbar#browser .tabbar-wrapper,`
`.transparent-tabbar#browser.tabs-top #header {`
  `--colorImageBgAlpha: rgb(0 0 0 / 20%) !important;`
  `--colorImageBgAlphaHeavy: rgb(0 0 0 / 20%) !important;`
`}`

`#browser:not(.tabs-top) .vivaldi:hover,`
`#browser:not(.tabs-top) .vivaldi:focus-visible {`
  `background-color: rgb(0 0 0 / 30%) !important;`
`}`

`/* Discarded tabs (normal + pinned) */`
`.tab.isdiscarded,`
`.tab[class*="discard"],`
`.tab.pinned.isdiscarded,`
`.tab.pinned[class*="discard"] {`
  `filter: grayscale(100%) brightness(95%) !important;`
  `opacity: 0.9 !important;`
`}`

`/* Hover effect for discarded tabs (normal + pinned) */`
`.tab.isdiscarded:hover,`
`.tab[class*="discard"]:hover,`
`.tab.pinned.isdiscarded:hover,`
`.tab.pinned[class*="discard"]:hover {`
  `filter: grayscale(90%) brightness(100%) !important;`
  `opacity: 1 !important;`
`}`

`/* Indicators always stay full color */`
`.tab.isdiscarded .media-indicator,`
`.tab.isdiscarded .badge,`
`.tab.isdiscarded .close,`
`.tab[class*="discard"] .media-indicator,`
`.tab[class*="discard"] .badge,`
`.tab[class*="discard"] .close,`
`.tab.pinned.isdiscarded .media-indicator,`
`.tab.pinned.isdiscarded .badge,`
`.tab.pinned.isdiscarded .close,`
`.tab.pinned[class*="discard"] .media-indicator,`
`.tab.pinned[class*="discard"] .badge,`
`.tab.pinned[class*="discard"] .close {`
  `filter: none !important;`
  `opacity: 1 !important;`
`}`

`/* === TOOLBAR & BUTTONS === */`
`#browser.win.address-top .toolbar-mainbar:has(.window-buttongroup.on-mainbar),`
`#browser.linux.address-top .toolbar-mainbar:has(.window-buttongroup.on-mainbar) {`
  `min-height: calc(30px / var(--uiZoomLevel)) !important;`
`}`

`.mainbar .toolbar-mainbar,`
`.disable-titlebar#browser.win .window-buttongroup {`
  `height: 30px !important;`
`}`

`.toolbar-mainbar .toolbar-extensions > .button-toolbar > button,`
`.toolbar-mainbar .page-zoom-controls > .button-toolbar > button,`
`.toolbar-mainbar > .button-toolbar > button,`
`.toolbar-mainbar .toolbar-extensions > .toolbar-group > .button-toolbar > button,`
`.toolbar-mainbar .page-zoom-controls > .toolbar-group > .button-toolbar > button,`
`.toolbar-mainbar > .toolbar-group > .button-toolbar > button {`
  `min-width: 32px !important;`
`}`

`.button-toolbar > button:hover,`
`.button-toolbar > button:active {`
  `background-color: rgb(0 0 0 / 30%) !important;`
`}`

`/* Panel auto hide */`
`div#panels-container.left.icons.overlay.minimized {`
    `display: none;`
`}`

`div#panels-container.overlay.minimized {`
    `position: absolute;`
`}`