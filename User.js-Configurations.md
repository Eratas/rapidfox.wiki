This page unifies all presets into a **tier-based system** for easy selection. Each tier scales **from very low-end to ultra-high-end systems**. All profiles are safe, tested, and respect the RapidFox prefs guide.

Each profile is **plug & play**: categorized into **Network, Cache, Memory, Processes, GPU/Rendering, Media, UI Smoothness, and Security/Privacy**.

---

```
## Low-End Preset (4GB RAM, All OS)
Conservative settings for minimal RAM usage, balanced across PC/Windows, Linux, macOS. Prioritizes stability over max speed.

```
// 2. Profile Preparation
user_pref("browser.preferences.defaultPerformanceSettings.enabled", false);

// 3. Network Performance
user_pref("network.http.max-connections", 1200);
user_pref("network.http.max-persistent-connections-per-server", 8);
user_pref("network.http.max-urgent-start-excessive-connections-per-host", 5);
user_pref("network.http.request.max-start-delay", 5);
user_pref("network.http.pacing.requests.enabled", false);
user_pref("network.http.pacing.requests.burst", 32);
user_pref("network.http.pacing.requests.min-parallelism", 10);
user_pref("network.dnsCacheExpiration", 600);
user_pref("network.dnsCacheExpirationGracePeriod", 120);
user_pref("network.dnsCacheEntries", 10000);
user_pref("network.ssl_tokens_cache_capacity", 32768);
user_pref("network.http.speculative-parallel-limit", 0);
user_pref("network.dns.disablePrefetch", true);
user_pref("network.dns.disablePrefetchFromHTTPS", true);
user_pref("network.prefetch-next", false);
user_pref("network.predictor.enabled", false);
user_pref("network.predictor.enable-prefetch", false);
user_pref("browser.urlbar.speculativeConnect.enabled", false);
user_pref("browser.places.speculativeConnect.enabled", false);

// 4. Memory & Caching
user_pref("javascript.options.mem.high_water_mark", 128);
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk.capacity", 1048576);
user_pref("browser.cache.memory.capacity", 32768);
user_pref("browser.cache.disk.smart_size.enabled", false);
user_pref("browser.cache.memory.max_entry_size", 32768);
user_pref("browser.cache.disk.metadata_memory_limit", 16384);
user_pref("browser.cache.max_shutdown_io_lag", 100);
user_pref("image.mem.max_decoded_image_kb", 512000);
user_pref("image.cache.size", 10485760);
user_pref("image.mem.decode_bytes_at_a_time", 65536);
user_pref("image.mem.shared.unmap.min_expiration_ms", 90000);
user_pref("media.memory_cache_max_size", 262144);
user_pref("media.memory_caches_combined_limit_kb", 1048576);
user_pref("media.cache_readahead_limit", 600);
user_pref("media.cache_resume_threshold", 300);
user_pref("dom.storage.default_quota", 20480);
user_pref("dom.storage.shadow_writes", true);
user_pref("browser.sessionstore.interval", 60000);
user_pref("browser.sessionhistory.max_total_viewers", 10);
user_pref("browser.sessionstore.max_tabs_undo", 10);
user_pref("browser.sessionstore.max_entries", 10);
user_pref("browser.tabs.min_inactive_duration_before_unload", 600000);

// 5. JavaScript & Content
user_pref("content.maxtextrun", 8191);
user_pref("content.interrupt.parsing", true);
user_pref("content.notify.ontimer", true);
user_pref("content.notify.interval", 200000);
user_pref("content.max.tokenizing.time", 500000);
user_pref("content.switch.threshold", 700000);
user_pref("layout.frame_rate", -1);
user_pref("nglayout.initialpaint.delay", 5);
user_pref("gfx.content.skia-font-cache-size", 32);

// 6. GPU & Rendering
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("gfx.webrender.compositor", true);
user_pref("gfx.webrender.precache-shaders", true);
user_pref("gfx.webrender.software", false);
user_pref("layers.acceleration.force-enabled", true);
user_pref("gfx.canvas.accelerated.cache-items", 32768);
user_pref("gfx.canvas.accelerated.cache-size", 4096);
user_pref("gfx.canvas.max-size", 16384);
user_pref("webgl.max-size", 16384);
user_pref("dom.webgpu.enabled", true);
user_pref("webgl.force-enabled", true);

