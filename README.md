# ValkyriaNPC

Stable villager-only NPC editor, placement and interaction backend.

## Downloads and compatibility

| Server target | Java | Final JAR name | Download |
| --- | --- | --- | --- |
| **Paper 1.18.2** | 17 | `MiraNPC_1.18.2.jar` | [Download 1.18.2 JAR](https://github.com/FiveSOCE/Valkyria-NPC/releases/download/dev-1.18.2/MiraNPC_1.18.2.jar) |
| **Paper 1.21.11–26.3** | Java 21 baseline; Paper 26.3 requires Java 25 | `ValkyriaNPC_1.21.11-26.3.jar` | [Download modern ValkyriaNPC JAR](https://github.com/FiveSOCE/Valkyria-NPC/releases/download/valkyria-modern-1.21.11-26.3/ValkyriaNPC_1.21.11-26.3.jar) |

**Build status:** Modern compatibility jobs, baseline build and release download verification passed in CI. In-game migration testing remains outstanding.

**Installation:** Back up plugin data, remove older JAR copies and install only the build matching your server. Never install both builds together.

[Legacy source](https://github.com/FiveSOCE/Valkyria-NPC/tree/compat/1.18.2) · [Modern source](https://github.com/FiveSOCE/Valkyria-NPC) · [All releases](https://github.com/FiveSOCE/Valkyria-NPC/releases)

## Dependencies and installation

- Paper 1.21.11 through 26.3
- Java 21
- PlaceholderAPI optional for dynamic text
- MiraFactions optional for faction/FTop data consumed through integrations/placeholders
- Vault-compatible economy provider used by economy leaderboard functionality where applicable

## NPC Modes

### VILLAGER

Uses a native Villager body as an interactive NPC.

### HOLOGRAM

Uses modern TextDisplay lines with a dedicated Interaction hitbox. The internal anchor remains hidden so the player sees floating interactive text rather than a mob body.

### PLAYER

Uses Paper's native `Mannequin` entity to create a real player-avatar body with Minecraft profile/skin support.

PLAYER mode includes:

- asynchronous Minecraft profile resolution
- cached resolved profiles
- immovable/invulnerable/non-collidable presentation
- persistent ValkyriaNPC identity
- normal ValkyriaNPC click/damage handling
- the same floating text, actions, rotations and timed states as other modes

## Persistence

Definitions and placed instances are stored separately:

```text
plugins/MiraNPC/npcs.yml
plugins/MiraNPC/placed.yml
```

Definitions contain display/action configuration. Placed-instance data owns persistent locations and runtime restoration.

## Text and Actions

ValkyriaNPC supports:

- multiple floating text lines
- PlaceholderAPI resolution
- rotating display frames
- timed display states
- visibility changes by time window
- chained PLAYER or CONSOLE actions

Action text supports placeholders such as:

```text
%player%
%username%
%uuid%
```

plus player-context PlaceholderAPI values when PlaceholderAPI is installed.

## Built-in Leaderboard Functions

Special function values can open player-facing leaderboard GUIs directly:

### `ftop`

Also accepts `f top`.

Shows the top factions with information such as total value, land assets, bank, members, claims and power. Clicking a faction opens its faction information flow.

### `baltop`

Also accepts `bal top`.

Shows ranked player heads with current Vault-backed balances.

These player-facing GUIs do not require `miranpc.admin`.

## Placement and Editor Reliability — v0.1.8

Recent placement/editor hardening includes:

- Villager NPC placement searches for safe two-block space
- placement uses an intentional command spawn reason
- managed Villager bodies have gravity disabled
- blocked placements return clear administrator feedback
- NPC name/command chat input is captured privately and no longer leaks into public chat

## Commands

All administration commands require `miranpc.admin`.

| Command | Purpose |
| --- | --- |
| `/mnpc` | Opens the creator/editor GUI. |
| `/mnpc place <npc>` | Places the selected NPC. |
| `/mnpc remove` | Removes the placed ValkyriaNPC being targeted. |
| `/mnpc delete <npc>` | Deletes an NPC definition and managed state. |
| `/mnpc mode <npc> <villager|hologram|player>` | Changes display/body mode. |
| `/mnpc skin <npc> <minecraftName|clear>` | Sets/clears the native player skin. |
| `/mnpc lines <npc> <line1|line2|...>` | Sets floating text. |
| `/mnpc action add <npc> <player|console> <command>` | Adds an action to the chain. |
| `/mnpc action clear <npc>` | Clears the action chain. |
| `/mnpc rotation <npc> <seconds|clear>` | Controls rotating frames. |
| `/mnpc frame <npc> <number> <lines>` | Creates/updates a frame. |
| `/mnpc state set <npc> ...` | Creates a timed state. |
| `/mnpc state remove <npc> <state>` | Removes a timed state. |
| `/mnpc status <npc>` | Shows runtime definition/body status. |
| `/mnpc reload` | Reloads definitions and display state. |

Regular players do not need a ValkyriaNPC permission merely to click an NPC. The action executed by the NPC can enforce its own permissions.

## Permissions

| Permission | Default | Purpose |
| --- | --- | --- |
| `miranpc.admin` | OP | NPC creation, editing, placement, removal and reload tools. |


## Dependencies and installation

- **Required:** No mandatory plugin dependencies declared; matching Paper version and Java runtime.
- **Optional integrations:** PlaceholderAPI, MiraFactions.
- Back up plugin data, remove old JARs, and restart after installing the appropriate release.

## Migration compatibility

`/valkyrianpc` retains `/mnpc`, `/miranpc` and `/vnpc` aliases. `valkyrianpc.admin` grants `miranpc.admin`. Legacy `miranpc` entity keys are retained. Existing data is copied from `plugins/MiraNPC/` without overwriting destination files. Back up before migration.
