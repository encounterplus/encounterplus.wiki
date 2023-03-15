_Encounter+ will support multiple game systems from version v5.0.0 (currently in beta)._

# Creating new game system

> Creating new game system from scratch it's not an easy task. It will probably take some time, but don't let that discourage you. The hardest part is to design a meaningful _data structures_ for each _entity_ you want to include in the system, so a good understanding of the system itself is a must. 

You can create new game system using `app settings > current game system > create` action, which will create new _system_ entity in the local database and corresponding system data folder with some configurations and data.

![Screenshot 2023-03-15 at 16 51 40](https://user-images.githubusercontent.com/925257/225365976-61bd0981-88c7-4bea-88f9-68e51c621bc8.png)

## System entity, configuration, and data location

Each game system installed in the E+ app is represented by the _system_ entity stored in the local database. You can see all installed systems in the `app settings > current game system`. Every _system_ entity have a corresponding data folder located in `Documents > Encounter+ > systems > systemID`. This data folder contains multiple configuration files (in JSON format), images, icons, and other assets required for the _system_ to fully operate. 

### Configuration files

System configuration files are stored in the system data folder `Documents > Encounter+ > systems > systemID` and must be written in the specific JSON format, depending on the configuration file, and type.

`entities.json`

This configuration file define a collection of entities supported by the game system.

Example configuration:
```json
[
  {
    "name": "Monster",
    "label": "monster",
    "collection": {
      "label": "monsters"
    },
    "loadable": true
  },
  {
    "name": "Hero",
    "label": "hero",
    "collection": {
      "label": "heroes"
    },
    "loadable": true,
    "role": "friendly"
  }
]

```

`types.json`

This configuration file define multiple data types (named key-value pairs) which can be used across the whole game system.

Example configuration:

```json
{
  "MonsterType": {
    "beast": "MonsterType.Beast",
    "dragon": "MonsterType.Dragon",
    "humanoid": "MonsterType.Humanoid",
    "undead": "MonsterType.Undead"
  },
  "ItemType": {
    "armor": "ItemType.Armor",
    "weapon": "ItemType.Weapon",
    "potion": "ItemType.Potion",
    "scroll": "ItemType.Scroll"
  }
}
```







