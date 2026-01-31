# 📊 PlaceholderAPI

SyncBoost provides placeholders for displaying performance metrics.

---

## 📋 Requirements

To use SyncBoost placeholders, you need:
- [PlaceholderAPI](https://www.spigotmc.org/resources/6245/) installed

No additional expansion download is needed - SyncBoost registers placeholders automatically.

---

## 🏷️ Available Placeholders

| Placeholder | Description | Example Output |
| :--- | :--- | :--- |
| `%syncboost_tps%` | Current server TPS | `19.8` |
| `%syncboost_mspt%` | Milliseconds per tick | `12.5` |
| `%syncboost_cpuprocess%` | Process CPU usage (%) | `45` |
| `%syncboost_cpusystem%` | System CPU usage (%) | `23` |
| `%syncboost_worldcleaner%` | Seconds until next clean | `120` |

---

## 📖 Placeholder Details

### TPS (Ticks Per Second)

```
%syncboost_tps%
```

Returns the current server TPS.

| Value | Meaning |
| :--- | :--- |
| 20.0 | Perfect |
| 18-20 | Good |
| 15-18 | Moderate lag |
| <15 | Significant lag |

**Use Case**: Display server health on scoreboard.

---

### MSPT (Milliseconds Per Tick)

```
%syncboost_mspt%
```

Returns how long each tick takes to process.

| Value | Meaning |
| :--- | :--- |
| <20ms | Excellent |
| 20-50ms | Good |
| >50ms | Causes TPS drop |

**Use Case**: Detect tick lag spikes.

---

### CPU Process Usage

```
%syncboost_cpuprocess%
```

Returns the Minecraft server process CPU usage percentage.

**Use Case**: Monitor server resource consumption.

---

### CPU System Usage

```
%syncboost_cpusystem%
```

Returns the total system CPU usage percentage.

**Use Case**: Detect if other processes are competing for resources.

---

### WorldCleaner Countdown

```
%syncboost_worldcleaner%
```

Returns seconds remaining until the next WorldCleaner run.

**Use Case**: Let players know when cleanup is coming.

---

## 💡 Usage Examples

### Scoreboard Plugin (e.g., TAB, Scoreboard-r)

```yaml
scoreboard:
  title: "&b&lServer Stats"
  lines:
    - ""
    - "&aTPS: &f%syncboost_tps%"
    - "&aMSPT: &f%syncboost_mspt%&7ms"
    - "&aCPU: &f%syncboost_cpuprocess%&7%"
    - ""
    - "&eCleanup in: &f%syncboost_worldcleaner%&7s"
```

### Chat Format (EssentialsX)

```yaml
format: '[TPS:{syncboost_tps}] {DISPLAYNAME}: {MESSAGE}'
```

### Hologram (HolographicDisplays/DecentHolograms)

```yaml
lines:
  - "&6&lServer Performance"
  - "&7TPS: &a%syncboost_tps%"
  - "&7MSPT: &a%syncboost_mspt%ms"
  - "&7CPU: &a%syncboost_cpuprocess%%"
```

### BossBar (BossBarAPI/CMI)

```yaml
bossbar:
  text: "&eTPS: %syncboost_tps% | MSPT: %syncboost_mspt%ms"
```

### Tab List (TAB plugin)

```yaml
header: |
  &b&lMy Server
  &7TPS: &a%syncboost_tps% &8| &7MSPT: &a%syncboost_mspt%ms
```

---

## 🎨 Formatting Tips

### Color-Coded TPS

Using JavaScript in DeluxeMenus or similar:
```javascript
%javascript_
if (%syncboost_tps% >= 19) return "&a" + %syncboost_tps%;
else if (%syncboost_tps% >= 15) return "&e" + %syncboost_tps%;
else return "&c" + %syncboost_tps%;
%
```

### Rounded Values

Some plugins support built-in rounding:
```
%syncboost_tps:1%     // One decimal place
%syncboost_tps:0%     // No decimal places
```

---

## 🔧 Troubleshooting

### Placeholders Not Working

1. **Check PlaceholderAPI is installed**
   ```
   /papi list
   ```
   Should show `SyncBoost` in the list.

2. **Reload PlaceholderAPI**
   ```
   /papi reload
   ```

3. **Verify SyncBoost is loaded**
   ```
   /plugins
   ```

### Placeholder Shows as Text

**Cause**: The plugin you're using doesn't support PlaceholderAPI.

**Fix**: Check the plugin's documentation for PlaceholderAPI support.

### Values Not Updating

**Cause**: Update interval may be configured low.

**Check**: In `config.yml`:
```yaml
main:
  monitor_interval: 5   # Update every 5 seconds
```

---

## 📝 Using in Lang.yml

You can use PlaceholderAPI placeholders in SyncBoost messages:

```yaml
# lang.yml
messages:
  example: "Server TPS is <papi:syncboost_tps>!"
```

Format: `<papi:placeholder_without_percent>`

---

## 🔗 Related

- [Integrations](Integrations.md) - All plugin integrations
- [Configuration](Configuration.md) - Configure update intervals
- [PlaceholderAPI Wiki](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki)

---

<div align="center">
  <a href="Home.md">← Back to Home</a> | <a href="Integrations.md">← Integrations</a>
</div>
