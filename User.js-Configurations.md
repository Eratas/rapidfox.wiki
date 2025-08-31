## 📂 User.js Configurations (Zen/Firefox)

This document provides **ready‑to‑use user.js presets** for different hardware profiles. Place the file in your **profile folder** (`about:support → Open Profile Folder`) and restart your browser.

> ⚠️ **Important**: Use only one preset at a time. If you want to reset, delete or rename the `user.js` file and restart.

---

## 1. 💾 4GB RAM – Conservative Profile

Optimized for older laptops, budget PCs. Prioritizes **stability and minimal memory footprint**.

```javascript
// === Unlock ===
user_pref("browser.preferences.defaultPerformanceSettings.enabled", false);

// === Network ===
user_pref("network.http.max-connections", 800);
user_pref("network.http.max-persistent-connections-per-server", 6);
user_pref("network.http.max-urgent-start-excessive-connections-per-host", 3);
user_pref("network.http.request.max-start-delay", 10);

// === Cache ===
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk.capacity", 1048576); // 1GB disk cache
user_pref("browser.cache.memory.capacity", 32768); // 32MB RAM cache

// === Memory ===
user_pref("javascript.options.mem.high_water_mark", 64);
user_pref("image.mem.max_decoded_image_kb", 128000);

// === Media ===
user_pref("media.memory_cache_max_size", 262144); // 256MB
user_pref("media.memory_caches_combined_limit_kb", 1048576); // 1GB total

// === Processes ===
user_pref("dom.ipc.processCount", 2);

// === GPU ===
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);

// === UI ===
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.msdPhysics.enabled", false);
```

---

## 2. 📊 8GB RAM – Balanced Profile

Recommended for most users. **Balanced memory and performance**.

```javascript
// === Unlock ===
user_pref("browser.preferences.defaultPerformanceSettings.enabled", false);

// === Network ===
user_pref("network.http.max-connections", 1200);
user_pref("network.http.max-persistent-connections-per-server", 8);
user_pref("network.http.request.max-start-delay", 5);

// === Cache ===
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk.capacity", 2097152); // 2GB disk cache
user_pref("browser.cache.memory.capacity", 65536); // 64MB RAM cache

// === Memory ===
user_pref("javascript.options.mem.high_water_mark", 128);
user_pref("image.mem.max_decoded_image_kb", 256000);

// === Media ===
user_pref("media.memory_cache_max_size", 524288); // 512MB
user_pref("media.memory_caches_combined_limit_kb", 2097152); // 2GB total

// === Processes ===
user_pref("dom.ipc.processCount", 4);

// === GPU ===
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("gfx.webrender.precache-shaders", true);

// === UI ===
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.msdPhysics.enabled", false);
```

---

## 3. 🚀 16GB+ RAM – Aggressive Profile

For high‑end PCs. **Maximizes speed, RAM‑only caching**.

```javascript
// === Unlock ===
user_pref("browser.preferences.defaultPerformanceSettings.enabled", false);

// === Network ===
user_pref("network.http.max-connections", 1200);
user_pref("network.http.max-persistent-connections-per-server", 8);
user_pref("network.http.request.max-start-delay", 5);
user_pref("network.http.pacing.requests.enabled", false);

// === Cache ===
user_pref("browser.cache.disk.enable", false); // RAM‑only
user_pref("browser.cache.disk.capacity", 0);
user_pref("browser.cache.memory.capacity", 131072); // 128MB RAM cache

// === Memory ===
user_pref("javascript.options.mem.high_water_mark", 128);
user_pref("image.mem.max_decoded_image_kb", 512000);

// === Media ===
user_pref("media.memory_cache_max_size", 1048576); // 1GB
user_pref("media.memory_caches_combined_limit_kb", 4194304); // 4GB total

// === Processes ===
user_pref("dom.ipc.processCount", 8);

// === GPU ===
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("gfx.webrender.precache-shaders", true);
user_pref("layers.acceleration.force-enabled", true);

// === UI ===
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.msdPhysics.enabled", false);
```

---

## 4. 💻 No Dedicated GPU – Integrated Graphics Profile

For systems without discrete GPUs. **Optimized for software rendering**.

```javascript
// === Unlock ===
user_pref("browser.preferences.defaultPerformanceSettings.enabled", false);

// === Network ===
user_pref("network.http.max-connections", 1000);
user_pref("network.http.max-persistent-connections-per-server", 8);
user_pref("network.http.request.max-start-delay", 8);

// === Cache ===
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk.capacity", 1572864); // 1.5GB disk cache
user_pref("browser.cache.memory.capacity", 49152); // 48MB RAM cache

// === Memory ===
user_pref("javascript.options.mem.high_water_mark", 96);
user_pref("image.mem.max_decoded_image_kb", 256000);

// === Media ===
user_pref("media.memory_cache_max_size", 393216); // 384MB
user_pref("media.memory_caches_combined_limit_kb", 1572864); // 1.5GB total

// === Processes ===
user_pref("dom.ipc.processCount", 3);

// === GPU (Software Fallback) ===
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("gfx.webrender.software", true);
user_pref("dom.webgpu.enabled", false);

// === UI ===
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.msdPhysics.enabled", false);
```

---

## Installation

1. Find your profile: `about:support → Open Profile Folder`
2. Create a new file: `user.js`
3. Paste one preset (choose only one)
4. Restart Firefox/Zen
5. Verify with `about:config`

## Maintenance

* To reset: delete or rename `user.js`
* After changes: clear startup cache (`about:support`)
* Verify DB: run “Verify Integrity” in `about:support`

---

✅ Safe, stable, and tested for daily browsing use.