// 7. UI Responsiveness
user_pref("ui.submenuDelay", 0);
user_pref("browser.uidensity", 0);
user_pref("dom.element.animate.enabled", true);
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.msdPhysics.enabled", false);
user_pref("general.smoothScroll.currentVelocityWeighting", 0);
user_pref("apz.overscroll.enabled", false);
user_pref("general.smoothScroll.stopDecelerationWeighting", 1);
user_pref("general.smoothScroll.mouseWheel.durationMaxMS", 150);
user_pref("general.smoothScroll.mouseWheel.durationMinMS", 50);
user_pref("mousewheel.min_line_scroll_amount", 18);
user_pref("mousewheel.scroll_series_timeout", 10);

// 8. Processes & Tabs
user_pref("dom.ipc.processCount", 2);
user_pref("dom.ipc.keepProcessesAlive.web", 1);
user_pref("dom.ipc.processPriorityManager.backgroundUsesEcoQoS", false);
user_pref("accessibility.force_disabled", 1);

// 9. Media & Codecs
user_pref("dom.media.webcodecs.h265.enabled", true);
user_pref("media.wmf.hevc.enabled", true);
user_pref("media.videocontrols.picture-in-picture.enable-when-switching-tabs.enabled", true);
user_pref("media.ffmpeg.vaapi.enabled", true);
user_pref("media.hardware-video-decoding.force-enabled", true);

// 10. Security & Privacy
user_pref("privacy.trackingprotection.enabled", true);
user_pref("privacy.query_stripping.enabled", true);
user_pref("privacy.query_stripping.enabled.pbmode", true);
user_pref("network.http.referer.XOriginPolicy", 0);
user_pref("network.http.referer.XOriginTrimmingPolicy", 0);
user_pref("privacy.partition.network_state", false);
user_pref("browser.safebrowsing.downloads.remote.enabled", false);

// 11. Platform-Specific
user_pref("config.trim_on_minimize", true);
user_pref("timer.auto_increase_timer_resolution", true);
user_pref("widget.windows.mica", false);
user_pref("widget.windows.mica.toplevel-backdrop", 3);
user_pref("widget.wayland.opaque-region.enabled", true);
user_pref("widget.wayland.fractional-scale.enabled", true);
user_pref("zen.haptic-feedback.enabled", true);
user_pref("widget.macos.titlebar-blend", true);

// 12. Zen-Exclusive Features
user_pref("zen.theme.accent-color", "#ffffff90");
user_pref("zen.theme.border-radius", 8);
user_pref("zen.theme.content-element-separation", 8);
user_pref("zen.theme.gradient", false);
user_pref("zen.theme.gradient.show-custom-colors", true);
user_pref("zen.theme.acrylic-elements", true);
user_pref("zen.urlbar.replace-newtab", true);
user_pref("zen.workspaces.open-new-tab-if-last-unpinned-tab-is-closed", true);
user_pref("reader.parse-on-load.enabled", false);

// 13. AI Tools & Automation
user_pref("browser.ml.chat.enabled", false);
user_pref("browser.search.suggest.enabled", false);
user_pref("browser.urlbar.suggest.searches", false);
user_pref("browser.findbar.suggest.enabled", false);
```

## Medium Preset (8GB RAM, All OS)
Balanced settings for everyday use on PC/Windows, Linux, macOS. Good mix of speed and efficiency.

```
// 2. Profile Preparation
user_pref("browser.preferences.defaultPerformanceSettings.enabled", false);

