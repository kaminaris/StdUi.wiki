# Component stability: **Beta**

# Text widgets

Documentation of [FontString](http://wowwiki.wikia.com/wiki/UIOBJECT_FontString) functions that comes in handy when creating lables, text

## Simple text
```lua
StdUi:FontString(parent, text, inherit)
```

**Description:**

Creates a simple [FontString](http://wowwiki.wikia.com/wiki/UIOBJECT_FontString) object that has set font, font size, effects according to `StdUi` configuration. Additionaly it is justified vertically to left and horizontally to middle.

**Arguments:**
* `parent` **Frame** - object that should be a parent of font string
* `text` **string** - Text that should be visible
* `inherit` **FontString** - object that should be used as template

**Returns:**
* [`FontString`](http://wowwiki.wikia.com/wiki/UIOBJECT_FontString)

**Example:**

```lua
local text = self:FontString(frame, 'Some text');
```