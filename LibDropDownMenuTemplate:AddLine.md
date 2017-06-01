### LibDropDownMenuTemplate:AddLine(_data_)

Adds a line using the given data to the menu menu.  
Everything™ is optional, some are exclusive with others.

- `data`:
	- `text`: Text to show on the line _(string)_
	- `isTitle`: Turns the `text` into a title _(boolean)_
	- `isSpacer`: Turns the line into a spacer _(boolean)_
	- `func`: Function to execute when clicking the line _(function)_  
	  Arguments passed: `button`, `args` (unpacked).
	- `args`: Table of arguments to pass through to the click function _(table)_
	- `tooltip`: Tooltip contents _(string)_
	- `tooltipTitle`: Tooltip title _(string)_
	- `tooltipWhileDisabled`: Enable tooltips while disabled _(boolean)_
	- `checked`: Show or hide a checkbox _(boolean)_
	- `isRadio`: Turns the checkbox into a radio button _(boolean)_
	- `isColorPicker`: Adds a color picker to the line _(boolean)_
	- `colorR`: Red color channel, 0-1 _(number)_
	- `colorG`: Green color channel, 0-1 _(number)_
	- `colorB`: Blue color channel, 0-1 _(number)_
	- `colorOpacity`: Alpha channel, 0-1 _(number)_
	- `colorPickerCallback`: Callback function for the color picker _(function)_  
	  Arguments passed: `color`, see [SharedXML\Util.lua's ColorMixin](https://www.townlong-yak.com/framexml/live/go/ColorMixin).
	- `icon`: Texture path for the icon to embed into the start of `text` _(string)_
	- `iconTexCoords`: Texture coordinates for cropping the `icon` _(array)_
	- `iconWidth`: Width of the displayed `icon` _(number)_
	- `iconHeight`: Height of the displayed `icon` _(number)_
	- `iconFileWidth`: File width of the `icon` _(number)_
	- `iconFileHeight`: File height of the `icon` _(number)_
	- `atlas`: Atlas to embed into the start of `text` _(string)_
	- `atlasWidth`: Width of the displayed `atlas` _(number)_
	- `atlasHeight`: Height of the displayed `atlas` _(number)_
	- `atlasOffsetX`: Horizontal offset for `atlas` _(number)_
	- `atlasOffsetY`: Vertical offset for `atlas` _(number)_
	- `atlasOffset`: Common offset for both axis for `atlas` _(number)_
	- `disabled`: Disables the whole line _(boolean)_
	- `texture`: Sets background texture that spans the line _(string)_
	- `textureColor`: Sets the color of the background texture _([ColorMixin object](https://www.townlong-yak.com/framexml/live/go/ColorMixin))_
	- `font`: Font to use for the line _(string)_
	- `fontSize`: Font size to use for the line, requires `font` to be set _(number)_
	- `fontFlags`: Font flags to use for the line, requires `font` to be set _(string)_
	- `fontObject`: Font object to use for the line _(string/[FontInstance](http://wowprogramming.com/docs/widgets/FontInstance))_
	- `menu`: Sub-menu for the current menu line _(array)_  
	  This needs to contain one or more tables of `data` (all of the above) in an  
	  indexed array. Can be chained.
#### Notes
The following are exclusive options, only one can be used at a time:
- isSpacer
- isTitle
- menu
- isColorPicker
- checked
- font
- fontObject