# UI (API)
Create powerful UI based programs.

## Importing
Use `require`.

**Example:**
```
local UI = require('UI')

--Rest of code here
```

## Methods
### util.tryTimed
* **Syntax:** `util.tryTimed(number timeout, function f, ...)`
* **Returns:** `f(...)` on success, `nil` on failure

Runs `f(...)` until returning a result, or fails after `timeout`.


function Manager:configure(appName, ...)

function Manager:disableEffects()

function Manager:loadTheme(filename)


function Manager:setDefaultDevice(dev)

function Manager:addPage(name, page)

function Manager:setPages(pages)

function Manager:getPage(pageName)

function Manager:setPage(pageOrName, ...)

function Manager:getCurrentPage()

function Manager:setPreviousPage()

function Manager:pullEvents(...)

function Manager:exitPullEvents()

UI.Window = class()

	x = 1,
	y = 1,

}

function UI.Window:add(children)


function UI.Window:draw()

function UI.Window:sync()

function UI.Window:enable()

function UI.Window:disable()

function UI.Window:setFocus(focus)


function UI.Window:emit(event)

UI.Page = class(UI.Window)


function UI.Page:getFocused()


function UI.Page:setFocus(child)

UI.Grid = class(UI.Window)

	inverseSort = false,
	disableHeader = false,


	values = { },
	columns = { },

function UI.Grid:setValues(t)

function UI.Grid:setInverseSort(inverseSort)

function UI.Grid:setSortColumn(column)


function UI.Grid:getDisplayValues(row, key)

function UI.Grid:getSelected()

function UI.Grid:setSelected(name, value)


-- Something about the displayed table has changed
-- resort the table
function UI.Grid:update()

function UI.Grid:sortCompare(a, b)

function UI.Grid:getRowTextColor(row, selected)

function UI.Grid:getRowBackgroundColor(row, selected)

function UI.Grid:setIndex(index)


UI.ScrollingGrid = class(UI.Grid)


UI.TitleBar = class(UI.Window)
	title = '',


UI.Button = class(UI.Window)

	text = 'button',
	centered = true,
	event = 'button_press',


UI.MenuBar = class(UI.Window)

	buttons = { },

UI.DropMenu = class(UI.MenuBar)

UI.TabBarMenuItem = class(UI.Button)

UI.TabBar = class(UI.MenuBar)  
function UI.TabBar:selectTab(text)

UI.Tabs = class(UI.Window)


function UI.Tabs:add(children)


UI.Wizard = class(UI.Window)

	pages = { },

function UI.Wizard:add(pages)

function UI.Wizard:getPage(index)



UI.SlideOut = class(UI.Window)

function UI.SlideOut:show(...)  
function UI.SlideOut:hide()


UI.Notification = class(UI.Window)

function UI.Notification:error(value, timeout)

function UI.Notification:info(value, timeout)

function UI.Notification:success(value, timeout)

UI.StatusBar = class(UI.Window)

	height = 1,

function UI.StatusBar:setStatus(status)
	if self.values ~= status then
		self.values = status
		self:draw()
	end
end


UI.ProgressBar = class(UI.Window)

	height = 1,
	value = 0,

UI.VerticalMeter = class(UI.Window)
	width = 1,
	value = 0,


UI.TextEntry = class(UI.Window)

	value = '',
	shadowText = '',

	limit = 6,

}

function UI.TextEntry:setValue(value)
	self.value = value
end

function UI.TextEntry:setPosition(pos)
	self.pos = pos
end

UI.Chooser = class(UI.Window)

	choices = { },
	nochoice = 'Select',

UI.Checkbox = class(UI.Window)

	nochoice = 'Select',
	value = false,

UI.Text = class(UI.Window)

UI.ScrollBar = class(UI.Window)

UI.TextArea = class(UI.Viewport)

UI.Form = class(UI.Window)  
function UI.Form:reset()  
function UI.Form:setValues(values)  
function UI.Form:save()  


UI.Dialog = class(UI.Page)  
UI.Image = class(UI.Window)  
function UI.Image:setImage(image)  
UI.NftImage = class(UI.Window)  
function UI.NftImage:setImage(image)  

