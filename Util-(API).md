The Util API adds many commonly used functions to speed up development.

# Importing
```
_G.requireInjector()
local Util = require('util')

--Rest of code here
```

# Contents
* [Util.tryTimed](#UtiltryTimed)
* [Util.tryTimes](#UtiltryTimes)
* [Util.throttle](#Utilthrottle)
* [Util.tostring](#Utiltostring)
* [Util.print](#Utilprint)
* [Util.getVersion](#UtilgetVersion)
* [Util.getMinecraftVersion](#UtilgetMinecraftVersion)
* [Util.checkMinecraftVersion](#UtilcheckMinecraftVersion)
* [Util.signum](#Utilsignum)
* [Util.clamp](#Utilclamp)
* [Util.round](#Utilround)
* [Util.randomFloat](#UtilrandomFloat)
* [Util.clear](#Utilclear)
* [Util.empty](#Utilempty)
* [Util.keys](#Utilkeys)
* [Util.merge](#Utilmerge)
* [Util.deepMerge](#UtildeepMerge)
* [Util.prune](#Utilprune)
* [Util.transpose](#Utiltranspose)
* [Util.contains](#Utilcontains)
* [Util.find](#Utilfind)
* [Util.findAll](#UtilfindAll)
* [Util.shallowCopy](#UtilshallowCopy)
* [Util.deepCopy](#UtildeepCopy)
* [Util.filterInplace](#UtilfilterInplace)
* [Util.filter](#Utilfilter)
* [Util.size](#Utilsize)
* [Util.removeByValue](#UtilremoveByValue)
* [Util.rpairs](#Utilrpairs)
* [Util.first](#Utilfirst)
* [Util.readFile](#UtilreadFile)
* [Util.writeFile](#UtilwriteFile)
* [Util.readLines](#UtilreadLines)
* [Util.writeLines](#UtilwriteLines)
* [Util.readTable](#UtilreadTable)
* [Util.writeTable](#UtilwriteTable)
* [Util.loadTable](#UtilloadTable)
* [Util.httpGet](#UtilhttpGet)
* [Util.download](#Utildownload)
* [Util.loadUrl](#UtilloadUrl)
* [Util.runUrl](#UtilrunUrl)
* [Util.loadUrl](#UtilloadUrl)
* [Util.toBytes](#UtiltoBytes)

# Methods
## Util.tryTimed
* **Syntax:** `Util.tryTimed(number timeout, function f, ...)`
* **Returns:** `any`

Runs `f(...)` until returning a result, or fails after `timeout`.

## Util.tryTimes
* **Syntax:** `Util.tryTimes(number attempts, function f, ...)`
* **Returns:** `f(...)` on success, `nil` on failure

Runs `f(...)` until returning a result, or fails after running `attempts` times.

## Util.throttle
* **Syntax:** `Util.throttle(function f)`
* **Returns:** `function`

Returns a function that when executed, prevents "too long without yielding" errors with large unyielding loops. Can be supplied a custom function to be run will being throttled.

**Example:**
```
local function alert()
  print("Please wait until Forge for Minecraft 1.13 comes out.")
end

local throttleAlert = Util.throttle(alert)

while not Util.checkMinecraftVersion('1.13') do
  throttleAlert()
end
print("Minecraft Forge 1.13 has come out.")
```

## Util.tostring
* **Syntax:** `Util.tostring(any pattern, ...)`
* **Returns:** `string`

Returns the supplied arguments as strings. If `pattern` is `string`, it works exactly as [string.format](http://www.lua.org/manual/5.1/manual.html#pdf-string.format). If `pattern` is `table`, it will print a list of keys and values in a human-readable format. If any other type, it will return `tostring(pattern)`.

**Example:**
```
local t = {name = 'A Table', id = 0, exists = true, sub = {a = 1, b = -1, c = 0}}
print(Util.string('%d %s', 5, 'hello')..'\n')
print(Util.string(t)..'\n')
print(Util.string(-5))

--[[Output:
5 hello

name: A Table
id: 1
exists: true
sub: table: 3

-5
]]--
```

## Util.print
* **Syntax:** `Util.print(string pattern, ...)`
* **Returns:** `nil`

Prints the result of `Util.tostring(pattern, ...)` to the terminal.

## Util.getVersion
* **Syntax:** `Util.getVersion()`
* **Returns** `number`

Returns the current Computercraft version.

## Util.getMinecraftVersion
* **Syntax:** `Util.getMinecraftVersion()`
* **Returns:** `string`

Returns the current Minecraft version Computercraft is being ran on.

## Util.checkMinecraftVersion
* **Syntax:** `Util.checkMinecraftVersion(string minVersion)`
* **Returns:** `boolean`

Returns `true` if the current Minecraft version meets the minimum version specified.

## Util.signum
* **Syntax:** `Util.signum(number num)`
* **Returns:** `number`

Returns a number corresponding to the sign of `num`. Returns `-1` is negative, `1` if positive, and `0` if zero.

**Example:**
```
print(Util.signum(-0.547))
print(Util.signum(53))
print(Util.signum(0))

--[[Output:
-1
1
0
]]--
```

## Util.clamp
* **Syntax:** `Util.clamp(number lo, number n, number hi)`
* **Returns:** `number`

Returns a number that is "clamped" between `lo` and `hi`.

**Example:**
```
print(Util.clamp(-1, 5, 1))
print(Util.clamp(-1, -5, 1))
print(Util.clamp(-1, 0.5, 1))

--[[Output:
1
-1
0.5
]]--
```

## Util.round
* **Syntax:** `Util.round(number num, number idp)`
* **Returns:** `number`

Rounds `num` to the nearest decimal place from the decimal point specified by `idp`. If `idp` is positive, it will start rounding to the right of the decimal point. If `idp` is negative, it will start rounding to the left of the decimal point. If `idp` is `0` or `nil`, it rounds `num` to the nearest integer.

**Example:**
```
print(Util.round(math.pi, 2))
print(Util.round(123456789, -6))
print(Util.round(-1337.43276))

--[[Output:
3.14
123000000
-1337
]]--
```

## Util.randomFloat
* **Syntax:** `Util.randomFloat([number max[, number min]])`
* **Returns:** `number`

Returns a random floating point integer between `min` and `max`. If `min` is `nil`, it defaults to `0`. If `max` is `nil`, it defaults to `1`.

**Example:**

## Util.clear
* **Syntax:** `Util.clear(table t)`
* **Returns:** `nil`

Sets all values in `t` to `nil`.

## Util.empty
* **Syntax:** `Util.empty(table t)`
* **Returns:** `boolean`

Returns true if `t` is empty.

## Util.keys
* **Syntax:** `Util.keys(table t)`
* **Returns:** `table`

Returns a numerically-indexed table containing keys in `t`.

## Util.merge
* **Syntax:** `Util.merge(table t1, table t2)`
* **Returns:** `table`

Merges `t2` into `t1`. Any values of type `table` will be shallow copied. Any overlapping keys in `t1` will be overwritten with `t2`. Returns `t1`.

## Util.deepMerge
* **Syntax:** `Util.deepMerge(table t1, table t2)`
* **Returns:** `nil`

Merges `t2` into `t1`. Any values of type `table` will deep copied. Any overlapping keys in `t1` will be overwritten with `t2`.

## Util.prune
* **Syntax:** `Util.prune(table t, function f)`
* **Returns:** `table`

Iterates over table `t` recursively and removes entries if `f(t[k])` evaluates to `false`. Numerically-indexed tables will not be reordered.

**Example:**
```
local function isNotZero(v)
	if type(v) == "number" then
		if v == 0 then
			return false
		end
	end
	return true
end

local t = {name = 'A Table', id = 0, exists = true, sub = {a = 1, b = -1, c = 0}}
Util.prune(t, isNotZero)
Util.print(t)
Util.print("\t"..t.sub:gsub("\n", "\n\t"))

--[[Output:
name: A Table
exists: true
sub: table: 3
	a: 1
	b: -1
]]--
```

## Util.transpose
* **Syntax:** `Util.transpose(table t)`
* **Returns:** `table`

Swaps the keys and values of `t`.

**Example:**
```
local t = {name = 'A Table', id = 1, }
local tt = Util.transpose(t)
Util.print(tt)

--[[Output:
A Table: name
1: id
]]--
```

## Util.contains
* **Syntax:** `Util.contains(table t, any value)`
* **Returns:** `any`

Returns the first key in `t` that contains `value`, or `nil` if none found.

## Util.find
* **Syntax:** `Util.find(table t, any key, any value)`
* **Returns:** `any` value, `any` name

Finds the first key-value pair in a table in `t`, or returns `nil` if none found. This function expects all values in `t` to be tables.

## Util.findAll
* **Syntax:** `Util.findAll(table t, any key, any value)`
* **Returns:** `table`

Finds all key-value pairs in all tables in `t`, or returns `nil` if none found. This function expects all values in `t` to be tables.

## Util.shallowCopy
* **Syntax:** `Util.shallowCopy(table t)`
* **Returns:** `table`

Returns a shallow copy of `t`.

## Util.deepCopy
* **Syntax:** `Util.deepCopy(table t)`
* **Return:** `table`

Returns a deep copy of `t`.

## Util.filterInplace
* **Syntax:** `Util.filterInplace(table t, function predicate)`
* **Returns:** `table`

Filters values from `t`. Intended for numerically-indexed tables. Returns the overwritten table.

## Util.filter
* **Syntax:** `Util.filter(table t, function predicate)`
* **Returns:** `table`

Filters values from `t`. Intended for numerically-indexed tables. Preserves `t` and returns an overwritten copy.

## Util.size
* **Syntax:** `Util.size(table t)`
* **Returns:** `number`

Returns the number of keys in `t`.

## Util.removeByValue
* **Syntax:** `Util.removeByValue(table t, any value)`
* **Returns:** `nil`

Removes the first value found in `t`.

## Util.rpairs
* **Syntax:** `Util.rpairs(table t)`
* **Returns:** `function` iterator

Returns an iterator that iterates over the numerically-indexed elements of `t` in reverse order. Returns `any` index, `any` value on each iteration.

**Example:**
```
local t = {5, 4, 3, 2, 1}
for i, v in Util.rpairs(t) do
	print(v)
end

--[[Output:
1
2
3
4
5
]]--
```

## Util.spairs
* **Syntax:** `Util.spairs(table t, function comp)`
* **Returns:** `function` iterator

Returns an iterator that iterates over the numerically-indexed elements of `t` in `table.sort(Util.keys(t), comp)` order (See [table.sort](http://www.lua.org/manual/5.1/manual.html#pdf-table.sort).

## Util.first
* **Syntax:** `Util.first(table t[, function comp])`
* **Returns:** `any` key, `any` value

Returns the first key and value of `t`. If `comp` is supplied, then it will return the first key and value of the sorted keys using [table.sort](http://www.lua.org/manual/5.1/manual.html#pdf-table.sort).

## Util.readFile
* **Syntax:** `Util.readFile(string path)`
* **Returns:** `string`

Reads the entire file in text mode and returns the contents. Errors if the file does not exist.

## Util.writeFile
* **Syntax:** `Util.writeFile(string path, string data)`
* **Returns:** `nil`

Writes `data` in text mode to the file located at `path`. Errors if file cannot be opened.

## Util.readLines
* **Syntax:** `Util.readLines(string path)`
* **Returns:** `table`

Returns a table of lines read from the file located at `path` in text mode. Errors if file cannot be opened.

## Util.writeLines
* **Syntax:** `Util.writeLines(string path, table lines)
* **Returns:** `nil`

Writes all lines contained in `lines` to the file located at `path` in text mode. Errors if file cannot be opened.

## Util.readTable
* **Syntax:** `Util.readTable(string path)`
* **Returns:** `table`

Returns the unserialized table read from the file in text mode located in `path`. Errors if file cannot be opened.

**Example:**
```
--[[data.tbl
{
	["name"] = "Sorucoder",
	["description"] = "The author of this documentation.",
	["characters"] = ,
	["sane"] = false
}
]]--

local player = Util.readTable("data.tbl")
Util.print(player)

--[[Output:
name: Sorucoder
description: The author of this documentation.
characters:
sane: false
]]--
```

## Util.writeTable
* **Syntax:** `Util.writeTable(string path, table data)`
* **Returns:** `nil`

Writes the entire serialized table `data` to the file located at `path`. Errors if file cannot be opened.

## Util.loadTable
* **Syntax:** `Util.loadTable(string path)`
* **Returns:** `table`

Like [Util.readTable](#UtilreadTable) but allows for types that would normally error from [textutils.unserialize](http://www.computercraft.info/wiki/Textutils.unserialize).

**Example:***
```
--[[data.tbl
{
	["myColor"] = colors.green,
	["square"] = function(n) return n * n end
}
]]--

local data = Util.loadTable("data.tbl")
print(data.myColor)
print(data.square(5))

--[[Output:
8192
25
]]--
```	

## Util.httpGet
* **Syntax:** `Util.httpGet(string url, string headers)`
* **Returns:** `string`

Reads the entire response from `http.get(string url, string headers)`. See [http.get](http://www.computercraft.info/wiki/Http.get).

## Util.download
* **Syntax:** `Util.download(string url, string path)`
* **Returns:** `nil`

Downloads the contents of `url` and writes to file located in `path`.

## Util.loadUrl
* **Syntax:** `Util.loadUrl(string url, table env)`
* **Returns:** `function`

The [loadfile](https://www.lua.org/manual/5.1/manual.html#pdf-loadfile) equivalent over HTTP.

## Util.runUrl
* **Syntax:** `Util.loadUrl(table env, string url, ...)`
* **Returns:** `any`

The [os.run](http://www.computercraft.info/wiki/Os.run) equivalent over HTTP.

## Util.run
* **Syntax:** `Util.run(table env, string path, ...)`
* **Returns:** `any`

Loads a chunk from the file located at `path`, sets the environment, and runs with the arguments specified.

## Util.toBytes
* **Syntax:** `Util.toBytes(number bytes)`
* **Returns:** `string`

Returns a formatted string that converts the given number of bytes to the closest byte unit.

**Example:**
```
print(Util.toBytes(512))
print(Util.toBytes(1000))
print(Util.toBytes(2000))
print(Util.toBytes(4000000))

--[[Output:
512
1K
2K
4M
]]--
```