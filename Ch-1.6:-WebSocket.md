### Ch 1.6: WebSocket

* **WebSockets** are not supported in "old" (before HTML5 browsers);
* **HTTP polling** = use a JavaScript timer to send AJAX requests at regularly scheduled times;
* TCP-based protocol;
* **HTTP long polling** = is a server-side technique in which: 
     1. The client makes an AJAX request to the server to retrieve data. 
     2. The server keeps the request open until it has data to return. 
     3. Long polling is done to make **a request in anticipation** of a possible future server event. Instead of immediately returning a response, the server blocks the incoming request until the data comes up or the connection times out.
* donut or donut hole caching;
* **If the browser does not handle HTML5**, the browser **will have to do the work to replace the WebSocket functionality**. In that case, you could include regularly timed AJAX calls, such as every 60 seconds, to substitute for the WebSocket functionality.
* Connection loss: **onclose** or **onerror** client event;

| Has | Http GET | Http POST | WebSocket |
| -------------| ------------- |:-------------:| -----:|
| HEADER | Yes | Yes | No (*) |
| BODY | No (URL) | Yes | Yes |

* Not only browser should support WebSockets, but also network (looking at the HTTP headers) may treat traffic as malicious.
* [SO example of similar issue](http://stackoverflow.com/questions/11582293/signalr-chat-just-working-on-local-network);
* [Another example](http://stackoverflow.com/questions/23368885/signalr-owin-self-host-on-linux-mono-socketexception-when-clients-lose-connectio)

***

### Long-polling (comet programming) [link](https://github.com/sukhoi1/Useful-Notes/wiki/Long-Polling-(comet-programming))

***

### SignalR in one table (5 steps)

[Introduction to SignalR](https://www.asp.net/signalr/overview/getting-started/tutorial-getting-started-with-signalr)

| Entity | Server | Client |
| :------------- |:------------- | :----- |
| 1. OWIN Startup | IAppBuilder app, app.MapSignalR(); | - |
| 2. Declaration | class **ChatHub** : Hub { /*method*/ } | var chat = $.connection.**chatHub** |
| 3. Connection | - | $.connection.**hub**.start().done(function() { ... }); [can not be substituted by variable **chat**] |
| 4. Msg To Client | Clients.All.**broadcastMessage**(name, message); [can not be called from ChatHub constructor] | chat.client.**broadcastMessage** = function (name, message) { ... } |
| 5. Msg To Server | void **Send**(string name, string message) { ... } | chat.server.**send**(a, b); |

***

### SignalR limitations

* https://www.future-processing.pl/blog/signalr-handling-browser-connection-limits/