Welcome to the Exam-70-486-web-app wiki!

* 2.1:
     * bundling (CH 24);
     * form, html helpers (CH 19-20);
     * partial views (CH 18);
* 2.2:
     * model validation (CH 23);
* 2.3 (CH18):
     * layout, inline functions;
     * partial view is view-centric, no business logic: @Html.Partial, **@{ Html.RenderPartial }**;
           * https://www.youtube.com/watch?v=6d8ZJFAAmVU
     * action is action-centric, business logic: @Html.Action;
     * editor template is model-centric: @Html.EditorFor(model => model.Foo);
     * display template is model-centric: @Html.DisplayFor(model => model.Foo);
     * @RenderBody();
     * @RenderSection("scripts", required: false);