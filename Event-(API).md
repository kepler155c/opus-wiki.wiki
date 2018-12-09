DOCUMENTATION HERE: http://www.computercraft.info/forums2/index.php?/topic/28884-coroutine-and-event-manager/


A combined coroutine manager and event callback handler.

An alternative to placing all logic in a single os.pullEvent while loop.
Event handlers are run in separate coroutines and are not reentrant.
Easily add new coroutines at any time (before or after event loop has started).
Advanced control of coroutines using the returned handler object.

Event.on(events, fn)  
returns handler  
```
Event.on('mouse_click', function(event, button, x, y)
  print('button: ' .. button)
  print('exiting')
  Event.exitPullEvents()
end)
```
function Event.off(h)  
```
local cancelTimer = Event.onInterval(2, function()
  print('2 second timer')
end)

Event.onTimeout(5, function()
  print('5 second timer')
  print('canceling 2 second timer')
  Event.off(cancelTimer)
end)  
```
Event.onInterval(interval, fn)  
returns handler  
```
Event.onInterval(1, function()
  print('interval ' .. os.clock())
end)
```
Event.onTimeout(timeout, fn)  
returns handler  
```
Event.onTimeout(5, function()
  print('5 second timer')
  print('canceling 2 second timer')
  Event.off(cancelTimer)
end)
```
Event.onTerminate(fn)

function Event.addRoutine(fn)  
returns handler

```
Event.addRoutine(function()
  while true do
        os.sleep(1.5)
        print('routine ' .. os.clock())
  end
end)

Event.pullEvents()
```

Event.pullEvents(...)

Event.exitPullEvents()


## Handler objects  
handler:isDead()

handler:terminate()

handler:resume(event, ...)
