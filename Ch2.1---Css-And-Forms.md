### Ch2.1 - Css And Forms

* css bundle: @Styles.Render("~/Content/css") => link href="/Content/site.css" rel="stylesheet";
* css: font family;
* html: html helpers;
* html: form post:
     * input id="joindate" name="joindate" type="date" value="" <- mistype is possible;
     * @Html.TextBox("lastname", **Request["lastname"]**) <- property name duplicate;
     * @Html.TextBoxFor(m => m.FirstName, new { @placeholder = "First name"}) <- ok.
* partial views;