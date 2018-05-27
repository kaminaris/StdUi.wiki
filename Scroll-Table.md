
# Scroll Table

Scroll Table is a special widget based on [https://www.wowace.com/projects/lib-st](https://www.wowace.com/projects/lib-st).

Code was rewritten and it is **not compatible with original**!

## Initialization
```lua
local scrollTable = StdUi:ScrollTable(parent, cols, numRows, rowHeight, highlight);
```

**Description:**

Creates a advanced scrolling table that is perfect for tabular data.

![](https://i.imgur.com/hpWLOPw.png)

**Arguments:**
* `parent` **Frame** - object that should be a parent of scrolling table
* `cols` **object** - Column definition object, explained below
* `numRows` **number** - Number of visible rows
* `rowHeight` **number** - Height of a row
* `highlight` (optional) **Color** - Color which should be used as highlight in format `{r = 1, g = 1, b = 1, a = 1,}`

**Returns:**
* `object`
