# Add to an array from a svelte store
[Stackoverflow article](
https://stackoverflow.com/questions/66469532/how-should-i-efficiently-add-to-an-array-from-a-svelte-store-subscription)



```sh
let socket = new WebSocket("ws://localhost:8765")

const datastream = readable(null, set => {
  socket.onmessage = function (event) {
   set ({ time, value } = JSON.parse(event.data));
  };
});
```
