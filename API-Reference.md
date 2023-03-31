## Library Methods
### :New(frameTitle)

Creates an interface.

#### Arguments
* **_frameTitle_** : _string_ - Text to be displayed on the title bar of the display frame for the interface.

#### Return Values
* **_interface_** : _table_

#### Example
``` lua
	local LibTextDump = LibStub("LibTextDump-1.0")
	local interface = LibTextDump:New("This is MY Title")
```

## Interface Methods
### :AddLine(text[, dateFormat])

Adds a line of text to the interface's buffer.

#### Arguments
* **_text_** : _string_ - Text to be added to a new line.
* **_dateFormat_** : _string_ - Optional format parameter passed to the Lua _date_ function. If present, prefixes text with [dateFormat].

#### Example
``` lua
  interface:AddLine("Hello, there!")
  interface:AddLine("What is the current time?", "%X")
  interface:AddLine("What is today's date?", "%Y-%m-%d")
```

Output:
> Hello, there!

> [02:04:55] What is the current time?

> [2016-08-09] What is today's date?

### :Clear()
Clears the contents of the interface's buffer.

### :Display([separator])
Shows the display frame for the interface, populated with the contents of the interface's buffer.

#### Arguments
* **_separator_** : _string_ or _nil_ - Optional separator for concatenating the buffer's lines together. Defaults to a newline.

### :InsertLine(position, text[, dateFormat])
Inserts a line of text at the specified position in the interface's buffer.

#### Arguments
* **_position_** : _number_ - Index of insertion.
* **_text_** : _string_ - Text to be added to a new line.
* **_dateFormat_** : _string_ - Optional format parameter passed to the Lua _date_ function. If present, prefixes text with [dateFormat].

#### Example
``` lua
	interface:InsertLine(3, "Hello, there!")
	interface:InsertLine(3, "What is the current time?", "%X")
	interface:InsertLine(3, "What is today's date?", "%Y-%m-%d")
```

Output:
> [2016-08-09] What is today's date?

> [02:04:55] What is the current time?

> Hello, there!

### :Lines()
Returns the number of lines in the interface's buffer.

### :String([separator])
Returns the string representation of the interface's buffer.

#### Arguments
* **_separator_** : _string_ or _nil_ - Optional separator for concatenating the buffer's lines together. Defaults to a newline.

#### Return Values
* **_interface buffer_** : _string_

