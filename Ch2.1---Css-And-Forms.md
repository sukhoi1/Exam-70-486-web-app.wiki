2.1 - Css And Forms

* css bundle: @Styles.Render("~/Content/css") => link href="/Content/site.css" rel="stylesheet";
* css: font family;
* html: html helpers;
* html: form post:
     * input id="joindate" name="joindate" type="date" value="" <- mistype is possible;
     * @Html.TextBox("lastname", **Request["lastname"]**) <- property name duplicate;
     * @Html.TextBoxFor(m => m.FirstName, new { @placeholder = "First name"}) <- ok.
* partial views;

***

2.2 - Client Side Validation

* client-side validation
* prototypal inheritance
* data annotations
* Note: data annotations, filters are attributes;
* @Html.ValidationSummary(true)
* @Html.ValidationMessageFor(model => model.Title)
* ModelState property;
* (?) Message to data-annotation attribute;
* Remote validation has three parts: 
     * Typically, you create a validation-specific controller to handle a validation check by an action;
     * Validation action, add the System.Web.Mvc.Remote Attribute;
     * Without proper configuration, the server does not pick up the Remote attribute. AppSettings:
          * ClientValidationEnabled
          * UnobtrusiveJavaScriptEnabled
* @using (Ajax.BeginForm("PerformAction", new AjaxOptions { OnSuccess = "OnSuccess", OnFailure = "OnFailure" })) { ... }

***

* client-side event handler;
* prototypal inheritance;
* jquery - fade show;

***

* UI - (the user interface) the interface to interact with the application
* UX - for web applications, the availability of numerous web browsers with varying capabilities makes it
_challenging to provide a consistent **user experience** across all browsers_.