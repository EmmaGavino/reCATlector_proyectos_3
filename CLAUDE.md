# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

reCATlector is a Blueprint-only Unreal Engine project (no `Source/`, no C++ modules, no project plugins). A cat (MaoMao) inside a physics ball rolls around collecting scrap, deposits it at a ship, spends it on an upgrade tree, and finds ship parts to repair the ship and trigger the ending. In-asset descriptions and UI text are in Spanish.

The engine version is whatever `EngineAssociation` in `reCATlector.uproject` says. Assets saved in a newer engine version cannot be opened in an older one.

## Consultar antes de actuar

- Lo más importante se consulta antes de hacerlo: explicar qué se va a cambiar y por qué, y esperar el visto bueno. Por ejemplo: cambiar cómo se juega o se controla la bola, tocar lógica o assets que ya funcionan o que ha hecho otro compañero, borrar, mover o renombrar, cambiar la configuración del proyecto, el guardado o los niveles.
- Si hay alguna duda sobre lo que se pide, preguntar antes de empezar, no a mitad ni suponer.
- Leer, medir y los cambios pequeños que se han pedido de forma clara no necesitan consulta.

## Normas de código

Todo el código tiene que estar bien estructurado, con buenas prácticas y sintaxis de programación, legible de arriba abajo y comentado, con comentarios lógicos y no redundantes. Los comentarios se escriben en inglés. Las variables tienen que seguir una misma nomenclatura en todo el proyecto.

Los comentarios en español que ya existen (por ejemplo, en las funciones Katamari de `AC_ScrapCollector`) no hace falta traducirlos.

En Blueprints:
- Una función por responsabilidad, con sus pasos en filas de arriba abajo y sin cables cruzados. Repetir un `Get` junto a donde se usa es mejor que un cable largo.
- Cada paso va en una caja de comentario numerada, en inglés, que explica qué se consigue o por qué, no lo que ya dice el nodo.
- Las variables que se ajustan a mano van en una categoría propia, con un valor por defecto que funcione.

Nomenclatura de variables: prefijo de tipo + `_` + nombre en inglés en PascalCase.

| Prefijo | Tipo | Ejemplo |
|---|---|---|
| `B_` | Boolean | `B_Collected` |
| `I_` | Integer | `I_ScrapValue` |
| `F_` | Float | `F_MaxBump` |
| `V2_` / `V3_` | Vector2D / Vector | `V2_MovementDir`, `V3_Up` |
| `R_` | Rotator | `R_Frame` |
| `E_` | Enum | `E_Size` |
| `M_` | Material | `M_ShipBroken` |
| `BP_` | Referencia o array de un Blueprint | `BP_CollectedScrap` |

Quedan variables antiguas sin prefijo (`Owner`, `Stats`, `test`, `StartLoc`). Las nuevas siguen la tabla; las antiguas no se renombran salvo que se pida, porque otros Blueprints las usan.

## Working with assets

All gameplay logic lives in binary `.uasset`/`.umap` files, so text tools cannot read or edit it. Use the `unreal-mcp` server (`.mcp.json`, `http://127.0.0.1:8000/mcp`), which only responds while the editor is open with this project.

- `BlueprintTools.read_graph_dsl` takes a graph ref such as `/Game/CODE/SCRAP/BP_Scrap.BP_Scrap:EventGraph`.
- It marks the Blueprint as unsaved even though it only reads: it creates and deletes temporary nodes to look up pins. Tell the user, and do not save those assets just because they are dirty.
- Its output is lossy: key and Enhanced Input events appear with empty bodies even when wired. Use `find_nodes` + `get_connected_subgraph` on those nodes before concluding that they do nothing.
- Enum values appear in the DSL as `NewEnumeratorN`. Property reads through `ObjectTools.get_properties` show the real names.
- `ProgrammaticToolset.execute_tool_script` batches many calls; call `get_execution_environment` once first.
- Git LFS is not active: the `.gitattributes` patterns are malformed (literal `[[:space:]]`), so assets are committed as plain git blobs.
- Move or rename assets through the editor (`AssetTools.move`), never on disk, or references break.

## Commands

There is no compile step, linter, or project test suite. Open the project (PowerShell, default engine install path):

```powershell
& "C:\Program Files\Epic Games\UE_5.8\Engine\Binaries\Win64\UnrealEditor.exe" "$PWD\reCATlector.uproject"
```

Package a Windows build:

```powershell
& "C:\Program Files\Epic Games\UE_5.8\Engine\Build\BatchFiles\RunUAT.bat" BuildCookRun "-project=$PWD\reCATlector.uproject" -platform=Win64 -clientconfig=Shipping -cook -stage -pak -package
```

Packaging only cooks the maps in `MapsToCook` (`Config/DefaultGame.ini`) plus what they reference: `L_MainMenu`, `L_Cinematica`, `landscape_test_WP`. A new level must be added there.

