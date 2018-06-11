Don't like flat buttons? Have idea for a custom widget? No problem!

You have 2 options here:

1. Mix StdUi with blizzard code. There is absolutely no problem with that. For example:
```lua
local window = StdUi:Window(UIParent, 'Title', 300, 300);

local button = CreateFrame('Button', nil, window, 'UIPanelButtonTemplate'); -- window as parent
button:SetSize(80 ,22);
button:SetText('Button');
button:SetPoint('CENTER');
button:SetScript('OnClick', function()
    print('Test');
end);

local flat = StdUi:Button(window, 100, 20, 'Flat button'); -- window as parent
StdUi:GlueBelow(flat, button, 0, -5, 'CENTER'); -- make it display below first button
flat:SetScript('OnClick', function()
    print('Test');
end);
```
![](https://i.imgur.com/QkdNeDK.png)

2. Register reusable widget  
StdUi provides a way to register your own widgets in `StdUi` namespace. However keep in mind that overriding widgets is not possible. So either make sure to prefix your widget names or create new `StdUi` instance like this:
```lua
local MyStdUi = LibStub('StdUi'):NewInstance();
```
Now create your widget
```lua
StdUi:RegisterWidget('MyPanelButton', function(self, parent, width, height, text)
    local button = CreateFrame('Button', nil, parent, 'UIPanelButtonTemplate'); -- window as parent
    self:InitWidget(button);
    self:SetObjSize(button, width, height);
    -- your other code
    button:SetText(text);
    return button;
end);
```
`RegisterWidget` will return `true` if registering widget succeeds and `false` if it already exists within `StdUi` namespace. And use it:
```lua
local window = StdUi:Window(UIParent, 'Title', 300, 300);

local nflat = StdUi:MyPanelButton(window, 100, 20, 'NOT flat button'); -- window as parent
nflat:SetPoint('CENTER');

local nflat2 = StdUi:MyPanelButton(window, 100, 20, 'NOT flat button 2'); -- window as parent
StdUi:GlueBelow(nflat2, nflat);

local nflat3 = StdUi:MyPanelButton(window, 100, 20, 'NOT flat button 3'); -- window as parent
StdUi:GlueBelow(nflat3, nflat2);
```
![](https://i.imgur.com/C3RcvFh.png)