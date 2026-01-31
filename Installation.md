# 🚀 Installation

This guide will help you install SyncBoost on your Minecraft server.

---

## 📋 Requirements

Before installing, make sure your server meets these requirements:

| Requirement | Minimum | Recommended |
| :--- | :--- | :--- |
| **Java** | 17 | 21 |
| **Minecraft** | 1.17.1 | 1.20.4+ |
| **RAM** | 2GB | 4GB+ |
| **Server Software** | Spigot | Paper/Purpur |

### Supported Server Software
- ✅ Spigot
- ✅ Paper (Recommended)
- ✅ Purpur
- ✅ Pufferfish
- ✅ Folia
- ✅ Any Paper/Spigot fork

---

## 📦 Step-by-Step Installation

### Step 1: Download SyncBoost

Download the latest version from [Modrinth](https://modrinth.com/plugin/syncboost):

```
https://modrinth.com/plugin/syncboost
```

> [!TIP]
> Always download from the official Modrinth page to ensure you get the latest, safe version.

### Step 2: Stop Your Server

Before installing any plugin, always stop your server first:

```bash
stop
```

Or use your hosting panel's stop button.

### Step 3: Upload the Plugin

1. Navigate to your server's `plugins/` folder
2. Upload `SyncBoost.jar` to this folder
3. Your structure should look like:
   ```
   server/
   ├── plugins/
   │   └── SyncBoost.jar   ← Place here
   ├── world/
   └── server.jar
   ```

### Step 4: Start Your Server

Start your server normally. SyncBoost will:
1. Generate default configuration files
2. Load all modules with default settings
3. Display startup information in console

### Step 5: Verify Installation

Check that SyncBoost is working:

```
/syncboost
```

You should see the main GUI menu open.

---

## 📁 Generated Files

After first startup, SyncBoost creates these files:

```
plugins/SyncBoost/
├── config.yml              # Main plugin settings
├── lang.yml                # Message customization
├── errors/                 # Error logs (if any)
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

## 🔄 Updating SyncBoost

To update SyncBoost:

1. **Stop** your server
2. **Delete** the old `SyncBoost.jar`
3. **Upload** the new `SyncBoost.jar`
4. **Start** the server

> [!NOTE]
> Your configuration files are preserved during updates. New options will be added automatically.

### Automatic Update Notifications

SyncBoost can notify you when updates are available:

```yaml
# config.yml
main:
  updater:
    enabled: true
    notify: true  # Notifies OPs on join
```

---

## 🐧 Platform-Specific Instructions

### Linux/Ubuntu
```bash
cd /path/to/server/plugins
wget https://modrinth.com/plugin/syncboost/latest/download -O SyncBoost.jar
```

### Windows
1. Open your server's `plugins` folder
2. Copy `SyncBoost.jar` into it
3. Restart the server

### Pterodactyl Panel
1. Go to File Manager
2. Navigate to `/plugins/`
3. Upload `SyncBoost.jar`
4. Restart server from Console tab

### Multicraft
1. Go to Files → FTP File Access
2. Navigate to `plugins/`
3. Upload the jar file
4. Restart from main panel

---

## ❌ Common Installation Issues

### Plugin Not Loading

**Check Java version:**
```bash
java -version
```
Must be Java 17 or higher.

**Check console for errors:**
Look for `[SyncBoost]` messages in startup log.

### Permission Errors

Make sure the jar file has correct permissions:
```bash
chmod 644 plugins/SyncBoost.jar
```

### Conflicts with Other Plugins

SyncBoost may conflict with:
- Other lag fix plugins (EntityClearer, ClearLagg)
- Other AI optimization plugins

Disable duplicate features to avoid conflicts.

---

## ➡️ Next Steps

Once installed, continue to:
- [⚡ Quick Start](Quick-Start.md) - Configure SyncBoost in 5 minutes
- [⚙️ Configuration](Configuration.md) - Detailed configuration guide
- [📖 Commands](Commands.md) - Learn all available commands

---

<div align="center">
  <a href="Home.md">← Back to Home</a>
</div>
