> **Notice:** This is an unofficial modified version of [electronicarts/CnC_Remastered_Collection](https://github.com/electronicarts/CnC_Remastered_Collection), modified on **2026-10** under GPL v3.

### Changes

#### Common / Build (VS 2026)
- **Visual Studio 2026 Support**: Upgraded solutions and projects (`.sln`, `.vcxproj`, `.csproj`) to VS 2026 (`v145` toolset, Windows SDK 10.0, .NET Framework 4.7.2), resolved SDK packing mismatch (`WINDOWS_IGNORE_PACKING_MISMATCH`), suppressed legacy compiler warnings (`4876`, `5298`), and replaced `afxres.h` with `winres.h` for MFC-free builds.
- **Assembly Crash Fix (`KEYFBUFF.ASM`)**: Fixed MASM offset subtraction syntax in both RA and TD to prevent `0xC0000005` access violations at runtime.

#### Red Alert (RA)
- **Helicopter / Chinook Landing Overlap Prevention**: Prioritizes aircraft by height, distance, and ID so competing helicopters disperse to nearby clear cells instead of stacking on the same cell.
- **Refinery Docking Priority**: Closer harvesters preempt distant undocked reservations and yield to nearer waiting harvesters.
- **Harvester Ore Re-scan AI**: Rescans for newly grown ore every 5 seconds instead of idling permanently when no ore is nearby.
- **Ore Mine Initial Stage Fix**: Mine-spawned ore now starts at stages 1–6 so immediately harvested ore yields credits.
- **Independent Ore Growth, Spread & Mine Rates**: Separated `GrowthRate`, `SpreadRate`, and `MineSpreadRate` (INI-configurable) and allowed ore mines to spawn up to 5 adjacent cells per cycle.
- **Transport Boarding (`MISSION_ENTER`) Fix**: Preserves `NavCom` near `CloseEnoughDistance` so infantry complete boarding without cancelling prematurely.
- **Factory Exit / Unload Guard**: Requires `Exit_Object == 2` and skips factories in `MISSION_UNLOAD` to prevent unit overlap and lost production.
- **Instant Unload Hotkey (`Shift + D`)**: Unloads all selected friendly transports (units, aircraft, vessels) carrying passengers at once.
- **Building Force-Fire (`Ctrl + Click`) & Null Guards**: Enabled Ctrl force-fire on cells/terrain/allies for buildings, cleared targets on Stop, and added weapon/warhead null guards.
- **Off-Map Aircraft Spawn Edge**: Spawns off-map aircraft from the nearest map edge to the production building within ±3 cells.

#### Tiberian Dawn (TD)
- **Airborne Helicopter Cell Occupancy Fix**: Restricts `Map.Place_Down()` on `MARK_DOWN` to landed helicopters (`LAYER_GROUND`) so flying helicopters do not block ground movement.
- **Weapons Factory Continuous Production Fix**: Requires `Exit_Object == 2`, redirects to idle factories when unloading, and ejects trapped units on `ExitPoint` before spawning.
- **ConYard Continuous Placement**: Allows placing completed buildings during Construction Yard animations by resetting prior radio contact cleanly.
- **Projectile Use-After-Free Fix**: Nulls `bullet` after deletion on `Unlimbo` failure before checking `IsFueled`.
- **Nuclear Explosion Freeze Fix**: Removed blocking `Fade_Palette_To` calls during single-player nuclear explosions.
- **Secondary Weapon ROF**: Applies the secondary weapon's ROF to rearm delay on two-shot salvos.
- **`PlayerPtr` Null Guards**: Added null checks in `Set_Scenario_Difficulty` and `CNC_Get_Start_Game_Info`.
- **Host ABI Stability (`CNC_Init`)**: Preserves `EBX` across `CNC_Init` for `InstanceServerG` compatibility.
- **C4 Demolition Survivor Fix**: Sets `IsSurvivorless = true` on C4 demolition so survivors do not spawn, matching RA behavior.
- **Refinery Docking Priority**: Prioritizes closer harvesters over distant undocked reservations and yields to nearer waiting harvesters.
- **Tiberium Re-scan AI**: Shortened idle wait to 5 seconds and loops `GOINGTOIDLE` back to `LOOKING` every 5 seconds when Tiberium is depleted.
- **Refinery Unload Speed**: Reduced `STRUCT_REFINERY` siphoning animation delay (`BSTATE_AUX1`) from `4` to `1`.
- **Tiberium Growth, Spread & Blossom Tree**: Blossom Trees spawn 1–5 cells (stages 2–5) every 5s; Tiberium grows every 1 minute and spreads only when fully grown every 2 minutes.
- **Cloaked First-Shot Firing**: Allows cloaked units to fire immediately and uncloak upon firing.


# Command & Conquer Remastered Collection

This repository includes source code for TiberianDawn.dll, RedAlert.dll and the Map Editor for the Command & Conquer Remastered Collection. This release provides support to the [Steam Workshop](https://steamcommunity.com/workshop/browse/?appid=1213210) for the C&C Remaster Collection.


## Dependencies

The following dependencies must be installed to successfully build the solution;

- Windows 8.1 SDK
- MFC for Visual Studio C++ 


## Compiling (Win32 Only)

To use the compiled binaries, you must own the game. The C&C Remastered Collection is available for purchase on [EA App](https://www.ea.com/games/command-and-conquer/command-and-conquer-remastered/buy/pc) or [Steam](https://store.steampowered.com/app/1213210/Command__Conquer_Remastered_Collection/).

The quickest way to build all configurations in the project is open [CnCRemastered.sln](CnCRemastered.sln) in Microsoft Visual Studio (we recommend using 2017 as later versions report an error due to a packing mismatch with the Windows SDK headers) and select “Build” from the toolbar, then select “Batch Build”. Click the "Select All" button, then click the "Rebuild" button.

When the solution has finished building, the compiled binaries can be found in the newly created `bin` folder in the root of the repository.


## Contributing

This repository will not be accepting any contributions (pull requests, issues, etc). If you wish to create changes to the source code and encourage collaboration, please create a fork of the repository under your GitHub user/organization space.


## Support

This repository is for preservation purposes only and is archived without support. 


## License

This repository and its contents are licensed under the GPL v3 license, with additional terms applied. Please see [LICENSE.md](LICENSE.md) for details. 
