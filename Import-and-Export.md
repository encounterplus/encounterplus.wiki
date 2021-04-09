## Data Format

EncounterPlus is using XML files as a data exchange format, packed into ZIP archive along with other files (images, tokens, fonts, styles, etc..).

A special file extension can be used for automatic import using Files app or Airdop transfer, although it’s not necessary.

### Compendium

The archive can use .compendium file extension and it must contain compendium.xml definition file in the root. It can contain monsters, players, items, spells folders with images.

* [Compendium](https://help.encounter.plus/elements/compendium.html)

Elements:

* [Monster](https://help.encounter.plus/elements/monster.html)
* [Player](https://help.encounter.plus/elements/player.html)
* [Item](https://help.encounter.plus/elements/item.html)
* [Spell](https://help.encounter.plus/elements/spell.html)
### Module & Campaign

The archive can use .campaign or .module file extensions and it must contain campaign.xml or module.xml file. It can contain multiple folders with various files, which will be copied during import. A special assets folder is used for HTML styles, javascript, font and images.

* [Campaign](https://help.encounter.plus/elements/campaign.html)
* [Module](https://help.encounter.plus/elements/module.html)

Elements:

* [Page](https://help.encounter.plus/elements/page.html)
* [Encounter](https://help.encounter.plus/elements/encounter.html)
* [Map](https://help.encounter.plus/elements/map.html)
* [Group](https://help.encounter.plus/elements/group.html)
### Pack

The archive can use .pack file extensins and it must contain pack.xml file. It can contain multiple folders with various files, which will be copied during import.

* [Pack](https://help.encounter.plus/elements/pack.html)

Elements:

* [Asset](https://help.encounter.plus/elements/asset.html)
* [Group](https://help.encounter.plus/elements/group.html)
