A widget that holds a [menu](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate), similiar to [UIDropDownMenuButtonTemplate](https://www.townlong-yak.com/framexml/go/UIDropDownMenuButtonTemplate).

### Methods:

- [Add](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:AddLines)
- [Remove](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:RemoveLine)
- [Clear](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:ClearLines)
- [Toggle](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:Toggle)
- [SetAnchor](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:SetAnchor)
- [GetAnchor](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:GetAnchor)
- [SetAnchorCursor](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:SetAnchorCursor)
- [IsAnchorCursor](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:GetAnchorCursor)
- [SetStyle](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:SetStyle)
- [GetStyle](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:GetStyle)
- [SetTimeout](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:SetTimeout)
- [GetTimeout](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate:GetTimeout)
- [SetJustifyH](http://wowprogramming.com/docs/widgets/FontInstance/SetJustifyH)
- [GetJustifyH](http://wowprogramming.com/docs/widgets/FontInstance/GetJustifyH)
- [SetText](http://wowprogramming.com/docs/widgets/Button/SetText)
- [GetText](http://wowprogramming.com/docs/widgets/Button/GetText)
- [SetFormattedText](http://wowprogramming.com/docs/widgets/Button/SetFormattedText)

### Example:

```Lua
local Menu = CreateFrame('Frame', nil, UIParent, 'LibDropDownButtonTemplate')
Menu:SetPoint('CENTER')
Menu:SetJustifyH('LEFT')
Menu:SetStyle('DEFAULT')
Menu:SetText('This is a dropdown')

Menu:Add({text = 'Title', isTitle = true})
```
