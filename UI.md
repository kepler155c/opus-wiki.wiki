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

local Canvas     = require('ui.canvas')
local class      = require('class')
local Event      = require('event')
local Input      = require('input')
local Peripheral = require('peripheral')
local Sound      = require('sound')
local Transition = require('ui.transition')
local Util       = require('util')

local _rep       = string.rep
local _sub       = string.sub
local colors     = _G.colors
local device     = _G.device
local fs         = _G.fs
local os         = _G.os
local term       = _G.term
local window     = _G.window

--[[
	Using the shorthand window definition, elements are created from
	the bottom up. Once reaching the top, setParent is called top down.

	On :init(), elements do not know the parent or can calculate sizing.
]]

local function safeValue(v)
	local t = type(v)
	if t == 'string' or t == 'number' then
		return v
	end
	return tostring(v)
end

-- need to add offsets to this test
local function getPosition(element)
	local x, y = 1, 1
	repeat
		x = element.x + x - 1
		y = element.y + y - 1
		element = element.parent
	until not element
	return x, y
end

--[[-- Top Level Manager --]]--
local Manager = class()
function Manager:init()
	local function keyFunction(event, code, held)
		local ie = Input:translate(event, code, held)

		if ie and self.currentPage then
			local target = self.currentPage.focused or self.currentPage
			self:inputEvent(target,
				{ type = 'key', key = ie.code == 'char' and ie.ch or ie.code, element = target })
			self.currentPage:sync()
		end
	end

	local handlers = {
		char = keyFunction,
		key_up = keyFunction,
		key = keyFunction,

		term_resize = function(_, side)
			if self.currentPage then
				-- the parent doesn't have any children set...
				-- that's why we have to resize both the parent and the current page
				-- kinda makes sense
				if self.currentPage.parent.device.side == side then
					self.currentPage.parent:resize()

					self.currentPage:resize()
					self.currentPage:draw()
					self.currentPage:sync()
				end
			end
		end,

		mouse_scroll = function(_, direction, x, y)
			if self.currentPage then
				local event = self.currentPage:pointToChild(x, y)
				local directions = {
					[ -1 ] = 'up',
					[  1 ] = 'down'
				}
				-- revisit - should send out scroll_up and scroll_down events
				-- let the element convert them to up / down
				self:inputEvent(event.element,
					{ type = 'key', key = directions[direction] })
				self.currentPage:sync()
			end
		end,

		-- this should be moved to the device !
		monitor_touch = function(_, side, x, y)
			Input:translate('mouse_click', 1, x, y)
			local ie = Input:translate('mouse_up', 1, x, y)
			if self.currentPage then
				if self.currentPage.parent.device.side == side then
					self:click(ie.code, 1, x, y)
				end
			end
		end,

		mouse_click = function(_, button, x, y)
			Input:translate('mouse_click', button, x, y)

			if self.currentPage then
				if not self.currentPage.parent.device.side then
					local event = self.currentPage:pointToChild(x, y)
					if event.element.focus and not event.element.inactive then
						self.currentPage:setFocus(event.element)
						self.currentPage:sync()
					end
				end
			end
		end,

		mouse_up = function(_, button, x, y)
			local ie = Input:translate('mouse_up', button, x, y)

			if ie.code == 'control-shift-mouse_click' then -- hack
				local event = self.currentPage:pointToChild(x, y)
				_ENV.multishell.openTab({
					path = 'sys/apps/Lua.lua',
					args = { event.element },
					focused = true })

			elseif ie and self.currentPage then
				--if not self.currentPage.parent.device.side then
					self:click(ie.code, button, x, y)
				--end
			end
		end,

		mouse_drag = function(_, button, x, y)
			local ie = Input:translate('mouse_drag', button, x, y)
			if ie and self.currentPage then
				local event = self.currentPage:pointToChild(x, y)
				event.type = ie.code
				self:inputEvent(event.element, event)
				self.currentPage:sync()
			end
		end,

		paste = function(_, text)
			Input:translate('paste')
			self:emitEvent({ type = 'paste', text = text })
			self.currentPage:sync()
		end,
	}

	-- use 1 handler to single thread all events
	Event.on({
		'char', 'key_up', 'key', 'term_resize',
		'mouse_scroll', 'monitor_touch', 'mouse_click',
		'mouse_up', 'mouse_drag', 'paste' },
		function(event, ...)
			handlers[event](event, ...)
		end)
