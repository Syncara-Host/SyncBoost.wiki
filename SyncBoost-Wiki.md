<div align="center">
  <img src="brand/logo-512.png" width="180" alt="SyncBoost Logo">
  <h1>📚 SyncBoost Wiki</h1>
  <p>
    <b>Complete documentation for SyncBoost - The Ultimate Server Performance Optimizer</b>
  </p>
</div>

---

## 📑 Table of Contents

1. [Introduction](#-introduction)
2. [Installation](#-installation)
3. [Quick Start](#-quick-start)
4. [Commands](#-commands)
5. [Permissions](#-permissions)
6. [Modules](#-modules)
   - [MobAiReducer](#-mobairreducer)
   - [EntityLimiter](#-entitylimiter)
   - [LagShield](#️-lagshield)
   - [ChunkAnalyzer](#-chunkanalyzer)
   - [WorldCleaner](#-worldcleaner)
   - [ExplosionOptimizer](#-explosionoptimizer)
   - [RedstoneLimiter](#-redstonelimiter)
   - [HopperOptimizer](#-hopperoptimizer)
   - [AbilityLimiter](#-abilitylimiter)
   - [VehicleMotionReducer](#-vehiclemotionreducer)
   - [ConsoleFilter](#-consolefilter)
   - [InstantLeafDecay](#-instantleafdecay)
7. [Configuration](#️-configuration)
8. [Integrations](#-integrations)
9. [PlaceholderAPI](#-placeholderapi)
10. [GUI System](#-gui-system)
11. [Troubleshooting](#-troubleshooting)
12. [FAQ](#-faq)

---

## 🚀 Introduction

**SyncBoost** is a comprehensive, professional-grade performance optimization plugin for Minecraft servers. Unlike simple "lag clear" plugins, SyncBoost targets the root causes of server degradation—identifying CPU bottlenecks, memory leaks, and excessive entity overhead.

### Key Features

| Feature | Description |
| :--- | :--- |
| **✨ Premium GUI** | Stunning, modern interface for easy server management |
| **🔧 Intelligent Automation** | Dynamic algorithms that sense lag spikes and proactively adjust server load |
| **🗑️ Surgical Optimization** | Reduce AI overhead, optimize redstone, and limit entities with precision |
| **📊 Deep Monitoring** | Real-time MSPT charts via interactive maps and hardware benchmarks |
| **⚡ Asynchronous Core** | Ultra-lightweight, ensuring optimization never burdens your server |
| **🧠 Memory Diagnostics** | Comprehensive memory leak detection and analysis |
| **🔍 Overselling Detection** | Automatic detection of resource overselling by hosting providers |

### Compatibility

| Requirement | Version |
| :--- | :--- |
| **Java** | 17 or newer (21 recommended) |
| **Minecraft** | 1.17.1 - 1.21.4+ |
| **Server Software** | Spigot, Paper, Purpur, Pufferfish, Folia, or compatible forks |

---

## 📦 Installation

### Step 1: Download
Download the latest `SyncBoost.jar` from [Modrinth](https://modrinth.com/plugin/syncboost).

### Step 2: Install
1. **Stop** your Minecraft server
2. **Place** the jar into your `plugins/` folder
3. **Start** the server

### Step 3: Configure
Configuration can be done via:
- In-game GUI: `/syncboost`
- Direct file editing in `plugins/SyncBoost/`

### File Structure
```
plugins/SyncBoost/
├── config.yml          # Main plugin settings
├── lang.yml            # User-facing messages
└── modules/
    ├── AbilityLimiter.yml
    ├── ChunkAnalyzer.yml
    ├── ConsoleFilter.yml
    ├── EntityLimiter.yml
    ├── ExplosionOptimizer.yml
    ├── HopperOptimizer.yml
    ├── InstantLeafDecay.yml
    ├── LagShield.yml
    ├── MobAiReducer.yml
    ├── RedstoneLimiter.yml
    ├── VehicleMotionReducer.yml
    └── WorldCleaner.yml
```

---

## ⚡ Quick Start

After installation, SyncBoost works out of the box with sensible defaults. Here's what to do:

1. **Open the GUI**: Run `/syncboost` to open the main menu
2. **Check Performance**: View your server's TPS, MSPT, CPU, and RAM usage
3. **Run Benchmark**: Use `/syncboost benchmark` to test your hardware
4. **Analyze Chunks**: Use `/syncboost chunks` to find problematic chunks
5. **Configure Modules**: Enable/disable modules based on your needs

---

## 📖 Commands

All commands use the `/syncboost` (or alias `/sb`) prefix.

| Command | Description |
| :--- | :--- |
| `/syncboost` | Open the main configuration GUI |
| `/syncboost help` | Display the full list of available commands |
| `/syncboost monitor` | View real-time server statistics (TPS, MSPT, RAM, CPU) |
| `/syncboost map` | Get a map item that displays a live performance graph |
| `/syncboost benchmark` | Run a CPU/RAM stress test to measure server hardware |
| `/syncboost chunks [world]` | Analyze chunks for performance issues |
| `/syncboost memory` | Analyze memory usage and detect potential leaks |
| `/syncboost memory gc` | Force run Java Garbage Collector |
| `/syncboost memory gui` | Open memory diagnostics GUI |
| `/syncboost memory listeners` | View plugin listener counts |
| `/syncboost free` | Force run the Java Garbage Collector |
| `/syncboost clear <type>` | Manually clear entities: `items`, `creatures`, or `projectiles` |
| `/syncboost ping [player]` | Check average or specific player latency |
| `/syncboost reload` | Reload all configuration files and modules |

---

## 🔑 Permissions

| Permission | Description |
| :--- | :--- |
| `syncboost.admin` | Access to all SyncBoost features |
| `syncboost.command` | Basic command access (configurable in config.yml) |

---

## 🧩 Modules

SyncBoost is modular by design. Each module can be enabled or disabled independently.

### 🧠 MobAiReducer

**Impact: 🔴 Very High**

Optimizes creature pathfinding and AI behavior. Essential for farm-heavy survival servers.

#### Configuration (`modules/MobAiReducer.yml`)

```yaml
MobAiReducer:
  enabled: true
  worlds:
    - '*'  # Use '*' for all worlds
  values:
    collides: true          # Entity collision (disable for 2x capacity, arrows may not hit)
    silent: false           # Disable audio packets for farms
    async: true             # Async processing
    force_load: true        # Overwrite AI on reload
    ignore_models: true     # Skip ModelEngine/MythicMobs entities
    purge_interval: 30      # Cache cleanup interval (seconds)
    
    spawn_reasons:          # Which spawn reasons to optimize
      - NATURAL
      - SPAWNER_EGG
      - SPAWNER
      - EGG
      - BREEDING
      - DISPENSE_EGG
      - ENDER_PEARL
      - COMMAND
    
    entities:
      animals: true
      monsters: true
      villagers: false      # Keep villager AI intact
      tameable: false       # Keep pet AI (wolves, cats)
      birds: false          # Keep flying entity AI
      others: true
    
    # Whitelist/blacklist mode
    list_mode: false
    list:
      - WOLF
      - IRON_GOLEM
      - ENDER_DRAGON
      - WARDEN
    
    # Pathfinder optimization
    pathfinder:
      keep_dedicated: true
      list_mode: false
      list:
        - AttackableTarget
        - HurtByTarget
        - Attack
        - BowShoot
        - Swell
    
    # Animal behavior optimizations
    animals:
      tempt:
        enabled: true
        range: 6.25
        speed: 1.25
        cooldown: 30
        villagers: true      # Villagers follow emeralds
      breed:
        enabled: true
        range: 5.0
        speed: 1.0
```

---

### 🚫 EntityLimiter

**Impact: 🔴 High**

Enforces limits on entity counts with Smart Mob Cap for dynamic balancing.

#### Configuration (`modules/EntityLimiter.yml`)

```yaml
EntityLimiter:
  enabled: true
  worlds:
    - '*'
  values:
    whitelist:              # Never removed entities
      - VILLAGER
      - ZOMBIE_VILLAGER
      - ENDER_DRAGON
      - WITHER
      - WOLF
      - CAT
    
    ignore_models: true     # Skip ModelEngine/MythicMobs
    
    # Per-chunk limits (-1 to disable)
    creatures: 15
    items: -1
    vehicles: 3
    projectiles: 5
    
    # Spawn reason filtering
    reasons:
      - DEFAULT
      - EGG
      - NATURAL
      - SPAWNER
      - SPAWNER_EGG
      - COMMAND
    
    # Overflow purge - removes excess entities periodically
    overflow_purge:
      enabled: false
      interval: 30
      limit_multiplier: 1.5
      types:
        creatures: true
        items: false
        vehicles: true
        projectiles: true
        named: false        # Protect named entities
    
    # Smart Mob Cap - dynamic limits based on TPS
    smart_cap:
      enabled: true
      check_interval: 10
      
      # TPS-based multipliers
      tps_multipliers:
        - "20.0:1.0"        # 100% at 20 TPS
        - "18.0:0.75"       # 75% at 18 TPS
        - "15.0:0.5"        # 50% at 15 TPS
        - "10.0:0.25"       # 25% at 10 TPS
      
      # High priority - NEVER removed
      priority_high:
        - ENDER_DRAGON
        - WITHER
        - ELDER_GUARDIAN
        - WARDEN
        - VILLAGER
        - IRON_GOLEM
        - ALLAY
      
      # Low priority - Removed FIRST
      priority_low:
        - ZOMBIE
        - SKELETON
        - SPIDER
        - CREEPER
        - DROWNED
        - HUSK
        - PHANTOM
      
      # Protection settings
      protect_named: true
      protect_tamed: true
      protect_leashed: true
```

---

### 🛡️ LagShield

**Impact: 🔴 High**

Active monitoring that triggers safety measures when TPS drops critically.

#### Configuration (`modules/LagShield.yml`)

```yaml
LagShield:
  enabled: true
  worlds:
    - world
    - world_the_end
    - world_nether
  values:
    # TPS thresholds (-1 to disable a feature)
    tps_threshold:
      entity_spawn: 19      # Disable spawning below this TPS
      tick_hopper: 18       # Disable hopper transfers
      redstone: 18          # Disable redstone updates
      projectiles: 15       # Cancel projectiles
      leaves_decay: 19      # Stop leaf decay
      mobai: -1             # Disable mob AI
      liquid_flow: 18       # Stop water/lava flow
      explosions: 18.5      # Cancel explosions
      fireworks: 19         # Cancel fireworks
    
    # Dynamic view distance
    dynamic_view_distance:
      enabled: false
      tps_thresholds:
        - "20.1:10"
        - "18.0:8"
        - "15.0:6"
        - "10.0:2"
    
    # Dynamic simulation distance
    dynamic_simulation_distance:
      enabled: true
      tps_thresholds:
        - "20.1:5"
        - "18.0:4"
        - "15.0:3"
        - "10.0:1"
    
    # Dynamic random tick speed
    dynamic_tick_speed:
      enabled: true
      tps_thresholds:
        - "20.1:3"          # Normal
        - "18.0:2"
        - "15.0:1"
        - "10.0:0"          # Disabled
```

---

### 📊 ChunkAnalyzer

**Impact: 🔴 High**

Comprehensive chunk analysis to identify performance bottlenecks.

#### Configuration (`modules/ChunkAnalyzer.yml`)

```yaml
ChunkAnalyzer:
  enabled: true
  worlds:
    - '*'
  values:
    # Score weights (higher = more impact on lag score)
    entity_weight: 1.0
    creature_weight: 1.5    # AI overhead
    tile_entity_weight: 2.0 # Chests, furnaces, etc.
    hopper_weight: 3.0      # Very intensive
    redstone_weight: 2.5
    
    # Severity thresholds
    warning_threshold: 50   # Yellow
    danger_threshold: 100   # Red
    critical_threshold: 200 # Dark red
    
    top_chunks_limit: 10
    
    # Automatic scanning
    auto_scan:
      enabled: false
      interval: 300         # 5 minutes
      alert_on_danger: true
```

#### Features
- Real-time chunk scanning
- Lag score calculation
- Severity levels: Normal, Warning, Danger, Critical
- Click-to-teleport in GUI
- Detailed breakdown (mobs, items, hoppers, furnaces, etc.)

---

### 🗑️ WorldCleaner

**Impact: 🟡 Medium**

Periodically removes ground items with optional "Abyss" recovery system.

#### Configuration (`modules/WorldCleaner.yml`)

```yaml
WorldCleaner:
  enabled: true
  worlds:
    - world
    - world_the_end
    - world_nether
  values:
    interval: 600           # 10 minutes
    
    alerts:
      enabled: true
      permission: ""        # Leave empty for all
      actionbar: false
      message: true
    
    items:
      enabled: true
      disable_item_despawn: false
      time_lived: 10000     # Minimum age before removal (ms)
      blacklist:
        - BEACON
      
      # Abyss - item recovery system
      abyss:
        enabled: false
        alerts: true
        permission: ""
        item_despawn: true
        close: 60           # Close after 60 seconds
        blacklist:
          - BEDROCK
          - BEACON
    
    creatures:
      enabled: true
      named: false          # Keep named entities
      drop_items: false
      stacked: true
      levelled: true
      ignore_models: true
      list_mode: true
      list:
        - BAT
        - ZOMBIE
        - SKELETON
        - SLIME
        - CREEPER
        - PHANTOM
    
    projectiles:
      enabled: true
      list_mode: true
      list:
        - EGG
        - SNOWBALL
        - ARROW
```

---

### 💥 ExplosionOptimizer

**Impact: 🔴 High**

Efficiently handles TNT and crystal explosions.

#### Configuration (`modules/ExplosionOptimizer.yml`)

```yaml
ExplosionOptimizer:
  enabled: true
  worlds:
    - '*'
  values:
    # Limit explosion power
    yield_limit:
      enabled: false
      default: 4.0
      per_entity:
        - "TNT:4.0"
        - "TNT_MINECART:4.0"
        - "CREEPER:3.0"
        - "FIREBALL:1.0"
        - "WITHER_SKULL:1.0"
        - "END_CRYSTAL:6.0"
    
    # Prevent chain reactions
    anti_chain:
      enabled: true
      prevent_tnt_chains: true
      prevent_creeper_chains: false
      prevent_crystal_chains: true
      prevent_block_ignition: true
      chain_radius: 8.0
      max_chain_size: 3
      chain_cooldown: 1000
    
    # Complete explosion management (use with caution!)
    management:
      enabled: false
      cancel_block_explosions: true
      cancel_creepers: false
      cancel_crystals: true
      cancel_fireballs: true
      cancel_tnt: true
      cancel_wither_skulls: true
      
      # Partial effects when disabled
      explosion_damage:
        enabled: false
        multiplier: 2.5
      explosion_sound:
        enabled: true
        volume: 1.0
      explosion_knockback:
        enabled: false
        multiplier: 0.6
```

---

### ⚡ RedstoneLimiter

**Impact: 🟡 Medium**

Detects and suppresses rapid-pulsing redstone clocks.

#### Configuration (`modules/RedstoneLimiter.yml`)

```yaml
RedstoneLimiter:
  enabled: true
  worlds:
    - '*'
  values:
    alerts: true
    
    ticks_limit:
      redstone: 1100        # Max ticks per chunk per second
      piston: 50            # Total pushed blocks
    
    break_block:
      redstone: false
      piston: false
    
    piston:
      push_blacklist:
        - SAND
        - RED_SAND
        - GRAVEL
    
    click_cooldown: 1500    # Cooldown for levers, buttons (ms)
```

---

### 🚂 HopperOptimizer

**Impact: 🟡 Medium**

Optimizes hopper performance with smart throttling.

#### Configuration (`modules/HopperOptimizer.yml`)

```yaml
HopperOptimizer:
  enabled: true
  worlds:
    - '*'
  values:
    smart_throttling: true
    
    chunk_limit:
      enabled: false
      limit: 16             # Max hoppers per chunk
    
    empty_hopper_optimization:
      enabled: true
      empty_check_delay: 100
    
    full_hopper_optimization:
      enabled: true
      full_check_delay: 80
    
    hopper_check_interval: 2000
    inactive_hopper_delay: 30000
```

---

### 🪂 AbilityLimiter

**Impact: 🟡 Medium**

Limits rapid Trident/Elytra usage to prevent excessive chunk loading.

#### Configuration (`modules/AbilityLimiter.yml`)

```yaml
AbilityLimiter:
  enabled: true
  worlds:
    - '*'
  values:
    elytra_boost:
      cooldown: 5
      speed_multiplier: 0.85
      additional_durability_loss: 5
    
    trident_riptide:
      cooldown: 3
      speed_multiplier: 0.85
      additional_durability_loss: 5
```

---

### 🚗 VehicleMotionReducer

**Impact: 🟡 Medium**

Optimizes boat and minecart collisions and movement logic.

#### Configuration (`modules/VehicleMotionReducer.yml`)

```yaml
VehicleMotionReducer:
  enabled: false            # Requires restart
  worlds:
    - '*'
  values:
    force_load: false
    
    minecart:
      enabled: true
      remove_chest: false   # Remove naturally generated minecarts
    
    boat:
      enabled: true
```

---

### 📝 ConsoleFilter

**Impact: 🔵 Visual**

Regex-based filtering to keep your server console clean.

#### Configuration (`modules/ConsoleFilter.yml`)

```yaml
ConsoleFilter:
  enabled: false
  worlds: []
  values:
    logs_limit: 10          # Max logs in /logs (-1 to disable)
    
    filter:
      enabled: false
      save_filtered: true
      error_filtering: false
      patterns:
        - '^<(([A-Za-z0-9_]{3,16}))> (.{0,})'  # Chat messages
        - '([A-Za-z0-9_]{3,16}) issued server command'  # Commands
        - 'Read timed out'
        - 'Connection reset'
```

---

### 🍃 InstantLeafDecay

**Impact: 🔵 Low**

Accelerates leaf decay after tree removal.

---

## ⚙️ Configuration

### Main Config (`config.yml`)

```yaml
main:
  prefix: "<gradient:#064FB4:#02276D>[SyncBoost]</gradient> "
  prefix_hover: true
  threads: 1
  monitor_interval: 5      # Metrics update interval (seconds)
  errors_reporter: true
  
  updater:
    enabled: true
    notify: true
  
  warnings: true
  bStats: true
  
  command:
    permission: "syncboost.command"
    aliases:
      - sb
  
  map:
    enabled: true
    interval: 3            # Map update interval (seconds)
```

### Language (`lang.yml`)

All messages support MiniMessage formatting with hex colors and gradients.

**Color Scheme:**
- Primary: `#064FB4` (Blue)
- Secondary: `#02276D` (Dark Blue)
- Accent: `#FFFFFF` (White)
- Background: `#000216` (Dark Navy)

---

## 🔗 Integrations

SyncBoost integrates with popular plugins:

| Plugin | Description |
| :--- | :--- |
| [PlaceholderAPI](https://www.spigotmc.org/resources/6245/) | Performance placeholders |
| [Spark](https://spark.lucko.me/) | Performance profiling compatibility |
| [WildStacker](https://bg-software.com/wildstacker/) | Stacked entity support |
| [RoseStacker](https://www.spigotmc.org/resources/82729/) | Stacked entity support |
| [UltimateStacker](https://songoda.com/product/16) | Stacked entity support |
| [ModelEngine](https://www.spigotmc.org/resources/79477/) | Custom model protection |
| [MythicMobs](https://mythiccraft.io/index.php?pages/mythicmobs/) | Custom mob protection |
| [LevelledMobs](https://www.spigotmc.org/resources/74304/) | Leveled mob support |

---

## 📊 PlaceholderAPI

| Placeholder | Description |
| :--- | :--- |
| `%syncboost_tps%` | Current Ticks Per Second |
| `%syncboost_mspt%` | Current Milliseconds Per Tick |
| `%syncboost_cpuprocess%` | Process CPU Usage |
| `%syncboost_cpusystem%` | System CPU Usage |
| `%syncboost_worldcleaner%` | Countdown to next world clean |

---

## 🖥️ GUI System

SyncBoost features a modern, card-based GUI system with:

### Main Menu
- **Performance Hub**: Real-time TPS, MSPT, CPU, RAM display
- **Module Browser**: Enable/disable modules
- **Chunk Analyzer**: Find problematic chunks
- **Memory Diagnostics**: Memory health analysis
- **Quick Actions**: Benchmark, Force GC, Clear entities

### Visual Features
- Rainbow animated borders
- Health-based side indicators (green/yellow/red)
- Glassmorphism decorations
- Color-coded status cards
- Progress bars for memory usage

### Chunk Analyzer GUI
- Color-coded chunk severity indicators
- Summary statistics
- One-click teleportation to problematic chunks
- Refresh button for real-time updates

### Memory Menu
- Memory health card with overall status
- Heap usage visualization
- GC overhead statistics
- Memory trend analysis
- Thread and warning cards
- Force GC button with feedback

---

## 🔧 Troubleshooting

### Common Issues

#### High MSPT Despite SyncBoost
1. Run `/syncboost benchmark` to check hardware
2. Use `/syncboost chunks` to find problematic chunks
3. Check `/syncboost memory` for memory issues
4. Enable more aggressive modules (increase limits)

#### Entities Not Being Removed
- Check entity whitelist in EntityLimiter
- Verify spawn reasons are configured
- Check if `protect_named/tamed/leashed` is blocking removal

#### Redstone Machines Breaking
- Increase `ticks_limit.redstone` in RedstoneLimiter
- Add specific blocks to piston push_blacklist
- Disable RedstoneLimiter for redstone-heavy worlds

#### Mob Farms Not Working
- Add farm mobs to MobAiReducer whitelist
- Adjust `creatures` limit in EntityLimiter
- Configure priority_high in Smart Mob Cap

### Overselling Detection

SyncBoost can detect when your hosting provider may be overselling resources:

- **CPU Issues**: Performance below expected thresholds
- **High Variance**: Indicates resource contention
- **Memory Bandwidth**: Issues with RAM access speed
- **RAM Overselling**: Memory allocation problems

Check status in the Main Menu Performance Hub or run `/syncboost benchmark`.

---

## ❓ FAQ

<details>
<summary><b>Why does SyncBoost recommend Java 21?</b></summary>
<p>Java 21 offers significant performance improvements. However, SyncBoost supports Java 17 for legacy compatibility.</p>
</details>

<details>
<summary><b>Will older Minecraft versions be supported?</b></summary>
<p>Yes! SyncBoost supports 1.17.1 - 1.21.4+. Even 1.16.5 is possible via manual build configuration.</p>
</details>

<details>
<summary><b>Is SyncBoost compatible with Folia?</b></summary>
<p>Yes! SyncBoost fully supports Folia's regionized multithreading. All optimization modules are compatible with Folia's architecture.</p>
</details>

<details>
<summary><b>What is the Abyss feature?</b></summary>
<p>The Abyss stores deleted items, which players can retrieve via /abyss command before it closes. This prevents accidental item loss during world cleaning.</p>
</details>

<details>
<summary><b>How does Smart Mob Cap work?</b></summary>
<p>Smart Mob Cap dynamically adjusts entity limits based on current TPS. When TPS drops, limits decrease to reduce server load. Priority settings ensure important entities (bosses, villagers, pets) are never removed.</p>
</details>

<details>
<summary><b>Can I use SyncBoost with other optimization plugins?</b></summary>
<p>Yes, but be careful of overlapping features. SyncBoost integrates well with Spark for profiling. Avoid running multiple entity limiter or AI optimization plugins simultaneously.</p>
</details>

---

## 📈 Usage Statistics

SyncBoost anonymously collects usage data via [bStats](https://bstats.org/plugin/bukkit/SyncBoost/29119) to help improve performance. You can disable this in `plugins/bStats/config.yml`.

![bStats](https://bstats.org/signatures/bukkit/SyncBoost.svg)

---

## 🔗 Links

- **Download**: [Modrinth](https://modrinth.com/plugin/syncboost)
- **Source Code**: [GitHub](https://github.com/Syncara-Host/SyncBoost)
- **Support**: [Discord](https://syncara.host/discord)
- **Issues**: [GitHub Issues](https://github.com/Syncara-Host/syncboost/issues)

---

## ⭐ Credits

SyncBoost is built upon the foundation of **[LagFixer](https://modrinth.com/plugin/lagfixer)** by **[Jenya705](https://github.com/Jenya705)**.

---

<div align="center">
  <p>Made with ❤️ by <b>Syncara Host</b></p>
  <p>© 2026 Syncara Host. All rights reserved.</p>
</div>
