Layout builder depends on `EasyLayout`. It basically lets you create UI from configuration. Similar to AceConfig however not just limited to addon configuration.

**Layout builder can be infinitely recursive, each widget can be container which can have yet another layout.

## BuildWindow

```lua
StdUi:BuildWindow(frame, info)
```

**Arguments**

* `frame` - Frame that will act as container
* `info` - layout info

**Layout Info**

Layout info is a simple object composed like this:

```lua
{
	layoutConfig = { padding = { top = 30 } }, -- layout config for easy layout
	rows         = {
		{ -- first row, equivalent of EasyLayoutRow
			widget = {
				type     = 'tab',
				-- other widget info
			}
		},
	},
};
```