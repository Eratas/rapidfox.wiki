This page unifies all presets into a **tier-based system** for easy selection. Each tier scales **from very low-end to ultra-high-end systems**. All profiles are safe, tested, and respect the RapidFox prefs guide.

Each profile is **plug & play**: categorized into **Network, Cache, Memory, Processes, GPU/Rendering, Media, UI Smoothness, and Security/Privacy**.

---

## Tiers

* **Very Low** → Old systems, 2–4GB RAM
* **Low** → Budget systems, 4–6GB RAM
* **Medium** → Standard laptops/desktops, 8GB RAM
* **Medium-High** → Performance systems, 12–16GB RAM
* **High** → Workstations, 16GB+ RAM
* **Ultra (Extreme)** → Enthusiast desktops, 16–32GB+ RAM

---

## 1. 🪫 Very Low (2–4GB RAM)

Optimized for stability and minimal usage.

```javascript
// === Network ===
user_pref("network.http.max-connections", 400);
user_pref("network.http.max-persistent-connections-per-server", 3);
user_pref("network.dnsCacheEntries", 2000);

// === Cache ===
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk.capacity", 524288); // 512MB
user_pref("browser.cache.memory.capacity", 8192); // 8MB

// === Memory ===
user_pref("javascript.options.mem.high_water_mark", 32);
user_pref("image.mem.max_decoded_image_kb", 64000);

// === Processes ===
user_pref("dom.ipc.processCount", 1);

// === GPU/Rendering ===
user_pref("gfx.webrender.enabled", false);

// === Media ===
user_pref("media.memory_cache_max_size", 65536); // 64MB

// === UI Smoothness ===
user_pref("general.smoothScroll", true);
user_pref("apz.overscroll.enabled", false);

// === Security/Privacy ===
user_pref("privacy.trackingprotection.enabled", true);
```

---

## 2. 💾 Low (4–6GB RAM)

Lightweight, smooth without overload.

```javascript
// === Network ===
user_pref("network.http.max-connections", 600);
user_pref("network.http.max-persistent-connections-per-server", 4);
user_pref("network.dnsCacheEntries", 5000);

// === Cache ===
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk.capacity", 786432); // 768MB
user_pref("browser.cache.memory.capacity", 16384); // 16MB

// === Memory ===
user_pref("javascript.options.mem.high_water_mark", 64);
user_pref("image.mem.max_decoded_image_kb", 128000);

// === Processes ===
user_pref("dom.ipc.processCount", 2);

// === GPU/Rendering ===
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);

// === Media ===
user_pref("media.memory_cache_max_size", 131072); // 128MB

// === UI Smoothness ===
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.stopDecelerationWeighting", 1);

// === Security/Privacy ===
user_pref("privacy.trackingprotection.enabled", true);
```

---

## 3. 📊 Medium (8GB RAM)

Balanced, recommended for most users.

```javascript
// === Network ===
user_pref("network.http.max-connections", 1000);
user_pref("network.http.max-persistent-connections-per-server", 6);
user_pref("network.dnsCacheEntries", 10000);

// === Cache ===
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk.capacity", 1572864); // 1.5GB
user_pref("browser.cache.memory.capacity", 49152); // 48MB

// === Memory ===
user_pref("javascript.options.mem.high_water_mark", 128);
user_pref("image.mem.max_decoded_image_kb", 256000);

// === Processes ===
user_pref("dom.ipc.processCount", 4);

// === GPU/Rendering ===
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("gfx.webrender.precache-shaders", true);

// === Media ===
user_pref("media.memory_cache_max_size", 262144); // 256MB

// === UI Smoothness ===
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.currentVelocityWeighting", 0);

// === Security/Privacy ===
user_pref("privacy.trackingprotection.enabled", true);
```

---

## 4. ⚡ Medium-High (12–16GB RAM)

Performance-oriented with RAM prioritization.