## Architecture

**Levels.** `/Game/MAPS/L_MainMenu` is the startup map, `L_Cinematica` plays the intro/ending sequences, and `landscape_test_WP` is the real gameplay level despite its name. It uses World Partition, so its placed actors are separate files under `Content/__ExternalActors__`. The other maps in `MAPS` are not in the cook list.

**Persistent state: `BP_ReCatGameInstance`** (`/Game/Blueprints/Upgrades`). Owns banked scrap, owned upgrades and collected ship parts, and broadcasts `OnBankedScrapChanged`, `OnUpgradePurchased`, `OnUpgradesChanged` and `OnShipPartsChanged`. Other Blueprints cast the game instance to it.
- Change scrap through the `SetBankedScrap` function, which clamps and broadcasts.
- It saves to slot `ReCatProgress` via `SG_ReCatProgress`, on purchase, on `DepositScrap` and on shutdown.
- Collected ship parts are not in the save game, so they last only for the session. `ResetProgress` does not clear them either.

**Data-driven upgrades.** Each upgrade is a `PDA_Upgrade` data asset in `/Game/Data/Upgrades` with a cost, prerequisites and `Effects` (stat + Add/Multiply/Override + value). Stats flow like this:

1. `AC_UpgradeStats` (on the player) holds `BaseStats`, keyed by `E_ReCatStat`.
2. On `OnUpgradesChanged` it recomputes `FinalStats` through `GetModifiedStat`: `(override or base + adds) * multipliers`.
3. Gameplay components read `GetStat` / `IsStatEnabled`; unlock flags are stats set to 1 by Override.

To add an upgrade: create the data asset with a unique `UpgradeId` (saves store this id), add it to `AllUpgrades` on the game instance (otherwise it is lost on load), and add its node and line to `WBP_UpgradeTree`, whose `Lines` and `LineTargets` arrays are hard-coded in matching order. `Effects` drives gameplay; the asset's `Stats` array is only display text.

**Player: `P_MaoMao`** (`/Game/CODE/CONTROLLER`), a physics-driven Pawn (not a Character) whose `SphereCollision` is the ball.
- `AC_MovementComponent`: torque rolling, charged boost, jetpack with fuel.
- `AC_ScrapCollector`: pickup, carry capacity, magnet, deposit. Collected scrap is attached to the ball and grows the sphere radius.
- Pickup uses the collector's `TryCollect`; the pawn's own `TryCollect` event is an older duplicate.

**Deposit and ending.** `BP_ShipDeposit` overlap → `AC_ScrapCollector.StartDeposit` → a timer releases one scrap at a time → `BP_Scrap.FlyToShip` → `BP_ShipReceiver` overlap (or flight end) → `BP_Scrap.Arrive` adds its value to the bank. This path calls `SetBankedScrap`, not `DepositScrap`, so it neither autosaves nor updates `LifetimeDeposited`. `BP_ShipPart` pickups register in the game instance; once `IsShipComplete`, pressing E in `BP_ShipTrigger` sets `B_PlayFinalCinematic` and opens `L_Cinematica`.

**Input.** Only move and camera use Enhanced Input (`IMC_Gameplay`). Its keys are stored under an empty-named profile in `MappingProfileOverrides`, not in `DefaultKeyMappings`, so they only work while Enhanced Input user settings are off (`bEnableUserSettings=False` in `Config/DefaultInput.ini`; UE 5.8 turned them on by default). Everything else is raw key events: Shift boost, Space jetpack, T upgrade tree, Esc pause, E at the ship. Debug keys are still wired in `P_MaoMao` and `AC_ScrapCollector`: 1–6 grant scrap and buy an upgrade, Y adds 1000 scrap, R resets progress, 0 drops all scrap.

## Leftovers and look-alikes

- The live upgrade UI is `/Game/Blueprints/Upgrades/WBP_UpgradeTree`. `/Game/UpgradeTree` (`WB_UpgradeTree`, `WB_Skill`, `E_Skill`) and the Restaurant assets in `/Game/Widgets_BP` are not referenced by the current gameplay Blueprints (they look like leftovers from another project).
- The main menu widget in use is `/Game/P1G03_MenuSystem/UI/Widgets/MainMenu`; the game mode is `/Game/CODE/GAMEMODE/GM_MainMenu`, not the one in `P1G03_MenuSystem`.
- `/Game/DROGA/VFX` holds the effects and `BP_Roka` (breakable rock) that the player uses; `/Game/Shaders_Vfx` has similarly named copies.
- Check `AssetTools.get_referencers` before editing an asset that has a duplicate.

Custom collision object channels: `Scrap` (GameTraceChannel1) and `PickUpZone` (GameTraceChannel2), both ignored by default.
