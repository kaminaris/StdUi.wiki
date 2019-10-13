## Component stability: **Beta**

StdUi has 2 scroll frames:

* [Scroll Frame](https://github.com/kaminaris/StdUi/wiki/Scroll-Frames#scroll-frame)
* [Faux Scroll Frame](https://github.com/kaminaris/StdUi/wiki/Scroll-Frames#faux-scroll-frame)
* [Hybrid Scroll Frame](https://github.com/kaminaris/StdUi/wiki/Scroll-Frames#hybrid-scroll-frame)


## Scroll Frame
```lua
StdUi:ScrollFrame(parent, width, height, scrollChild)
```

### Description

This is the simplest implementation of [`ScrollFrame`](http://wowwiki.wikia.com/wiki/UIOBJECT_ScrollFrame). 
It's worth to note that implementation is **completely different** from blizzard. What does that mean?

* `ScrollBar` is **inside** of the element.
* Whole `ScrollFrame` is embedded on `Panel` (`Frame`).
* ScrollChild will have smaller width by approximately 18 pixels (17px for ScrollBar and 3x1px for padding)
* None of the elements have name, everything is kept private (as named children).

In practice, it means that it will **keep the constraints** of width/height or anchors. Nothing will be drawn outside of panel.

### Arguments

| Argument      | Type       | Optional | Description                                                                                                    |
|---------------|------------|----------|----------------------------------------------------------------------------------------------------------------|
| `parent`      | **Frame**  | -        | Object that should be a parent of ScrollFrame                                                                  |
| `width`       | **number** | -        | Width of the ScrollFrame                                                                                       |
| `height`      | **number** | -        | Height of the ScrollFrame                                                                                      |
| `scrollChild` | **Frame**  | Y        | Frame that should be used as ScrollChild, if you don't provide any element, new blank `Frame` will be created. |

### Named children

| Child         | Type      | Description                                                                     |
|---------------|-----------|---------------------------------------------------------------------------------|
| `scrollWidget.scrollFrame` | **Frame** | `ScrollFrame` child                                                             |
| `scrollWidget.scrollChild` | **Frame** | Frame that is used as scrollChild                                               |
| `scrollWidget.scrollBar`   | **Frame** | Scroll bar, refer to [this page](https://github.com/kaminaris/StdUi/wiki/Slider-and-ScrollBar#scrollbar). |

### Methods

| Function                          | Returns | Arguments | Description                                                                   |
|-----------------------------------|---------|-----------|-------------------------------------------------------------------------------|
| `SetScrollStep(scrollStep)`       | -       | **number**          | Sets scroll step in pixels                                                    |
| `GetChildFrames()`                | **Frame**, **Frame**, **Frame**, **Frame**      | -         | returns scrollBar, scrollChild, scrollUpButton, scrollDownButton child frames |
| `UpdateSize(newWidth, newHeight)` | -        | **number**, **number**          | Updates scroll frame size to new width and height                             |


### Returns

* [`Frame`](http://wowwiki.wikia.com/wiki/UIOBJECT_Frame)

### Example

```lua
local scrollWidget = StdUi:ScrollFrame(window, 200, 400);
```


## Faux Scroll Frame
```lua
StdUi:FauxScrollFrame(parent, width, height, displayCount, lineHeight, scrollChild)
```

### Description

`FauxScrollFrame` **directly inherits** `ScrollFrame`

Works pretty much the same as `ScrollFrame` however it does not have smooth scroll and only display a 
certain amount of items. Scrolling snaps to full items.

> **Note:** `FauxScrollFrame` must know how many of the items are inside and how much it can display at once.

### Arguments

| Argument       | Type       | Optional | Description                                                                                                    |
|----------------|------------|----------|----------------------------------------------------------------------------------------------------------------|
| `parent`       | **Frame**  | -        | Object that should be a parent of faux scroll frame                                                            |
| `width`        | **number** | -        | Width of the faux scroll frame                                                                                 |
| `height`       | **number** | -        | Height of the faux scroll frame                                                                                |
| `displayCount` | **number** | -        | Amount of items to display at once                                                                             |
| `lineHeight`   | **number** | -        | Height of each item inside                                                                                     |
| `scrollChild`  | **Frame**  | Y        | Frame that should be used as ScrollChild, if you don't provide any element, new blank `Frame` will be created. |

### Methods

| Function                                               | Returns | Arguments | Description                                                                                                             |
|--------------------------------------------------------|---------|-----------|-------------------------------------------------------------------------------------------------------------------------|
| `GetOffset()`                                          | **number** | -         | Gets scrolled offset                                                                                                    |
| `DoVerticalScroll(offset, itemHeight, updateFunction)` | -        | **number**, **number**, **function** | Performs verticall scroll to specified offset. **Do not use if if you don't know how to write updateFunction**          |
| `Redraw()`                                             | -        | -         | Redraws items in case of manual update from outside without changing parameters                                         |
| `Update(numItems, numToDisplay, buttonHeight)`         | -        | **number**, **number**, **number** | Forces redraw if you decide to change `lineHeight` or `displayCount`                                                    |
| `UpdateItemsCount(newCount)`                           | -        | **number** | Updates the total amount of items in ScrollChild and redraws. It is required if you dynamically change amount of items. |

`DoVerticalScroll` function paramters

| Parameter                 | Type | Description                                                                                                                                                                                     |
|--------------------------|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `offset`                 | **number**        | vertical scroll offset                                                                                                                                                                          |
| `itemHeight`             | **number** | height of single item in pixels                                                                                                                                                                 |
| `updateFunction(widget)` | **function** | `function` that will be executed after setting offset, `widget` is the referece to whole widget, example usage [is here](https://github.com/kaminaris/StdUi/blob/master/widgets/Scroll.lua#L295 | L310). |


### Named children

Same as `ScrollFrame` plus:

| Child                      | Type       | Description                                                                           |
|----------------------------|------------|---------------------------------------------------------------------------------------|
| `scrollFrame.lineHeight`   | **number** | Line height you provided when creating widget, it is used when redraw/scroll occurs   |
| `scrollFrame.displayCount` | **number** | Display count you provided when creating widget, it is used when redraw/scroll occurs |

### Returns

* [`Frame`](http://wowwiki.wikia.com/wiki/UIOBJECT_Frame)

### Example

![](https://i.imgur.com/jiLULT2.gif)

```lua
local StdUi = LibStub('StdUi');

local window = StdUi:Window(UIParent, 500, 500, 'Title');
window:SetPoint('CENTER');

local sf = StdUi:ScrollFrame(window, 200, 402);
StdUi:GlueTop(sf, window, 10, -30, 'LEFT');

local fsf = StdUi:FauxScrollFrame(window, 200, 402, 19, 21);
StdUi:GlueTop(fsf, window, -10, -30, 'RIGHT');

window.items = {};
window.items2 = {};

local list = {};
local function generateData(i)
	list = {};
	for n = 1, i do
		list[n] = {text = tostring(n), value = 'obj' .. n};
	end

end

generateData(100);

local function update(parent, btn, data)
	btn.data = data;
	btn:SetText(data.text);
	StdUi:SetObjSize(btn, 60, 20);
	btn:SetPoint('RIGHT');
	btn:SetPoint('LEFT');

	if not btn:HasScript('OnClick') then
		btn:SetScript('OnClick', function(self)
			print(self.data.value);
		end);
	end

	return btn;
end

StdUi:ObjectList(sf.scrollChild, window.items, 'Button', update, list, 1, 0, 0);

StdUi:ObjectList(fsf.scrollChild, window.items2, 'Button', update, list, 1, 0, 0);
fsf.itemCount = #list;
```

## Hybrid Scroll Frame
```lua
StdUi:HybridScrollFrame(parent, width, height, scrollChild)
```

### Description

`HybridScrollFrame` **directly inherits** `ScrollFrame`

This widget is completely different from other scrolling widgets because it supports smooth scrolling while 
maintaining object creation inside widget itself. `HybridScrollFrame` is data driven. This means only visible 
number of items are created and scrolling is emulated by updating objects inside. **Supports gigantic datasets**

### Arguments

| Argument      | Type       | Optional | Description                                                                                                    |
|---------------|------------|----------|----------------------------------------------------------------------------------------------------------------|
| `parent`      | **Frame**  | -        | object that should be a parent of hybrid scroll frame                                                          |
| `width`       | **number** | -        | Width of the hybrid scroll frame                                                                               |
| `height`      | **number** | -        | Height of the hybrid scroll frame                                                                              |
| `scrollChild` | **Frame**  | Y        | Frame that should be used as ScrollChild, if you don't provide any element, new blank `Frame` will be created. |


### Methods

| Function                                             | Returns | Arguments | Description                                                                   |
|------------------------------------------------------|---------|-----------|-------------------------------------------------------------------------------|
| `Update(totalHeight)`                                | -       | **number** | Recalculates scroll range based on total item height, not just visible ones.  |
| `SetData(data)`                                      | -       | **table** | Sets data for rendering                                                       |
| `SetUpdateFunction(updateFn)`                        | -       | **function** | Sets new update function                                                      |
| `UpdateScrollBarState(currValue)`                    | -       | **number**  | Checks if we are at beginning or end of scroll and disable scrollbar buttons. |
| `GetOffset()`                                        | **number** | -         | Gets scroll offset ** this is different than other scroll frames**            |
| `SetOffset(offset)`                                  | -        | **number**  | Sets scroll offset and redraws items according to it                          |
| `CreateItems(data, create, update, padding, oX, oY)` | -        | **table**, **function**, **function**, **number**, **number**, **number** | **this function needs to be called to render items**                          |
| `UpdateItems()`                                      | -        | -          | Redraws items based on current scroll offset                                  |
| `GetItems()`                                         | **table** | -          | Redraws item frames as simple array                                           |
| `SetDoNotHideScrollBar(flag)`                        | -       | **boolean**,  | if flag set to true, scrollbar will be always visible                         |
| `ScrollToIndex(index, getHeightFunc)`                | -        | **number**, **function** | scrolls to specified item index                                               |

`CreateItems` parameters explained

| Argument                              | Type                       | Optional    | Description                                                          |
|---------------------------------------|----------------------------|-------------|----------------------------------------------------------------------|
| `data`                                | **table**                  | -           | Simple array that contains data to display                           |
| `create(parent, value, i)`            | **function** or **string** | -           | Function to create items at the beginning when widget is created     |
| `update(parent, itemFrame, value, i)` | **function**               | -           | Function to modify item according to data                            |
| `padding`                             | **number**                 | Default: 0  | Padding between items                                                |
| `oX`                                  | **number**                 | Default: 1  | Initial offset of X axis                                             |
| `oy`                                  | **number**                 | Default: -1 | Initial offset of Y axis (negative number will push down first item) |

Both `create` and `update` functions will receive similar parameters with the exception of `itemFrame` because 
at the point of creating widgets, frame does not exist - obviously.

If you provide a string as `create` it needs to be valid `StdUi` widget, or registered widget.

| Argument    | Type      | Description                       |
|-------------|-----------|-----------------------------------|
| `parent`    | **Frame** | `scrollChild` parent frame        |
| `itemFrame` | **Frame** | Widget item instance, **not present in `create` function**   |
| `value`     | **any** | Data from the table of each index |
| `i`         | **number** | Index of data                     |


`ScrollToIndex` function explained

| Argument           | Type         | Description                                                  |
|--------------------|--------------|--------------------------------------------------------------|
| `index`            | **number**   | Offset to item                                               |
| `getHeightFunc(i)` | **function** | Function that must return height of specified item index `i` |


### Named children

Same as `ScrollFrame`

### Returns

* [`Frame`](http://wowwiki.wikia.com/wiki/UIOBJECT_Frame)

### Example

![](https://i.imgur.com/S4lVem0.gif)

```lua
---@type StdUi
local StdUi = LibStub('StdUi');

local window = StdUi:Window(UIParent, 600, 600, 'Title');
window:SetPoint('CENTER');

-- Generate data
local data = {};

for i = 1, 100 do
	tinsert(data, {text = i, value = 1});
end

-- Draw hybrid scroll frame

local hsf = StdUi:HybridScrollFrame(window, 400, 300);
hsf:SetScrollStep(10);
hsf:SetPoint('CENTER');
hsf:SetDoNotHideScrollBar(true);

-- d is the single row of data you have provided: {text = i, value = 1}
local update = function(parent, itemFrame, d)
	itemFrame.data = d;
	itemFrame:SetText(d.text);
end;

-- You can create any type of widget here or just pass 'Button' instead,
-- Any StdUi simple widget should work
local create = function(parent)
	local btn = StdUi:Button(parent, 120, 40, 'Z');
	return btn;
end

hsf:CreateItems(data, create, update, 1);
```

