Socket.connect(host, port)  
returns socket if successful
returns false, msg if unsuccessful

```
local socket, msg = Socket.connect(config.server, 4242)
if not socket then
  error(msg)
end
socket:write(..)
```

Socket.server(port)
returns socket, msg

example:  
```
while true do
  local socket = Socket.server(4242)
  Event.addRoutine(function()
	client(socket)
	socket:close()
	end)
end
```


socket:read(timeout)  
returns data or nil on timeout or disconnected

if timeout is not passed, the function will not return until a message is received


socket:write(data)  
write data to a socket  
returns true if socket is connected, nil otherwise


socket:close()  
terminate a connection  

the socket.connected flag can be checked at anytime to determine connection status
