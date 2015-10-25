View the [source code](/Steve53/examples-javascript/blob/master/04-show-hide/show-hide.html).

This page displays a red box that contains a recipe.
The recipe has two steps, each with a check box. If a box
is checked, the details for that step are hidden. If the
box is not checked, the details are visible.

The details of a step are in a &lt;div&gt; element.
We show or hide the &lt;div&gt; by its
[**style.display**](http://www.w3schools.com/jsref/prop_style_display.asp)
property.

    document.getElementById("dry").style.display = "none";
