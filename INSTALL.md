# rgarage_suspar — Installation

Air-suspension system (per-plate height) with database persistence.
Works on **vRP / vRPeX / Creative (network & v5)**, **ESX** and **QBCore**.

---

## 1. Dependencies

- `oxmysql`
- `ox_lib`
- your framework (`vrp` / `es_extended` / `qb-core`)

Start them **before** `rgarage_suspar` in `server.cfg`.

The server also needs **OneSync** enabled and **GTA game build 1604 or newer**:

```cfg
set sv_enforceGameBuild 1604
```

A newer build than this one is fine: keep yours.

## 2. Database

Run `rgarage_suspar.sql` once. The resource also creates the table by itself and,
when you update from 2.x, adds the new column on the first start (your installed
cars and memories are kept).

## 3. Add to server.cfg

```cfg
ensure oxmysql
ensure ox_lib
ensure rgarage_suspar
```

## 4. Choose your framework — `config.lua`

```lua
Config.Framework = "vrp"   -- "vrp" | "vrpex" | "esx" | "qb" | "creative_network" | "creative_v5" | "standalone"
```

| Value | Use for |
|---|---|
| `"vrp"` | vRP clássico |
| `"vrpex"` | VRPeX |
| `"creative_network"` | Creative Network |
| `"creative_v5"` | Creative V5 |
| `"esx"` | ESX / es_extended |
| `"qb"` | QBCore |
| `"standalone"` | no framework (no permission check) |

### vRP / vRPeX / Creative only — fxmanifest.lua

```lua
shared_scripts {
    'config.lua',
    '@ox_lib/init.lua',
    '@vrp/lib/utils.lua',   -- vrp/vrpex/creative ONLY
}
```

**For ESX / QB / standalone you MUST comment out / remove `@vrp/lib/utils.lua`** —
there is no `vrp` resource on those servers, so the path is invalid and the
resource fails to start. The `vrp` entry in `dependencies` is already commented out.

## 5. Command & permissions — `config.lua`

```lua
Config.comandoSuspensao = "suspar"   -- /suspar

Config.Commands = {
    enabled = true,
    groups  = {}   -- {} = anyone | restrict by group/job below
}
```

- **vRP / Creative**: key = group/permission name (exact case from `Groups.lua`).
- **ESX**: key matches the permission group (`getGroup()`) **or** the job name.
- **QBCore**: key matches the **job** name or the **gang** name.

## 6. Creating the item (step by step)

The item name is set in `config.lua`:

```lua
Config.EnableItem = true
Config.ItemName   = "rtechsuspar"   -- name of the item in your inventory
```

This resource can **auto-register** the usable item. You never touch
`client.lua` / `server.lua`.

### A) ox_inventory (works on QB and ESX)

1. In `config.lua`:

```lua
Config.OxInventoryExport = true
```

2. Open `ox_inventory/data/items.lua` and paste:

```lua
['rtechsuspar'] = {
    label = 'Air Suspension Kit',
    weight = 500,
    stack = true,
    close = true,
    description = 'Install / control air suspension on your vehicle',
    server = { export = 'rgarage_suspar.useSusparItem' }
},
```

Done — using the item starts the install. **Nothing else to do.**

### How the install works (guided)

The player walks the car through the steps, with prompts floating over it (keyboard or
controller): **1)** bolt the air cylinder in the boot, **2)** connect the air line at each
wheel, **3)** power up the compressor, then the car raises and lowers by itself as a test.
The item is only taken at the end, so cancelling or walking away costs nothing. An upgrade
is a single step in the boot. The cylinders (one per tank level) and the compressors (one
per compressor level) stay in the boot and show while it is open.

- `Config.Installation.mode = "classic"` brings back the old flow (open the hood, one progress bar).
- `Config.Installation.steps` sets how long each step takes.
- `Config.Parts` sets the models and where they sit. The models are props that come with
  the game; set your own in `Config.Parts.tank.models` / `compressor.models`.
  `Config.Parts.debugCommand` turns on a command to place them by eye.

### B) QBCore (qb-inventory) / ESX / vRP — auto register

1. In `config.lua`:

```lua
Config.RegisterUsableItem = true
```

2. Add the item to your inventory list:
   - **QBCore**: `qb-core/shared/items.lua`
     ```lua
     rtechsuspar = { name = 'rtechsuspar', label = 'Air Suspension Kit', weight = 500, type = 'item', image = 'rtechsuspar.png', unique = false, useable = true, shouldClose = true, description = 'Air suspension kit' },
     ```
   - **ESX**: add `rtechsuspar` to your ESX items (DB `items` table).
   - **vRP / vRPeX**: add `rtechsuspar` to your itemlist.

The resource registers it (and the two upgrade items) as usable automatically
(`CreateUseableItem` on QB, `RegisterUsableItem` on ESX). **No extra code needed.**

### Open / install from your own code (no item)

