A menu widget, can be used separately without a [button](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownButtonTemplate)

### Methods:

- [AddLine](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:AddLine)
- [AddLines](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:AddLines)
- [Toggle](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:Toggle)
- [SetAnchor](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:SetAnchor)
- [GetAnchor](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:GetAnchor)
- [SetAnchorCursor](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:SetAnchorCursor)
- [IsAnchorCursor](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:GetAnchorCursor)
- [SetStyle](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:SetStyle)
- [GetStyle](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:GetStyle)
- [SetTimeout](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:SetTimeout)
- [GetTimeout](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:GetTimeout)

### Example:

```Lua
local Menu = CreateFrame('Frame', nil, UIParent, 'LibDropDownMenuTemplate')
Menu:SetAnchor('CENTER')
Menu:SetStyle('DEFAULT')

Menu:AddLine({text = 'Title', isTitle = true})
```
