Defines _Form_ configuration for specific _Entity_ inside game system.

### Example configuration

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

## Attributes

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
| attribute | String? | _attributeKeyPath_ for `list` type. Must be array of objects. |
| attributeType | String? | _SystemType_ data mapping for `picker` type. |
| listItemTitle | String? | Item title for `list` type. Stencil template supported | 
| listItemDetail | String? | Item detail for `list` type. Stencil template supported | 
| listItemValue | String? | Item value for `list` type. Stencil template supported | 
| visibleIf | String? | Stencil template to evaluate _Visible_ condition.  |
| hiddenIf | String? | Stencil template to evaluate _Hidden_ condition. |

#### SectionType
* `group` - Standard section with fields groupled together
* `list` - Dynamic list where each entry represent another form.
* `picker` - Dynamic picker where each entry represent one value to pick from