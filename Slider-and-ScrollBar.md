# Component stability: **Beta**

Slider component lets you create or style existing scrollbars:

As for styling:

* [StyleScrollBar](https://github.com/kaminaris/StdUi/wiki/Slider-and-ScrollBar#style-scrollbar)

And for creating:

* [Slider Button](https://github.com/kaminaris/StdUi/wiki/Slider-and-ScrollBar#slider-button)
* [Slider](https://github.com/kaminaris/StdUi/wiki/Slider-and-ScrollBar#slider)
* [Slider With Box](https://github.com/kaminaris/StdUi/wiki/Slider-and-ScrollBar#slider-with-box)
* [ScrollBar](https://github.com/kaminaris/StdUi/wiki/Slider-and-ScrollBar#scrollbar)

## Style Scrollbar
```lua
StdUi:StyleScrollBar(scrollBar)
```

**Description:**

Removes all textures from existing scrollbar and changes it to look more like StdUi (ElvUI) style.

**Arguments:**
* `scrollBar` **ScrollBar** - object that should be styled

## Slider Button
```lua
StdUi:SliderButton(parent, width, height, direction)
```

**Description:**

Simple Slider button with arrow texture (up or down)

**Arguments:**
* `parent` **Frame** - object that should be a parent of Button
* `width` **number** (Optional) - Width of the Button
* `height` **number** (Optional) - Height of the Button
* `direction` **string** - Direction of arrow, either `UP` or `DOWN`

**Returns:**
* [`Button`](https://wowwiki.fandom.com/wiki/Widget_API#Button)

**Example:**

```lua
local slider = StdUi:SliderButton(window, 100, 20, 'UP');
```

## Slider
```lua
StdUi:Slider(parent, width, height, value, vertical, min, max)
```

**Description:**

Simple Slider with thumb button that lets users drag it.

**Arguments:**
* `parent` **Frame** - object that should be a parent
* `width` **number** (Optional) - Width of the Slider
* `height` **number** (Optional) - Height of the Slider
* `value` **number** (Optional) - Current value
* `vertical` **boolean** (Optional) - If slider should be vertical, default = false (horizontal)
* `min` **number** - Minimum value
* `max` **number** - Maximum value

**Returns:**
* [`Slider`](https://wowwiki.fandom.com/wiki/UIOBJECT_Slider)

**Example:**

```lua
local slider = StdUi:Slider(window, 200, 30, 5, false, 0, 20);
```