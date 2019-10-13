StdUi Provides a way to build your own window using 12 column layout like Bootstrap:
[https://getbootstrap.com/docs/4.3/layout/grid/](https://getbootstrap.com/docs/4.3/layout/grid/)

# EasyLayout

First, you need to bootstrap easy layout functionality to any frame that is going to be container:

```lua
StdUi:EasyLayout(parent, config)
```

**Arguments:**

* `parent` - `Frame` that is going to be layout container
* `config` - optional configuration, look below

**Config:**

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