```lua
exports['rgarage_suspar']:OpenRemote()                       -- client-side, open the remote
exports['rgarage_suspar']:InstallFromItem(source, 'rtechsuspar')  -- server-side, force install
```

## 7. Vehicle ownership check — `config.lua`

`Config.OwnerCheck` (enabled by default) only lets the **owner** install on a
vehicle. The default points at the vRP table, so on **ESX / QBCore you must set
the table for your base** (or disable it):

```lua
-- vRP (default)
Config.OwnerCheck = { enabled = true, table = "garages_vehicles", userCol = "user_id",    plateCol = "plate" }
-- ESX
Config.OwnerCheck = { enabled = true, table = "owned_vehicles",   userCol = "owner",      plateCol = "plate" }
-- QBCore
Config.OwnerCheck = { enabled = true, table = "player_vehicles",  userCol = "citizenid",  plateCol = "plate" }
-- Disable entirely (anyone can install on any vehicle)
Config.OwnerCheck = { enabled = false }
```

If the table is misconfigured the check **fails open** (install is allowed)
instead of locking everyone out — so set it correctly to actually enforce ownership.

`Config.AnyoneInside = true` (default): anyone **sitting in** a car with air ride, driver or
passenger, can open `/suspar` and control it, owner or not. Made for servers where cars have no
owner (spawned cars, race servers). Removing the kit stays with the owner / installer.
Set it to `false` to keep the controls with the owner only.

`Config.LastDriver = true` (default): the **last driver** of a car with air ride keeps its
controls from outside too (`/suspar` on foot lists it, the remote works near it). Spawn a car,
drive it, step out: it is yours to control. Another player driving it takes the controls over.

## 8. Notify / Progress — `config.lua`

```lua
Config.Notify   = { enabled = true, type = "ox_lib" }   -- "ox_lib" | "ryu" | "custom"
Config.Progress = { enabled = true, type = "ox_lib" }   -- "ox_lib" | "event" | "custom"
```

## 9. Air tank and compressor

Lifting the car uses air from the tank, letting it down is free. The compressor
refills the tank with the engine running (`Config.Air.refill = "always"` to
ignore the engine). Turn the whole thing off with `Config.Air.enabled = false`.

Two optional upgrade items, installed in the boot (one step, the car shows the bigger cylinder or one more compressor):

| Item | Effect |
|---|---|
| `rgarage_airtank` | bigger tank (levels in `Config.Air.tank`) |
| `rgarage_compressor` | faster compressor (levels in `Config.Air.compressor`) |

Create them in your inventory the same way as `rtechsuspar`. With ox_inventory use
`server = { export = 'rgarage_suspar.useSusparItem' }` on each of them. Staff
groups (`Config.Commands.groups`) can also type `/suspar upgrade tank` or
`/suspar upgrade compressor` inside the car.

## 10. Controls

| | Keyboard / mouse | Gamepad |
|---|---|---|
| Open inside the car | `/suspar` (bindable in the game key settings) | hold D-pad down |
| Move around | mouse, or arrow keys | D-pad |
| Press / hold a switch | click, or Enter | A |
| Change tab | click, or Tab / Shift+Tab | LB / RB |
| Back, close | Esc | B |
| Back to ride height | | X |
| Settings | gear button | Y |

Outside a car `/suspar` opens the list of your cars.

## 11. Wheels, poses, shows and meets

- **Wheels / Poses:** the game only offers one height for the whole car, so the
  difference between front and rear or left and right is done with physics on the
  corners (four wheeled cars only; bikes keep the height controls). The tilt
  eases out above `Config.Corners.maxSpeed`.
- **Show:** built-in sequences, or record your own poses and play them. Everyone
  nearby sees and hears it. A show stops when the car drives away.
- **Meet:** cars that joined obey one order together (all air out, all up,
  domino, wave) within `Config.Meet.radius`.

Staff groups can tune the tilt in game: `/suspar_debug`, `/suspar_force 1.2`,
`/suspar_type 0|1` (put the value you like in `Config.Corners.strength` /
`forceType`).

## 12. Updating from 2.x

Replace the whole folder (old `client.lua`, `server.lua`, `ui/css.css` and
`ui/script.js` are gone), merge your settings into the new `config.lua`, keep your
database. Texts moved to `Locales.lua`. Items, command, ownership check and the
exports `OpenRemote`, `InstallFromItem` and `LoadOnSpawn` work as before.

---

## Quick start per framework

**vRP / Creative**: pick the matching `Config.Framework`, keep `@vrp/lib/utils.lua`, run SQL, add item, `ensure`.
**ESX**: `Config.Framework = "esx"`, comment out `@vrp/lib/utils.lua`, run SQL, add item, `ensure`.
**QBCore**: `Config.Framework = "qb"`, comment out `@vrp/lib/utils.lua`, run SQL, add item, `ensure`.