// 3. Network Performance
user_pref("network.http.max-connections", 1200);
user_pref("network.http.max-persistent-connections-per-server", 8);
user_pref("network.http.max-urgent-start-excessive-connections-per-host", 5);
user_pref("network.http.request.max-start-delay", 5);
user_pref("network.http.pacing.requests.enabled", false);
user_pref("network.http.pacing.requests.burst", 32);
user_pref("network.http.pacing.requests.min-parallelism", 10);
user_pref("network.dnsCacheExpiration", 600);
user_pref("network.dnsCacheExpirationGracePeriod", 120);
user_pref("network.dnsCacheEntries", 10000);
user_pref("network.ssl_tokens_cache_capacity", 32768);
user_pref("network.http.speculative-parallel-limit", 0);
user_pref("network.dns.disablePrefetch", true);
user_pref("network.dns.disablePrefetchFromHTTPS", true);
user_pref("network.prefetch-next", false);
user_pref("network.predictor.enabled", false);
user_pref("network.predictor.enable-prefetch", false);
user_pref("browser.urlbar.speculativeConnect.enabled", false);
user_pref("browser.places.speculativeConnect.enabled", false);

// 4. Memory & Caching
user_pref("javascript.options.mem.high_water_mark", 128);
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk.capacity", 2097152);
user_pref("browser.cache.memory.capacity", 65536);
user_pref("browser.cache.disk.smart_size.enabled", false);
user_pref("browser.cache.memory.max_entry_size", 32768);
user_pref("browser.cache.disk.metadata_memory_limit", 16384);
user_pref("browser.cache.max_shutdown_io_lag", 100);
user_pref("image.mem.max_decoded_image_kb", 512000);
user_pref("image.cache.size", 10485760);
user_pref("image.mem.decode_bytes_at_a_time", 65536);
user_pref("image.mem.shared.unmap.min_expiration_ms", 90000);
user_pref("media.memory_cache_max_size", 524288);
user_pref("media.memory_caches_combined_limit_kb", 2097152);
user_pref("media.cache_readahead_limit", 600);
user_pref("media.cache_resume_threshold", 300);
user_pref("dom.storage.default_quota", 20480);
user_pref("dom.storage.shadow_writes", true);
user_pref("browser.sessionstore.interval", 60000);
user_pref("browser.sessionhistory.max_total_viewers", 10);
user_pref("browser.sessionstore.max_tabs_undo", 10);
user_pref("browser.sessionstore.max_entries", 10);
user_pref("browser.tabs.min_inactive_duration_before_unload", 600000);

// 5. JavaScript & Content
user_pref("content.maxtextrun", 8191);
user_pref("content.interrupt.parsing", true);
user_pref("content.notify.ontimer", true);
user_pref("content.notify.interval", 100000);
user_pref("content.max.tokenizing.time", 1000000);
user_pref("content.switch.threshold", 500000);
user_pref("layout.frame_rate", -1);
user_pref("nglayout.initialpaint.delay", 5);
user_pref("gfx.content.skia-font-cache-size", 32);

// 6. GPU & Rendering
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("gfx.webrender.compositor", true);
user_pref("gfx.webrender.precache-shaders", true);
user_pref("gfx.webrender.software", false);
user_pref("layers.acceleration.force-enabled", true);
user_pref("gfx.canvas.accelerated.cache-items", 32768);
user_pref("gfx.canvas.accelerated.cache-size", 4096);
user_pref("gfx.canvas.max-size", 16384);
user_pref("webgl.max-size", 16384);
user_pref("dom.webgpu.enabled", true);
user_pref("webgl.force-enabled", true);

// 7. UI Responsiveness
user_pref("ui.submenuDelay", 0);
user_pref("browser.uidensity", 0);
user_pref("dom.element.animate.enabled", true);
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.msdPhysics.enabled", false);
user_pref("general.smoothScroll.currentVelocityWeighting", 0);
user_pref("apz.overscroll.enabled", false);
user_pref("general.smoothScroll.stopDecelerationWeighting", 1);
user_pref("general.smoothScroll.mouseWheel.durationMaxMS", 150);
user_pref("general.smoothScroll.mouseWheel.durationMinMS", 50);
user_pref("mousewheel.min_line_scroll_amount", 18);
user_pref("mousewheel.scroll_series_timeout", 10);

// 8. Processes & Tabs
user_pref("dom.ipc.processCount", 4);
user_pref("dom.ipc.keepProcessesAlive.web", 2);
user_pref("dom.ipc.processPriorityManager.backgroundUsesEcoQoS", false);
user_pref("accessibility.force_disabled", 1);

