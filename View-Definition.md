Defines _View_ configuration for specific _Entity_ inside game system.

### Example configuration

```json
{
  "debug": false,
  "spacing": 8,
  "padding": [
    20,
    20,
    20,
    20
  ],
  "footer": true,
  "images": false,
  "views": [
    {
      "type": "hStack",
      "alignment": "leading",
      "width": 0,
      "views": [
        {
          "type": "image",
          "value": "{{imagePath}}",
          "link": "{{imagePath}}",
          "borderWidth": 5,
          "borderColor": "#000000",
          "height": 80
        },
        {
          "type": "vStack",
          "alignment": "leading",
          "width": 0,
          "views": [
            {
              "value": "{{name}}",
              "style": "title",
            },
            {
              "value": "{{data.class}}",
              "style": "subtitle",
            },
          ]
        }
      ]
    },
    {
      "type": "divider",
    },
    {
      "type": "text",
      "value": 
      "**Strength** [{{data.strength|signed|default:'+0'}}](/roll/d20{{data.strength|signed|default:'+0'}})  **Agility** [{{data.agility|signed|default:'+0'}}](/roll/d20{{data.agility|signed|default:'+0'}}) **Presence** [{{data.presence|signed|default:'+0'}}](/roll/d20{{data.presence|signed|default:'+0'}}) **Toughness** [{{data.toughness|signed|default:'+0'}}](/roll/d20{{data.toughness|signed|default:'+0'}})",
    },
    {
      "type": "text",
      "value": "**HP** {{data.hpCurrent}}/{{data.hpMaximum}} {% if data.armor.name and data.armor.value %}**{{data.armor.name}}** {{data.armor.value}}{% else %}**Armor** —{% endif %} **Omens** {{data.omens|default:'—'}}",
    },
    {
      "type": "divider",
    },
    {
      "value": "Equipment",
      "style": "section",
      "padding": [6, 0, 6, 0]
    },
    {
      "type": "text",
      "value": "{% for item in data.items %}▸**{{item.name}}** {{item.text}}\n{% endfor %}\n\n**Silver** {{data.silver|default:'0'}}",
    },
    {
      "type": "divider",
    },
    {
      "value": "Description",
      "style": "section",
      "padding": [6, 0, 6, 0]
    },
    {
      "type": "text",
      "value": "{{descr}}",
    },
    {
      "type": "image",
      "alignment": "center",
      "value": "/images/sigil-yellow.png",
      "width": 0,
      "height": 80,
    },
  ],
  "background": {
    "type": "zStack",
    "views": [
      {
        "type": "vStack",
        "views": [
          {
            "type": "image",
            "value": "/images/top.jpg",
            "imageResizeMode": "tile",
            "height": 60,
          },
          {
            "type": "spacer",
          },
          {
            "type": "image",
            "value": "/images/paper-bottom.png",
            "imageResizeMode": "tile",
            "height": 400,
          }
        ]
      }
    ]
  }
}
```

## Attributes

| attribute | type | description |
| --- | --- | --- |
| title | String? | View title, not showing anywhere right now |
| debug | Bool? | Enable/Disable view debugging (show view frames and data context in JSON) |
| spacing | Number? | Default spacing between views in the root layout |
| padding | PaddingArray? | Padding for the root layout. See _PaddingArray_ bellow. |
| views | [View]? | Child views managed by the root layout. See _ViewDefinition.View_ bellow. |
| background | View? | Child view used as background. Can be complex layout or simple image. |
| footer | Bool? | Display footer text at bottom (source, and tags)
| images | Bool? | Display all images related to the entity at bottom

### PaddingArray

Array of numbers which specify padding around edges. Can be configured in several ways:

* 4 values `[Top, Leading, Bottom, Trailing]` - Different padding on all edges
* 2 values `[Top/Bottom, Leading/Trailing]` - Same padding on sides
* 1 value `[All Edges]` - Same padding on all edges

### VewDefinition.View

## Attributes

| attribute | type | description |
| --- | --- | --- |
| title | String? | View title, visible depending on view `type` |
| value | String? | Value, visible depending on view `type`. It supports Stencil Template, based on view `type` |
| type | ViewType? | Base view type. See _ViewType_ bellow. Available values: `group`, `list`, `picker`. Default: `group` |
| attribute | String? | _attributeKeyPath_ . |

