## Overview
WoW2D is a (de)make of Vanilla (or Classic) World of Warcraft.

The primary goal is not to create patch-by-patch content, but rather create a framework and structure that feels and looks similar to the Classic WoW ecosystem, ultimately emulating the WoW experience on a much smaller scale.

## Development Structure

### Phases
The project will be completed in "phases" so as not to veer too far off track:

- **Phase 1**
   - Networking foundation (login, connect/disconnect, character selection)
   - Game client functionality (local and online player movement, reconciliation and interpolation)
   - Realmserver and Authserver functionality
   - MySQL support
   - Basic gui using (most likely) ImGui

- **Phase 2**
   - Tiled map support (loading, unloading(?))
   - Spawn locations
   - Day/night cycle

- **Phase 3**
   - New Actor type: the NPC
   - NPC AI (behavior trees or state machines?)
   - Networked collisions for players and NPCs
   - Player and NPC basic RPG stats (WoW-related stats)

- **Phase 4**
   - Player -> NPC combat (tab-targeting)
   - Item system and inventory management (major database changes, in-game gui changes, player/npc inventory and equipment)

_More coming soon..._
