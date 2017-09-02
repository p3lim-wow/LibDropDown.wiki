### Sections:
- [LibDropDown](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDown)
- [LibDropDownButtonTemplate](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownButtonTemplate)
- [LibDropDownMenuTemplate](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate)
- [LibDropDownLineTemplate](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownLineTemplate)

A test implementation can be found in [/tests/dropdown.lua](https://github.com/p3lim-wow/LibDropDown/blob/master/tests/dropdown.lua).

#### Implement with a button:
```Lua
local Menu = CreateFrame('Frame', 'MyFrame', UIParent, 'LibDropDownButtonTemplate')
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

#### Implement just a menu:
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