// 9. Media & Codecs
user_pref("dom.media.webcodecs.h265.enabled", true);
user_pref("media.wmf.hevc.enabled", true);
user_pref("media.videocontrols.picture-in-picture.enable-when-switching-tabs.enabled", true);
user_pref("media.ffmpeg.vaapi.enabled", true);
user_pref("media.hardware-video-decoding.force-enabled", true);

// 10. Security & Privacy
user_pref("privacy.trackingprotection.enabled", true);
user_pref("privacy.query_stripping.enabled", true);
user_pref("privacy.query_stripping.enabled.pbmode", true);
user_pref("network.http.referer.XOriginPolicy", 0);
user_pref("network.http.referer.XOriginTrimmingPolicy", 0);
user_pref("privacy.partition.network_state", false);
user_pref("browser.safebrowsing.downloads.remote.enabled", false);

// 11. Platform-Specific
user_pref("config.trim_on_minimize", true);
user_pref("timer.auto_increase_timer_resolution", true);
user_pref("widget.windows.mica", false);
user_pref("widget.windows.mica.toplevel-backdrop", 3);
user_pref("widget.wayland.opaque-region.enabled", true);
user_pref("widget.wayland.fractional-scale.enabled", true);
user_pref("zen.haptic-feedback.enabled", true);
user_pref("widget.macos.titlebar-blend", true);

// 12. Zen-Exclusive Features
user_pref("zen.theme.accent-color", "#ffffff90");
user_pref("zen.theme.border-radius", 8);
user_pref("zen.theme.content-element-separation", 8);
user_pref("zen.theme.gradient", false);
user_pref("zen.theme.gradient.show-custom-colors", true);
user_pref("zen.theme.acrylic-elements", true);
user_pref("zen.urlbar.replace-newtab", true);
user_pref("zen.workspaces.open-new-tab-if-last-unpinned-tab-is-closed", true);
user_pref("reader.parse-on-load.enabled", false);

// 13. AI Tools & Automation
user_pref("browser.ml.chat.enabled", false);
user_pref("browser.search.suggest.enabled", false);
user_pref("browser.urlbar.suggest.searches", false);
user_pref("browser.findbar.suggest.enabled", false);
```

## Ultra Preset (16GB+ RAM, All OS)
Aggressive settings for high-end hardware on PC/Windows, Linux, macOS. Maximizes speed with heavy RAM caching.

```
// 2. Profile Preparation
user_pref("browser.preferences.defaultPerformanceSettings.enabled", false);

// 3. Network Performance
user_pref("network.http.max-connections", 1200);
user_pref("network.http.max-persistent-connections-per-server", 8);
user_pref("network.http.max-urgent-start-excessive-connections-per-host", 5);
user_pref("network.http.request.max-start-delay", 5);
user_pref("network.http.pacing.requests.enabled", false);
user_pref("network.http.pacing.requests.burst", 32);
user_pref("network.http.pacing.requests.min-parallelism", 10);
user_pref("network.dnsCacheExpiration", 600);
user_pref("network.dnsCacheExpirationGracePeriod", 120);
user_pref("network.dnsCacheEntries", 10000);
user_pref("network.ssl_tokens_cache_capacity", 32768);
user_pref("network.http.speculative-parallel-limit", 0);
user_pref("network.dns.disablePrefetch", true);
user_pref("network.dns.disablePrefetchFromHTTPS", true);
user_pref("network.prefetch-next", false);
user_pref("network.predictor.enabled", false);
user_pref("network.predictor.enable-prefetch", false);
user_pref("browser.urlbar.speculativeConnect.enabled", false);
user_pref("browser.places.speculativeConnect.enabled", false);

