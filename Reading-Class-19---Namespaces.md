# Namespaces
- this is a feature of Socket.io which allows you to assign different endpoints or paths to your sockets
- The default namespace is `/`
- This is what socket.io connects to by default

## To create a custom namespace
```js
const namespace = io.of('/test-namespace');
namespace.on('connection', function(socket){
...}
```
## Rooms
- you can use the `socket.join` to subscribe a socket to a given channel.