# Create three files and host them

*  Create the following files:
   *   `widget.html` to contain your widget
   *   `index.html` to contain an example invocation
   *   `widget.cts` to map the two together.
*  Host them by typing `python -m SimpleHTTPServer`

Now you can load those files in your web browser.

In the `index.html` file, link to the CTS library (we'll use Cloudstitch.js since it's the most up to date version) and the treesheet.

```html
<html>
  <head>
    <script src="http://cloudstitch.io/release/cloudstitch.js"></script>
    <link rel="treesheet" href="widget.cts" />
  </head>
  <body>
  </body>
</html>
```