// 4. Memory & Caching
user_pref("javascript.options.mem.high_water_mark", 128);
user_pref("browser.cache.disk.enable", false);
user_pref("browser.cache.disk.capacity", 0);
user_pref("browser.cache.memory.capacity", 131072);
user_pref("browser.cache.disk.smart_size.enabled", false);
user_pref("browser.cache.memory.max_entry_size", 32768);
user_pref("browser.cache.disk.metadata_memory_limit", 16384);
user_pref("browser.cache.max_shutdown_io_lag", 100);
user_pref("image.mem.max_decoded_image_kb", 512000);
user_pref("image.cache.size", 10485760);
user_pref("image.mem.decode_bytes_at_a_time", 65536);
user_pref("image.mem.shared.unmap.min_expiration_ms", 90000);
user_pref("media.memory_cache_max_size", 1048576);
user_pref("media.memory_caches_combined_limit_kb", 4194304);
user_pref("media.cache_readahead_limit", 600);
user_pref("media.cache_resume_threshold", 300);
user_pref("dom.storage.default_quota", 20480);
user_pref("dom.storage.shadow_writes", true);
user_pref("browser.sessionstore.interval", 60000);
user_pref("browser.sessionhistory.max_total_viewers", 10);
user_pref("browser.sessionstore.max_tabs_undo", 10);
user_pref("browser.sessionstore.max_entries", 10);
user_pref("browser.tabs.min_inactive_duration_before_unload", 600000);

// 5. JavaScript & Content
user_pref("content.maxtextrun", 8191);
user_pref("content.interrupt.parsing", true);
user_pref("content.notify.ontimer", true);
user_pref("content.notify.interval", 50000);
user_pref("content.max.tokenizing.time", 2000000);
user_pref("content.switch.threshold", 300000);
user_pref("layout.frame_rate", -1);
user_pref("nglayout.initialpaint.delay", 5);
user_pref("gfx.content.skia-font-cache-size", 32);

// 6. GPU & Rendering
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("gfx.webrender.compositor", true);
user_pref("gfx.webrender.precache-shaders", true);
user_pref("gfx.webrender.software", false);
user_pref("layers.acceleration.force-enabled", true);
user_pref("gfx.canvas.accelerated.cache-items", 32768);
user_pref("gfx.canvas.accelerated.cache-size", 4096);
user_pref("gfx.canvas.max-size", 16384);
user_pref("webgl.max-size", 16384);
user_pref("dom.webgpu.enabled", true);
user_pref("webgl.force-enabled", true);

// 7. UI Responsiveness
user_pref("ui.submenuDelay", 0);
user_pref("browser.uidensity", 0);
user_pref("dom.element.animate.enabled", true);
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.msdPhysics.enabled", false);
user_pref("general.smoothScroll.currentVelocityWeighting", 0);
user_pref("apz.overscroll.enabled", false);
user_pref("general.smoothScroll.stopDecelerationWeighting", 1);
user_pref("general.smoothScroll.mouseWheel.durationMaxMS", 150);
user_pref("general.smoothScroll.mouseWheel.durationMinMS", 50);
user_pref("mousewheel.min_line_scroll_amount", 18);
user_pref("mousewheel.scroll_series_timeout", 10);

// 8. Processes & Tabs
user_pref("dom.ipc.processCount", 8);
user_pref("dom.ipc.keepProcessesAlive.web", 4);
user_pref("dom.ipc.processPriorityManager.backgroundUsesEcoQoS", false);
user_pref("accessibility.force_disabled", 1);

// 9. Media & Codecs
user_pref("dom.media.webcodecs.h265.enabled", true);
user_pref("media.wmf.hevc.enabled", true);
user_pref("media.videocontrols.picture-in-picture.enable-when-switching-tabs.enabled", true);
user_pref("media.ffmpeg.vaapi.enabled", true);
user_pref("media.hardware-video-decoding.force-enabled", true);

// 10. Security & Privacy
user_pref("privacy.trackingprotection.enabled", true);
user_pref("privacy.query_stripping.enabled", true);
user_pref("privacy.query_stripping.enabled.pbmode", true);
user_pref("network.http.referer.XOriginPolicy", 0);
user_pref("network.http.referer.XOriginTrimmingPolicy", 0);
user_pref("privacy.partition.network_state", false);
user_pref("browser.safebrowsing.downloads.remote.enabled", false);

// 11. Platform-Specific
user_pref("config.trim_on_minimize", true);
user_pref("timer.auto_increase_timer_resolution", true);
user_pref("widget.windows.mica", false);
user_pref("widget.windows.mica.toplevel-backdrop", 3);
user_pref("widget.wayland.opaque-region.enabled", true);
user_pref("widget.wayland.fractional-scale.enabled", true);
user_pref("zen.haptic-feedback.enabled", true);
user_pref("widget.macos.titlebar-blend", true);

