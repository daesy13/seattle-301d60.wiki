**Is a JavaScript file that lets you find elements using CSS-style selectors and do something with them**

1. jQuery is much faster at selecting elements.
2. jQuery is a simpler way to perform common tasks.
3. jQuery has cross-browser compatibility.

## Things you can do with jQuery
* It can manipulate Attributes, Content, CSS, DOM, Events, and Effects.

## Where to Place your Script
The position of <script> elements can affect how quickly a web page seems to load.
Placing the script at the end of the page before the closing </body> tag, it won't affect the rendering of the rest of the page.

```html
<!DOCTYPE html>
  <html>
    <head>
      <title>Title of the document</title>
    </head>

    <body>
      The content of the document......
      <script src="js/sample.js"></script>
    </body>
</html>
```