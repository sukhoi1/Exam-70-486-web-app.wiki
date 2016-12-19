2.1 - 
* css bundle: @Styles.Render("~/Content/css") => <link href="/Content/site.css" rel="stylesheet"/>;
* css: font family;
* html: html helpers;
* html: form post:
     * <input id="joindate" name="joindate" type="date" value="" />
     * @Html.TextBox("lastname", Request["lastname"])
     * @Html.TextBoxFor(m => m.FirstName, new { @placeholder = "First name"})

***

* UI - (the user interface) the interface to interact with the application
* UX - for web applications, the availability of numerous web browsers with varying capabilities makes it
_challenging to provide a consistent **user experience** across all browsers_.