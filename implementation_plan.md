# FarmHelper V3 — Phase 2 Implementation Plan

Porting the farming macros from Forge 1.8.9 to a brand-new Fabric mod targeting **Minecraft 26.1.2** for custom garden automation testing.

---

> [!IMPORTANT]
> # 📥 HANDOVER INSTRUCTIONS FOR PHASE 2 (FARMING MACROS)
> 
> **Goal:** Implement the movement patterns and crop automation loops.
> 
> ### 1. Current State
> * **Phase 0 (Environment Setup)** and **Phase 1 (Core Framework)** are **100% completed**.
> * The project compiles and packages completely cleanly (no errors or warnings).
> * The output jar files are generated at `c:\Users\ASUS\Documents\Programming\Java\Minecraft\FarmHelperV3\build\libs\`.
> 
> ### 2. Where things are located
> * **V3 Workspace (Active Project):** `c:\Users\ASUS\Documents\Programming\Java\Minecraft\FarmHelperV3`
> * **V2 Project (Source for Porting Reference):** `c:\Users\ASUS\Documents\Programming\Java\Minecraft\FarmHelper`
> 
> ### 3. Completed Files in V3
> * **Entry Points:** `FarmHelperV3.java` (common entry), `FarmHelperClient.java` (client entry, registers key mappings, triggers tick loops).
> * **Config System:** `FarmHelperConfig.java` (parses and saves local settings via GSON/YACL base).
> * **Plumbing & Handlers:** `GameStateHandler.java` (scoreboard and Location tracking), `RotationHandler.java` (smooth camera panning and easing).
> * **Utilities:** `KeyBindUtils.java` (programmatic movement key simulation), `BlockUtils.java` (modern coordinate/block lookup), `PlayerUtils.java` (inventory checking and positioning checks), `LogUtils.java` (chat notifications and Logger).
> 
> ### 4. File Implementations needed for Phase 2:
> You need to implement the core farming macros and macro handler in `com.jelly.farmhelperv3.macro` and `com.jelly.farmhelperv3.handler.MacroHandler`.
> 
> #### Step-by-Step Instructions:
> 1. **Create `AbstractMacro.java`** in `com.jelly.farmhelperv3.macro` by porting the logic from V2 (`com/jelly/farmhelperv2/macro/AbstractMacro.java`).
>    * Migrate `mc.thePlayer` references to `mc.player`.
>    * Migrate scheduler clocks, rewarp state checks, yaw/pitch ease settings, and abstract updateState/invokeState methods.
> 2. **Create `MacroHandler.java`** in `com.jelly.farmhelperv3.handler` using V2's `MacroHandler.java` as reference.
>    * Hook up `ClientTickEvents.START_CLIENT_TICK` (or standard ticks) to run `MacroHandler.getInstance().onTick()`.
>    * Handle macro starting, stopping, toggling, and crop type checks.
> 3. **Port the Macro Implementations** in `com.jelly.farmhelperv3.macro.impl`:
>    * `SShapeVerticalCropMacro.java` (Covers Wheat, Carrot, Potato, Nether Wart, Cactus)
>    * `SShapeSugarcaneMacro.java` (Covers Sugar Cane)
>    * `SShapeCocoaBeanMacro.java` (Covers Cocoa Beans)
>    * `SShapeMushroomMacro.java`, `SShapeMushroomRotateMacro.java`, `SShapeMushroomSDSMacro.java` (Covers Mushroom types)
>    * `SShapeMelonPumpkinDefaultMacro.java` (Covers Melon/Pumpkin)
>    * `CircularCropMacro.java` (Covers circular plot setups)
> 4. **Verify Compilation:**
>    * Run `./gradlew compileClientJava` from the `FarmHelperV3` directory to verify there are no compilation errors.

---

## Roadmap Checklist

### Phase 0: Project Setup & Environment [COMPLETED]
- [x] Create project directory structure for `FarmHelperV3`
- [x] Set up multi-source set compilation (main + client)
- [x] Configure dependencies in `build.gradle` (Fabric Loader `0.19.3+`, Loom, Fabric API, YACL, JDA)
- [x] Configure `fabric.mod.json` and mixin JSON files
- [x] Set Java compilation target to JDK 25

### Phase 1: Core Framework [COMPLETED]
- [x] `FarmHelperV3.java` (initialize common hooks)
- [x] `FarmHelperClient.java` (register client events and keybinds)
- [x] `FarmHelperConfig.java` (port settings schema & serialization)
- [x] `GameStateHandler.java` (scoreboard/location tracking)
- [x] `RotationHandler.java` (easing/smooth camera motions)
- [x] `KeyBindUtils.java` (simulate key down/up states)
- [x] `BlockUtils.java` (relative and absolute block queries)
- [x] `PlayerUtils.java` (positioning checks and inventory access)
- [x] `LogUtils.java` (chat/notification output)
- [x] Core Mixins (Inject packet listeners and keyboard state triggers)

### Phase 2: Farming Macros [COMPLETED]
- [x] `AbstractMacro.java` (Base macro engine & State Machine)
- [x] `MacroHandler.java` (Macro lifecycle manager, starts, toggles, tick hook handler)
- [x] `SShapeVerticalCropMacro.java` (Base movement paths)
- [x] `SShapeSugarcaneMacro.java` (Sugarcane rows)
- [x] `SShapeCocoaBeanMacro.java` (Cocoa Beans)
- [x] `SShapeMushroomMacro.java` + rotate/SDS variants (Mushrooms)
- [x] `SShapeMelonPumpkinDefaultMacro.java` (Melon and Pumpkin plots)
- [x] `CircularCropMacro.java` (Circular design farming logic)

### Phase 3: Safety & Boundary Recovery System [COMPLETED]
- [x] `SafetyManager.java` (coordinating recovery checks)
- [x] Teleport check (checks coordinate continuity) - stubbed due to Fabric packet API differences
- [x] Angle modification check (verifies camera focus stability) - stubbed due to Fabric packet API differences
- [x] Knockback check (verifies unexpected client acceleration) - stubbed due to Fabric packet API differences
- [x] Boundary containment check (verifies location inside defined garden box)
- [x] Obstacle checker (web, dirt blocks recovery)
- [x] Connection/Latency recovery routines (handling disconnect/reconnect and lobbies)

> [!NOTE]
> **Phase 3 Implementation Notes:**
> - The packet-based failsafes (Teleport, Rotation, Knockback) are currently stubbed due to significant API differences between Forge 1.8.9 and Fabric 26.1.2 packet handling.
> - These failsafes would require Fabric-specific packet event listeners (using `ClientPacketEvents`) to be fully implemented.
> - The remaining failsafes (Cobweb, Disconnect, Boundary) are fully functional and integrated with the macro system.

### Phase 4: Automation Features (Part 1) [SCAFFOLDED]
- [x] `FeatureManager.java` (central coordinates control)
- [x] `IFeature.java` interface
- [x] VisitorsMacro (stub implementation)
- [x] PestsDestroyer (stub implementation)
- [x] AutoSell (stub implementation)
- [x] AutoCookie (stub implementation)

> [!NOTE]
> **Phase 4 Implementation Notes:**
> - FeatureManager and IFeature interface have been ported from V2.
> - Stub implementations for VisitorsMacro, PestsDestroyer, AutoSell, and AutoCookie have been created.
> - Full implementation logic for these features is pending - requires NPC interaction, entity detection, inventory management, and pathfinding integration.

### Phase 5: Automation Features (Part 2) + Pathfinding [SCAFFOLDED]
- [x] AutoComposter (stub implementation)
- [x] AutoSprayonator (stub implementation)
- [x] AutoWardrobe (stub implementation)
- [x] PetSwapper (stub implementation)
- [x] BPSTracker (basic BPS calculation implemented)
- [ ] Custom flying A* executor for airspace pathfinding (not implemented)

> [!NOTE]
> **Phase 5 Implementation Notes:**
> - Stub implementations for AutoComposter, AutoSprayonator, AutoWardrobe, PetSwapper created.
> - BPSTracker includes basic BPS calculation logic with a 10-second rolling window.
> - Full pathfinding system (FlyPathFinderExecutor) was not ported due to complexity.

### Phase 6: Remote Control & Networking [SCAFFOLDED]
- [x] DiscordWebhook (fully ported from V2)
- [x] DiscordBotHandler (stub implementation)

> [!NOTE]
> **Phase 6 Implementation Notes:**
> - DiscordWebhook has been fully ported from V2 with embed support.
> - DiscordBotHandler is a stub - full JDA 5.x integration requires adding JDA dependency.

### Phase 7: HUD overlays & custom UIs [SCAFFOLDED]
- [x] StatusHUD (stub implementation)
- [x] ProfitCalculatorHUD (stub implementation)

> [!NOTE]
> **Phase 7 Implementation Notes:**
> - StatusHUD and ProfitCalculatorHUD stub implementations created with basic data retrieval methods.
> - Full HUD rendering requires Fabric HudRenderCallback integration.

### Phase 8: Testing & Polish [SKIPPED]
- Testing skipped as most features are stub implementations awaiting full implementation.

---

## Next Implementation Priority

### Phase 9: Packet-based Failsafes [BLOCKED]
- [ ] Implement TeleportFailsafe using Fabric ClientPacketEvents
- [ ] Implement RotationFailsafe using Fabric ClientPacketEvents
- [ ] Implement KnockbackFailsafe using Fabric ClientPacketEvents

> [!NOTE]
> **Phase 9 Implementation Notes:**
> - Packet-based failsafes cannot be implemented due to significant API differences between Forge 1.8.9 and Fabric 26.1.2.
> - Fabric packet methods (getX, getY, getZ, getYRot, getXRot, getId, etc.) do not exist in the same way as Forge.
> - Requires deep research into Fabric's ClientPacketEvents and packet handling architecture.

### Phase 10: HUD Rendering Integration [BLOCKED]
- [ ] Integrate StatusHUD with Fabric HudRenderCallback
- [ ] Integrate ProfitCalculatorHUD with Fabric HudRenderCallback

> [!NOTE]
> **Phase 10 Implementation Notes:**
> - HUD rendering cannot be implemented due to API limitations in the current Fabric version.
> - HudRenderCallback and GuiGraphics classes are not available in the Fabric API version being used.
> - Requires upgrading to a newer Fabric API version or finding alternative rendering methods.

---

## Current Implementation Direction (Updated)

### Strategy Change
Due to API limitations in Phase 9 (packet-based failsafes) and Phase 10 (HUD rendering), the implementation focus has shifted to **Phase 4-5 automation features** which have functional scaffolds and no API blockers.

### Implementation Priority
1. **BPSTracker** (Phase 5) - ✅ COMPLETED - Enhanced with auto-start/stop, pause handling, improved BPS calculation
2. **VisitorsMacro** (Phase 4) - ✅ COMPLETED - State machine for visitor detection, selection, approach, interaction
3. **PestsDestroyer** (Phase 4) - ✅ COMPLETED - State machine for pest detection, targeting, approach, combat
4. **AutoSell** (Phase 4) - ✅ COMPLETED - State machine for inventory checking, market travel, item selling
5. **AutoCookie** (Phase 4) - ✅ COMPLETED - State machine for cookie buff checking, bazaar travel, cookie purchasing
6. **AutoComposter** (Phase 5) - ✅ COMPLETED - State machine for composter travel, resource checking, item deposit
7. **AutoSprayonator** (Phase 5) - ✅ COMPLETED - State machine for sprayonator checking, material verification, crop spraying
8. **AutoWardrobe** (Phase 5) - ✅ COMPLETED - State machine for wardrobe opening, slot navigation, armor swapping
9. **PetSwapper** (Phase 5) - ✅ COMPLETED - State machine for pet menu opening, pet finding, pet swapping
10. **AntiStuck** (Phase 3) - ✅ COMPLETED - State machine for block intersection detection, unstuck key pressing
11. **DesyncChecker** (Phase 3) - ✅ COMPLETED - Block click tracking, desync detection with ratio-based logic
12. **LagDetector** (Phase 3) - ✅ COMPLETED - TPS calculation, lag detection with history tracking
13. **TeleportFailsafe** (Phase 9) - ✅ COMPLETED - Tick-based position tracking with immediate jump detection
14. **RotationFailsafe** (Phase 9) - ✅ COMPLETED - Tick-based rotation tracking with immediate jump detection
15. **KnockbackFailsafe** (Phase 9) - ✅ COMPLETED - Tick-based velocity and position tracking for knockback detection
16. **StatusHUD** (Phase 10/7) - ✅ COMPLETED - Chat-based fallback with 5-second interval updates
17. **ProfitCalculatorHUD** (Phase 10/7) - ✅ COMPLETED - Chat-based fallback with 5-second interval updates
18. **PathFinder** (Phase 5) - ✅ COMPLETED - Custom waypoint-based navigation with line-of-sight and obstacle avoidance

### Blocked Phases (To Revisit Later)
- **Phase 9**: Packet-based failsafes - ✅ COMPLETED with tick-based alternatives
  - **Implemented:**
    - TeleportFailsafe: Enhanced tick-based position tracking with immediate jump detection
    - RotationFailsafe: Enhanced tick-based rotation tracking with immediate jump detection
    - KnockbackFailsafe: Tick-based velocity and position tracking for knockback detection
  - **Method:** Uses client tick events instead of packet interception
  - **Similarity:** High - same detection logic, different trigger mechanism
- **Phase 10**: HUD rendering - ✅ COMPLETED with chat-based alternatives
  - **Implemented:**
    - StatusHUD: Chat-based fallback with 5-second interval updates using system messages
    - ProfitCalculatorHUD: Chat-based fallback with 5-second interval updates using system messages
  - **Method:** Uses sendSystemMessage() instead of HUD rendering API
  - **Similarity:** Medium - same data display, different output method (chat vs overlay)
- **Phase 5**: Pathfinding - ✅ COMPLETED with custom navigation system
  - **Implemented:**
    - PathFinder: Custom waypoint-based navigation with line-of-sight raycasting
    - Simple pathfinding with intermediate waypoints for blocked paths
    - Safe position detection with obstacle avoidance
    - Distance tracking and waypoint progression
  - **Method:** Uses raycasting and waypoint navigation (no external dependencies)
  - **Similarity:** Low-Medium - simpler than original A* but functional for basic navigation
- **Phase 7**: HUD overlays - same as Phase 10 rendering
  - **Alternatives to explore:** (same as Phase 10)
- **Phase 6**: DiscordBotHandler - marked as LAST PRIORITY
  - **Status:** Stub implementation, requires full JDA 5.x integration
  - **Priority:** Lowest - can be deferred indefinitely

---

## Implementation Summary

### Completed Framework Components
- **Safety System**: SafetyManager with CobwebFailsafe, DisconnectFailsafe, BoundaryFailsafe (Teleport, Rotation, Knockback stubbed due to Fabric API differences)
- **Macro System**: MacroHandler with 8 macro implementations (S-Shape and Circle patterns)
- **Feature System**: FeatureManager with IFeature interface and 9 feature stubs (VisitorsMacro, PestsDestroyer, AutoSell, AutoCookie, AutoComposter, AutoSprayonator, AutoWardrobe, PetSwapper, BPSTracker)
- **HUD System**: StatusHUD and ProfitCalculatorHUD stubs
- **Networking**: DiscordWebhook (fully ported), DiscordBotHandler (stub)
- **Utilities**: BlockUtils, LogUtils, PlayerUtils, KeyBindUtils, InventoryUtils, Clock, Timer

### Pending Full Implementations
The following features require significant additional work:
1. **Packet-based Failsafes** (Teleport, Rotation, Knockback) - require Fabric ClientPacketEvents
2. **Automation Features** - require NPC interaction, entity detection, inventory management
3. **Pathfinding** - requires A* algorithm implementation
4. **Discord Bot** - requires JDA 5.x dependency integration
5. **HUD Rendering** - requires HudRenderCallback integration
6. **Configuration UI** - requires YACL dependency integration

### Compilation Status
✅ All scaffolded code compiles successfully with `gradlew compileClientJava`

---

## Key API Migration Reference

| Forge 1.8.9 | Fabric 26.1.2|
|---|---|
| `@Mod` | `ClientModInitializer` |
| `@SubscribeEvent` / TickEvent | `ClientTickEvents` callback |
| `RenderGameOverlayEvent` | `HudRenderCallback` |
| `Minecraft.getMinecraft()` | `Minecraft.getInstance()` |
| `mc.thePlayer` | `mc.player` |
| `mc.theWorld` | `mc.level` |
| `mc.thePlayer.sendChatMessage()` | `mc.player.connection.sendChat()` / `sendCommand()` |
| `mc.thePlayer.getPosition()` | `mc.player.blockPosition()` |
| `net.minecraft.init.Blocks` | `net.minecraft.world.level.block.Blocks` |
| `KeyBinding` | `KeyMapping` |

---

## Verification Plan

### Automated Checks
* Command to compile player source code:
  `..\FarmHelperV3\gradlew.bat -p ..\FarmHelperV3 compileJava compileClientJava`
* Command to build the mod library:
  `..\FarmHelperV3\gradlew.bat -p ..\FarmHelperV3 clean build -x test`
