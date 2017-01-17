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

* [Hacking with WebSockets - Video - Black Hat](https://media.blackhat.com/bh-us-12/Briefings/Shekyan/BH_US_12_Shekyan_Toukharian_Hacking_Websocket_Slides.pdf)

| Has | Http GET | Http POST | WebSocket |
| -------------| ------------- |:-------------:| -----:|
| HEADER | Yes | Yes | No (*) |
| BODY | No (URL) | Yes | Yes |

* Not only browser should support WebSockets, but also network (looking at the HTTP headers) may treat traffic as malicious.

***

### Long-polling (comet programming)

<img src="http://1.bp.blogspot.com/-i79ElUMQ5Kk/UgrSYN8bXEI/AAAAAAAAA_A/u7o6ss2qkNk/s1600/simplexhalfduplexfullduplex.JPG"/>

* An HTTP operation is based on a request-response schema, which is always started by the client.

<img src="http://devgirl.org/wp-content/uploads/2009/07/picture-701.png" />

Implementing two-way communication:
* polling: request/response;
* long-polling ([comet programming](https://en.wikipedia.org/wiki/Comet_%28programming%29)): request/suspend/response;
     * [Example: HTTP Push from SQL Server — Comet SQL](https://www.codeproject.com/Articles/63568/HTTP-Push-from-SQL-Server-Comet-SQL)
* duplex.

***

[Introduction to SignalR](https://www.asp.net/signalr/overview/getting-started/tutorial-getting-started-with-signalr)

* Startup
     * IAppBuilder app, app.MapSignalR();
* Server
     * class ChatHub : Hub;
* Client
     * var chat = $.connection.chatHub;
     * chat.client.broadcastMessage = function() { ... };
     * $.connection.hub.start().done(function () { ... };
          * chat.server.send($('#displayname').val(), $('#message').val());