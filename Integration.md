# 🔗 Integrations

SyncBoost integrates seamlessly with many popular plugins.

---

## 📊 PlaceholderAPI

SyncBoost provides placeholders for use in scoreboards, chat, and other plugins.

### Requirements
- [PlaceholderAPI](https://www.spigotmc.org/resources/6245/)

### Available Placeholders

| Placeholder | Description | Example |
| :--- | :--- | :--- |
| `%syncboost_tps%` | Current TPS | `19.8` |
| `%syncboost_mspt%` | Milliseconds per tick | `12.5` |
| `%syncboost_cpuprocess%` | Process CPU usage | `45%` |
| `%syncboost_cpusystem%` | System CPU usage | `23%` |
| `%syncboost_worldcleaner%` | Seconds until next clean | `120` |

### Usage Example

In EssentialsX Chat:
```yaml
format: '&7[TPS: %syncboost_tps%] {DISPLAYNAME}&7: {MESSAGE}'
```

In Scoreboard plugins:
```yaml
lines:
  - '&aTPS: &f%syncboost_tps%'
  - '&aMSPT: &f%syncboost_mspt%ms'
  - '&aCPU: &f%syncboost_cpuprocess%'
```

---

## 🔥 Spark

SyncBoost is compatible with [Spark](https://spark.lucko.me/) profiling.

### Usage Together

1. Use Spark to identify performance issues
2. Use SyncBoost to address them
3. Re-profile with Spark to verify improvements

### Recommended Workflow

```bash
# 1. Start Spark profiler
/spark profiler start

# 2. Wait for lag to occur
# 3. Stop profiler
/spark profiler stop

# 4. Analyze results
# 5. Configure SyncBoost modules accordingly
# 6. Test again
```

---

## 📦 Stacker Plugins

SyncBoost respects stacked entities from popular stacker plugins.

### Supported Stackers

| Plugin | Support |
| :--- | :--- |
| [WildStacker](https://bg-software.com/wildstacker/) | ✅ Full |
| [RoseStacker](https://www.spigotmc.org/resources/82729/) | ✅ Full |
| [UltimateStacker](https://songoda.com/product/16) | ✅ Full |

### Configuration

In WorldCleaner:
```yaml
creatures:
  stacked: true    # Include stacked mobs
  # or
  stacked: false   # Skip stacked mobs
```

In EntityLimiter:
```yaml
# Stacked entities count as 1 entity toward limits
creatures: 15
```

### How It Works

- Stacked entities count as **one entity** for limits
- When removing, the entire stack is removed
- Stacked items are handled similarly

---

## 🎭 ModelEngine & Custom Mobs

SyncBoost can ignore custom model entities to prevent breaking them.

### Supported

| Plugin | Support |
| :--- | :--- |
| [ModelEngine](https://www.spigotmc.org/resources/79477/) | ✅ Full |
| [MythicMobs](https://mythiccraft.io/) | ✅ Full |

### Configuration

```yaml
# MobAiReducer.yml
values:
  ignore_models: true    # Skip ModelEngine entities

# EntityLimiter.yml
values:
  ignore_models: true    # Skip custom entities

# WorldCleaner.yml
values:
  creatures:
    ignore_models: true  # Don't clean custom mobs
```

---

## 📈 LevelledMobs

SyncBoost integrates with [LevelledMobs](https://www.spigotmc.org/resources/74304/).

### Configuration

```yaml
# WorldCleaner.yml
creatures:
  levelled: true    # Include levelled mobs in cleaning
  # or
  levelled: false   # Skip levelled mobs
```

---

## 🌍 Multiverse / World Plugins

SyncBoost works with any world management plugin.

### World-Specific Configuration

Configure modules per world:
```yaml
worlds:
  - world
  - world_nether
  - world_the_end
  - skyblock_world
```

Or all worlds:
```yaml
worlds:
  - '*'
```

### Exclude Creative/Lobby Worlds

```yaml
# Don't optimize spawn/lobby
worlds:
  - survival
  - survival_nether
  # Exclude: - spawn
  # Exclude: - creative
```

---

## 🔐 Permission Plugins

SyncBoost works with all major permission systems.

### Supported

| Plugin | Support |
| :--- | :--- |
| [LuckPerms](https://luckperms.net/) | ✅ Recommended |
| [PermissionsEx](https://dev.bukkit.org/projects/permissionsex) | ✅ Full |
| [GroupManager](https://www.spigotmc.org/resources/69258/) | ✅ Full |
| [UltraPermissions](https://www.spigotmc.org/resources/42678/) | ✅ Full |

### See [Permissions](Permissions.md) for full permission list.

---

## 💬 Chat Plugins (MiniMessage Support)

SyncBoost messages use MiniMessage format, compatible with:

| Plugin | Support |
| :--- | :--- |
| [InteractiveChat](https://www.spigotmc.org/resources/75870/) | ✅ |
| [Adventure API plugins](https://docs.advntr.dev/) | ✅ |

### Customizing Messages

In `lang.yml`, use MiniMessage formatting:
```yaml
prefix: "<gradient:#064FB4:#02276D>[SyncBoost]</gradient> "
message: "<red>Error: <gray><error>"
```

---

## 📋 Plugin Compatibility Matrix

| Plugin Type | Compatible | Notes |
| :--- | :--- | :--- |
| **Combat** | ✅ | No conflicts |
| **Economy** | ✅ | No conflicts |
| **Permissions** | ✅ | All supported |
| **Worlds** | ✅ | Per-world config |
| **Chat** | ✅ | MiniMessage support |
| **Stackers** | ✅ | Built-in support |
| **Custom Mobs** | ✅ | ignore_models option |
| **Profilers** | ✅ | Spark compatible |
| **Other Lag Fixers** | ⚠️ | May conflict |

---

## ⚠️ Known Conflicts

### Other Entity Limiters
- **ClearLagg** - May conflict with WorldCleaner
- **EntityClearer** - Overlapping functionality

**Solution**: Disable conflicting features in one plugin.

### Other AI Optimizers
- **EntityOptimizer** - May conflict with MobAiReducer

**Solution**: Use only one AI optimization solution.

---

## 🔧 Custom Integration

For developers who want to integrate with SyncBoost:

### API Access

SyncBoost provides a simple API:
```java
// Get plugin instance
SyncBoost syncboost = (SyncBoost) Bukkit.getPluginManager().getPlugin("SyncBoost");

// Access metrics
double tps = syncboost.getTPS();
double mspt = syncboost.getMSPT();
```

### Events

SyncBoost fires events for:
- Entity cleaning
- Chunk analysis
- Module status changes

---

<div align="center">
  <a href="Home.md">← Back to Home</a> | <a href="PlaceholderAPI.md">PlaceholderAPI →</a>
</div>
