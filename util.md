# util (API)
The util API adds many commonly used functions to speed up development.

## Importing
Use `require`.

**Example:**
```
local util = require('util')

--Rest of code here
```

## Methods
### util.tryTimed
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
* **Syntax:** `util.tostring(string pattern, ...)`
* **Returns:** `string`

Runs exactly like `string.format`, but allows any data type to be supplied.

### util.print
* **Syntax:** `util.print(string pattern, ...)`