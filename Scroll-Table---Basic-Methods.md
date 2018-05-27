
# Methods of Scroll Table


## Show
```lua
scrollTable:Show();
```

**Description:**

Makes scroll table visible.

## Hide
```lua
scrollTable:Hide();
```

**Description:**

Hides scroll table.

## SetHeight
```lua
scrollTable:SetHeight();
```

**Description:**

Automatically adjusts table height to match number of visible rows.

## SetWidth
```lua
scrollTable:SetWidth();
```

**Description:**

Automatically adjusts table width to match number of visible columns.

## SetColumns
```lua
scrollTable:SetColumns(cols);
```

**Description:**

Sets the column definitions and redraws header.

**Arguments:**
* `cols` **object** - object that holds information about columns

## SetDisplayRows
```lua
scrollTable:SetDisplayRows(num, rowHeight);
```

**Description:**

Sets the number of visible rows and row height and redraws the whole table.

**Arguments:**
* `num` **number** - number of visible rows
* `rowHeight` **number** - height of a row
