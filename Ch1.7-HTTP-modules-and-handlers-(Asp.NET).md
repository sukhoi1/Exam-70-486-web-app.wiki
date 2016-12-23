### Ch1.7 HTTP modules and handlers

* http module (sync/async) are event-based and inject preprocessing logic before a resource is requested:
     * IHttpModule;
     * HttpApplication has 22 available events that can be subscribed to in the Init method (of IHttpModule);
     * httpModule: configuration section in the Web.config;
* http handler (sync/async) inject preprocessing logic based on the extension of the file name requested;
* request life-cycle (pipeline, application flow); 
* HttpRequest and HttpResponse;
* Default modules and handlers;

***

**Difference**: when planning to develop an IIS feature, the first question you should ask is whether this feature is responsible for serving requests to a specific URL/extension or applies to all requests based on a set of arbitrary rules. 
* If thekey consideration is the URL, you should use an **HTTP handler**. 
* If you want to work on every request regardless of URL, and you are prepared to work with an event-driven framework, you should create an **HTTP module**.

***

### What is the difference between a **module** and a **handler**?

Modules are called before and after the handler executes.
Modules and handlers intercept, participate, or modify each request.


**Task:** What should be used **module** or **handler** when you want to add a watermark for all images on website?

The general application flow is:

1. validation, 
2. URL mapping, 
3. a set of events, 
4. the handler, and 
5. a set of events.