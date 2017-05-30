A widget that holds a menu, similiar to [UIDropDownMenuButtonTemplate](https://www.townlong-yak.com/framexml/go/UIDropDownMenuButtonTemplate).

### Methods:

- [Add](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownButtonTemplate:Add)
- [Toggle](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownButtonTemplate:Toggle)
- [SetAnchor](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownButtonTemplate:SetAnchor)
- [GetAnchor](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownButtonTemplate:GetAnchor)
- [SetAnchorCursor](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownButtonTemplate:SetAnchorCursor)
- [IsAnchorCursor](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownButtonTemplate:GetAnchorCursor)
- [SetStyle](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownButtonTemplate:SetStyle)
- [GetStyle](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownButtonTemplate:GetStyle)
- [SetTimeout](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownButtonTemplate:SetTimeout)
- [GetTimeout](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownButtonTemplate:GetTimeout)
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