end

function Manager:configure(appName, ...)
	local options = {
		device     = { arg = 'd', type = 'string',
									 desc = 'Device type' },
		textScale  = { arg = 't', type = 'number',
									 desc = 'Text scale' },
	}
	local defaults = Util.loadTable('usr/config/' .. appName) or { }
	if not defaults.device then
		defaults.device = { }
	end

	Util.getOptions(options, { ... }, true)
	local optionValues = {
		name = options.device.value,
		textScale = options.textScale.value,
	}

	Util.merge(defaults.device, optionValues)

	if defaults.device.name then

		local dev

		if defaults.device.name == 'terminal' then
			dev = term.current()
		else
			dev = Peripheral.lookup(defaults.device.name) --- device[defaults.device.name]
		end

		if not dev then
			error('Invalid display device')
		end
		self:setDefaultDevice(self.Device({
			device = dev,
			textScale = defaults.device.textScale,
		}))
	end

	if defaults.theme then
		for k,v in pairs(defaults.theme) do
			if self[k] and self[k].defaults then
				Util.merge(self[k].defaults, v)
			end
		end
	end
end

function Manager:disableEffects()
	self.defaultDevice.effectsEnabled = false
end

function Manager:loadTheme(filename)
	if fs.exists(filename) then
		local theme, err = Util.loadTable(filename)
		if not theme then
			error(err)
		end
		for k,v in pairs(theme) do
			if self[k] and self[k].defaults then
				Util.merge(self[k].defaults, v)
			end
		end
	end
end

function Manager:emitEvent(event)
	if self.currentPage and self.currentPage.focused then
		return self.currentPage.focused:emit(event)
	end
end

function Manager:inputEvent(parent, event)
	while parent do
		if parent.accelerators then
			local acc = parent.accelerators[event.key]
			if acc then
				if parent:emit({ type = acc, element = parent }) then
					return true
				end
			end
		end
		if parent.eventHandler then
			if parent:eventHandler(event) then
				return true
			end
		end
		parent = parent.parent
	end
end

function Manager:click(code, button, x, y)
	if self.currentPage then

		local target = self.currentPage

		-- need to add offsets into this check
		--[[
		if x < target.x or y < target.y or
			x > target.x + target.width - 1 or
			y > target.y + target.height - 1 then
			target:emit({ type = 'mouse_out' })

			target = self.currentPage
		end
		--]]

		local clickEvent = target:pointToChild(x, y)

		if code == 'mouse_doubleclick' then
			if self.doubleClickElement ~= clickEvent.element then
				return
			end
		else
			self.doubleClickElement = clickEvent.element
		end

		clickEvent.button = button
		clickEvent.type = code
		clickEvent.key = code

		if clickEvent.element.focus then
			self.currentPage:setFocus(clickEvent.element)
		end
		if not self:inputEvent(clickEvent.element, clickEvent) then
			--[[
			if button == 3 then
				-- if the double-click was not captured
				-- send through a single-click
				clickEvent.button = 1
				clickEvent.type = events[1]
				clickEvent.key = events[1]
				self:inputEvent(clickEvent.element, clickEvent)
			end
			]]
		end

		self.currentPage:sync()
	end
end

function Manager:setDefaultDevice(dev)
	self.defaultDevice = dev
	self.term = dev
end

function Manager:addPage(name, page)
	if not self.pages then
		self.pages = { }
	end
	self.pages[name] = page
end

function Manager:setPages(pages)
	self.pages = pages
end

