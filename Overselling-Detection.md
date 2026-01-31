# 🔍 Overselling Detection

SyncBoost can detect when your hosting provider may be overselling resources.

---

## 📖 What is Overselling?

Overselling occurs when a hosting provider sells more resources than they actually have, relying on not all customers using their full allocation simultaneously. This can lead to:

- Inconsistent CPU performance
- Memory access delays
- Unexpected performance drops
- "Phantom lag" with no apparent cause

---

## 🔬 How SyncBoost Detects It

SyncBoost analyzes several metrics during benchmarks:

### CPU Analysis
| Indicator | Detection Method |
| :--- | :--- |
| Performance Below Threshold | CPU scores consistently lower than expected |
| High Variance | Performance fluctuates significantly between tests |
| Contention Patterns | Spikes of poor performance followed by normal |

### Memory Analysis
| Indicator | Detection Method |
| :--- | :--- |
| Bandwidth Issues | Memory access slower than expected |
| Allocation Delays | RAM operations taking longer than normal |
| Inconsistent Access | Variable memory performance |

---

## 🎮 Checking for Overselling

### Method 1: Startup Check

SyncBoost automatically checks on plugin startup. If issues are detected:

```
[SyncBoost] ⚠️ Resource Health Warning Detected!
[SyncBoost] Your hosting may be overselling resources.
[SyncBoost] Run /syncboost benchmark for detailed analysis.
```

### Method 2: Benchmark Command

Run a full analysis:

```
/syncboost benchmark
```

This will:
1. Run CPU stress tests
2. Measure memory bandwidth
3. Check performance consistency
4. Report any overselling indicators

### Method 3: GUI Indicator

Check the **Performance Hub** in the main menu (`/syncboost`):
- 🟢 Green: Resources appear healthy
- 🟡 Yellow: Minor concerns detected
- 🔴 Red: Significant overselling indicators

---

## 📊 Understanding Results

### Benchmark Output

```
╔═══════════════════════════════════════════════════╗
║           SYNCBOOST BENCHMARK RESULTS             ║
╠═══════════════════════════════════════════════════╣
║  CPU Score: 8,542 operations/ms                   ║
║  CPU Variance: 12.3% (WARNING)                    ║
║  Memory Bandwidth: 2.1 GB/s                       ║
║  Memory Variance: 5.2% (OK)                       ║
╠═══════════════════════════════════════════════════╣
║  OVERSELLING INDICATORS:                          ║
║  ⚠️ High CPU variance suggests resource           ║
║     contention with other customers.              ║
╚═══════════════════════════════════════════════════╝
```

### What Each Metric Means

| Metric | Good | Warning | Bad |
| :--- | :--- | :--- | :--- |
| CPU Variance | <5% | 5-15% | >15% |
| Memory Variance | <3% | 3-8% | >8% |
| CPU Score | Consistent | Drops occasionally | Unpredictable |

---

## 🚨 Warning Signs

### Definite Overselling Indicators

1. **High CPU Variance**
   - Performance swings wildly between tests
   - Suggests CPU is shared and contested

2. **Time-Based Performance Changes**
   - Server runs well at 3 AM, poorly at 8 PM
   - Other customers using resources during peak

3. **Phantom Lag Spikes**
   - TPS drops with no in-game cause
   - No timings report shows issues

### Possible Overselling Indicators

1. **Inconsistent Benchmarks**
   - Different results each time you test
   - Some tests perform well, others poorly

2. **Memory Bandwidth Issues**
   - RAM access slower than expected
   - May indicate shared memory bus

---

## 💡 What To Do If Overselling Is Detected

### 1. Verify the Issue

Run multiple benchmarks at different times:
- Morning
- Afternoon
- Evening/Night
- Weekend vs. Weekday

If results vary significantly by time, it's likely overselling.

### 2. Contact Your Host

Report the issue with evidence:
- Benchmark results
- Time stamps of poor performance
- Comparison with hosted specifications

### 3. Consider Migration

If the host can't resolve:
- Look for providers with "dedicated resources" or "no overselling" policies
- Consider VPS/dedicated options
- Check reviews for performance consistency

### 4. Optimize Despite Overselling

SyncBoost can help mitigate impact:
- Enable aggressive LagShield thresholds
- Use Smart Mob Cap for dynamic adjustment
- Lower entity limits during peak times

---

## 🏢 Recommended Hosting

> **Sponsored: [Syncara Host](https://syncara.host)**
> 
> - ✅ **No Overselling Policy** - Dedicated resources guaranteed
> - ✅ **Aikar Flags Optimized** - Best Java tuning
> - ✅ **Indonesia Location** - Low latency for SEA
> 
> Starting from Rp 50.000/month

---

## 📋 Interpreting Performance Hub

The main menu shows a resource health indicator:

| Status | Meaning |
| :--- | :--- |
| 🟢 **Healthy** | No overselling indicators |
| 🟡 **Caution** | Minor variance detected, monitor |
| 🔴 **Warning** | Significant overselling likely |
| ⚫ **Critical** | Severe resource issues |

---

## 🔧 Configuration

Overselling detection is automatic, but you can disable warnings:

```yaml
# config.yml
main:
  warnings: false   # Disable all warnings including overselling
```

---

## 📚 Additional Resources

- [Troubleshooting](Troubleshooting.md) - Performance issue solutions
- [FAQ](FAQ.md) - Common questions
- [Memory Diagnostics](Memory-Diagnostics.md) - Memory analysis

---

<div align="center">
  <a href="Home.md">← Back to Home</a>
</div>
