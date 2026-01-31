# 🖥️ GUI System

SyncBoost features a modern, card-based GUI system with stunning visual effects.

---

## 🎨 Design Features

### Visual Elements

| Feature | Description |
| :--- | :--- |
| **Rainbow Borders** | Animated rainbow effect on menu edges |
| **Glassmorphism** | Modern frosted glass decorations |
| **Health Indicators** | Color-coded status based on server health |
| **Card Layout** | Organized information cards |
| **Progress Bars** | Visual representation of usage stats |

### Color Scheme

| Status | Color | Meaning |
| :--- | :--- | :--- |
| 🟢 Green | Healthy | TPS > 19, Memory < 70% |
| 🟡 Yellow | Warning | TPS 15-19, Memory 70-85% |
| 🔴 Red | Critical | TPS < 15, Memory > 85% |

---

## 📱 Menu Overview

### Main Menu

Access with: `/syncboost` or `/sb`

```
╔══════════════════════════════════════════════╗
║  ◆ ◆ ◆       SYNCBOOST        ◆ ◆ ◆        ║
╠══════════════════════════════════════════════╣
║                                              ║
║  [Performance]  [Modules]   [Chunk Analyzer] ║
║      Hub          Menu           Menu        ║
║                                              ║
║  [Memory]      [Clear Menu]   [Settings]     ║
║   Health                                     ║
║                                              ║
╠══════════════════════════════════════════════╣
║  ◆ ◆ ◆ ◆ ◆ ◆ ◆ ◆ ◆ ◆ ◆ ◆ ◆ ◆ ◆ ◆           ║
╚══════════════════════════════════════════════╝
```

#### Cards:

1. **Performance Hub** 📊
   - Current TPS with color indicator
   - Memory usage with progress bar
   - CPU usage percentage
   - Resource health status (overselling indicator)

2. **Modules** 🧩
   - Opens module management menu
   - Toggle modules on/off

3. **Chunk Analyzer** 📍
   - Opens chunk analysis GUI
   - View problematic chunks

4. **Memory Health** 🧠
   - Opens memory diagnostics
   - View heap, GC stats, trends

5. **Clear Menu** 🗑️
   - Quick access to clear functions
   - Items, creatures, projectiles

6. **Settings** ⚙️
   - Quick configuration access

---

### Modules Menu

Manage all optimization modules:

```
╔══════════════════════════════════════════════╗
║             MODULE MANAGER                   ║
╠══════════════════════════════════════════════╣
║                                              ║
║  [MobAiReducer]  [EntityLimiter]  [LagShield]║
║    ✅ ENABLED      ✅ ENABLED      ✅ ENABLED ║
║                                              ║
║  [ChunkAnalyzer] [WorldCleaner]  [Explosion] ║
║    ✅ ENABLED      ✅ ENABLED     ❌ DISABLED ║
║                                              ║
║  [Redstone]      [Hopper]       [Ability]    ║
║    ✅ ENABLED      ✅ ENABLED     ✅ ENABLED  ║
║                                              ║
║  [Vehicle]       [Console]      [LeafDecay]  ║
║   ❌ DISABLED      ❌ DISABLED    ✅ ENABLED  ║
║                                              ║
╠══════════════════════════════════════════════╣
║         [← Back]              [Refresh]      ║
╚══════════════════════════════════════════════╝
```

- **Click** to toggle module on/off
- **Status updates** in real-time
- **Color coded** enabled (green) / disabled (red)

---

### Chunk Analyzer Menu

View and manage problematic chunks:

```
╔══════════════════════════════════════════════╗
║            CHUNK ANALYZER                    ║
╠══════════════════════════════════════════════╣
║  [Summary Card]                              ║
║  Total Chunks: 156 | Problem: 12             ║
╠══════════════════════════════════════════════╣
║                                              ║
║  🟢 Chunk (0, 5)   🟡 Chunk (12, -8)         ║
║  Score: 25         Score: 67                 ║
║  world             world                     ║
║                                              ║
║  🔴 Chunk (-4, 22) 🔴 Chunk (8, 15)          ║
║  Score: 145        Score: 189                ║
║  world_nether      world                     ║
║                                              ║
║  ⚫ Chunk (0, 0)                              ║
║  Score: 256 CRITICAL                         ║
║  world                                       ║
║                                              ║
╠══════════════════════════════════════════════╣
║  [← Back]    [Refresh]    [Scan All Worlds]  ║
╚══════════════════════════════════════════════╝
```

