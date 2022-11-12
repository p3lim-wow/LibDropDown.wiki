Documentation for the [Line](Line) object.
Created with [LibDropDown:CreateLine()](LibDropDown#libdropdowncreatelinemenu).

***

### Line:SetRadioState(_state_)

Sets the state of a radio button.

* `state`: Enables/disables a radio button _(boolean)_

***

### Line:GetRadioState()

Returns the current boolean state of a radio button.

***

### Line:SetCheckedState(_state_)

Sets the state of a checkbutton.

* `state`: Enables/disables a checkbutton _(boolean)_

***

### Line:GetCheckedState()

Returns the current boolean state of a checkbutton.

***

### Line:SetIcon(_..._)

See [FrameXML/Util.lua's CreateTextureMarkup](https://www.townlong-yak.com/framexml/live/go/CreateTextureMarkup)

***

### Line:GetIcon()

See [FrameXML/Util.lua's CreateTextureMarkup](https://www.townlong-yak.com/framexml/live/go/CreateTextureMarkup)

***

### Line:SetAtlas(_..._)

See [FrameXML/Util.lua's CreateAtlasMarkup](https://www.townlong-yak.com/framexml/live/go/CreateAtlasMarkup)

***

### Line:GetAtlas()

See [FrameXML/Util.lua's CreateAtlasMarkup](https://www.townlong-yak.com/framexml/live/go/CreateAtlasMarkup)

***

### Line:SetText(_text_)

Sets the Line text.

* `text` - text to set on the Line _(string)_

***

### Line:UpdateText()

Updates the Line text.

***

### Line:SetTexture(_texture[, color]_)

Sets the texture (and optional color) on the Line.

* `texture` - texture to set _(string)_
* `color` - color to set _(object)_

***

### Line:UpdateState()

Updates the displayed state of the line.

***

### Line:Reset()

Resets the state of the Line back to default.  
Is called at the start of [Menu:UpdateLine()](Menu#menuupdatelineindexdata).
