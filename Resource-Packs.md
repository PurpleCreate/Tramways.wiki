## Station Name Signs

When retexturing Station Name Signs, you may want to override the default text color and positioning. You can do this by creating a JSON file at `(pack root)/tramways/tramways_name_sign/(block id).json`. The content should look like this:

```json
{
  "align": "center",
  "color": "white",
  "offset": 0,
  "width": 80
}
```

- `align` - the text's alignment, valid values:
  - `left`
  - `right`
  - `center`
- `color` - the text's color, valid values:
  - `white`
  - `orange`
  - `magenta`
  - `light_blue`
  - `yellow`
  - `lime`
  - `pink`
  - `gray`
  - `light_gray`
  - `cyan`
  - `purple`
  - `blue`
  - `brown`
  - `green`
  - `red`
  - `black`
- `offset` - the text's offset
- `width` - the max width of a line of text ***[removed in 0.1.3, will be set to 80 or 160 (for extended signs)]***