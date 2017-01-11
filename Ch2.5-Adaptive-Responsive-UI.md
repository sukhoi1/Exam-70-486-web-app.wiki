### Bad Questions

* Responsive (R#, advanced) - websites respond to the size of the browser at any given point.
* Adaptive websites adapt to the width of the browser at a specific points.

**Image**. Responsive is **continuous** and adaptive is **discrete**: 
https://cdn.css-tricks.com/wp-content/uploads/2015/11/rwd-vs-adapt-example.gif

***

Subtle difference:
* **Devise readable** (@media query) website vs. **devise-specific** UI;
* Small screens, mobile-friendly: we have to define **both** master page(Index.Mobile.cshtml) **as well as** mobile-friendly layouts (_Layout.Mobile.cshtml);
* Install-Package jQuery.Mobile.MVC;