```javascript
// === Network ===
user_pref("network.http.max-connections", 1400);
user_pref("network.http.max-persistent-connections-per-server", 8);
user_pref("network.dnsCacheEntries", 15000);

// === Cache ===
user_pref("browser.cache.disk.enable", false);
user_pref("browser.cache.memory.capacity", 98304); // 96MB RAM
user_pref("browser.cache.memory.max_entry_size", 32768);

// === Memory ===
user_pref("javascript.options.mem.high_water_mark", 192);
user_pref("image.mem.max_decoded_image_kb", 512000);

// === Processes ===
user_pref("dom.ipc.processCount", 8);

// === GPU/Rendering ===
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("layers.acceleration.force-enabled", true);

// === Media ===
user_pref("media.memory_cache_max_size", 524288); // 512MB

// === UI Smoothness ===
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.stopDecelerationWeighting", 1);

// === Security/Privacy ===
user_pref("privacy.trackingprotection.enabled", true);
```

---

## 5. 🖥️ High (16GB+ RAM)

Workstation tuning, heavy multitasking.

```javascript
// === Network ===
user_pref("network.http.max-connections", 1600);
user_pref("network.http.max-persistent-connections-per-server", 10);
user_pref("network.dnsCacheEntries", 20000);

// === Cache ===
user_pref("browser.cache.disk.enable", false);
user_pref("browser.cache.memory.capacity", 131072); // 128MB RAM
user_pref("browser.cache.memory.max_entry_size", 65536);

// === Memory ===
user_pref("javascript.options.mem.high_water_mark", 256);
user_pref("image.mem.max_decoded_image_kb", 1048576);

// === Processes ===
user_pref("dom.ipc.processCount", 12);
user_pref("dom.ipc.keepProcessesAlive.web", 6);

// === GPU/Rendering ===
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("gfx.webrender.precache-shaders", true);
user_pref("layers.acceleration.force-enabled", true);

// === Media ===
user_pref("media.memory_cache_max_size", 1048576); // 1GB

// === UI Smoothness ===
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.stopDecelerationWeighting", 1);

// === Security/Privacy ===
user_pref("privacy.trackingprotection.enabled", true);
```

---

## 6. 🚀 Ultra (Extreme, 16–32GB+ RAM)

Max safe optimizations for enthusiasts.

```javascript
// === Network ===
user_pref("network.http.max-connections", 1800);
user_pref("network.http.max-persistent-connections-per-server", 12);
user_pref("network.http.max-urgent-start-excessive-connections-per-host", 6);
user_pref("network.http.request.max-start-delay", 3);
user_pref("network.dnsCacheEntries", 25000);
user_pref("network.dnsCacheExpiration", 86400);

// === Cache (RAM-only) ===
user_pref("browser.cache.disk.enable", false);
user_pref("browser.cache.memory.capacity", 262144); // 256MB
user_pref("browser.cache.memory.max_entry_size", 65536);
user_pref("image.mem.max_decoded_image_kb", 1048576);
user_pref("media.memory_cache_max_size", 2097152); // 2GB
user_pref("media.memory_caches_combined_limit_kb", 6291456); // 6GB

// === Memory ===
user_pref("javascript.options.mem.high_water_mark", 256);

// === Processes ===
user_pref("dom.ipc.processCount", 16);
user_pref("dom.ipc.keepProcessesAlive.web", 8);

// === GPU & Rendering ===
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("gfx.webrender.precache-shaders", true);
user_pref("layers.acceleration.force-enabled", true);
user_pref("webgl.force-enabled", true);

// === Media ===
user_pref("media.memory_cache_max_size", 3145728); // 3GB

// === UI Smoothness ===
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.msdPhysics.enabled", false);
user_pref("general.smoothScroll.stopDecelerationWeighting", 1);
user_pref("apz.overscroll.enabled", false);

// === Security/Privacy ===
user_pref("privacy.trackingprotection.enabled", true);
user_pref("privacy.query_stripping.enabled", true);
user_pref("network.trr.mode", 2); // DoH enabled
```

---

## Installation

1. Go to `about:support → Open Profile Folder`
2. Create a file named **`user.js`**
3. Copy one profile (choose only one)
4. Restart Firefox/Zen
5. Verify in `about:config`

## [Maintenance](https://github.com/Eratas/rapidfox/wiki/Maintenance,-Diagnostics-&-Troubleshooting)

* Reset: delete/rename `user.js`
* Refresh: clear startup cache (`about:support`)
* DB check: run **Verify Integrity** (`about:support`)

---
