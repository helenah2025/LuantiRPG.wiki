# Technical Documentation for Developers
## Overview
The LuantiRPG engine is a mod for Luanti that provides a framework for MMORPG games. It includes:
- Race and class selection mechanics
- Stat calculation
- Persistent player profiles
- Character creation workflow
- Faction-based race system
## Registration Functions
### `rpg.register_race(id, def)`
Registers a new playable race.
**Parameters:**
- `id` (string): Unique race ID (e.g., "human")
- `def` (table): Race definition table
  ```lua
  {
    display_name = "Human",          -- Display name
    faction = "alliance",            -- Faction affiliation
    starting_coordinates = {x,y,z},  -- Spawn location
    playable_classes = {"warrior"},  -- Allowed classes
    base_statistics = {              -- Base stats
      strength = 20,
      agility = 20,
      stamina = 20,
      intellect = 20,
      spirit = 20
    },
    racial_traits = {}               -- Reserved for future use
  }