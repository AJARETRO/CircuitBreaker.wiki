# 🚀 Version 2.0: The Performance Suite Update

[cite_start]This is a major feature update that transforms CircuitBreaker from a specialized physics-lag tool into an all-in-one server performance suite[cite: 170]. [cite_start]This update introduces a second, completely optional system for managing **Entity Lag**[cite: 140, 170].

---

## ✨ New Feature: Entity Culling System

[cite_start]The primary feature of v2.0 is the **Entity Culling System**[cite: 140]. This system is designed to run alongside the original v1.0 physics lag detector, allowing server owners to control both major sources of server lag.

* **Disabled by Default:** This is a new, optional feature. [cite_start]To use it, you must manually set `entity-culling.enabled: true` in the `config.yml`[cite: 142, 163].
* [cite_start]**New, Separate Ticker:** A new, slower `BukkitRunnable` (`startEntityScanner`) runs on its own configurable timer (`scan-interval-seconds`)[cite: 143, 163].
* **Detection Logic:** This scanner loops through all loaded chunks. [cite_start]If a chunk's total entity count (`chunk.getEntities()`) is higher than the `entity-threshold`, it triggers a cull[cite: 144, 145].
* **Admin Notifications:** When a cull occurs, a message is sent to the console and to all in-game admins (with the `antilag.notify` permission). This message details *how many* entities were removed and the *coordinates* of the culled chunk.

### 🧠 The "Smart Culling" Logic (`isImportant()`)
This system is *not* a "dumb" culler. [cite_start]It intelligently checks every entity *before* removing it[cite: 146]. The plugin **will NOT remove** an entity if it meets *any* of the following conditions:

* [cite_start]It is on the `entity-culling.whitelist` in the config (e.g., "PLAYER", "VILLAGER")[cite: 147, 163].
* [cite_start]It has a **custom name** (`entity.getCustomName() != null`)[cite: 148].
* [cite_start]It is a **tamed pet** (`instanceof Tameable` and `isTamed()`)[cite: 148].
* [cite_start]It is a **vehicle**[cite: 149].

[cite_start]Only "unimportant" entities (like vast quantities of unnamed, untamed mobs from a farm) will be removed[cite: 146].

---

## 🔧 New Configuration (in `config.yml`)
[cite_start]Version 2.0 adds the following new section to your `config.yml` file[cite: 142, 163]:

```yaml
# ------------------------------
# v2.0: Entity Culling Settings
# ------------------------------
entity-culling:
  # Set to true to enable this new entity-culling feature.
  # This is disabled by default.
  enabled: false

  # How often (in seconds) to scan all loaded chunks.
  # This is a HEAVY task. Do not set this too low!
  scan-interval-seconds: 15

  # How many entities must be in a *single chunk* to trigger a cull.
  threshold: 500

  # A list of entity types to *NEVER* kill (case-insensitive).
  whitelist:
    - "PLAYER"
    - "VILLAGER"
    - "IRON_GOLEM"
    - "ARMOR_STAND"
    - "ITEM_FRAME"
    - "PAINTING"