# 🎥 KBReplay
*Developed by Zenologia - commissioned by linnwyn from* [DevRoom](https://discord.gg/M5b6JWcceP)

**Note: This is only public documenation.  The code is private.**

KBReplay listens for Grim flag detections and automatically records the flagged player's session using AdvancedReplay (API integration or command fallback). It persists replay metadata to a database (SQLite or MySQL), publishes start/finish events over Redis for cross-server systems, and provides an in-game GUI and command suite for viewing, playback, and managing replays.  
Built to be lightweight, reliable, and easy to integrate with moderation/anti-cheat workflows.

## What it does (and doesn’t) do

- ✅ Automatically starts/stops replay recording when a Grim flag detection occurs.
- ✅ Records replay metadata (owner, timestamps, duration, server) to persistent storage (SQLite or MySQL).
- ✅ Publishes start/finish events over Redis (pub/sub) for external listeners / cross-server orchestration.
- ✅ Integrates with AdvancedReplay via API when available, falls back to command-based control when necessary.
- ✅ In-game GUI for browsing and previewing saved replays (configurable).
- ❌ Not a replacement for full moderation tooling — it focuses on reliable capture + storage and integration hooks.
- ❌ Does not host replays externally — it records and manages metadata; replay files/streams are handled by AdvancedReplay.

---

## ⚙️ FEATURES
- 🎯 Automatic recording triggered by Grim flag detections
- 🔁 API-first integration with AdvancedReplay (command fallback available)
- 🗄️ Persistent replay metadata storage (SQLite included; MySQL supported)
- 🔔 Redis pub/sub events for start/finish (easy integration with other services)
- 🧭 In-game GUI for browsing replays and quick playback
- 🛠️ Admin commands for manual recording, playback, deletion, and metadata inspection
- 🧹 Configurable retention / auto-cleanup policies for old replays
- 🔐 Fine-grained permission nodes for staff workflows
- ⚡ Minimal performance overhead; non-blocking database operations where possible

---

## Requirements
- Paper (recommended) / Purpur / compatible server
- Java 21
- AdvancedReplay (required for full replay functionality; plugin should be present for API mode)
- Redis (optional but recommended for cross-server event propagation)
- SQLite (included) or MySQL (optional; configure in `config.yml`)

---

## Optional dependencies
- Any permissions plugin (for fine-grained command access)
- Redis server (for pub/sub integration)
- External monitoring / ingestion services that subscribe to Redis events

---

## Installation

1. Drop `KBReplay.jar` into your server's `plugins/` folder.
2. Start the server once to auto-generate configuration and data files.
3. Edit `config.yml` to configure:
   - Storage backend (SQLite/MySQL)
   - Redis connection (if using pub/sub)
   - AdvancedReplay integration mode and command fallback
   - Retention / cleanup policy
   - Permissions and GUI options
4. Reload or restart:
```
/kbreplay reload
```
Note: If you change storage types, restart the whole server (changing storage at runtime is unsupported).

---

## Configuration (`config.yml`)

Example (representative excerpt):
```yaml
# KBReplay configuration 
serverId: "survival-1"

# How long (seconds) to record after a Grim flag triggers a recording
recordingSeconds: 60

# If TPS falls below this value recordings will be canceled
tpsCancelThreshold: 18.0

# How often to check active recordings (ticks). 20 = 1 second.
recordingPollTicks: 20

advancedreplay:
  # API | COMMAND
  control: "COMMAND"
  # In COMMAND mode, KBReplay starts a session with this duration and stops it manually
  # to support extension (sliding window). Must be >= recordingSeconds.
  commandModeSessionDurationSeconds: 3600
  # Root directory where AdvancedReplay stores replays. Used for locating/hash/delete.
  replayRootPath: "plugins/AdvancedReplay/replays"
  # If true, KBReplay will attempt to stop with "-force" (when command supports it).
  stopForce: true
  # Delta-mode detection: KBReplay will scan AdvancedReplay config for "delta" keys and log status.
  deltaMode:
    enabled: true

database:
  # sqlite | mysql
  type: "sqlite"
  sqlite:
    file: "kbreplay.db"
  mysql:
    host: "172.18.0.1" # Default IP is internal IP of Pterodactyl game panel.  Adjust as deeded.
    port: 3306
    database: "kbreplay"
    username: "root"
    password: "change_me"
    useSSL: false
    parameters: "useUnicode=true&characterEncoding=utf8&serverTimezone=UTC"

redis:
  enabled: true
  host: "172.18.0.1" # Default IP is internal IP of Pterodactyl game panel.  Adjust as deeded.
  port: 6379
  username: ""
  password: ""
  ssl: false
  channel: "kbreplay:events"
  # connection timeouts (ms)
  connectTimeoutMs: 3000
  soTimeoutMs: 3000

retention:
  days: 7
  # Daily purge time in UTC (HH:mm)
  dailyPurgeTimeUtc: "04:00"
  # Startup recovery: rows in RECORDING older than this are treated as crashed and cleaned up.
  staleRecordingMinutes: 5

logging:
  level: "INFO" # ERROR, WARN, INFO, DEBUG

# ==========================================================
# GRIM flag -> recording trigger configuration
#
# Control which Grim flags will start (or extend) a KBReplay recording.
#
# enabled-categories:
#    - High-level categories (case-insensitive). Selecting a main category
#      will include all subcategories (matching is substring-based against
#      the check's fully-qualified class name and check name).
#
# Use "ALL" to enable all categories.
# ==========================================================
grim:
  # List of categories which should cause a replay recording when a Grim flag is raised.
  # Valid category names (case-insensitive):
  # Aim, BadPackets, Baritone, Breaking, Chat, Combat, Crash, Elytra,
  # Exploit, GroundSpoof, Misc, Movement, MultiActions, PacketOrder, Prediction,
  # Scaffolding, Sprint, Timer, Vehicle, Velocity
  enabled-categories:
    - Aim
    - BadPackets
    - Baritone
    - Breaking
    - Chat
    - Combat
    - Crash
    - Elytra
    - Exploit
    - GroundSpoof
    - Misc
    - Movement
    - MultiActions
    - PacketOrder
    - Prediction
    - Scaffolding
    - Sprint
    - Timer
    - Vehicle
    - Velocity

messages:
# Use & color codes; the Messages class converts & -> section colors.

no-permission: "&cYou do not have permission."
replay-started: "&aReplay recording started for &e%player%&a (ID: &f%replayId%&a)."
replay-finished: "&aReplay finished (ID: &f%replayId%&a)."
replay-canceled-tps: "&eReplay canceled due to low TPS (ID: &f%replayId%&e)."
replay-deleted: "&cReplay deleted (ID: &f%replayId%&c)."
purge-summary: "&aPurge complete. Deleted &e%count%&a replays."
reload-complete: "&aKBReplay reloaded."
error-generic: "&cAn error occurred. Check console for details."

# Search/chat prompt - single controlling line used for both GUI lore and chat prompt
search.instructions: "&eKBReplay » &7Please type the player name to search in chat. Type 'cancel' to abort."
# Message shown when search is cancelled by user
search.cancelled: "&eKBReplay » &7Search cancelled."
# Display name for the GUI search item
search.item-name: "&eSearch by player"

# GUI strings
gui-title: "&8KBReplay &7(Page %page%)"
gui-item-name: "&b%player% &7(&f%replayId%&7)"
gui-item-lore:
  - "&7Server: &f%serverId%"
  - "&7Created: &f%createdAt%"
  - "&7Check: &f%grimCheck% &7VL:&f %grimVl%"
  - "&7Duration: &f%duration%s &7Status: &f%status%"
  - ""
  - "&aLeft-click: View"
  - "&cRight-click: Delete"
gui-prev: "&ePrevious"
gui-next: "&eNext"
```

### Notes on configuration
- `advanced_replay.use_api` prefers an API integration with AdvancedReplay; if unavailable the plugin can run configured commands (useful for servers without direct API access).
- `redis.channel_prefix` is prepended to published channels; events are published as JSON on `{prefix}start` and `{prefix}finish`.
- Retention settings allow space-bound or time-bound pruning of stored metadata.

---

## Commands

| Command | Description | Permission |
|---|---:|---|
| `/kbreplay` (alias: `/kbr`) | With no args, opens the KBReplay GUI (players only). Console shows usage. | `kbreplay.view` |
| `/kbreplay gui [page]`<br>`/kbreplay gui <player> [page]` | Open the in-game GUI. Supports page numbers and player name filters (player names may contain spaces; last token can be a page number). Players only. | `kbreplay.view` |
| `/kbreplay view <replayId>` | Play a stored replay by delegating to AdvancedReplay (`replay play <replayId>`). Inserts an audit VIEW row. Players only. | `kbreplay.view` |
| `/kbreplay delete <replayId>` | Delete a replay (files + DB row) and insert an audit DELETE row. Runs asynchronously and notifies the player on completion. Players only. | `kbreplay.delete` |
| `/kbreplay purge` | Trigger the plugin's purge/retention routine (runs the configured purge hook). | `kbreplay.admin` |
| `/kbreplay reload` | Reload configuration (runs the configured reload hook) and send the configured reload-complete message. | `kbreplay.admin` |

Notes:
- `/kbreplay view` delegates to AdvancedReplay by performing `replay play <replayId>` as the player, so playback requires AdvancedReplay to provide that command.
- Tab-completion:
  - First-argument suggestions: `gui`, `view`, `delete`, `purge`, `reload`.
  - For `/kbreplay gui <player>` the second-argument tab-completes online player names.

## Permissions

| Node | Default | Effect |
|---|---:|---|
| `kbreplay.view` | op | View, browse and play replays; opens GUI |
| `kbreplay.delete` | op | Delete replay entries (files + DB) |
| `kbreplay.admin` | op | Administrative actions: purge & reload |
| `kbreplay.bypass` | false | Exempt from recording triggers (used by integration/filters) |

Message keys referenced by commands (see messages config):
- `no-permission` — shown when a player lacks required permission
- `replay-deleted` — shown to confirm successful delete
- `reload-complete` — shown when a reload finishes

---

## Events & Integration

KBReplay publishes lightweight JSON events over Redis when recordings start and finish:

- Channel: `<channel_prefix>start`
  - Payload example:
  ```json
  {
    "replay_id": "uuid",
    "player": "SomePlayer",
    "player_uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "server": "lobby-1",
    "timestamp": 1670000000000
  }
  ```

- Channel: `<channel_prefix>finish`
  - Payload includes duration, replay id, and recorded metadata.

These events are suitable for automation (alerts, cross-server GUI updates, external moderation dashboards).

AdvancedReplay integration:
- If `use_api: true` and AdvancedReplay is present, KBReplay will call the API to start/stop recordings and to request playback.
- If API integration is not available, configured `start_command` / `stop_command` are executed as console commands as a fallback.

---

## Troubleshooting

- Recordings not starting: ensure AdvancedReplay is installed and accessible or that fallback commands are valid. Check `debug.log_db_errors` and `debug.log_redis`.
- Redis events not received: verify host/port/password and channel prefix. Enable `debug.log_redis` for detailed logs.
- Replay metadata missing: confirm storage is configured correctly and that the plugin has write permissions to the data directory (for SQLite) or that MySQL credentials are valid.

---

## Uninstall

1. Remove the JAR from `plugins/`.
2. (Optional) Delete the plugin data directory (e.g., `plugins/KBReplay/`) if you do not need stored metadata.
3. Restart the server.

---

## 🧑‍💻 Author

- **Zenologia**
