### Ch 1.1: Plan the application layers

* https://github.com/sukhoi1/Architecture/wiki/1.-Application-Architecture
* https://github.com/sukhoi1/Architecture/wiki/1.1.-Layer:-Data-Access
* https://github.com/sukhoi1/Architecture/wiki/1.2.-Layer:-Representation-(MVC)
* http://dataguidance.codeplex.com/
* Master vs. layout page;


### Ch 1.2: Design a distributed application
* **Session**: InProc, OutProc, StateServer, SQLServer;
* ServiceProxy [3 ways to generate proxy](http://www.topwcftutorials.net/2014/06/3-ways-generate-proxy-wcf-service.html), [SO MVC-WCF](http://stackoverflow.com/a/15717335);

Table from [CodeProject](https://www.codeproject.com/articles/406096/a-beginners-tutorial-for-understanding-windows):

| Web Service  | WCF Service |
| ------------- | ------------- |
| Communication can happen over HTTP only  | Communication can happen over HTTP, TCP, IPC, or even MSMQ |
| Only simplex and request-response communication is possible  | It can be configured to have simplex, request-response, or even full duplex communication |
| They work in an stateless fashion over HTTP and are hosted inside a web server like IIS | These can be hosted in many ways inside IIS, inside a Windows service, or even self hosted |

### Related: 
* [Architecture: WCF](https://github.com/sukhoi1/Architecture/wiki/WCF,-WEB.API,-SignalR)