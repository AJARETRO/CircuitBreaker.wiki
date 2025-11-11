# How It Works: The 3-Strike System

CircuitBreaker is not a simple entity clearer or block limiter. It functions as a smart "fuse box" for your server, monitoring chunks for extreme activity that indicates a lag machine.

The core logic is built around the **`BlockPhysicsEvent`**. The plugin counts how many of these events fire in each chunk, every second.

---

### 🥇 Strike 1 & 2: The "Soft Reset"

If a chunk exceeds the `lag-threshold` defined in the config, it receives a **Strike**.

* **Action:** The plugin performs a "Soft Reset." It safely **unloads the chunk** from memory, which immediately halts all redstone and physics.
* **Cooldown:** After `soft-reset-duration-ticks` (e.g., 10 seconds), the chunk is loaded back into memory.
* **Purpose:** This serves as a "warning" and gives a legitimate player a chance to see their machine was stopped and fix it.

---

### 🥉 Strike 3: The "Hard Freeze"

If a chunk is soft-reset and *immediately* triggers the lag threshold again, it will continue to gain strikes until it hits the `strike-limit` (default: 3).

* **Action:** The plugin performs a "Hard Freeze." The chunk is added to a `frozenChunks` list.
* **Effect:** The plugin will now **cancel all `BlockPhysicsEvent`s** that try to fire in that specific chunk. The machine is rendered completely non-functional, stopping the lag at its source.
* **Duration:** The chunk remains frozen for `freeze-duration-ticks` (e.g., 5 minutes), after which it is automatically unfrozen. If this value is set to `-1`, the chunk is frozen permanently until an admin unfreezes it with `/cb unfreeze`.

---

### ♻️ The "Forgiveness" Timer

To ensure fairness, a separate global timer runs in the background.

* **Action:** Every `strike-reset-minutes` (e.g., 15 minutes), the plugin **clears the strike list** for *all* chunks on the server.
* **Purpose:** This prevents a chunk from being permanently stuck at "Strike 2" and gives all contraptions a clean slate, rewarding machines that are only used occasionally.