// 12. Zen-Exclusive Features
user_pref("zen.theme.accent-color", "#ffffff90");
user_pref("zen.theme.border-radius", 8);
user_pref("zen.theme.content-element-separation", 8);
user_pref("zen.theme.gradient", false);
user_pref("zen.theme.gradient.show-custom-colors", true);
user_pref("zen.theme.acrylic-elements", true);
user_pref("zen.urlbar.replace-newtab", true);
user_pref("zen.workspaces.open-new-tab-if-last-unpinned-tab-is-closed", true);
user_pref("reader.parse-on-load.enabled", false);

// 13. AI Tools & Automation
user_pref("browser.ml.chat.enabled", false);
user_pref("browser.search.suggest.enabled", false);
user_pref("browser.urlbar.suggest.searches", false);
user_pref("browser.findbar.suggest.enabled", false);
```

## No GPU Preset (Integrated/Software Rendering, 8GB RAM Base, All OS)
For systems without dedicated GPU (e.g., old laptops). Uses software rendering fallbacks, medium RAM base for balance. Adjusted to avoid hardware accel issues.

```
// 2. Profile Preparation
user_pref("browser.preferences.defaultPerformanceSettings.enabled", false);

// 3. Network Performance
user_pref("network.http.max-connections", 1200);
user_pref("network.http.max-persistent-connections-per-server", 8);
user_pref("network.http.max-urgent-start-excessive-connections-per-host", 5);
user_pref("network.http.request.max-start-delay", 5);
user_pref("network.http.pacing.requests.enabled", false);
user_pref("network.http.pacing.requests.burst", 32);
user_pref("network.http.pacing.requests.min-parallelism", 10);
user_pref("network.dnsCacheExpiration", 600);
user_pref("network.dnsCacheExpirationGracePeriod", 120);
user_pref("network.dnsCacheEntries", 10000);
user_pref("network.ssl_tokens_cache_capacity", 32768);
user_pref("network.http.speculative-parallel-limit", 0);
user_pref("network.dns.disablePrefetch", true);
user_pref("network.dns.disablePrefetchFromHTTPS", true);
user_pref("network.prefetch-next", false);
user_pref("network.predictor.enabled", false);
user_pref("network.predictor.enable-prefetch", false);
user_pref("browser.urlbar.speculativeConnect.enabled", false);
user_pref("browser.places.speculativeConnect.enabled", false);

// 4. Memory & Caching
user_pref("javascript.options.mem.high_water_mark", 128);
user_pref("browser.cache.disk.enable", true);
user_pref("browser.cache.disk.capacity", 2097152);
user_pref("browser.cache.memory.capacity", 65536);
user_pref("browser.cache.disk.smart_size.enabled", false);
user_pref("browser.cache.memory.max_entry_size", 32768);
user_pref("browser.cache.disk.metadata_memory_limit", 16384);
user_pref("browser.cache.max_shutdown_io_lag", 100);
user_pref("image.mem.max_decoded_image_kb", 512000);
user_pref("image.cache.size", 10485760);
user_pref("image.mem.decode_bytes_at_a_time", 65536);
user_pref("image.mem.shared.unmap.min_expiration_ms", 90000);
user_pref("media.memory_cache_max_size", 524288);
user_pref("media.memory_caches_combined_limit_kb", 2097152);
user_pref("media.cache_readahead_limit", 600);
user_pref("media.cache_resume_threshold", 300);
user_pref("dom.storage.default_quota", 20480);
user_pref("dom.storage.shadow_writes", true);
user_pref("browser.sessionstore.interval", 60000);
user_pref("browser.sessionhistory.max_total_viewers", 10);
user_pref("browser.sessionstore.max_tabs_undo", 10);
user_pref("browser.sessionstore.max_entries", 10);
user_pref("browser.tabs.min_inactive_duration_before_unload", 600000);

// 5. JavaScript & Content
user_pref("content.maxtextrun", 8191);
user_pref("content.interrupt.parsing", true);
user_pref("content.notify.ontimer", true);
user_pref("content.notify.interval", 100000);
user_pref("content.max.tokenizing.time", 1000000);
user_pref("content.switch.threshold", 500000);
user_pref("layout.frame_rate", -1);
user_pref("nglayout.initialpaint.delay", 5);
user_pref("gfx.content.skia-font-cache-size", 32);

