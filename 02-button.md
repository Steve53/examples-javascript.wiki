View the [source code](/Steve53/examples-javascript/blob/master/02-button/button.html).

This page has two buttons. For the first button, we set
the click handler to myFunction(), which is defined in
a &lt;script&gt; element. For the second button, we define the 
handler code in the **onClick** attribute itself.

When a web page is loaded, the browser creates a
[Document Object Model (DOM)](http://www.w3.org/DOM/)
of the page. The DOM is a tree of objects. The root object
in the tree in named
[**document**](http://www.w3.org/TR/2004/REC-DOM-Level-3-Core-20040407/core.html#i-Document). 
The **document** object has a
[**getElementById**](http://www.w3.org/TR/2004/REC-DOM-Level-3-Core-20040407/core.html#ID-getElBId)
method, which returns an
[**Element**](http://www.w3.org/TR/2004/REC-DOM-Level-3-Core-20040407/core.html#ID-745549614)
object.

The click handler for the **Try it** button sets the
[**innerHTML**](http://dev.w3.org/html5/spec-LC/apis-in-html-documents.html#innerhtml)
property for each of three **Element** objects.
The click handler for the **Try something else** button
sets the **innerHTML** property for the **Element** that 
represents the &lt;p id="par3"&gt; element. 

    <p id="par1">filler</p>
    <p id="par2">filler</p>
    <p id="par3">filler</p>

    <button onclick="myFunction()">Try it</button>

    <button onclick="getElementById('par3').innerHTML=Date()">Try something else</button>

    <script>
      function myFunction() {

        document.getElementById("par1").innerHTML = "Hello";

        var p2 = document.getElementById("par2");
        p2.innerHTML = "Steve";

        var d = document;
        var p3 = d.getElementById("par3");
        p3.innerHTML = "Perry";
      }
    </script>
