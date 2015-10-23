Use JavaScript to display Hello World.

[JavaScript HTML DOM](http://www.w3schools.com/js/js_htmldom.asp)


When a web page is loaded, the browser creates a
Document Object Model (DOM) of the page. The DOM is a tree
of objects. The root object in the tree in named document. 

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
