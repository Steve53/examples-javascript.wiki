View the [source code](/Steve53/examples-javascript/blob/master/03-make-page/make-page.html).

Most of this page is created by JavaScript code.

To create an element, call
[**document.createElement**](http://www.w3.org/TR/2004/REC-DOM-Level-3-Core-20040407/core.html#ID-2141741547).

To create a text node, call
[**document.createTextNode**](http://www.w3.org/TR/DOM-Level-3-Core/core.html#ID-1975348127).

To append a child element to an element, call
[**appendChild**](http://www.w3.org/TR/DOM-Level-3-Core/core.html#ID-184E7107).

     var par2 = document.createElement("p");
     par2.appendChild(document.createTextNode("Hello Steve"));
     document.body.appendChild(par2);


To set styles, you can use the
[**style**](http://www.w3schools.com/jsref/prop_style_color.asp)
property.

    par3.style.color = "red";
    par3.style.backgroundColor = "silver";
    par3.style.fontSize = "x-large";

To set styles for tables, you can specify CSS styles in
a &lt;style&gt; element.

    <style>
    table {
      width: 50%;
      border: 5px solid black;
    }
    td {
      border: 3px solid red;
    }
    </style>



