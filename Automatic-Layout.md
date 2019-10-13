StdUi Provides a way to build your own window using 12 column layout like Bootstrap:
[https://getbootstrap.com/docs/4.3/layout/grid/](https://getbootstrap.com/docs/4.3/layout/grid/)

# EasyLayout

First, you need to bootstrap easy layout functionality to any frame that is going to be container. This will add 2 new methods to your `Frame`:

**Methods:**

* `AddRow(config)` - Adds new row to config, returns `Row` object, for config reference, look below.
* `DoLayout()` - Performs layout mechanism to align widgets. This needs to be called each time frame is resized or once when it is shown.

```lua
StdUi:EasyLayout(parent, config)
```

**Arguments:**

* `parent` - `Frame` that is going to be layout container
* `config` - optional configuration, look below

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
}```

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