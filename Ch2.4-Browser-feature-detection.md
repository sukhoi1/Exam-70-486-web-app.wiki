### Ch2.4 Browser feature detection (I'd call this chapter "USER AGENT")

> **The key** is **user-agent** which is part of each **http-request**:
> - Server: DisplayModeProvider (I'd name this class as: UserAgentViewProvider) -> switch device-specific views;
> - Server: HttpBrowserCapabilities (I'd name this class as: UserAgentViewProperties) -> view `@Request.Browser.[etc]` properties;
> - Client: browser detection `navigator.userAgent.indexOf("MSIE")`;

Exam tip: _questions do not explain the key differences and tools to detect: device, browser, feature)_;

* mobile devices;
* browser detection;
* feature detection;

***
### Browser and feature detection

1. browser **feature detection** (**modernizr** is a JavaScript library that detects HTML5 and CSS3 features in the user's browser);
2. userAgent header, **pure javascript** (`navigator` is part of `window` object): navigator.userAgent.indexOf("MSIE");
3. **fallback** - is alternative content to be substituted (external resource cannot be used because of browser limitiations);
     * vendor extensions: -moz-, -o-, -ie-;
     * browser-specific feature check: `if(window.addEventListener) { window.addEventListener(...); }`;

### Device detection and responsive design (the difference is subtle)
* Visible area of device: < meta name="viewport" content="width=device-width" >;
     * Example: http://www.w3schools.com/css/css_rwd_viewport.asp
* **Responsive design**: @media (min-width:px) and (**orientation**:portrait) query (do not confuse with REST hypermedia, that sounds similar); `class="hidden-xs"`; 
* **System.Web.Mvc.VirtualPathProviderViewEngine.DisplayModeProvider** default values: mobile and default.
     * To add a mobile version of an Index.cshtml page **Index.Mobile.cshtml**;
     * Registering **context condition** logic of DisplayModeProvider in Global.asax file: `context.GetOverridenUserAgent().IndexOf("ie", IgnoreCase) >= 0`;
     * Evaluates incoming requests and routes them _based on the values in the user agent_;
* jQuery Mobile, Sencha Touch, and Kendo UI: to create more cohesive UIs;

CRUD is turned off on mobile version of some websites. Read only access is available.

### Not listed: HttpBrowserCapabilities 
* **System.Web.HttpBrowserCapabilities** (which is populated by **user-agent** string using a set of **browser files**):
     * View: @Request.Browser.Browser;
     * View: @Request.Browser.IsMobileDevice;
     * View: @Request.Browser.MobileDeviceModel;
     * View: @Request.Browser.[etc];

* **HttpBrowserCapabilities** is populated from **user-agent** request value; Handling user-agent options:

1. Path to **browser** files: %SystemRoot%\Microsoft.NET\Framework\v4.0.30319\Config\Browsers;
2. **Alternative** to browser files: KindleCapabilities : HttpCapabilitiesProvider;
3. **Third-party** capabilities provider;

### Emulation mobile devices
* Google chrome view engine - at the beginning;
* [browserstack.com](http://browserstack.com);
* testing on real devices - for complete result;

### Meta ViewPort
| Without the viewport meta tag | With the viewport meta tag |
| ------------- | ------------- |
| <img src="http://www.w3schools.com/css/img_viewport1.png" />  | <img src="http://www.w3schools.com/css/img_viewport2.png" /> |

>             DisplayModeProvider.Instance.Modes.Insert(0, new DefaultDisplayMode("demo")
>             {
>                 ContextCondition = (context => context.GetOverriddenUserAgent().IndexOf
>                     ("iemobile", StringComparison.OrdinalIgnoreCase) >= 0)
>             });