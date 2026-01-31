# 📖 Commands Reference

Complete command reference for SyncBoost.

---

## 🎮 Main Command

**Primary:** `/syncboost`  
**Alias:** `/sb`

All commands require the `syncboost.admin` permission by default.

---

## 📋 Command List

### Core Commands

| Command | Description | Usage |
| :--- | :--- | :--- |
| `/syncboost` | Opens the main GUI menu | `/sb` |
| `/syncboost help` | Shows all available commands | `/sb help` |
| `/syncboost reload` | Reloads all configuration files | `/sb reload` |

---

### Monitoring Commands

| Command | Description | Usage |
| :--- | :--- | :--- |
| `/syncboost monitor` | Real-time server statistics | `/sb monitor` |
| `/syncboost benchmark` | CPU/RAM stress test | `/sb benchmark` |
| `/syncboost ping [player]` | Check player latency | `/sb ping` or `/sb ping Steve` |

#### Monitor Output
```
╔══════════════════════════════════════╗
║         SyncBoost Monitor            ║
╠══════════════════════════════════════╣
║  TPS: 20.0 ████████████████████ 100% ║
║  MSPT: 12.5ms                        ║
║  CPU: 45%                            ║
║  RAM: 2.1GB / 4.0GB (52%)            ║
╚══════════════════════════════════════╝
```

---

### Analysis Commands

| Command | Description | Usage |
| :--- | :--- | :--- |
| `/syncboost chunks` | Opens chunk analyzer GUI | `/sb chunks` |
| `/syncboost chunks <world>` | Analyze specific world | `/sb chunks world_nether` |
| `/syncboost memory` | Memory usage summary | `/sb memory` |
| `/syncboost memory gui` | Opens memory diagnostics GUI | `/sb memory gui` |
| `/syncboost memory gc` | Force garbage collection | `/sb memory gc` |
| `/syncboost memory listeners` | Show plugin listener counts | `/sb memory listeners` |

---

### Utility Commands

| Command | Description | Usage |
| :--- | :--- | :--- |
| `/syncboost map` | Get live performance map | `/sb map` |
| `/syncboost free` | Force garbage collection | `/sb free` |

#### Map Item
The map item displays a live graph of:
- TPS history
- MSPT spikes
- Server health trend

Hold the map to see real-time updates!

---

### Cleaning Commands

| Command | Description | Usage |
| :--- | :--- | :--- |
| `/syncboost clear items` | Remove dropped items | `/sb clear items` |
| `/syncboost clear creatures` | Remove specified creatures | `/sb clear creatures` |
| `/syncboost clear projectiles` | Remove projectiles | `/sb clear projectiles` |

#### Clear Output
```
[SyncBoost] Successfully removed:
  • 156 items
  • 42 creatures  
  • 23 projectiles
```

---

### Abyss Commands

| Command | Description | Usage |
| :--- | :--- | :--- |
| `/abyss` | Open abyss inventory | `/abyss` |

> [!NOTE]
> The Abyss stores items deleted by WorldCleaner. Players can recover their items before the abyss closes.

---

## 🔐 Permissions

| Permission | Description | Default |
| :--- | :--- | :--- |
| `syncboost.admin` | Access to all commands | OP |
| `syncboost.command` | Basic command access | OP |
| `syncboost.abyss` | Access to /abyss | Everyone |

### Custom Permission Setup

You can change the command permission in `config.yml`:

```yaml
main:
  command:
    permission: "syncboost.command"
    aliases:
      - sb
      - boost
      - lagfix
```

---

## 💡 Command Examples

### Daily Maintenance Routine
```bash
# Check server health
/sb monitor

# Analyze problem areas
/sb chunks

# Clear unnecessary entities
/sb clear items
/sb clear creatures

# Free up memory
/sb free
```

### Troubleshooting Low TPS
```bash
# Get detailed stats
/sb monitor

# Find lag sources
/sb chunks world

# Check memory status
/sb memory

# Run hardware benchmark
/sb benchmark
```

### After Major Event
```bash
# Mass cleanup after event
/sb clear items
/sb clear projectiles
/sb clear creatures

# Force memory cleanup
/sb memory gc
```

---

## 🎛️ Command Flags

Some commands support additional flags:

### Benchmark
```bash
/sb benchmark          # Standard benchmark
/sb benchmark full     # Extended benchmark with more tests
```

### Memory
```bash
/sb memory             # Quick summary
/sb memory detailed    # Full memory report
/sb memory gc          # Force GC and show freed memory
/sb memory listeners   # Plugin listener analysis
/sb memory gui         # Open interactive GUI
```

---

## ⚠️ Important Notes

1. **All commands require OP or permission** by default
2. **Reload command** requires no players using GUI
3. **Clear commands** respect module configurations
4. **Benchmark** may cause brief TPS drop during execution
5. **Force GC** should not be spammed (once per minute recommended)

---

## 📊 Tab Completion

SyncBoost provides full tab completion for all commands:

```
/sb <TAB>
→ help, monitor, benchmark, chunks, memory, map, free, clear, ping, reload

/sb clear <TAB>
→ items, creatures, projectiles

/sb chunks <TAB>
→ [world names]

/sb memory <TAB>
→ gc, gui, listeners
```

---

<div align="center">
  <a href="Home.md">← Back to Home</a> | <a href="Permissions.md">Permissions →</a>
</div>
