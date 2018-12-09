# util (API)
The util API adds many commonly used functions to speed up development.

## util.tryTimed
* **Syntax:** `util.tryTimed(_number_ timeout, _function_ f, ...)`
* **Returns:** `f(...)` on success, _nil_ on failure

Runs `f(...)` until returning a result, or fails after `timeout`.

## util.tryTimes
* **Syntax:** `util.tryTimes(_number_ attempts, _function_ f, ...)`
* **Returns:** `f(...)` on success, _nil_ on failure

Runs `f(...)` until returning a result, or fails after running `attempts` times.
