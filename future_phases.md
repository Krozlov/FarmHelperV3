# FarmHelper V3 — Future Roadmap Settings (Phases 3 to 8)

This document contains the roadmap files for subsequent phases of the project, stored separately to keep Phase 2 isolated.

---

### Phase 3: Safety & Boundary Recovery System
- `SafetyManager.java` (coordinating recovery checks)
- Routine implementations:
  - Teleport check (checks coordinate continuity)
  - Angle modification check (verifies camera focus stability)
  - Knockback check (verifies unexpected client acceleration)
  - Boundary containment check (verifies location inside defined garden box)
  - Obstacle checker (web, dirt blocks recovery)
  - Connection/Latency recovery routines (handling disconnect/reconnect and lobbies)

### Phase 4: Automation Features (Part 1)
- `FeatureManager.java` (central coordinates control)
- Interactivity routines:
  - Automatic visitor processing (interacting with customer NPCs)
  - Pest containment assistance (locating and attacking pests)
  - Sack/NPC auto sell routines
  - Automatically purchasing system cookies or potions

### Phase 5: Automation Features (Part 2) + Pathfinding
- Custom flying A* executor for airspace pathfinding.
- Composter interactions, crop sprayers, wardrobe swappers, pet selectors.
- Game metrics tracking (BPS counter, profit calculator HUD logic).

### Phase 6: Remote Control & Networking
- JDA 5.x Discord bot (starts server sockets to receive screenshot requests, command triggers, status reports).
- Webhook logging (POST requests reporting session counters).

### Phase 7: HUD overlays & custom UIs
- HUD widgets on the client screen (rendering stats, session time, profit estimate overlay).
- YetAnotherConfigLib (YACL) configuration menus.

### Phase 8: Handshake Adjustments & Verification
- Injecting packet filters during network handshakes (to customize the reports sent to the host server regarding loaded client modifications).
- Final optimizations, code cleanup, and complete testing.
