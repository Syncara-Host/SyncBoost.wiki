# ⚙️ Configuration Guide

Complete guide to configuring SyncBoost.

---

## 📁 Configuration Files

SyncBoost uses a modular configuration system:

```
plugins/SyncBoost/
├── config.yml          # Main plugin settings
├── lang.yml            # Messages and translations
└── modules/            # Individual module configs
    ├── MobAiReducer.yml
    ├── EntityLimiter.yml
    ├── LagShield.yml
    └── ... (9 more modules)
```

---

## 📝 Main Configuration (config.yml)

### Full Configuration

```yaml
# ╔═══════════════════════════════════════════════════════════════════╗
# ║  SyncBoost - Server Performance Optimizer by Syncara Host         ║
# ║  GitHub: https://github.com/Syncara-Host/syncboost                ║
# ╚═══════════════════════════════════════════════════════════════════╝

main:
  # Message prefix using MiniMessage format
  # SyncBoost colors: #FFFFFF #064FB4 #02276D #000216
  prefix: "<gradient:#064FB4:#02276D>[SyncBoost]</gradient> "
  
  # Show version info when hovering over prefix
  prefix_hover: true
  
  # Thread count for async operations (1 recommended)
  threads: 1
  
  # Update interval for TPS, MSPT, CPU metrics (seconds)
  monitor_interval: 5
  
  # Enable local error logging
  errors_reporter: true

  # Automatic update checker
  updater:
    enabled: true
    notify: true  # Notify OPs on join

  # Show deprecation warnings
  warnings: true
  
  # Enable bStats metrics
  bStats: true

  # Command configuration
  command:
    permission: "syncboost.command"
    aliases:
      - sb
      - boost
      - lagfix

  # Performance map settings
  map:
    enabled: true
    interval: 3  # Update interval (seconds)

# Do not modify!
version: 1.2.2
```

---

### Configuration Sections Explained

#### Prefix
```yaml
prefix: "<gradient:#064FB4:#02276D>[SyncBoost]</gradient> "
```
Uses MiniMessage format. You can customize colors:
- `<red>`, `<green>`, `<blue>` - Basic colors
- `<#FF5733>` - Hex colors
- `<gradient:#000:#FFF>text</gradient>` - Gradients

#### Monitor Interval
```yaml
monitor_interval: 5
```
How often to update performance metrics. Lower = more accurate but more overhead.

| Value | Use Case |
| :--- | :--- |
| 1-2 | Debugging/troubleshooting |
| 5 | Normal operation (recommended) |
| 10+ | Low-resource servers |

#### Command Aliases
```yaml
aliases:
  - sb
  - boost
  - lagfix
```
Add custom command shortcuts. Players can use `/sb`, `/boost`, or `/lagfix`.

---

## 🌐 Language Configuration (lang.yml)

### Message Format

SyncBoost uses [MiniMessage](https://docs.advntr.dev/minimessage/format.html) format:

```yaml
messages:
  Main:
    no_access: "<gradient:#064FB4:#02276D>SyncBoost</gradient> <dark_gray>» <gray>Missing permission: <color:#064FB4><permission></color>"
    
  WorldCleaner:
    countingdown:
      - "15=<gradient:#064FB4:#02276D>SyncBoost</gradient> » Clearing in <remaining> seconds!"
      - "10=<gradient:#064FB4:#02276D>SyncBoost</gradient> » Clearing in <remaining> seconds!"
      - "5=<gradient:#064FB4:#02276D>SyncBoost</gradient> » Clearing in <remaining> seconds!"
```

### Placeholders

| Placeholder | Description |
| :--- | :--- |
| `<permission>` | Required permission |
| `<module>` | Module name |
| `<remaining>` | Countdown seconds |
| `<items>` | Cleared items count |
| `<creatures>` | Cleared creatures count |
| `<projectiles>` | Cleared projectiles count |
| `<ticks>` | Redstone ticks blocked |
| `<location>` | World location |
| `<cooldown>` | Remaining cooldown (ms) |

### Using PlaceholderAPI

You can include PAPI placeholders:
```yaml
prefix: "<papi:luckperms_prefix> <gradient:#064FB4:#02276D>[SyncBoost]</gradient>"
```

---

## 🧩 Module Configuration

Each module has its own config file in `modules/` folder.

### Common Structure

All modules follow this structure:

```yaml
ModuleName:
  enabled: true           # Enable/disable module
  worlds:                 # Affected worlds
    - '*'                 # '*' = all worlds
    - world
    - world_nether
  values:                 # Module-specific settings
    setting1: value
    setting2: value
```

### World Selection

```yaml
worlds:
  - '*'              # All worlds
```

Or specific worlds:
```yaml
worlds:
  - world            # Overworld
  - world_nether     # Nether
  - world_the_end    # End
  - skyblock_world   # Custom world
```

---

## 🔄 Reloading Configuration

### In-Game
```
/syncboost reload
```

### Via Console
```
syncboost reload
```

> [!WARNING]
> Some module changes (like MobAiReducer, VehicleMotionReducer) require a full server restart to take effect.

---

## 📊 Configuration Best Practices

### 1. Start with Defaults
Don't change everything at once. Use defaults first and adjust as needed.

### 2. Test Changes
After each change:
1. Reload config
2. Monitor TPS for 5-10 minutes
3. Check if gameplay is affected

### 3. Document Changes
Keep notes of what you changed and why:
```yaml
# Changed from 15 to 20 because large farms were breaking
creatures: 20
```

### 4. Backup Configurations
Before major changes:
```bash
cp -r plugins/SyncBoost plugins/SyncBoost.backup
```

---

## 🎛️ Recommended Configurations

### High-Performance Server
```yaml
# EntityLimiter.yml
values:
  creatures: 10
  smart_cap:
    enabled: true
    
# MobAiReducer.yml
values:
  entities:
    animals: true
    monsters: true
    
# LagShield.yml
values:
  dynamic_simulation_distance:
    enabled: true
```

### Player-Friendly Server
```yaml
# EntityLimiter.yml
values:
  creatures: 25
  whitelist:
    - VILLAGER
    - WOLF
    - CAT
    - HORSE
    
# WorldCleaner.yml
values:
  interval: 900  # 15 minutes
  creatures:
    named: false  # Keep named mobs
```

### Technical/Redstone Server
```yaml
# RedstoneLimiter.yml
values:
  ticks_limit:
    redstone: 5000  # High limit
    piston: 200
    
# ExplosionOptimizer.yml
values:
  anti_chain:
    enabled: false  # Allow TNT machines
```

---

## 🔧 Troubleshooting Configuration

### Config Not Loading
1. Check for YAML syntax errors
2. Use a YAML validator: https://yamlchecker.com/
3. Check console for error messages

### Values Not Applied
1. Make sure you reloaded: `/sb reload`
2. Some values need restart
3. Check if module is enabled

### Common YAML Mistakes

❌ Wrong:
```yaml
list:
-item1
-item2
```

✅ Correct:
```yaml
list:
  - item1
  - item2
```

❌ Wrong:
```yaml
message: "Hello "world""
```

✅ Correct:
```yaml
message: "Hello 'world'"
# or
message: 'Hello "world"'
```

---

<div align="center">
  <a href="Home.md">← Back to Home</a> | <a href="Commands.md">← Commands</a> | <a href="modules/MobAiReducer.md">Modules →</a>
</div>
