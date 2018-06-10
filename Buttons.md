
# Buttons

Documentation of [FontString](http://wowwiki.wikia.com/wiki/UIOBJECT_FontString) functions that comes in handy when creating lables, text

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