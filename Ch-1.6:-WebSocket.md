### Ch 1.6: WebSocket

* WebSockets;
* **HTTP polling** = use a JavaScript timer to send AJAX requests at regularly scheduled times;
* TCP-based protocol;
* **HTTP long polling** = is a server-side technique in which: 
     1. The client makes an AJAX request to the server to retrieve data. 
     2. The server keeps the request open until it has data to return. 
     3. Long polling is done to make **a request in anticipation** of a possible future server event. Instead of immediately returning a response, the server blocks the incoming request until the data comes up or the connection times out.
* donut or donut hole caching;