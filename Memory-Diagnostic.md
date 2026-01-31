# 🧠 Memory Diagnostics

SyncBoost provides comprehensive memory analysis and leak detection.

---

## 📖 Overview

Memory Diagnostics helps you understand your server's memory usage, detect potential leaks, and optimize garbage collection.

---

## 🎮 Commands

| Command | Description |
| :--- | :--- |
| `/syncboost memory` | Quick memory summary |
| `/syncboost memory gui` | Open interactive GUI |
| `/syncboost memory gc` | Force garbage collection |
| `/syncboost memory listeners` | View plugin listener counts |

---

## 📊 Memory Summary

```
/syncboost memory
```

Output:
```
╔═══════════════════════════════════════════╗
║         MEMORY DIAGNOSTICS                ║
╠═══════════════════════════════════════════╣
║  Heap Used:    2.1 GB / 4.0 GB (52%)      ║
║  Heap Max:     4.0 GB                     ║
║  GC Overhead:  2.3% (Healthy)             ║
║  Memory Trend: Stable                     ║
║  Health Score: 85/100                     ║
╚═══════════════════════════════════════════╝
```

---

## 🖥️ Memory GUI

```
/syncboost memory gui
```

### Cards Displayed

| Card | Description |
| :--- | :--- |
| **Memory Health** | Overall status and health score |
| **Heap Usage** | Current memory consumption with bar |
| **GC Overhead** | Garbage collection impact |
| **Memory Trend** | Increasing/stable/decreasing |
| **Thread Count** | Active threads |
| **Warnings** | Any detected issues |

### Actions

| Button | Action |
| :--- | :--- |
| **Force GC** | Run garbage collection |
| **Refresh** | Update statistics |
| **Back** | Return to main menu |

---

## 🔍 Understanding Metrics

### Heap Usage

```
Heap Used: 2.1 GB / 4.0 GB (52%)
```

| Percentage | Status |
| :--- | :--- |
| <60% | 🟢 Healthy |
| 60-80% | 🟡 Moderate |
| >80% | 🔴 High (may trigger frequent GC) |

### GC Overhead

```
GC Overhead: 2.3%
```

Percentage of time spent in garbage collection.

| Overhead | Status | Meaning |
| :--- | :--- | :--- |
| <3% | 🟢 Healthy | Normal operation |
| 3-5% | 🟡 Elevated | Increasing memory pressure |
| >5% | 🔴 High | Frequent GC, may cause lag spikes |

### Memory Trend

| Trend | Meaning |
| :--- | :--- |
| **Stable** | Memory usage consistent |
| **Increasing** | Memory slowly leaking |
| **Decreasing** | Memory being freed |
| **Sawtooth** | Normal allocation/GC cycle |

---

## 🚨 Leak Detection

### What Memory Leaks Look Like

1. **Steadily Increasing Memory**
   - Memory grows over hours/days
   - Never returns to baseline
   - Eventually causes OutOfMemoryError

2. **Growing Thread Count**
   - Threads created but never terminated
   - Indicates plugin not cleaning up

3. **Listener Accumulation**
   - Plugin listeners increasing
   - Events registered but never unregistered

### Checking for Leaks

1. **Monitor Memory Trend**
   ```
   /syncboost memory
   ```
   
   Watch the trend over several hours.

2. **Check Listener Count**
   ```
   /syncboost memory listeners
   ```
   
   Look for unusually high counts.

3. **Track Thread Count**
   Check via GUI for growing thread numbers.

---

## 🗑️ Garbage Collection

### Force GC

```
/syncboost memory gc
```

or

```
/syncboost free
```

**Output:**
```
[SyncBoost] Forcing garbage collection...
[SyncBoost] Freed 512 MB of memory!
```

### When to Force GC

✅ **Do Use:**
- After major events (raids, etc.)
- Before expected player rush
- When memory is >80%

❌ **Don't Use:**
- Constantly (let JVM manage)
- During active gameplay (causes lag spike)
- More than once per minute

---

## 🔢 Health Score

The health score (0-100) is calculated from:

| Factor | Weight |
| :--- | :--- |
| Heap usage | 30% |
| GC overhead | 25% |
| Memory trend | 25% |
| Thread health | 20% |

| Score | Status |
| :--- | :--- |
| 80-100 | 🟢 Excellent |
| 60-80 | 🟡 Good |
| 40-60 | 🟠 Fair |
| <40 | 🔴 Poor |

---

## 📋 Plugin Listener Analysis

```
/syncboost memory listeners
```

Shows registered event listeners per plugin:

```
Plugin Listener Counts:
  EssentialsX: 45
  WorldGuard: 23
  SyncBoost: 12
  Vault: 8
  ...
```

### Interpreting Results

| Count | Status |
| :--- | :--- |
| <50 | Normal |
| 50-100 | Moderate |
| >100 | High (investigate) |

**High listener count may indicate:**
- Plugin not unregistering events
- Memory leak
- Inefficient plugin design

---

## 💡 Optimization Tips

### 1. Allocate Appropriate RAM

```bash
# Good
java -Xms4G -Xmx4G -jar server.jar

# Bad (too much or mismatched)
java -Xms1G -Xmx16G -jar server.jar
```

**Tip**: Set Xms equal to Xmx for consistent performance.

### 2. Use Aikar's Flags

```bash
java -Xms4G -Xmx4G -XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -jar server.jar
```

### 3. Remove Unused Plugins

Each plugin consumes memory. Remove plugins you don't need.

### 4. Monitor Regularly

Set a schedule to check memory health:
- Weekly: Full memory review
- Daily: Quick check via GUI
- During issues: Detailed analysis

---

## 🔧 Troubleshooting

### High Memory Usage

1. Force GC: `/syncboost memory gc`
2. Check for leaks via trend analysis
3. Review plugin listener counts
4. Consider removing memory-heavy plugins

### Frequent GC Pauses (Lag Spikes)

1. Increase heap size if possible
2. Use Aikar's GC flags
3. Reduce entity/chunk counts via SyncBoost modules

### OutOfMemoryError

1. Increase Xmx allocation
2. Identify memory leak source
3. Reduce world size/entities
4. Consider server upgrade

---

<div align="center">
  <a href="Home.md">← Back to Home</a> | <a href="Overselling-Detection.md">← Overselling Detection</a>
</div>