#### Severity Colors:
- 🟢 **Normal** (Score < 50) - No issues
- 🟡 **Warning** (Score 50-99) - Worth monitoring
- 🔴 **Danger** (Score 100-199) - Causing lag
- ⚫ **Critical** (Score 200+) - Severe impact

#### Features:
- **Click any chunk** to teleport
- **Hover** for detailed breakdown
- **Refresh** for real-time updates

---

### Memory Menu

Comprehensive memory diagnostics:

```
╔══════════════════════════════════════════════╗
║            MEMORY DIAGNOSTICS                ║
╠══════════════════════════════════════════════╣
║  [Memory Health]                             ║
║  Status: HEALTHY ████████░░ 78%              ║
║  Health Score: 85/100                        ║
╠══════════════════════════════════════════════╣
║                                              ║
║  [Heap Usage]        [GC Overhead]           ║
║  2.1GB / 4.0GB       2.3%                    ║
║  ████████████░░░░    Low                     ║
║                                              ║
║  [Memory Trend]      [Thread Count]          ║
║  ↗ Increasing        45 threads              ║
║  +12MB/min           Normal                  ║
║                                              ║
║  [Warnings]          [Listener Count]        ║
║  None                127 listeners           ║
║  ✅ All Clear        Normal                  ║
║                                              ║
╠══════════════════════════════════════════════╣
║  [← Back]    [Force GC]    [Detailed Report] ║
╚══════════════════════════════════════════════╝
```

#### Cards:
1. **Memory Health** - Overall status with score
2. **Heap Usage** - Current memory consumption
3. **GC Overhead** - Garbage collection impact
4. **Memory Trend** - Leak detection indicator
5. **Thread Count** - Active thread monitoring
6. **Warnings** - Active issues and alerts

#### Actions:
- **Force GC** - Run garbage collection with feedback
- **Detailed Report** - Full memory analysis in chat

---

### Abyss Menu

Recover deleted items:

```
╔══════════════════════════════════════════════╗
║              THE ABYSS                       ║
║           (Page 1 of 3)                      ║
╠══════════════════════════════════════════════╣
║                                              ║
║  [Diamond]  [Iron Sword] [Cobblestone x64]   ║
║  [Gold Ore] [Apple x16]  [Arrow x32]         ║
║  [Leather]  [Book]       [Coal x48]          ║
║                                              ║
║  ... more items ...                          ║
║                                              ║
╠══════════════════════════════════════════════╣
║  [← Previous]            [Next →]            ║
╚══════════════════════════════════════════════╝
```

- **Click items** to recover to inventory
- **Paginated** for many items
- **Time limited** - closes after configurable period

---

## 🎮 GUI Navigation

### Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `ESC` | Close menu |
| `Click` | Select/activate |
| `Shift+Click` | Quick action (where applicable) |

### Common Buttons

| Button | Function |
| :--- | :--- |
| `← Back` | Return to previous menu |
| `Refresh` | Update current view |
| `Close` | Exit GUI |

---

## 🎨 Animation Effects

### Rainbow Border
The menu border cycles through rainbow colors smoothly, creating an elegant visual effect.

### Health Pulsing
Status indicators pulse gently based on server health:
- Slow pulse = Healthy
- Fast pulse = Warning/Critical

### Progress Bars
Memory and TPS bars animate smoothly when values change.

---

## ⚙️ GUI Configuration

Some GUI elements can be customized in module configs:

```yaml
# ChunkAnalyzer.yml
values:
  top_chunks_limit: 10  # How many chunks to show in GUI
```

---

## 📱 Responsive Design

The GUI adapts to different inventory sizes:
- **Main Menu**: 27 slots (3 rows)
- **Modules Menu**: 45 slots (5 rows)
- **Chunk Analyzer**: 54 slots (6 rows)
- **Abyss**: Dynamic based on items

---

<div align="center">
  <a href="Home.md">← Back to Home</a> | <a href="Permissions.md">← Permissions</a> | <a href="modules/MobAiReducer.md">Modules →</a>
</div>
