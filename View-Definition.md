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
| spacing | Number? | Default spacing between subviews in the root view |
| padding | PaddingArray? | Padding for the root layout. See _PaddingArray_ bellow. |
| views | [View]? | Array of subviews managed by the root view. See _ViewDefinition.View_ bellow. |
| background | View? | Background view. Can be complex layout or simple image. |
| footer | Bool? | Display footer text at bottom (source, and tags)
| images | Bool? | Display all images related to the entity at bottom

### PaddingArray

Array of numbers which specify padding around edges. Can be configured in several ways:

* 4 values `[Top, Leading, Bottom, Trailing]` - Different padding on all edges
* 2 values `[Top/Bottom, Leading/Trailing]` - Same padding on sides
* 1 value `[All Edges]` - Same padding on all edges

### VewDefinition.View

| attribute | type | description |
| --- | --- | --- |
| title | String? | View title, visible depending on view `type` |
| value | String? | Content value depending on view `type`. It supports Stencil Template, based on view `type` |
| type | ViewType? | Base view type. See _ViewType_ bellow. Available values: `vStack`, `hStack`, `zStack`, `list`, `grid`, `flow`, `divider`, `spacer`, `text`, `label`, `image`. Default: `label` |
| attribute | String? | _attributeKeyPath_ for `list` type. Must be array of objects. |
| style | String? | Name of the text style from base theme |
| link | String? | url triggered after view tap |
| alignment | Alignment? | Frame alignment. Available values: `topLeading`, `top`, `topTrailing`, `leading`, `center`, `trailing`, `bottomLeading`, `bottom`, `bottomTrailing` |
| spacing | Number? | Spacing between sub views |
| padding | PaddingArray? | Padding for the content layout. See _PaddingArray_ bellow. |
| bgColor | String? | Background color. Hex format |
| borderColor | String? | Border color. Hex format |
| borderWidth | Number? | Border width. |
| imageResizeMode | ImageResizeMode? | Resize mode for `image` type. Available values: `stretch`, `aspectFit`, `aspectFill`, `tile`. Default: `stretch` |
| divider | Bool? | Horizontal divider below `label` type |
| width | Number? | Frame width. 0 = Maximum Width, -1 = Minimal Width |
| height | Number? | Frame Height. 0 = Maximum Height, -1 = Minimal Height |
| views | [View]? | Array of subviews managed by this view |

### ViewType

Each view inside View Definition has a type. Some attributes are relevant only for specific view types.

**Layouts**
* `vStack` - Vertical layout.
* `hStack` - Horizontal layout.
* `zStack` - Zaxis layout. 
* `flow`, - Horizontal flow layout.

**Generators**
* `list` - Subviews are automatically generated based on `attribute` property, where each view is using the same `view` configuration.

**Views**
* `label` - Simple text view. Fastest to render. Stencil template supported.
* `text` - Text view. Markdown supported. Stencil template supported. Can be used in conjunction with `title` attribute.
* `image` - Image view. Image source is defined in `value` attribute. Supports multiple resize modes `imageResizeMode`
* `divider` - Horizontal or vertical line
* `spacer` - Empty spacer

## Stencil Templates

Text content inside text views can be modified by using Stencil templates. It's a powerful template system which can be used to format or transform entity data in specific way. More information about language syntax can be found at [Stencil Website](https://stencil.fuller.li/en/latest/)

```markdown
{% if data.perception %}
### Perception
{{data.perception|map: 'Proficiency'}} in Perception
{% endif %}

### Saving Throws
{{data.fortitude|map: 'Proficiency'|suffix: ' in Fortitude'}}
{{data.reflex|map: 'Proficiency'|suffix: ' in Reflex'}}
{{data.will|map: 'Proficiency'|suffix: ' in Will'}}

{% if data.skills%}
### Skills
{% for text in data.skills %}
{{text}}{% endfor %}
{% endif %}
```






