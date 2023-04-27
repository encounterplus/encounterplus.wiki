## Entity Defintion

Defines _Entity_ configuration inside game system. 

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
| collection | Collection | See _EntityDefintion.Collection_ below.
| role | String? | Role value used when creating token on battle map. Available values: `friendly`, `hostile`, `neutral`. Default: `hostile` |
| loadable | Bool? | Defines if entity can be loaded into initiative tracker and/or battle map. Default: false

#### EntityDefintion.Collection

| attribute | type | description |
| --- | --- | --- |
| title | String? | Translated entity collection name. When empty, app will try to find language translation using using `label.many` attribute. |
| label | String | Slugified entity collection. Used when referencing entity collection, filenames, asset directory |

## Form Defintion

Defines _Form_ configuration for specific _Entity_ inside game system.

```json
{
  "title": "Test",
  "sections": [
    {
      "type": "group",
      "fields": [
        {
          "title": "Picker",
          "type": "picker",
          "attribute": "data.picker",
          "attributeType": "Rarity"
        },
        {
          "title": "MultiPicker",
          "type": "multiPicker",
          "attribute": "data.multiPicker",
          "visibleIf": "{{data.picker}}",
          "attributeType": "Feat"
        },
        {
          "title": "Text",
          "attribute": "data.text"
        }, 
        {
          "title": "Number",
          "type": "number",
          "attribute": "data.number"
        }, 
        {
          "placeholder": "Text Area",
          "type": "textArea",
          "attribute": "data.textArea"
        }, 
      ]
    },
    {
      "type": "group",
      "fields": [
        {
          "title": "Form",
          "type": "form",
          "text": "{{data.nested.name}} | {{data.nested.text}}",
          "form": {
            "title": "Feat",
            "sections": [
              {
                "type": "group",
                "fields": [
                  {
                    "title": "Name",
                    "attribute": "data.nested.name"
                  }, 
                ]
              },
              {
                "type": "group",
                "fields": [
                  {
                    "placeholder": "Text",
                    "type": "textArea",
                    "attribute": "data.nested.text"
                  },
                ]
              }
            ]
          }
        },
      ]
    }
  ]
}
```

| attribute | type | description |
| --- | --- | --- |
| title | String? | Form title showing inside navigation bar. |
| sections | [Section] | Array of sections containing form fields. See _FormDefinition.Section_ bellow.
| partial | String? | Name of partial form definition located in the `partials` directory.

### FormDefinition.Section

| attribute | type | description |
| --- | --- | --- |
| title | String? | Section title. |
| type | SectionType? | Available values: `group`, `list`, `picker`. Default: `group` |

#### SectionType
* `group` - Standard section with fields groupled together
* `list` - Dynamic list where each entry represent another form.
* `picker` - Dynamic picker where each entry represent one value to pick from



