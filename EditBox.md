## Component stability: **Beta**

StdUi has few editboxes that you can use:

* [Simple Edit Box](https://github.com/kaminaris/StdUi/wiki/EditBox#simple-edit-box)
* [Search Edit Box](https://github.com/kaminaris/StdUi/wiki/EditBox#search-edit-box)
* [Edit Box](https://github.com/kaminaris/StdUi/wiki/EditBox#edit-box)
* [Numeric Box](https://github.com/kaminaris/StdUi/wiki/EditBox#numeric-box)
* [Money Box](https://github.com/kaminaris/StdUi/wiki/EditBox#money-box)
* [Multi Line Box](https://github.com/kaminaris/StdUi/wiki/EditBox#multi-line-box)

## Simple Edit Box
```lua
StdUi:SimpleEditBox(parent, width, height, text)
```

### Description

This is the simplest implementation of [`EditBox`](http://wowwiki.wikia.com/wiki/UIOBJECT_EditBox). It does not have any validators and its value is updated on the fly. It is worth to mention that `OnEscapePressed` is already hooked and clears focus so you don't need to hook it yourself.

### Arguments:

| Argument | Type       | Optional | Description                               |
|----------|------------|----------|-------------------------------------------|
| `parent` | **Frame**  | -        | Object that should be a parent of EditBox |
| `width`  | **number** | -        | Width of the EditBox                      |
| `height` | **number** | -        | Height of the EditBox                     |
| `text`   | **string** | Y        | String that should be as initial value    |

### Returns

* [`EditBox`](http://wowwiki.wikia.com/wiki/UIOBJECT_EditBox)

### Example

```lua
local editBox = StdUi:SimpleEditBox(window, 100, 20, 'Initial Text');
```


## Search Edit Box

```lua
StdUi:SearchEditBox(parent, width, height, placeholderText)
```

### Description

Very similar to simple edit box with few key differences: It has placeholder text and placeholder icon. 
Placeholder automatically hides when you type something in the editbox. `OnTextChanged` is hooked because of that.

### Arguments

| Argument          | Type       | Optional | Description                               |
|-------------------|------------|----------|-------------------------------------------|
| `parent`          | **Frame**  | -        | object that should be a parent of EditBox |
| `width`           | **number** | -        | Width of the EditBox                      |
| `height`          | **number** | -        | Height of the EditBox                     |
| `placeholderText` | **string** | Y        | String that should be placeholder         |

### Named children

| Child                       | Type           | Description                                 |
|-----------------------------|----------------|---------------------------------------------|
| `editBox.placeholder.label` | **FontString** | FontString that is used as placeholder text |
| `editBox.placeholder.icon`  | **Texture**    | Texture that is used as placeholder icon    |

### Returns

* [`EditBox`](http://wowwiki.wikia.com/wiki/UIOBJECT_EditBox)

### Example

```lua
local editBox = StdUi:SearchEditBox(window, 100, 20, 'Search');
```

## Edit Box
```lua
StdUi:EditBox(parent, width, height, text, validator)
```

### Description

A proper implementation of EditBox with validator. It does have OK button that shows whenever value has 
changed and is different from last value. Because of that `OnTextChanged`, `OnEnterPressed` hooks are used.

### Arguments

| Argument    | Type         | Optional | Description                                                                                                                                                                                                                                        |
|-------------|--------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`    | **Frame**    | n        | Object that should be a parent of EditBox                                                                                      |
| `width`     | **number**   | n        | Width of the EditBox                                                                                                                                                                                                                               |
| `height`    | **number**   | -        | Height of the EditBox                                                                                                                                                                                                                              |
| `text`      | **string**   | Y        | String that should be as initial value                                                                                                                                                                                                             |
| `validator` | **function** | Y        | Function that is fired each time value has been confirmed either by clicking OK button or pressing Enter. It has the ability to mark edit box value as Invalid. If you do not provide validator, default one will be used that accepts everything. |

### Named children

| Child                 | Type       | Description                                                       |
|-----------------------|------------|-------------------------------------------------------------------|
| `editBox.isValid`     | **bool**   | Variable that indicates if EditBox value is valid                 |
| `editBox.isValidated` | **bool**   | Variable that indicates when EditBox is being currently validated |
| `editBox.button`      | **Button** | The 'OK' button itself                                            |

### Methods

StdUi adds few additional methods:

| Function           | Returns | Arguments | Description                                                  |
|--------------------|---------|-----------|--------------------------------------------------------------|
| `IsValid()`        | **boolean** |           | Returns if current value is valid according to validator |
| `Validate()`       | -       |           | Calls the validator and changes value is it is valid         |
| `GetValue()`       | **string**  |           | Gets the current (or last valid) value                       |
| `SetValue(value)`  | -       | **string** | Sets the current value                                       |
| `OnValueChanged()` |         | widget, newValue | Callback that fires when value has been changed, override this if you wish to get notified whenever value has been changed. |

### Returns

* [`EditBox`](http://wowwiki.wikia.com/wiki/UIOBJECT_EditBox)

### Example

```lua
local editBox = StdUi:EditBox(window, 100, 20, 'Some Text');
```

## Numeric Box
```lua
StdUi:NumericBox(parent, width, height, text, validator)
```

### Description

Very similar to the above EditBox but it only accepts numerical values.

### Arguments

| Argument    | Type         | Optional | Description                                                                                                                                                                                                                                        |
|-------------|--------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`    | **Frame**    | -        | Object that should be a parent of EditBox         |
| `width`     | **number**   | -        | Width of the EditBox                                                      |
| `height`    | **number**   | -        | Height of the EditBox                                        |
| `text`      | **number**   | Y        | String that should be as initial value                                                                                           |
| `validator` | **function** | Y        | Function that is fired each time value has been confirmed either by clicking OK button or pressing Enter. It has the ability to mark Editbox value as Invalid. If you do not provide validator, default one will be used that accepts everything. |

### Named children

Check above [EditBox](https://github.com/kaminaris/StdUi/wiki/EditBox#edit-box) for named children, 
additionaly it has 2 more:

| Child              | Type       | Description               |
|--------------------|------------|---------------------------|
| `editBox.minValue` | **number** | minimum value for EditBox |
| `editBox.maxValue` | **number** | maximum value for EditBox |

### Methods

Check [EditBox](https://github.com/kaminaris/StdUi/wiki/EditBox#edit-box) methods, additionally NumericBox has:

| Function             | Returns | Arguments | Description                                        |
|----------------------|---------|-----------|----------------------------------------------------|
| `SetMinValue(value)` |         | **number**  | Sets minimum value for EditBox and validates input |
| `SetMaxValue(value)` |         | **number**  | Sets maximum value for EditBox and validates input |


### Returns

* [`EditBox`](http://wowwiki.wikia.com/wiki/UIOBJECT_EditBox)

### Example

```lua
local editBox = StdUi:NumericBox(window, 100, 20, 50);
```


## Money Box

```lua
StdUi:MoneyBox(parent, width, height, text, validator)
```

### Description

Very similar to the above EditBox but it accepts money input such as:

* `5g`
* `55g 24s 40c`
* `55g24s40c`
* `55g 40c`
* `55g9990c` - yes it does accept it and convert it to proper value

So as you can see it is very flexible. 

> **Note:** It does return `number` of coppers, not the actual money string.

### Arguments

| Argument    | Type         | Optional | Description                                                                                                                                                                                                                                                               |
|-------------|--------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`    | **Frame**    | -        | object that should be a parent of EditBox                                                                                                                                                                                                                                 |
| `width`     | **number**   | -        | Width of the EditBox                                                                                                                                                                                                                                                      |
| `height`    | **number**   | -        | Height of the EditBox                                                                                                                                                                                                                                                     |
| `text`      | **string**   | Y        | String that should be as initial value                                                                                                                                                                                                                                    |
| `validator` | **function** | Y        | Function that is fired each time value has been confirmed either by clicking OK button or pressing Enter. It has the ability to mark edit box value as Invalid. If you do not provide validator, default one will be used that accepts a properly formatted money inputs. |


### Named children

Check above [EditBox](https://github.com/kaminaris/StdUi/wiki/EditBox#edit-box) for named children, 
additionaly it has 2 more:

| Child              | Type       | Description               |
|--------------------|------------|---------------------------|
| `editBox.minValue` | **number** | minimum value for EditBox |
| `editBox.maxValue` | **number** | maximum value for EditBox |

### Methods

Check [EditBox](https://github.com/kaminaris/StdUi/wiki/EditBox#edit-box) methods. No additional methods are provided.

### Returns

* [`EditBox`](http://wowwiki.wikia.com/wiki/UIOBJECT_EditBox)

### Example

```lua
local editBox = StdUi:MoneyBox(window, 100, 20, '55g 6s 999c');
```

## Multi Line Box
```lua
StdUi:MultiLineBox(parent, width, height, text)
```

### Description

Multi line box is a special kind of widget which is a combination of `ScrollFrame` + `EditBox`. As the name suggests, it supports multiple lines of text.

### Arguments

| Argument | Type       | Optional | Description                               |
|----------|------------|----------|-------------------------------------------|
| `parent` | **Frame**  | -        | object that should be a parent of EditBox |
| `width`  | **number** | -        | Width of the EditBox                      |
| `height` | **number** | -        | Height of the EditBox                     |
| `text`   | **string** | Y        | String that should be as initial value    |

### Named children

| Child                 | Type            | Description                          |
|-----------------------|-----------------|--------------------------------------|
| `editBox.scrollFrame` | **ScrollFrame** | ScrollFrame that has `EditBox` in it |


From a `scrollFrame` you can actually get to its `ScrollBar` if needed.

### Returns

* [`Frame`](http://wowwiki.wikia.com/wiki/UIOBJECT_Frame) - Frame that is a parent for whole `EditBox` and `ScrollFrame`. Use it to make your anchors.

### Example

```lua
local widget = StdUi:MultiLineBox(window, 200, 106, 'test');
```

## Demo

![](https://i.imgur.com/lC6HmlV.png)

```lua
local StdUi = LibStub('StdUi');


local window = StdUi:Window(UIParent, 400, 400, 'Title');
window:SetPoint('CENTER');

local eb1 = StdUi:SimpleEditBox(window, 150, 24, 'Initial Text');
StdUi:GlueTop(eb1, window, 10, -40, 'LEFT');

local eb2 = StdUi:SearchEditBox(window, 150, 24, 'Search');
StdUi:GlueBelow(eb2, eb1, 0, -20, 'LEFT');

local eb3 = StdUi:EditBox(window, 150, 24, 'Initial Text');
StdUi:GlueBelow(eb3, eb2, 0, -20, 'LEFT');

local function customValidator(self)
	local text = self:GetText();
	if text == 'abc' then
		StdUi:MarkAsValid(self, false); -- red edge
		return false;
	else
		self.value = text;
		StdUi:MarkAsValid(self, true);
		return true;
	end

end

local eb4 = StdUi:EditBox(window, 150, 24, 'Initial Text', customValidator);
StdUi:GlueBelow(eb4, eb3, 0, -20, 'LEFT');

local eb5 = StdUi:NumericBox(window, 150, 24, 99);
eb5:SetMaxValue(100);
eb5:SetMinValue(20);
StdUi:GlueBelow(eb5, eb4, 0, -20, 'LEFT');

local eb6 = StdUi:MoneyBox(window, 150, 24, '55g 6s 999c');
eb6:Validate();
StdUi:GlueBelow(eb6, eb5, 0, -20, 'LEFT');

local mb = StdUi:MultiLineBox(window, 200, 106, 'test');
StdUi:GlueTop(mb, window, -10, -40, 'RIGHT');
```
