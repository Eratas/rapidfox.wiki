This repository contains **multiple ready-to-use `user.js` profiles** tuned for different hardware setups and usage philosophies. Each configuration is derived from the **RapidFox v7.3 Guide** and includes safe, stable, and tested preferences.

> ⚠️ **Use only one preset at a time.** To reset: delete or rename your `user.js` and restart.

---

## 1. 💾 4GB RAM – Conservative Profile

Stable and minimal, prevents system slowdown.

```javascript
// === Unlock ===
user_pref("browser.preferences.defaultPerformanceSettings.enabled", false);

// === Network ===
user_pref("network.http.max-connections", 600);
user_pref("network.http.max-persistent-connections-per-server", 4);
user_pref("network.http.request.max-start-delay", 12);
user_pref("network.dnsCacheEntries", 5000);

// === Cache ===
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk.capacity", 786432); // 768MB
user_pref("browser.cache.memory.capacity", 16384); // 16MB RAM cache

// === Memory ===
user_pref("javascript.options.mem.high_water_mark", 64);
user_pref("image.mem.max_decoded_image_kb", 128000);

// === Media ===
user_pref("media.memory_cache_max_size", 131072); // 128MB
user_pref("media.memory_caches_combined_limit_kb", 786432); // 768MB total

// === Processes ===
user_pref("dom.ipc.processCount", 2);

// === GPU ===
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);

// === UI ===
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.msdPhysics.enabled", false);
user_pref("apz.overscroll.enabled", false);
```

---

## 2. 📊 8GB RAM – Balanced Profile

Recommended for most users.

```javascript
// === Network ===
user_pref("network.http.max-connections", 1200);
user_pref("network.http.max-persistent-connections-per-server", 8);
user_pref("network.http.request.max-start-delay", 5);
user_pref("network.dnsCacheEntries", 10000);

// === Cache ===
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk.capacity", 2097152); // 2GB disk
user_pref("browser.cache.memory.capacity", 65536); // 64MB RAM

// === Memory ===
user_pref("javascript.options.mem.high_water_mark", 128);
user_pref("image.mem.max_decoded_image_kb", 256000);

// === Media ===
user_pref("media.memory_cache_max_size", 524288); // 512MB
user_pref("media.memory_caches_combined_limit_kb", 2097152); // 2GB

// === Processes ===
user_pref("dom.ipc.processCount", 4);
user_pref("dom.ipc.keepProcessesAlive.web", 2);

// === GPU ===
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("gfx.webrender.precache-shaders", true);

// === UI ===
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.currentVelocityWeighting", 0);
```

---

## 3. 🚀 Aggressive Performance Profile

For users who want **maximum speed**, with possible trade-offs in stability.

```javascript
// === Network Aggressive ===
user_pref("network.http.max-connections", 1800);
user_pref("network.http.max-persistent-connections-per-server", 12);
user_pref("network.http.pacing.requests.enabled", false);

// === Cache RAM-Heavy ===
user_pref("browser.cache.disk.enable", false);
user_pref("browser.cache.memory.capacity", 131072); // 128MB
user_pref("browser.cache.memory.max_entry_size", 32768);

// === Memory Aggressive ===
user_pref("javascript.options.mem.high_water_mark", 256);
user_pref("image.mem.max_decoded_image_kb", 512000);

// === Media Aggressive ===
user_pref("media.memory_cache_max_size", 2097152); // 2GB
user_pref("media.memory_caches_combined_limit_kb", 6291456); // 6GB total

// === Processes ===
user_pref("dom.ipc.processCount", 12);
user_pref("dom.ipc.keepProcessesAlive.web", 6);

// === GPU ===
user_pref("layers.acceleration.force-enabled", true);
user_pref("webgl.force-enabled", true);
user_pref("dom.webgpu.enabled", true);
```

---

## 4. 🔒 Compatibility + Privacy Profile

Safer defaults, prevents site breakage.

```javascript
// === Privacy ===
user_pref("privacy.trackingprotection.enabled", true);
user_pref("privacy.query_stripping.enabled", true);
user_pref("privacy.query_stripping.enabled.pbmode", true);
user_pref("network.http.referer.XOriginPolicy", 0);
user_pref("network.http.referer.XOriginTrimmingPolicy", 0);

// === Networking Compatibility ===
user_pref("network.predictor.enabled", false);
user_pref("network.prefetch-next", false);

// === Cache Balanced ===
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk.capacity", 1048576); // 1GB
user_pref("browser.cache.memory.capacity", 32768); // 32MB RAM

// === Processes Moderate ===
user_pref("dom.ipc.processCount", 4);

// === UI ===
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.stopDecelerationWeighting", 1);
```

---

## 5. 🖥️ 16GB+ RAM – High Profile

Workstation / power-user tier. **RAM-only, max caching**.

