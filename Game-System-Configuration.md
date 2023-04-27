## Entity Defintion

Defines specific Entity inside game system. 

```json
{
    "name": "Hero",
    "label": "hero",
    "collection": {
      "label": "heroes"
    },
    "loadable": true,
    "role": "friendly"
 }
```

| attribute | type | description |
| --- | --- | --- |
| name | String | Internal entity name. |
| title | String? | Translated entity name. When empty, app will try to find language translation using `label` attribute. |
| label | String | Slugified entity name. Used when referencing single entity. | 
| icon | String? | Path to default entity icon. If empty, app will try to load icon as `/icons/{label}.png` |
| collection | [Collection](#EntityDefintion-Collection) | See _EntityDefintion.Collection_ below.
| role | Role? | Role value used when creating token on battle map. Available values: `friendly`, `hostile`, `neutral`. Default: `hostile` |
| loadable | Bool? | Defines if entity can be loaded into initiative tracker and/or battle map. Default: false

#### EntityDefintion.Collection

| attribute | type | description |
| --- | --- | --- |
| title | String? | Translated entity collection name. When empty, app will try to find language translation using using `label.many` attribute. |
| label | String | Slugified entity collection. Used when referencing entity collection, filenames, asset directory |

