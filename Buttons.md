
StdUi has few buttons that you can use:

* [Highlight Button](https://github.com/kaminaris/StdUi/wiki/Buttons#highlight-button)
* [Button](https://github.com/kaminaris/StdUi/wiki/Buttons#button)
* [Square Button](https://github.com/kaminaris/StdUi/wiki/Buttons#square-button)

## Highlight Button
```lua
StdUi:HighlightButton(parent, width, height, text)
```

**Description:**

This is the simplest implementation of [Button](http://wowwiki.wikia.com/wiki/XML/Button) object that that does not have any backdrop. This button has just `text` and `highlight`. If you will not provide any text, button will be just Frame that has hover highlight.

**Arguments:**
* `parent` **Frame** - object that should be a parent of font string
* `width` **number** (Optional) - Width of the button
* `height` **number** (Optional) - Height of the button
* `text` **string** (Optional) - String that should be on button

**Returns:**
* [`Button`](http://wowwiki.wikia.com/wiki/XML/Button)

**Named children:**

* `button.text` - **FontString** - font string that is used as button text
* `button.highlightTexture` - **Texture** - Texture that is used

**Example:**

```lua
local button = StdUi:HighlightButton(window, 200, 20, 'Button Text');
```

## Button
```lua
StdUi:Button(parent, width, height, text)
```

**Description:**

This widget is the very similar to Highlight Button except it has proper backdrop.

**Arguments:**
* `parent` **Frame** - object that should be a parent of font string
* `width` **number** (Optional) - Width of the button
* `height` **number** (Optional) - Height of the button
* `text` **string** (Optional) - String that should be on button

**Returns:**
* [`Button`](http://wowwiki.wikia.com/wiki/XML/Button)

**Named children:**

* `button.text` - **FontString** - font string that is used as button text
* `button.highlightTexture` - **Texture** - Texture that is used

**Example:**

```lua
local button = StdUi:Button(window, 200, 20, 'Button Text');
```

## Square Button
```lua
StdUi:SquareButton(parent, width, height, icon)
```

**Description:**

Button with icon from this texture:  
![](https://raw.githubusercontent.com/Gethe/wow-ui-textures/live/Buttons/SquareButtonTextures.PNG)

**Arguments:**
* `parent` **Frame** - object that should be a parent of font string
* `width` **number** (Optional) - Width of the button
* `height` **number** (Optional) - Height of the button
* `icon` **string** (Optional) - Which icon should be used, allowed:
    * `'UP'` - Up arrow
    * `'DOWN'` - Down arrow
    * `'LEFT'` - Left arrow
    * `'RIGHT'` - Right arrow
    * `'DELETE'` - Delete icon

**Returns:**
* [`Button`](http://wowwiki.wikia.com/wiki/XML/Button)

**Named children:**

* `button.icon` - **Texture** - Texture of icon
* `button.iconDisabled` - **Texture** - Texture of icon when button is disabled
* `button.highlightTexture` - **Texture** - Texture that is used

**Example:**

```lua
local button = StdUi:SquareButton(window, 20, 20, 'DOWN');
```

## Demo

```lua
local StdUi = LibStub('StdUi');

local window = StdUi:Window(nil, 'test', 400, 300);
window:SetPoint('CENTER', 0, 0);

local hb = StdUi:HighlightButton(window, 200, 20, 'Highlight');
local b = StdUi:Button(window, 200, 20, 'Normal Button');
local sb = StdUi:SquareButton(window, 20, 20, 'DELETE');

StdUi:AutoPosition(window);
```

Result:  
![](blob:https://imgur.com/0683ffa2-0f4c-465a-988f-a19f80681a1a)