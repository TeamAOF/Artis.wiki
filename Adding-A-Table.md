There are two locations where tables can be added. One is in the `config` folder of an instance, and the other is in the `static_data` folder of an instance or a mod. In either case, the file must be named `artis.json5` and be in the root directory of whichever folder it's in.

## Structure
A standard config file would look like this:
```json5
{
  "tables": {
    "artis:test_table": {
      "width": 4,
      "height": 3,
      "generate_assets": true,
      "color": "#7F76D1"
    }
  },
}
```

The elements are as follows:
- `tables`: The JSON block that tables are entered in. If a `tables` block does not exist, the whole file will be treated as a `tables` block.
- Table type
  - The key of a table type object *must* be a valid Identifier. It will be used as the ID for registering both the block and the table type itself. May not collide with other tables, or block or item IDs.
- `width`: How many columns the table will have. See note below. Required.
- `height`: How many rows the table will have. See note below. Required.
- `generate_assets`: Whether Artis should generate a blockstate and model for the table. Optional; defaults to `false` if not present.
- `color`: The color to be used for the table's GUI, and to be displayed on the generated model. Optional; defaults to having a vanilla-colored GUI and no color overlay on the model.

## A note
The `width` and `height` parameters can *technically* be any number between 1 and 9. However, it is not recommended to have either a width or height above 5 slots. This can cause some issues with auto-sized guis, due to the gui simply being too large to fit on a standard screen. Artis auto-generates the placement and sizing for all of its guis, and multiple hours of work have not been able to rectify this situation. This issue has been declared as a **wontfix**, and it can lead to issues with the accessibility of your mod pack. If you don't want to have your table look like the image below, please restrict your table dimensions to 5x5 or lesser. Thank you for your concern.

![A demonstration of a table greater than 5x5](https://cdn.discordapp.com/attachments/635610913235402762/639704905258500106/unknown.png)