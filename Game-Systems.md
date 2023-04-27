_Encounter+ will support multiple game systems from version v5.0.0 (currently in beta)._

# Creating new game system

> Creating new game system from scratch it's not an easy task. It will probably take some time, but don't let that discourage you. The hardest part is to design a meaningful _data structures_ for each _entity_ you want to include in the system, so a good understanding of the system itself is a must. 

You can create new game system using `app settings > current game system > create` action, which will create new _system_ entity in the local database and corresponding system data folder with some configurations and data.

<img width="473" alt="Screenshot 2023-03-15 at 17 15 41" src="https://user-images.githubusercontent.com/925257/225372840-95240042-8b08-4114-8c8a-d9610aece8c4.png">

## System entity, configuration, and data location

Each game system installed in the E+ app is represented by the _system_ entity stored in the local database. You can see all installed systems in the `app settings > current game system`. Every _system_ entity have a corresponding data folder located in `Documents > Encounter+ > systems > systemID`. This data folder contains multiple configuration files (in JSON format), images, icons, and other assets required for the _system_ to fully operate. 

<img width="730" alt="Screenshot 2023-03-15 at 17 12 37" src="https://user-images.githubusercontent.com/925257/225372116-0365f4fa-7c1a-45fa-a395-2bffbe35806e.png">

### Configuration files

System configuration files are stored in the system data folder `Documents > Encounter+ > systems > systemID` and must be written in the specific JSON format, depending on the configuration file, and type.

---

#### Main configuration files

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

#### Entity Defintion

| attribute | type | description |
| --- | --- | --- |
| name | String | Internal entity name. |
| title | String? | Translated entity name. When empty, app will populate it from language translation using `label` attribute as a key |
| label | String? | Slugified entity name. Used as key when referencing entities |
| icon | String? | Path to default entity icon. If empty, app will try to load icon as `/icons/{label}.png` |
| collection | EntityDefinition.Collection |
| role | Role? | Role value used when creating token on battle map. Available values: `friendly`, `hostile`, `neutral`. Default: `hostile`


`types.json`

This configuration file define multiple data types (named key-value pairs) which can be used across the whole game system. Values can localised to multiple languages using a specific string format (see localisation section later in this document)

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

`filters.json`

This configuration file define search filters for each entity.

Example configuration:

```json
[
  {
    "entity": "Spell",
    "params": [
      {
        "attribute": "type",
        "attributeType": "SpellType",
        "title": "Spell.Type"
      },
      {
        "attribute": "source",
        "title": "Spell.Source",
        "dynamic": true
      }
    ],
    "group": [
      {
        "attribute": "type",
        "title": "Spell.Type"
      },
      {
        "attribute": "name",
        "title": "Spell.Name"
      }
    ],
    "sort": [
      {
        "attribute": "name",
        "title": "Spell.Name"
      }
    ]
  }
]
```