function Manager:getPage(pageName)
	local page = self.pages[pageName]

	if not page then
		error('UI:getPage: Invalid page: ' .. tostring(pageName), 2)
	end

	return page
end

function Manager:setPage(pageOrName, ...)
	local page = pageOrName

	if type(pageOrName) == 'string' then
		page = self.pages[pageOrName] or error('Invalid page: ' .. pageOrName)
	end

	if page == self.currentPage then
		page:draw()
	else
		local needSync
		if self.currentPage then
			if self.currentPage.focused then
				self.currentPage.focused.focused = false
				self.currentPage.focused:focus()
			end
			self.currentPage:disable()
			page.previousPage = self.currentPage
		else
			needSync = true
		end
		self.currentPage = page
		self.currentPage:clear(page.backgroundColor)
		page:enable(...)
		page:draw()
		if self.currentPage.focused then
			self.currentPage.focused.focused = true
			self.currentPage.focused:focus()
		end
		if needSync then
			page:sync() -- first time a page has been set
		end
	end
end

function Manager:getCurrentPage()
	return self.currentPage
end

function Manager:setPreviousPage()
	if self.currentPage.previousPage then
		local previousPage = self.currentPage.previousPage.previousPage
		self:setPage(self.currentPage.previousPage)
		self.currentPage.previousPage = previousPage
	end
end

function Manager:getDefaults(element, args)
	local defaults = Util.deepCopy(element.defaults)
	if args then
		Manager:mergeProperties(defaults, args)
	end
	return defaults
end

function Manager:mergeProperties(obj, args)
	if args then
		for k,v in pairs(args) do
			if k == 'accelerators' then
				if obj.accelerators then
					Util.merge(obj.accelerators, args.accelerators)
				else
					obj[k] = v
				end
			else
				obj[k] = v
			end
		end
	end
end

function Manager:pullEvents(...)
	Event.pullEvents(...)
	self.term:reset()
end

function Manager:exitPullEvents()
	Event.exitPullEvents()
end

local UI = Manager()

--[[-- Basic drawable area --]]--
UI.Window = class()
UI.Window.uid = 1
UI.Window.defaults = {
	UIElement = 'Window',
	x = 1,
	y = 1,
	-- z = 0, -- eventually...
	offx = 0,
	offy = 0,
	cursorX = 1,
	cursorY = 1,
}
function UI.Window:init(args)
	-- merge defaults for all subclasses
	local defaults = args
	local m = getmetatable(self)  -- get the class for this instance
	repeat
		defaults = UI:getDefaults(m, defaults)
		m = m._base
	until not m
	UI:mergeProperties(self, defaults)

	-- each element has a unique ID
	self.uid = UI.Window.uid
	UI.Window.uid = UI.Window.uid + 1

	-- at this time, the object has all the properties set

	-- postInit is a special constructor. the element does not need to implement
	-- the method. But we need to guarantee that each subclass which has this
	-- method is called.
	m = self
	local lpi
	repeat
		if m.postInit and m.postInit ~= lpi then
			m.postInit(self)
			lpi = m.postInit
		end
		m = m._base
	until not m
end

function UI.Window:postInit()
	if self.parent then
		-- this will cascade down the whole tree of elements starting at the
		-- top level window (which has a device as a parent)
		self:setParent()
	end
end

function UI.Window:initChildren()
	local children = self.children

	-- insert any UI elements created using the shorthand
	-- window definition into the children array
	for k,child in pairs(self) do
		if k ~= 'parent' then -- reserved
			if type(child) == 'table' and child.UIElement and not child.parent then
				if not children then
					children = { }
				end
				table.insert(children, child)
			end
		end
	end
	if children then
		for _,child in pairs(children) do
			if not child.parent then
				child.parent = self
				child:setParent()
				-- child:reposition() -- maybe
				if self.enabled then
					child:enable()
				end
			end
		end
		self.children = children
	end
end