// 6. GPU & Rendering
user_pref("gfx.webrender.all", true);
user_pref("gfx.webrender.enabled", true);
user_pref("gfx.webrender.compositor", true);
user_pref("gfx.webrender.precache-shaders", true);
user_pref("gfx.webrender.software", true);
user_pref("layers.acceleration.force-enabled", false);
user_pref("gfx.canvas.accelerated.cache-items", 32768);
user_pref("gfx.canvas.accelerated.cache-size", 4096);
user_pref("gfx.canvas.max-size", 16384);
user_pref("webgl.max-size", 16384);
user_pref("dom.webgpu.enabled", false);
user_pref("webgl.force-enabled", false);

// 7. UI Responsiveness
user_pref("ui.submenuDelay", 0);
user_pref("browser.uidensity", 0);
user_pref("dom.element.animate.enabled", true);
user_pref("general.smoothScroll", true);
user_pref("general.smoothScroll.msdPhysics.enabled", false);
user_pref("general.smoothScroll.currentVelocityWeighting", 0);
user_pref("apz.overscroll.enabled", false);
user_pref("general.smoothScroll.stopDecelerationWeighting", 1);
user_pref("general.smoothScroll.mouseWheel.durationMaxMS", 150);
user_pref("general.smoothScroll.mouseWheel.durationMinMS", 50);
user_pref("mousewheel.min_line_scroll_amount", 18);
user_pref("mousewheel.scroll_series_timeout", 10);

// 8. Processes & Tabs
user_pref("dom.ipc.processCount", 4);
user_pref("dom.ipc.keepProcessesAlive.web", 2);
user_pref("dom.ipc.processPriorityManager.backgroundUsesEcoQoS", false);
user_pref("accessibility.force_disabled", 1);

// 9. Media & Codecs
user_pref("dom.media.webcodecs.h265.enabled", true);
user_pref("media.wmf.hevc.enabled", true);
user_pref("media.videocontrols.picture-in-picture.enable-when-switching-tabs.enabled", true);
user_pref("media.ffmpeg.vaapi.enabled", true);
user_pref("media.hardware-video-decoding.force-enabled", false);

// 10. Security & Privacy
user_pref("privacy.trackingprotection.enabled", true);
user_pref("privacy.query_stripping.enabled", true);
user_pref("privacy.query_stripping.enabled.pbmode", true);
user_pref("network.http.referer.XOriginPolicy", 0);
user_pref("network.http.referer.XOriginTrimmingPolicy", 0);
user_pref("privacy.partition.network_state", false);
user_pref("browser.safebrowsing.downloads.remote.enabled", false);

// 11. Platform-Specific
user_pref("config.trim_on_minimize", true);
user_pref("timer.auto_increase_timer_resolution", true);
user_pref("widget.windows.mica", false);
user_pref("widget.windows.mica.toplevel-backdrop", 3);
user_pref("widget.wayland.opaque-region.enabled", true);
user_pref("widget.wayland.fractional-scale.enabled", true);
user_pref("zen.haptic-feedback.enabled", true);
user_pref("widget.macos.titlebar-blend", true);

// 12. Zen-Exclusive Features
user_pref("zen.theme.accent-color", "#ffffff90");
user_pref("zen.theme.border-radius", 8);
user_pref("zen.theme.content-element-separation", 8);
user_pref("zen.theme.gradient", false);
user_pref("zen.theme.gradient.show-custom-colors", true);
user_pref("zen.theme.acrylic-elements", true);
user_pref("zen.urlbar.replace-newtab", true);
user_pref("zen.workspaces.open-new-tab-if-last-unpinned-tab-is-closed", true);
user_pref("reader.parse-on-load.enabled", false);

// 13. AI Tools & Automation
user_pref("browser.ml.chat.enabled", false);
user_pref("browser.search.suggest.enabled", false);
user_pref("browser.urlbar.suggest.searches", false);
user_pref("browser.findbar.suggest.enabled", false);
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
