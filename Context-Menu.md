# Component stability: **Alpha**

## Context Menu
```lua
StdUi:ContextMenu(window, opts);
```

**Description:**

Context menu known in WoW addon world as UIDropdownMenu, which is a standard right mouse button click menu that behaves like you would normally do right clicking things in other various applications.

**Arguments:**
* `window` **Frame** - object that should be a parent
* `opts` **object** - Table options explained below

**Options format:**

Options are array of single line context menu option like this:

```lua
local options = {
	{...},
	{...},
	{...},
};
```

And each option can be either one of those:

```lua
{title = 'Your name'} -- not clickable header
{text = 'Set Focus'} -- clickable button with text
{isSeparator = true} -- straight line separator
{checkbox = 'Enable'} -- checkbox button with label
{radio = 'Marksmanship'} -- radiobutton with label
```

Aside from separator, every type of option can have children nodes. Children options follow the same options and main options and can be infinitely nested.

```lua
{text = 'Dungeon Difficulty', children = {
    {radio = 'Normal', value = 1, radioGroup = 'dd-diff'},
    {radio = 'Heroic', value = 2, radioGroup = 'dd-diff'},
    {radio = 'Mythic', value = 3, radioGroup = 'dd-diff'},
}},
```

Every option type except for separator also can have it's color (which changes text color):

```lua
{title = 'Other Options', color = {1, 0.9, 0}}
```

Checkbox and radiobutton can have `value` node which does exactly what value does in StdUi widget. Radiobuttons can also have `radioGroup` node which automatically adds them to specific radio group.

**Callback:**

Setting a callback is equal to setting on click event handler. **WARNING**: Do not set `OnClick` handler manually, use callback node instead.

```lua
{text = 'Set Focus', callback = eventHandler}
```

**Events:**

Setting other events on options is fairly straightforward. This will set up `SetScript` on Option frame where `EventName` is standard blizzard event names like `OnShow`.

```lua
{title = 'Other Options', events = {
    EventName = eventHandler,
    -- key value pairs where key is the event name and eventHandler is the function
}}
```

**Custom data:**

If you wish to add custom data to each option frame, use `custom` node. This is very useful for remembering custom data when you have common event handlers.
**WARNING**: This will override any values already set on item, so it is best idea to not use any common names like `text`.
It has been specifically set up like this to allow overriding existing keys on frame object.

```lua
{title = 'Other Options', custom = {
    someNode = SomeValue,
    -- key value pairs
}}
```

**Demo:**

```lua
local StdUi = LibStub('StdUi');

local window = StdUi:Window(UIParent, 300, 200, 'Title');
window:SetPoint('CENTER');

local function generateChildren(num, depth)
	depth = depth or 1;
	if depth == 1 then
		return nil;
	end

	local out = {};
	for i = 1, num do
		local children = generateChildren(num, depth -1);
		local item = {text = 'Sub' .. i};
		if children then
			item.children = children;
		end
		tinsert(out, item);
	end

	return out;
end

local opts = {

	{title = 'Your name', color = {0, 1, 0}},
	{text = 'Target Marker Icon'},
	{text = 'Set Focus'},
	{text = 'Player vs Player', children = {
		{checkbox = 'Enable'},
		{checkbox = 'Disable'},
	}},

	{text = 'SuperMenu', children = generateChildren(4, 5)},
	{isSeparator = true},
	{title = 'Loot Options', color = {1, 0.9, 0}},
	{text = 'Loot Specialization', children = {
		{radio = 'Current Specialization', value = 'current', radioGroup = 'l-spec'},
		{radio = 'Marksmanship', value = 1, radioGroup = 'l-spec'},
		{radio = 'Beast Mastery', value = 2, radioGroup = 'l-spec'},
		{radio = 'Survival', value = 3, radioGroup = 'l-spec'},
	}},
	{isSeparator = true},
	{title = 'Instance Options', color = {1, 0.9, 0}},
	{text = 'Dungeon Difficulty', children = {
		{radio = 'Normal', value = 1, radioGroup = 'dd-diff'},
		{radio = 'Heroic', value = 2, radioGroup = 'dd-diff'},
		{radio = 'Mythic', value = 3, radioGroup = 'dd-diff'},
	}},
	{text = 'Raid Difficulty'},
	{text = 'Reset All Instances'},
	{isSeparator = true},
	{title = 'Other Options', color = {1, 0.9, 0}},
	{text = 'Voice Chat'},
	{text = 'Cancel'},

}

StdUi:ContextMenu(window, opts);

```
