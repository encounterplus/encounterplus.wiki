## EntityDefintion

Defines specific Entity inside game system. 

| attribute | type | description |
| --- | --- | --- |
| name | String | Internal entity name. |
| title | String? | Translated entity name. When empty, app will populate it from language translations using `label` attribute as a key |
| label | String | Slugified entity name. Used when referencing single entity. | 
| icon | String? | Path to default entity icon. If empty, app will try to load icon as `/icons/{label}.png` |
| collection | EntityDefinition.Collection | 
| role | Role? | Role value used when creating token on battle map. Available values: `friendly`, `hostile`, `neutral`. Default: `hostile` |

#### EntityDefintion.Collection

| attribute | type | description |
| --- | --- | --- |
| title | String? | Translated entity collection name. When empty, app will populate it from language translations using `label.many` attribute |
| label | String | Slugified entity collection. Used when referencing entity collection, filenames, asset directory | 