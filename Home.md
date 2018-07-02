### Sections:
- [LibDropDown](LibDropDown)
- [Menu](Menu)
- [Line](Line)
- [Button](Button)

A test implementation can be found in [/tests/dropdown.lua](https://github.com/p3lim-wow/LibDropDown/blob/master/tests/dropdown.lua).

#### Example with a button:
```Lua
local Menu = LibStub('LibDropDown'):NewButton(UIParent, 'MyMenuButton')
Menu:SetPoint('CENTER', 0, -50)
Menu:SetJustifyH('LEFT')
Menu:SetStyle('MENU') -- can be omitted, defaults to 'DEFAULT'
Menu:SetText('My Dropdown')

Menu:Add({
    checked = true,
    text = 'Line 1',
    args = {'value1', 'value2'}
    func = function(self, button, ...)
        print('click', button, ...)
    end
})
```

#### Example menu only:
```Lua
local Menu = LibStub('LibDropDown'):NewMenu(MyFrame, 'MyFrameDropDown')
Menu:SetAnchor('CENTER', 0, -50)
Menu:SetStyle('MENU') -- can be omitted, defaults to 'DEFAULT'

Menu:Add({
    checked = true,
    text = 'Line 1',
    args = {'value1', 'value2'}
    func = function(self, button, ...)
        print('click', button, ...)
    end
})

Menu:Toggle()
```