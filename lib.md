### lib:IsStyleRegistered(_name_)

Returns `true`/`false` whether a style with the given name is already registered or not.

***

### lib:NewMenu(_parent_, _name_)

Creates and returns a new, empty dropdown [Menu](Menu).

* `parent`: Frame for parenting. _(frame/string)_
* `name`: Global name for the menu. Falls back to `parent` name with suffix. _(string)_

***

### lib:NewButton(_parent[, name]_)

Creates and returns a new menu button object.

* `parent`: parent for the new button _(string|object)_
* `name`: name for the new button _(string, default = derived from parent)_