local function setSize(self)
	if self.x < 0 then
		self.x = self.parent.width + self.x + 1
	end
	if self.y < 0 then
		self.y = self.parent.height + self.y + 1
	end

	if self.ex then
		local ex = self.ex
		if self.ex <= 1 then
			ex = self.parent.width + self.ex + 1
		end
		if self.width then
			self.x = ex - self.width + 1
		else
			self.width = ex - self.x + 1
		end
	end
	if self.ey then
		local ey = self.ey
		if self.ey <= 1 then
			ey = self.parent.height + self.ey + 1
		end
		if self.height then
			self.y = ey - self.height + 1
		else
			self.height = ey - self.y + 1
		end
	end

	if not self.width then
		self.width = self.parent.width - self.x + 1
	end
	if not self.height then
		self.height = self.parent.height - self.y + 1
	end
end

-- bad name... should be called something like postInit
-- normally used to determine sizes since the parent is
-- only known at this point
function UI.Window:setParent()
	self.oh, self.ow = self.height, self.width
	self.ox, self.oy = self.x, self.y

	setSize(self)

	self:initChildren()
end

function UI.Window:resize()
	self.height, self.width = self.oh, self.ow
	self.x, self.y = self.ox, self.oy

	setSize(self)

	if self.children then
		for _,child in ipairs(self.children) do
			child:resize()
		end
	end
end

function UI.Window:add(children)
	UI:mergeProperties(self, children)
	self:initChildren()
end

function UI.Window:getCursorPos()
	return self.cursorX, self.cursorY
end

function UI.Window:setCursorPos(x, y)
	self.cursorX = x
	self.cursorY = y
	self.parent:setCursorPos(self.x + x - 1, self.y + y - 1)
end

function UI.Window:setCursorBlink(blink)
	self.parent:setCursorBlink(blink)
end

function UI.Window:draw()
	self:clear(self.backgroundColor)
	if self.children then
		for _,child in pairs(self.children) do
			if child.enabled then
				child:draw()
			end
		end
	end
end

function UI.Window:sync()
	if self.parent then
		self.parent:sync()
	end
end

function UI.Window:enable()
	self.enabled = true
	if self.children then
		for _,child in pairs(self.children) do
			child:enable()
		end
	end
end

function UI.Window:disable()
	self.enabled = false
	if self.children then
		for _,child in pairs(self.children) do
			child:disable()
		end
	end
end

function UI.Window:setTextScale(textScale)
	self.textScale = textScale
	self.parent:setTextScale(textScale)
end

function UI.Window:clear(bg, fg)
	if self.canvas then
		self.canvas:clear(bg or self.backgroundColor, fg or self.textColor)
	else
		self:clearArea(1 + self.offx, 1 + self.offy, self.width, self.height, bg)
	end
end

function UI.Window:clearLine(y, bg)
	self:write(1, y, _rep(' ', self.width), bg)
end

function UI.Window:clearArea(x, y, width, height, bg)
	if width > 0 then
		local filler = _rep(' ', width)
		for i = 0, height - 1 do
			self:write(x, y + i, filler, bg)
		end
	end
end

function UI.Window:write(x, y, text, bg, tc)
	bg = bg or self.backgroundColor
	tc = tc or self.textColor
	x = x - self.offx
	y = y - self.offy
	if y <= self.height and y > 0 then
		if self.canvas then
			self.canvas:write(x, y, text, bg, tc)
		else
			self.parent:write(
				self.x + x - 1, self.y + y - 1, tostring(text), bg, tc)
		end
	end
end

function UI.Window:centeredWrite(y, text, bg, fg)
	if #text >= self.width then
		self:write(1, y, text, bg, fg)
	else
		local space = math.floor((self.width-#text) / 2)
		local filler = _rep(' ', space + 1)
		local str = _sub(filler, 1, space) .. text
		str = str .. _sub(filler, self.width - #str + 1)
		self:write(1, y, str, bg, fg)
	end
end

function UI.Window:print(text, bg, fg)


function UI.Window:setFocus(focus)

function UI.Window:focusFirst()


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

