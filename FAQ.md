# ❓ Frequently Asked Questions

Common questions about SyncBoost answered.

---

## General Questions

<details>
<summary><b>What is SyncBoost?</b></summary>

SyncBoost is a comprehensive server performance optimization plugin for Minecraft. It goes beyond simple "lag clear" plugins by targeting root causes of performance issues including CPU bottlenecks, memory leaks, and entity overhead.
</details>

<details>
<summary><b>Is SyncBoost free?</b></summary>

Yes! SyncBoost is free and open-source. You can download it from [Modrinth](https://modrinth.com/plugin/syncboost) and view the source code on [GitHub](https://github.com/Syncara-Host/SyncBoost).
</details>

<details>
<summary><b>What's the difference between SyncBoost and LagFixer?</b></summary>

SyncBoost is a modernized fork of LagFixer. It includes:
- Support for newer Minecraft versions (1.20.5+)
- New features like ChunkAnalyzer and Memory Diagnostics
- Overselling detection
- Improved GUI system
- Active development and support

We thank [Jenya705](https://github.com/Jenya705) for the original LagFixer foundation.
</details>

---

## Compatibility

<details>
<summary><b>What Minecraft versions are supported?</b></summary>

SyncBoost supports Minecraft **1.17.1 - 1.21.4+**. Both modern (1.20.5+) and legacy (1.17.1-1.20.4) versions are fully supported.
</details>

<details>
<summary><b>What server software is supported?</b></summary>

SyncBoost works with:
- ✅ Spigot
- ✅ Paper (recommended)
- ✅ Purpur
- ✅ Pufferfish
- ✅ Folia (full support)
- ✅ Most Paper/Spigot forks
</details>

<details>
<summary><b>Is SyncBoost compatible with Folia?</b></summary>

Yes! SyncBoost fully supports Folia's regionized multithreading. All optimization modules are designed to work with Folia's architecture.
</details>

<details>
<summary><b>Does SyncBoost work with other optimization plugins?</b></summary>

Generally yes, but avoid running multiple plugins that do the same thing. SyncBoost integrates well with:
- ✅ Spark (profiling)
- ✅ PlaceholderAPI
- ✅ Stacker plugins (WildStacker, RoseStacker)
- ⚠️ Avoid other entity limiters (conflicts)
- ⚠️ Avoid other lag clear plugins (conflicts)
</details>

<details>
<summary><b>What Java version is required?</b></summary>

- **Minimum**: Java 17
- **Recommended**: Java 21

Java 21 offers significant performance improvements and is recommended for best results.
</details>

---

## Features

<details>
<summary><b>What does the Smart Mob Cap do?</b></summary>

Smart Mob Cap dynamically adjusts entity limits based on server TPS:
- At 20 TPS: Full entity limits (100%)
- At 18 TPS: Reduced limits (75%)
- At 15 TPS: Half limits (50%)
- At 10 TPS: Minimal limits (25%)

It also uses a priority system to protect important entities (bosses, villagers, pets) while removing common mobs first.
</details>

<details>
<summary><b>What is the Abyss feature?</b></summary>

The Abyss is an item recovery system. When WorldCleaner removes items, they're stored in the Abyss instead of being deleted. Players can use `/abyss` to recover their items before the abyss closes (60 seconds by default).
</details>

<details>
<summary><b>How does overselling detection work?</b></summary>

SyncBoost benchmarks your server hardware and compares it to expected performance. It can detect:
- CPU performance below expected thresholds
- High CPU variance (indicates resource contention)
- Memory bandwidth issues
- RAM overselling signs

If issues are detected, you'll see warnings on startup and in the Performance Hub.
</details>

<details>
<summary><b>What does the Chunk Analyzer do?</b></summary>

Chunk Analyzer scans your server for problematic chunks with:
- High entity counts
- Many tile entities (hoppers, chests)
- Excessive redstone
- High mob concentrations

Each chunk gets a "lag score" and severity level. You can teleport directly to problem chunks from the GUI.
</details>

---

## Configuration

<details>
<summary><b>Do I need to configure anything?</b></summary>

No! SyncBoost works out of the box with sensible defaults. However, you can fine-tune settings for your specific server needs via the GUI or config files.
</details>

<details>
<summary><b>How do I reload configurations?</b></summary>

Use the command:
```
/syncboost reload
```

Note: Some modules (MobAiReducer, VehicleMotionReducer) require a full server restart to apply changes.
</details>

<details>
<summary><b>How do I disable a specific module?</b></summary>

Option 1: Via GUI
1. Open `/syncboost`
2. Click "Modules"
3. Click the module to toggle

Option 2: Via Config
```yaml
# modules/ModuleName.yml
ModuleName:
  enabled: false
```
</details>

<details>
<summary><b>How do I exclude specific worlds?</b></summary>

In the module config:
```yaml
worlds:
  - world
  - world_nether
  # Exclude world_the_end by not listing it
```

Or for all worlds:
```yaml
worlds:
  - '*'
```
</details>

---

## Troubleshooting

<details>
<summary><b>Why are my mobs disappearing?</b></summary>

Check these settings:

1. **EntityLimiter whitelist** - Add important mobs
2. **Smart Mob Cap protections** - Enable `protect_named`, `protect_tamed`
3. **WorldCleaner creature list** - Remove mobs you want to keep

See [Troubleshooting](Troubleshooting.md) for detailed solutions.
</details>

<details>
<summary><b>Why is my TPS still low?</b></summary>

1. Run `/syncboost benchmark` to check hardware
2. Run `/syncboost chunks` to find problem areas
3. Run `/syncboost memory` to check for leaks
4. Enable more aggressive module settings

SyncBoost helps, but can't fix hardware limitations or plugin conflicts.
</details>

<details>
<summary><b>Why aren't entities being limited?</b></summary>

Check:
1. Module is enabled
2. World is in the worlds list
3. Entity type isn't in whitelist
4. Spawn reason is in the reasons list
</details>

<details>
<summary><b>How do I get support?</b></summary>

1. Check [Troubleshooting](Troubleshooting.md)
2. Join our [Discord](https://syncara.host/discord)
3. Open an issue on [GitHub](https://github.com/Syncara-Host/syncboost/issues)
</details>

---

## Performance

<details>
<summary><b>How much TPS improvement can I expect?</b></summary>

It depends on your server's issues:
- Entity-heavy servers: 5-15 TPS improvement
- Farm-heavy servers: 2-8 TPS improvement
- Redstone-heavy servers: 2-5 TPS improvement

Your mileage may vary based on hardware, player count, and server plugins.
</details>

<details>
<summary><b>Does SyncBoost cause lag?</b></summary>

SyncBoost is designed to be lightweight and uses asynchronous operations where possible. The optimization process itself should not cause lag. If you experience issues, please report them.
</details>

<details>
<summary><b>What's the recommended module setup?</b></summary>

For most servers, enable:
- ✅ MobAiReducer
- ✅ EntityLimiter (with Smart Mob Cap)
- ✅ LagShield
- ✅ WorldCleaner
- ✅ ChunkAnalyzer

Then add others based on your needs.
</details>

---

## Miscellaneous

<details>
<summary><b>Does SyncBoost collect data?</b></summary>

SyncBoost uses [bStats](https://bstats.org/plugin/bukkit/SyncBoost/29119) to collect anonymous usage statistics. This helps us understand how the plugin is used and prioritize features. You can disable this in `plugins/bStats/config.yml`.
</details>

<details>
<summary><b>Can players recover items deleted by WorldCleaner?</b></summary>

Yes, if you enable the Abyss feature:
```yaml
# WorldCleaner.yml
abyss:
  enabled: true
```

Players can then use `/abyss` to recover items.
</details>

<details>
<summary><b>How do I contribute?</b></summary>

Contributions are welcome! Visit our [GitHub repository](https://github.com/Syncara-Host/SyncBoost) to:
- Report bugs
- Suggest features
- Submit pull requests
</details>

---

## Still Have Questions?

Join our community:
- **Discord**: [syncara.host/discord](https://syncara.host/discord)
- **GitHub Discussions**: [GitHub](https://github.com/Syncara-Host/SyncBoost)

---

<div align="center">
  <a href="Home.md">← Back to Home</a> | <a href="Troubleshooting.md">← Troubleshooting</a>
</div>
