

Event.on(events, fn)  
returns handler

function Event.off(h)

Event.onInterval(interval, fn)  
returns handler

Event.onTimeout(timeout, fn)  
returns handler

Event.onTerminate(fn)

function Event.addRoutine(fn)  
returns handler

Event.pullEvents(...)

Event.exitPullEvents()


## Handler objects  
handler:isDead()

handler:terminate()

handler:resume(event, ...)
