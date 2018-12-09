# util (API)
The util API adds many commonly used functions to speed up development.

## Importing
Use `require('util')`.

**Example:**
```
local util = require('util')

--Rest of code here
```

## Contents
* [[util.tryTimed|#util-trytimed]]

## Methods
### [util.tryTimed](#util-trytimed)
* **Syntax:** `util.tryTimed(number timeout, function f, ...)`
* **Returns:** `f(...)` on success, `nil` on failure

Runs `f(...)` until returning a result, or fails after `timeout`.

### util.tryTimes
* **Syntax:** `util.tryTimes(number attempts, function f, ...)`
* **Returns:** `f(...)` on success, `nil` on failure

Runs `f(...)` until returning a result, or fails after running `attempts` times.

### util.throttle
* **Syntax:** `util.throttle(function f)`
* **Returns:** `nil`

Prevents "too long without yielding" errors with large unyielding loops. Can be supplied a custom function to be run will being throttled.

**Example:**
```
local function alert()
  print("Please wait until Forge for Minecraft 1.13 comes out.")
end

while not util.checkMinecraftVersion('1.13') do
  util.throttle(alert)
end
```

### util.tostring
* **Syntax:** `util.tostring(any pattern, ...)`
* **Returns:** `string`

Returns the supplied arguments as strings. If `pattern` is `string`, it works exactly as `string.format`. If `pattern` is `table`, it will print a list of keys and values in a human-readable format. If any other type, it will return `tostring(pattern)`.

**Example:**
```
local t = {name = 'A Table', id = 1, exists = true, sub = {5, 6, 7}}
print(util.string('%d %s', 5, 'hello')..'\n')
print(util.string(t)..'\n')
print(util.string(-5))

--[[Output:
5 hello

name: A Table
id: 1
exists: true
sub: table: 3

-5
]]--
```

### util.print
* **Syntax:** `util.print(string pattern, ...)`
* **Returns:** `nil`

Prints the result of `util.tostring(pattern, ..)` to the terminal.

### util.getVersion
* **Syntax:** `util.getVersion()`
* **Returns** `number`

Returns the current Computercraft version.

### util.getMinecraftVersion
* **Syntax:** `util.getMinecraftVersion()`
* **Returns:** `string`

Returns the current Minecraft version Computercraft is being ran on.

### util.checkMinecraftVersion
* **Syntax:** `util.checkMinecraftVersion(string minVersion)`
* **Returns:** `boolean`

Returns `true` if the current Minecraft version meets the minimum version specified.

### util.signum
* **Syntax:** `util.signum(number num)`
* **Returns:** `number`

Returns a number corresponding to the sign of `num`. Returns `-1` is negative, `1` if positive, and `0` if zero.

**Example:**
```
print(util.signum(-0.547))
print(util.signum(53))
print(util.signum(0))

--[[Output:
-1
1
0
]]--
```

### util.clamp
* **Syntax:** `util.clamp(number lo, number n, number hi)`
* **Returns:** `number`

Returns a number that is "clamped" between `lo` and `hi`.

**Example:**
```
print(util.clamp(-1, 5, 1))
print(util.clamp(-1, -5, 1))
print(util.clamp(-1, 0.5, 1))

--[[Output:
1
-1
0.5
]]--
```

### util.round
* **Syntax:** `util.round(number num, number idp)`
* **Returns:** `number`

Rounds `num` to the nearest decimal place from the decimal point specified by `idp`. If `idp` is positive, it will start rounding to the right of the decimal point. If `idp` is negative, it will start rounding to the left of the decimal point. If `idp` is `0` or `nil`, it rounds `num` to the nearest integer.

**Example:**
```
print(util.round(math.pi, 2))
print(util.round(123456789, -6))
print(util.round(-1337.43276))

--[[Output:
3.14
123000000
-1337
]]--
```

### util.randomFloat
* **Syntax:** `util.randomFloat(number max, number min)`
* **Returns:** `number`

Returns a random floating point integer between `min` and `max`. If `min` is `nil`, it defaults to `0`. If `max` is `nil`, it defaults to `1`.

### util.clear
* **Syntax:** `util.clear(table t)`
* **Returns:** `nil`

Sets all values in `t` to `nil`.