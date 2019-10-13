## Component stability: **Beta**

## Progress Bar
```lua
StdUi:ProgressBar(parent, width, height, vertical)
```

### Description

Progress Bar is actually blizzard [`StatusBar`](http://wowwiki.wikia.com/wiki/Widget_API#StatusBar) which has additional features. Keep in mind that widget will not be visible if you will not provide width and height, it has no defaults.

### Arguments

| Argument   | Type       | Optional | Description                                                                  |
|------------|------------|----------|------------------------------------------------------------------------------|
| `parent`   | **Frame**  | -        | Object that should be a parent                                               |
| `width`    | **number** | -        | Width of the progress bar                                                    |
| `height`   | **number** | -        | Height of the progress bar                                                   |
| `vertical` | **bool**   | Default: false        | Indicates if progress bar should be vertical (default horizontal) |

### Named children

| Child                 | Type           | Description                                   |
|-----------------------|----------------|-----------------------------------------------|
| `progressBar.text`    | **FontString** | Font string that is used as progress bar text |
| `progressBar.texture` | **Texture**    | Texture that is used as bar                   |

### Returns

* [`StatusBar`](http://wowwiki.wikia.com/wiki/Widget_API#StatusBar)

### Example

```lua
local progressBar = StdUi:ProgressBar(window, 200, 20);
```

### Methods

StdUi adds 2 custom methods to this object

| Function                      | Returns | Arguments | Description                                                                                                    |
|-------------------------------|---------|-----------|----------------------------------------------------------------------------------------------------------------|
| `GetPercentageValue()`        | **number** | -         | returns value in percentage, not rounded                                                                       |
| `TextUpdate(min, max, value)` | -        | **number**, **number**, **number** | returns formatted text to display on progress bar,  |

Override `TextUpdate` this if you wish to display custom text like this:

```lua
progressBar.TextUpdate = function(self, min, max, value) -- custom text, self is instance of progress bar
   return min .. ' - ' .. max .. ' (' .. value .. ')';
end;
```

In addition it has all `StatusBar` methods:

| Function                                           |  Description                            |
|----------------------------------------------------|---------------------------------------|
| `GetMinMaxValues()`                                | Get the current bounds of the bar.     |
| `GetOrientation()`                                 | 'HORIZONTAL' or 'VERTICAL'             |
| `GetStatusBarColor()`                              |                                        |
| `GetStatusBarTexture()`                            | Returns the texture object for the bar |
| `GetValue()`                                       | Get the current value of the bar.      |
| `SetMinMaxValues(min, max)`                        | Set the bounds of the bar.             |
| `SetOrientation(orientation)`                      | 'HORIZONTAL' or 'VERTICAL'.            |
| `SetStatusBarColor(r, g, b[, alpha])`              | Set the color of the bar.              |
| `SetStatusBarTexture('file' or texture[,'layer'])` | Sets the texture of the bar.           |
| `SetValue(value)`                                  | Set the value of the bar.              |


It also inherits from Frame, so for rest of the methods check: [Here](https://github.com/kaminaris/StdUi/wiki/Frame-Methods)

### Events

* `OnValueChanged(self, value)`

> **Warning**: By default progress bar is already hooked on `OnValueChanged` script handler. 
So if you plan to override it. Make sure to update text yourself.

Other than that, `StatusBar` inherits from `Frame` so it has all event handlers from it. 
You can check list: [Here](https://github.com/kaminaris/StdUi/wiki/Frame-Script-Handlers).

## Demo

![](https://i.imgur.com/8eqlXSn.gif)

```lua
local StdUi = LibStub('StdUi');

local window = StdUi:Window(UIParent, 300, 400, 'Title');
window:SetPoint('CENTER');

local pb = StdUi:ProgressBar(window, 200, 20);
StdUi:GlueTop(pb, window, 20, -40, 'LEFT');
pb:SetMinMaxValues(0, 1000);
pb:SetValue(300);

local pb2 = StdUi:ProgressBar(window, 200, 20);
StdUi:GlueBelow(pb2, pb, 0, -10);
pb2:SetMinMaxValues(0, 1000);
pb2:SetReverseFill(true);
pb2.TextUpdate = function(self, min, max, value) -- custom text
	return min .. ' - ' .. max .. ' (' .. value .. ')';
end;
pb2:SetValue(700);

local pb3 = StdUi:ProgressBar(window, 30, 200, true);
StdUi:GlueBelow(pb3, pb2, 0, -10, 'LEFT');
pb3:SetMinMaxValues(0, 1000);
pb3:SetValue(700);
pb3:SetReverseFill(true);
pb3.text:Hide(); -- no text

local pb4 = StdUi:ProgressBar(window, 30, 200, true);
StdUi:GlueAfter(pb4, pb3, 10, 0);
pb4:SetMinMaxValues(0, 1000);
pb4:SetValue(300);
pb4:SetStatusBarColor(1,0,0,0.6) --custom color

local t1 = 0;
local val = pb3:GetValue();
window:SetScript('OnUpdate', function(_, elapsed)
	t1 = t1 + elapsed;
	if t1 > 0.1 then
		t1 = 0;
		val = val + 5;
		if val >= 1000 then
			val = 0;
		end
		pb:SetValue(val);
		pb2:SetValue(val);
		pb3:SetValue(val);
		pb4:SetValue(val);
	end
end);
```