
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

## Column definition

Columns definition (parameter `cols`) is basically an array of objects. Each object is a column definition as follows:

```lua
{
	name         = 'Item', -- Header text
	width        = 32, -- Width of a column
	align        = 'LEFT', -- Align of text in cell (it does NOT affect header text alignment)
	index        = 'icon', -- Data index of cell
	format       = 'icon', -- Format of data - explained below 
	sortable	 = false, -- If this is set to false, column is not sortable
	events		 = { -- Events that are set to each cell in this column, explained below
		OnEnter = function(rowFrame, cellFrame, data, cols, row, realRow, column, table, button, ...)
			-- event handler
		end,
		onLeave = function(rowFrame, cellFrame, data, cols, row, realRow, column, table, button, ...)
			-- event handler
		end
	},
},
```
