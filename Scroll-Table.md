# Component stability: **Beta**

# Scroll Table

Scroll Table is a special widget based on [LibScrollingTable](https://www.wowace.com/projects/lib-st).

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
* `ScrollTable`

## Column definition

Columns definition (parameter `cols`) is basically an array of objects. Each object is a column definition as follows:

```lua
{
	name         = 'Item', -- Header text
	width        = 32, -- Width of a column
	align        = 'LEFT', -- Align of text in cell (it does NOT affect header text alignment)
	index        = 'icon', -- Data index of cell
	format       = 'icon', -- Defines how ScrollTable should display cells in this column - explained below 
	sortable     = false, -- If this is set to false, column will not be sortable
	events	     = { -- Events that are set to each cell in this column, explained below
		OnEnter = function(rowFrame, cellFrame, data, cols, row, realRow, column, table, button, ...)
			-- event handler
		end,
		onLeave = function(rowFrame, cellFrame, data, cols, row, realRow, column, table, button, ...)
			-- event handler
		end
	},
},
```

## Table data format

This widget as opposed to [LibScrollingTable](https://www.wowace.com/projects/lib-st) supports only one but very flexible data format. Basically each row is table that can have any data in it. You decide which of them are being displayed by defining `index` (Data index of cell). Example data format:

```lua
local data = {
	{columnSomething = 'My data', column2 = 23, notVisibleData = 'abc'},
	{columnSomething = 'My data2', column2 = 12, notVisibleData = 'abc'},
	{columnSomething = 'My data3', column2 = 43, notVisibleData = 'abc'},
};
```

If there is no column that has index = `'notVisibleData'` then it will not be visible in table. Columns index can be number as well.

## Events

There are 2 types of events in this widget:

1. Cell Events - executed on each cell
2. Header Events - executed on each header

Handlers are NOT limited to `OnEnter`, `OnLeave`, `OnClick`. It can be anything that is supported by [`Button`](https://wow.gamepedia.com/Widget_handlers#Button). Possible event types:

* OnAttributeChanged
* OnChar
* OnClick
* OnDoubleClick
* OnDragStart
* OnDragStop
* OnEnter
* OnEvent
* OnHide
* OnKeyDown
* OnKeyUp
* OnLeave
* OnLoad
* OnMouseDown
* OnMouseUp
* OnMouseWheel
* OnReceiveDrag
* OnShow
* OnSizeChanged
* OnUpdate
* PostClick
* PreClick

Keep in mind that setting `OnEnter`, `OnLeave`, `OnClick` on cell events or `OnClick` on header events **will override default handlers**.

## Column data format

Column data format defines how each cell in particular column is being displayed. So far supported types are:

* `'text'` - cell will be displayed and sorted as string
* `'number'` - cell will be displayed and sorted as number
* `'money'` - cell will be displayed as colored money string and sorted as number
* `'icon'` - cell will be displayed as texture and sorted as string
* `function` - cell will execute a custom function that was provided in column definition