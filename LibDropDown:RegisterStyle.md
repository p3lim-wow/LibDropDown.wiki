### LibDropDown:RegisterStyle(_name, data_)

Register a style for use with [Button](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownButtonTemplate) and [Menu](https://github.com/p3lim-wow/LibDropDown/wiki/LibDropDownMenuTemplate).

- `name`: Any name _(string)_
- `data`: Table containing (all optional) values:
	- `gap`: space between submenus _(number)_
	- `padding`: space between menu contents and backdrop border _(number)_
	- `spacing`: space between lines in menus _(number)_
	- `backdrop`: standard [Backdrop](http://wowprogramming.com/docs/widgets/Frame/SetBackdrop) _(table)_
	- `backdropColor`: color object, see notes _(object)_
	- `backdropBorderColor`: color object, see notes _(object)_
	- `normalFont`: font object, see notes _(object/string)_
	- `highlightFont`: font object, see notes _(object/string)_
	- `disabledFont`: font object, see notes _(object/string)_
	- `titleFont`: font object, see notes _(object/string)_
	- `highlightTexture`: texture path to replace the highlight texture _(string)_
	- `radioTexture`: texture path to replace the radio/checkbox texture _(string)_
	- `expandTexture`: texture path to replace the expand arrow texture _(string)_
#### Notes
- All fonts must be [font objects](http://wowprogramming.com/docs/widgets/Font) (by reference or name).  
  See [CreateFont](http://wowprogramming.com/docs/api/CreateFont), and [SharedXML/SharedFontStyles.xml](https://www.townlong-yak.com/framexml/ptr/SharedFontStyles.xml).
- All colors must be color objects (by reference).  
  See [CreateColor](https://www.townlong-yak.com/framexml/live/go/CreateColor).
- `radioTexture` is dependant on texture coordinates.  
  See [Interface/Common/UI-DropDownRadioChecks](https://github.com/Gethe/wow-ui-textures/blob/live/COMMON/UI-DropDownRadioChecks.PNG).

See the [/styles](https://github.com/p3lim-wow/LibDropDown/tree/master/styles) directory for examples.