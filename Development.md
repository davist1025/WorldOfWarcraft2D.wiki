## Overview
WPP is a collection of projects that all function together:
* Engine
   * The backend of the project utilized by client and server.
   * Nez (3.8)
   * LiteNetLib
* WoW.Authserver
   * The authentication server; houses information about the realmlist and handles client authentication procedures.
* WoW.Client
   * The game client.
   * Shared
      * Shared data between the client and server(s).
* WoW.DevKit
   * A graphical tool for the database.
* WoW.Realmserver
   * The realmserver; handles the game world's processing.
* WoW.Server.Shared
   * Shared data between servers.
* WoW.Web

## Status
WPP's goal is producing a minimal viable product. Below is a comprehensive technical roadmap leading up to 0.1:

> _Disclaimer: Project status can be updated/changed/modified at any time. Check back frequently._

- [ ] World state synchronization across all players
   - [ ] Players
   - [ ] World time
   - [ ] NPCs
- [ ] Web-interface for account management, realmlist information, news, etc
- [ ] Player account management
- [x] Realmlist w/ support for multiple servers on one authentication server
- [x] MySQL support and integration
- [ ] Player character management (create, delete, etc)
   - [x] Class
   - [x] Race
   - [x] Name
   - [ ] Design
- [ ] Two races and two starting zones
- [ ] PvP 
- [ ] Quests
- [ ] NPCs
   - [ ] AI
      - [ ] Hostile
      - [ ] Passive
      - [ ] Action/event handlers
   - [ ] Dialogue/Gossip
      - [ ] Action/event handlers
      - [ ] Support for multiple menus
      - [ ] Dialogue options
   - [x] Flags
      - Flags indicate what the NPC can do in terms of interaction
   - [ ] Bartering
   - [ ] Loot tables
- [ ] Game chat
   - [ ] Channels (world, general, trade)
   - [ ] Support for multiple mediums (/say, /yell, /whisper)
      - [x] Say
      - [ ] Yell
      - [ ] Whisper
   - [ ] GM-specific chat window
- [ ] Gamemaster functionality
   - [ ] Ranking
   - [ ] Ticket reporting system
   - [ ] Commands
      - [ ] Server (announce, restart, etc)
      - [ ] World (drop rates, ticket, etc)
      - [ ] Player (kick, ban, xp modify, inventory, unstuck, etc)
      - [ ] NPC (add, remove, etc)
- [ ] Character progression
   - [ ] Level to 10
   - [ ] Inventory/equipment
   - [ ] Abilities
   - [ ] Currency
- [ ] Economy