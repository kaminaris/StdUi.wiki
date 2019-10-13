StdUi Provides a way to build your own window using 12 column layout like Bootstrap:
[https://getbootstrap.com/docs/4.3/layout/grid/](https://getbootstrap.com/docs/4.3/layout/grid/)

# EasyLayout

First, you need to bootstrap easy layout functionality to any frame that is going to be container. This will add 2 new methods to your `Frame`:

**Methods:**

* `AddRow(config)` - Adds new row to config, returns `Row` object, for config reference, [look below](https://github.com/kaminaris/StdUi/wiki/Automatic-Layout#easylayoutrow).
* `DoLayout()` - Performs layout mechanism to align widgets. This needs to be called each time frame is resized or once when it is shown.

```lua
StdUi:EasyLayout(parent, config)
```

**Arguments:**

* `parent` - `Frame` that is going to be layout container
* `config` - optional configuration, look below

**Named children:**

In addition to new methods, 2 new named children will be added to frame:

* `stdUi` - reference to current `StdUi` library instance
* `layout` - layout configuration, if you decide to modify layout config, run `DoLayout()` again.

**Layout Config:**

```lua
{
	gutter  = 10, -- distance between component horizontally
	columns = 12, -- number of columns
	padding = { -- internal container padding
		top    = 0, 
		right  = 10,
		left   = 10,
		bottom = 10,
	}
}
```

**Row Config**

```lua
{
	margin = { -- Whole row margins
		top    = 0,
		right  = 0,
		bottom = 15,
		left   = 0
	}
}
```

## EasyLayoutRow

This function is equivalent of running directly `frame:AddRow(config)` and basically it is responsible for handling and drawing rows.

```lua
StdUi:EasyLayout(parent, config)
```

**Returns:**

`Row` object as follows:

```lua
{
	parent   = parent, -- parent frame
	config   = {}, -- row config or default row config
	elements = {}, -- list of row elements
	-- And methods described below
}
```

**Row Methods**

* `AddElement(frame, config)` - adds a single widget to row, as for config look below
* `AddElements(..., config)` - adds multiple widgets to row, config parameter unlike in previous function, supports even columns by setting config to `{ column = 'even' }`
* `GetColumnsTaken()`- Calculates how many columns has been taken in this row
* `DrawRow(parentWidth, yOffset)` - Draws a single row, **Do not call it directly**, it gets called in `DoLayout()` function.

### Widget Config

```lua
{
	fullSize = false, -- if you set it to true, a single widget will cover entire parent, not just horizontally
	fullHeight = false, -- if you set it to true, widget will take remaining vertical space in parent.
	margin = {
		top    = 0,
		right  = 0,
		bottom = 0,
		left   = 0
	}
}
```