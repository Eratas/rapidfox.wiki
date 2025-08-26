# Speedfox v7.2 – Incremental Update

This section lists **only the new additions and changes** since v7.1.

---

## 🔹 New Section: AI Features & Assistant Controls

### Disable Integrated AI

```
browser.ml.chat.enabled = false
browser.search.suggest.enabled = false
browser.urlbar.suggest.searches = false
browser.findBar.suggest.enabled = false
```

### Disable Telemetry (extended)

```
toolkit.telemetry.enabled = false
toolkit.telemetry.unified = false
datareporting.healthreport.uploadEnabled = false
browser.newtabpage.activity-stream.feeds.telemetry = false
browser.ping-centre.telemetry = false
```

### Enable AI (Optional)

```
browser.ml.chat.enabled = true
browser.ml.chat.provider = <id>
browser.ml.chat.prompt.prefix = <custom>
```

---

## 🔹 Updated / Deprecated

* `browser.firefox-view.search.enabled` → **Removed in Firefox 142** (safe to delete).

---

## 🔹 New Platform-Specific Prefs

### 🪟 Windows

```
widget.windows.mica = false
widget.windows.mica.toplevel-backdrop = 3
```

### 🐧 Linux

```
widget.wayland.opaque-region.enabled = true
widget.wayland.fractional-scale.enabled = true
```

### 🍎 macOS

```
zen.haptic-feedback.enabled = true
widget.macos.titlebar-blend = true
```

---

## 🔹 Notes

* Added new section dedicated to **AI features and assistant controls**.
* Deprecated prefs flagged for removal.
* Platform-specific refinements expanded.

---

## 📜 Changelog (v7.1 → v7.2)

### Added

* **AI Features & Assistant Controls** section with prefs to disable or enable AI chat and suggestions.
* Extended **Telemetry disabling** prefs.
* **Platform-specific prefs**:

  * Windows: `widget.windows.mica`, `widget.windows.mica.toplevel-backdrop`
  * Linux: `widget.wayland.opaque-region.enabled`, `widget.wayland.fractional-scale.enabled`
  * macOS: `zen.haptic-feedback.enabled`, `widget.macos.titlebar-blend`