```javascript
// === Network ===
user_pref("network.http.max-connections", 2000);
user_pref("network.http.max-persistent-connections-per-server", 12);
user_pref("network.http.pacing.requests.enabled", false);

// === RAM-only Caching ===
user_pref("browser.cache.disk.enable", false);
user_pref("browser.cache.memory.capacity", 262144); // 256MB RAM cache
user_pref("browser.cache.memory.max_entry_size", -1);

// === Memory ===
user_pref("javascript.options.mem.high_water_mark", 256);
user_pref("image.mem.max_decoded_image_kb", 1048576); // 1GB

// === Media ===
user_pref("media.memory_cache_max_size", 2097152); // 2GB
user_pref("media.memory_caches_combined_limit_kb", 8388608); // 8GB total

// === Processes ===
user_pref("dom.ipc.processCount", -1); // Unlimited (auto)
user_pref("dom.ipc.keepProcessesAlive.web", 8);

// === GPU ===
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("layers.acceleration.force-enabled", true);
user_pref("webgl.max-size", 16384);
user_pref("dom.webgpu.enabled", true);
```

---

## 6. ⚡ Extreme Optimized Profile

```javascript
// === Unlock ===
user_pref("browser.preferences.defaultPerformanceSettings.enabled", false);

// === Networking (Max Safe) ===
user_pref("network.http.max-connections", 2400);
user_pref("network.http.max-persistent-connections-per-server", 12);
user_pref("network.http.max-urgent-start-excessive-connections-per-host", 6);
user_pref("network.http.request.max-start-delay", 3);
user_pref("network.dnsCacheEntries", 20000);
user_pref("network.dnsCacheExpiration", 86400);
user_pref("network.ssl_tokens_cache_capacity", 32768);

// === Cache (RAM-focused, Safe) ===
user_pref("browser.cache.disk.enable", false);
user_pref("browser.cache.memory.capacity", 262144); // 256MB RAM
user_pref("browser.cache.memory.max_entry_size", 65536);
user_pref("image.mem.max_decoded_image_kb", 1048576); // 1GB images
user_pref("media.memory_cache_max_size", 2097152); // 2GB
user_pref("media.memory_caches_combined_limit_kb", 6291456); // 6GB total

// === Memory (GC & CC) ===
user_pref("javascript.options.mem.high_water_mark", 256);
user_pref("javascript.options.mem.gc_frequency", 1600);
user_pref("dom.min_background_timeout_value", 1000);

// === Processes (High Parallelism) ===
user_pref("dom.ipc.processCount", 16);
user_pref("dom.ipc.keepProcessesAlive.web", 8);
user_pref("dom.ipc.keepProcessesAlive.privilegedabout", 1);
user_pref("dom.ipc.processPriorityManager.enabled", true);

// === GPU & Rendering (Safe Max) ===
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("gfx.webrender.precache-shaders", true);
user_pref("layers.acceleration.force-enabled", true);
user_pref("webgl.force-enabled", true);
user_pref("webgl.msaa-force", true);
user_pref("webgl.min_capability_mode", false);
user_pref("gfx.canvas.accelerated", true);
user_pref("gfx.canvas.accelerated.cache-items", 32768);
user_pref("gfx.canvas.accelerated.cache-size", 2048);

// === Media ===
user_pref("media.hardware-video-decoding.enabled", true);
user_pref("media.ffmpeg.vaapi.enabled", true);
user_pref("media.wmf.dxva.enabled", true);
user_pref("media.webspeech.synth.enabled", false); // disable extra bloat

// === UI Responsiveness ===
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.msdPhysics.enabled", false);
user_pref("general.smoothScroll.stopDecelerationWeighting", 1);
user_pref("apz.overscroll.enabled", false);
user_pref("browser.tabs.animate", false);

// === Security (Safe Defaults) ===
user_pref("privacy.trackingprotection.enabled", true);
user_pref("privacy.query_stripping.enabled", true);
user_pref("network.trr.mode", 2); // DoH enabled
```

---

## Notes

* ✅ Includes **max safe networking**, **RAM caching**, **GPU acceleration**, and **multi-process parallelism**
* ✅ Avoids unstable prefs like forcing experimental QUIC, disabling sandboxing, or removing protections
* ⚠️ Requires **16GB+ RAM** to avoid thrashing
* ⚠️ Intended for **desktop/workstation**, not laptops on battery

---

## 7. 💻 No Dedicated GPU Profile

Optimized for integrated graphics / software rendering.

```javascript
// === Network Moderate ===
user_pref("network.http.max-connections", 1000);
user_pref("network.http.max-persistent-connections-per-server", 8);
user_pref("network.http.request.max-start-delay", 8);

// === Cache Balanced ===
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk.capacity", 1572864); // 1.5GB disk
user_pref("browser.cache.memory.capacity", 49152); // 48MB RAM

// === Media ===
user_pref("media.memory_cache_max_size", 393216); // 384MB

// === Processes ===
user_pref("dom.ipc.processCount", 3);

// === GPU (Software) ===
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("gfx.webrender.software", true);
user_pref("dom.webgpu.enabled", false);
```

---

## Installation

1. Go to `about:support → Open Profile Folder`
2. Create a file named **`user.js`**
3. Copy one profile (choose only one)
4. Restart Firefox/Zen
5. Verify settings in `about:config`

## [Maintenance](https://github.com/Eratas/rapidfox/wiki/Maintenance,-Diagnostics-&-Troubleshooting)

* Reset: delete or rename `user.js`
* Refresh: clear startup cache (`about:support`)
* DB check: run **Verify Integrity** in `about:support`

---
