# Technical Documentation for Developers
## Overview
The LuantiRPG engine is a mod for Luanti that provides a framework for MMORPG games. It includes:
- Race and class selection mechanics
- Stat calculation
- Persistent player profiles
- Character creation workflow
- Faction-based race system
## Registration Functions
Registration functions provide a way to register definitions.
### `rpg.register_race(id, def)`
Registers a mew playable race.

**Parameters:**
- `id` (string): Unique race ID (e.g., "human")
- `def` (table): Race definition table
  ```lua
  {
    display_name = "Human",          -- Display name
    faction = "alliance",            -- Faction affiliation
    starting_coordinates = {         -- Spawn location
      x = 0,
      y = 0,
      z = 0
    },
    playable_classes = {             -- Playable classes
      "priest",
      "rogue",
      "warrior",
      "mage",
      "warlock",
      "paladin"
    },
    base_statistics = {              -- Base stats
      strength = 20,
      agility = 20,
      stamina = 20,
      intellect = 20,
      spirit = 21
    },
    racial_traits = {}               -- Reserved for future use
  }

### `rpg.register_class(id, def)`
Registers a new playable class.

**Parameters:**
- `id` (string): Unique class ID (e.g., "priest")
- `def` (table): Class definition table
  ```lua
  {
    display_name = "Priest",
    armor_types = {
      "cloth"
    },
    bonus_statistics = {
      strength = 0,
      agility = 0,
      stamina = 0,
      intellect = 2,
      spirit = 3
    },
  }

### `rpg.register_armor_type(id, def)`
Registers a new armor type.

**Parameters:**
- `id` (string): Unique class ID (e.g., "priest")
- `def` (table): Class definition table

**Example:**

  ```lua
  {
    display_name = "Cloth",
  }

### `rpg.register_welcome_message(msg)`
Registers welcome messages that are sent to the player after character creation. The messages can contain placeholders.

**Placeholders:**
- `{player_name}`: Player's name.
- `{race}`: Race display name.
- `{class}`: Class display name.
- `{level}`: Starting level.

**Example:**
  ```lua
  rpg.register_welcome_message("Welcome, {player_name}! You are a {race} {class}.")