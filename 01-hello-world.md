View the [source code](/Steve53/examples-javascript/blob/master/01-hello-world/hello-world.html).

Use JavaScript to display Hello World.

[JavaScript HTML DOM](http://www.w3schools.com/js/js_htmldom.asp)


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

The JavaScript in this example gets an
[**Element**](http://www.w3.org/TR/2004/REC-DOM-Level-3-Core-20040407/core.html#ID-745549614)
object that represents the &lt;p id="par1"&gt; element. Then it sets the
[**innerHTML**](http://dev.w3.org/html5/spec-LC/apis-in-html-documents.html#innerhtml)
property of the **Element** object.

Note: 
This
[Stack Overflow post](http://stackoverflow.com/questions/4879066/what-innerhtml-is-doing-in-javascript)
says that (until HTML5) **innerHTML** is not a property mentioned
in any standard, but is supported by all major browsers. This
[Stack Overflow post](http://stackoverflow.com/questions/718091/alternative-for-innerhtml)
discusses alternatives to using **innerHTML**.

The browser processes the page in order (I think).
When the browser comes to the &lt;script&gt; element, it
executes the JavaScript code inside. But at that point,
the second paragraph hasn't been processed yet. So the innerHTML
of the demo paragraph gets changed, but the innerHTML of the
demo2 paragraph does not get changed.

    <html>
    <body>

    <p id="demo">Filler</p>

    <script>
    document.getElementById("demo").innerHTML = "Hello World!";
    document.getElementById("demo2").innerHTML = "Perry"
    </script>

    <p id="demo2">Steve</p>

    </body>
    </html>



