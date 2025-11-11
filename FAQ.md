# FAQ & Troubleshooting

**Q: My lag machine isn't being stopped!**
**A:** There are two likely reasons:
1.  Your `lag-threshold` in the config is set too high for your machine.
2.  Your machine is not causing *block physics* lag. This plugin does not stop entity-based lag (e.g., thousands of chickens in one block).

**Q: The machine in my chunk stopped, but then started again a few seconds later?**
**A:** This is the "Soft Reset" (Strike 1 or 2) working as intended! The plugin gave the chunk a 10-second "time out." If it continues to cause lag, it will be "Hard Frozen" on Strike 3.

**Q: How do I whitelist my big, important farm so the plugin never touches it?**
**A:** Stand in the chunk(s) the farm occupies and type `/cb ignore`. The plugin will now permanently ignore all activity in that chunk.

**Q: Why did the plugin disable itself on startup?**
**A:** You are running Folia. This plugin is built for Paper's scheduling system and is **incompatible with Folia**. The plugin has safely disabled itself to prevent issues.

**Q: What's the difference between this and ClearLagg?**
**A:** ClearLagg is a "sledgehammer." It deletes items and entities across the *entire server*, which punishes innocent players. CircuitBreaker is a "scalpel." It finds the *single chunk* causing the problem and "freezes" it, leaving the rest of the server and all players' items completely untouched.