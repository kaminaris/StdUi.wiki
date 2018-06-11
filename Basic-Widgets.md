There are few basic widgets you can use:

* [Frame](https://github.com/kaminaris/StdUi/wiki/Buttons#highlight-button)
* [Panel](https://github.com/kaminaris/StdUi/wiki/Buttons#button)
* [Panel With Label](https://github.com/kaminaris/StdUi/wiki/Buttons#square-button)
* [Panel With Title](https://github.com/kaminaris/StdUi/wiki/Buttons#square-button)
* [Texture](https://github.com/kaminaris/StdUi/wiki/Buttons#square-button)
* [Arrow Texture](https://github.com/kaminaris/StdUi/wiki/Buttons#square-button)

## Frame
```lua
StdUi:Frame(parent, width, height, inherits)
```

**Description:**

This is the simplest implementation of [Frame](http://wowwiki.wikia.com/wiki/XML/Frame) object that that does not have any backdrop.

**Arguments:**
* `parent` **Frame** - object that should be a parent
* `width` **number** (Optional) - Width of the frame
* `height` **number** (Optional) - Height of the frame
* `inherits` **string** (Optional) - Template to inherit from

**Returns:**
* [`Frame`](http://wowwiki.wikia.com/wiki/XML/Frame)

**Example:**

```lua
local frame = StdUi:Frame(UIParent, 50, 50);
```

## Panel
```lua
StdUi:Panel(parent, width, height, inherits)
```

**Description:**

Similar to [Frame]() widget but has proper backdrop.

**Arguments:**
* `parent` **Frame** - object that should be a parent
* `width` **number** (Optional) - Width of the panel
* `height` **number** (Optional) - Height of the panel
* `inherits` **string** (Optional) - Template to inherit from

**Returns:**
* [`Frame`](http://wowwiki.wikia.com/wiki/XML/Frame)

**Example:**

```lua
local panel = StdUi:Panel(UIParent, 100, 100);
```


## Panel With Label
```lua
StdUi:PanelWithLabel(parent, width, height, inherits, text)
```

**Description:**

Panel that has FontString in the center of frame. That font string is initially anchored to whole frame.

**Arguments:**
* `parent` **Frame** - object that should be a parent
* `width` **number** (Optional) - Width of the panel
* `height` **number** (Optional) - Height of the panel
* `inherits` **string** (Optional) - Template to inherit from
* `text` **string** - Text that should be on the Panel

**Returns:**
* [`Frame`](http://wowwiki.wikia.com/wiki/XML/Frame)

**Named children:**

* `panel.label` - **FontString** - font string that is used as panel text

**Example:**

```lua
local panel = StdUi:PanelWithLabel(UIParent, 200, 100, nil, 'Some text');
```


## Panel With Title
```lua
StdUi:PanelWithTitle(parent, width, height, text, titleWidth, titleHeight)
```

**Description:**

Panel that has title bar on the top of it. Title bar is anchored above the actual frame in 50% of its height.

**Arguments:**
* `parent` **Frame** - object that should be a parent
* `width` **number** (Optional) - Width of the panel
* `height` **number** (Optional) - Height of the panel
* `text` **string** (Optional) - Text that should be on the title bar
* `titleWidth` **number** (Optional, default: 100) - Width of title bar
* `titleHeight` **number** (Optional, default: 20) - Height of title bar

**Returns:**
* [`Frame`](http://wowwiki.wikia.com/wiki/XML/Frame)

**Named children:**

* `panel.titlePanel` - **Frame** - Title bar frame (instance of PanelWithLabel)
* `panel.titlePanel.label` - **FontString** - font string that is used as title bar text

**Example:**

```lua
local panel = StdUi:PanelWithTitle(UIParent, 200, 100, 'Title bar', 200, 32);
```