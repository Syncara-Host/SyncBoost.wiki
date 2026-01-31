# 🔑 Permissions

Complete permissions reference for SyncBoost.

---

## 📋 Permission Nodes

### Core Permissions

| Permission | Description | Default |
| :--- | :--- | :--- |
| `syncboost.admin` | Full access to all features | OP |
| `syncboost.command` | Basic command access | OP |
| `syncboost.abyss` | Access to /abyss command | Everyone |

### Command-Specific Permissions

| Permission | Command | Description |
| :--- | :--- | :--- |
| `syncboost.command.help` | `/sb help` | View help menu |
| `syncboost.command.monitor` | `/sb monitor` | View server stats |
| `syncboost.command.benchmark` | `/sb benchmark` | Run benchmarks |
| `syncboost.command.chunks` | `/sb chunks` | Chunk analysis |
| `syncboost.command.memory` | `/sb memory` | Memory diagnostics |
| `syncboost.command.map` | `/sb map` | Get performance map |
| `syncboost.command.clear` | `/sb clear` | Clear entities |
| `syncboost.command.free` | `/sb free` | Force GC |
| `syncboost.command.ping` | `/sb ping` | Check latency |
| `syncboost.command.reload` | `/sb reload` | Reload config |

### Notification Permissions

| Permission | Description |
| :--- | :--- |
| `syncboost.notify.update` | Receive update notifications |
| `syncboost.notify.redstone` | Receive redstone limiter alerts |
| `syncboost.notify.cleaner` | Receive world cleaner alerts |

---

## 🔧 Permission Setup

### Using LuckPerms

```bash
# Grant full admin access
/lp user <player> permission set syncboost.admin true

# Grant specific commands only
/lp user <player> permission set syncboost.command.monitor true
/lp user <player> permission set syncboost.command.ping true

# Create a moderator group
/lp creategroup syncboost-mod
/lp group syncboost-mod permission set syncboost.command.monitor true
/lp group syncboost-mod permission set syncboost.command.chunks true
/lp group syncboost-mod permission set syncboost.command.clear true
```

### Using PermissionsEx

```yaml
groups:
  admin:
    permissions:
      - syncboost.admin
  moderator:
    permissions:
      - syncboost.command.monitor
      - syncboost.command.chunks
      - syncboost.command.clear
```

### Using GroupManager

```yaml
groups:
  admin:
    permissions:
      - syncboost.admin
  helper:
    permissions:
      - syncboost.command.monitor
      - syncboost.command.ping
```

---

## 👥 Recommended Permission Setups

### Server Owner/Admin
```
syncboost.admin
```
Full access to everything.

### Senior Moderator
```
syncboost.command.monitor
syncboost.command.chunks
syncboost.command.memory
syncboost.command.clear
syncboost.command.ping
syncboost.notify.*
```
Can monitor and clean, but not configure.

### Junior Moderator
```
syncboost.command.monitor
syncboost.command.ping
syncboost.command.clear
```
Basic monitoring and cleaning only.

### Regular Player
```
syncboost.abyss
```
Only recover items from abyss.

---

## ⚙️ Custom Permission Configuration

You can change the base command permission in `config.yml`:

```yaml
main:
  command:
    permission: "myserver.lagfix"  # Custom permission
    aliases:
      - sb
      - optimize
```

---

## 📊 Permission Inheritance

Permissions follow this hierarchy:

```
syncboost.admin
  └── syncboost.command
        ├── syncboost.command.help
        ├── syncboost.command.monitor
        ├── syncboost.command.benchmark
        ├── syncboost.command.chunks
        ├── syncboost.command.memory
        ├── syncboost.command.map
        ├── syncboost.command.clear
        ├── syncboost.command.free
        ├── syncboost.command.ping
        └── syncboost.command.reload
```

> [!TIP]
> Granting `syncboost.admin` automatically grants all child permissions.

---

## 🚫 Denying Permissions

To explicitly deny a permission:

### LuckPerms
```bash
/lp user <player> permission set syncboost.command.reload false
```

### PermissionsEx
```yaml
permissions:
  - -syncboost.command.reload
```

---

## 🔒 Security Best Practices

1. **Never give `syncboost.admin` to regular players**
   - This allows config changes and reloads

2. **Limit `clear` access**
   - Can be used to grief by clearing legitimate entities

3. **Restrict `reload` strictly**
   - Only for trusted admins

4. **Use specific permissions**
   - Instead of wildcards, grant specific command access

---

<div align="center">
  <a href="Home.md">← Back to Home</a> | <a href="Commands.md">← Commands</a> | <a href="GUI-System.md">GUI System →</a>
</div>
