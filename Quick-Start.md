# ⚡ Quick Start Guide

Get SyncBoost up and running in 5 minutes!

---

## 🎯 Step 1: Open the Main Menu

After installation, run:

```
/syncboost
```

or use the shorter alias:

```
/sb
```

This opens the main GUI where you can access all features.

---

## 📊 Step 2: Check Server Performance

Click on **Performance Hub** or run:

```
/syncboost monitor
```

This shows you:
- **TPS** - Ticks Per Second (target: 20)
- **MSPT** - Milliseconds Per Tick (target: <50)
- **CPU** - Server CPU usage
- **RAM** - Memory usage

> [!TIP]
> Healthy TPS is 19.5-20. If your TPS is below 18, you need optimization!

---

## 🔍 Step 3: Run a Benchmark

Test your hardware performance:

```
/syncboost benchmark
```

This will:
1. Measure CPU performance
2. Test memory bandwidth
3. Detect potential overselling issues
4. Give you a performance score

---

## 📊 Step 4: Analyze Problematic Chunks

Find chunks causing lag:

```
/syncboost chunks
```

Or specify a world:

```
/syncboost chunks world
```

The analyzer will show:
- High entity count chunks
- Tile entity concentrations
- Redstone activity hotspots

Click on any chunk to teleport and investigate!

---

## 🧠 Step 5: Check Memory Health

Analyze memory usage:

```
/syncboost memory
```

Or open the GUI:

```
/syncboost memory gui
```

This shows:
- Heap usage
- GC overhead
- Memory trends
- Potential leak detection

---

## ⚙️ Step 6: Configure Modules

### Via GUI
1. Open `/syncboost`
2. Click on **Modules**
3. Toggle modules on/off

### Via Config Files
Edit files in `plugins/SyncBoost/modules/`:

```yaml
# Example: EntityLimiter.yml
EntityLimiter:
  enabled: true
  values:
    creatures: 15    # Adjust based on your needs
    smart_cap:
      enabled: true  # Enable dynamic limits
```

---

## 🚀 Recommended First-Time Setup

### For Survival Servers

| Module | Recommended Setting |
| :--- | :--- |
| MobAiReducer | ✅ Enabled |
| EntityLimiter | ✅ Enabled, creatures: 15 |
| LagShield | ✅ Enabled |
| WorldCleaner | ✅ Enabled, interval: 600 |
| ChunkAnalyzer | ✅ Enabled |

### For Minigame/Lobby Servers

| Module | Recommended Setting |
| :--- | :--- |
| MobAiReducer | ⚠️ Careful with boss mobs |
| EntityLimiter | ✅ Enabled, lower limits |
| ConsoleFilter | ✅ Enable for clean logs |
| WorldCleaner | ✅ Frequent clearing |

### For Redstone/Technical Servers

| Module | Recommended Setting |
| :--- | :--- |
| RedstoneLimiter | ⚠️ Increase limits or disable |
| HopperOptimizer | ✅ Enabled carefully |
| ExplosionOptimizer | ⚠️ May affect TNT machines |

---

## 📋 Quick Command Reference

| Command | What it does |
| :--- | :--- |
| `/sb` | Open main menu |
| `/sb monitor` | Real-time stats |
| `/sb benchmark` | Hardware test |
| `/sb chunks` | Find lag chunks |
| `/sb memory` | Memory analysis |
| `/sb clear items` | Clear ground items |
| `/sb free` | Force garbage collection |
| `/sb reload` | Reload configs |

---

## ✅ Verification Checklist

Before going live, verify:

- [ ] TPS is stable at 19.5+
- [ ] No error messages in console
- [ ] Important entities aren't being removed
- [ ] Farms are still functional
- [ ] Redstone machines still work
- [ ] Players can still use elytra/tridents

---

## 🔧 Quick Fixes

### TPS Still Low?
1. Run `/sb chunks` and fix problematic chunks
2. Enable Smart Mob Cap in EntityLimiter
3. Lower entity limits
4. Enable more LagShield thresholds

### Mobs Disappearing?
1. Add to EntityLimiter whitelist
2. Check WorldCleaner creature list
3. Enable `protect_named` in Smart Mob Cap

### Redstone Breaking?
1. Increase `ticks_limit.redstone` in RedstoneLimiter
2. Add blocks to piston blacklist
3. Exclude redstone-heavy worlds

---

## ➡️ Next Steps

Now that you're set up:
- [⚙️ Configuration](Configuration.md) - Fine-tune your settings
- [🧩 Modules](Home.md#modules) - Learn about each module
- [🔧 Troubleshooting](Troubleshooting.md) - Solve common issues

---

<div align="center">
  <a href="Home.md">← Back to Home</a> | <a href="Installation.md">← Installation</a> | <a href="Configuration.md">Configuration →</a>
</div>
