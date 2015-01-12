# Create three files and host them

*  Create the following files:
   *   `widget.html` to contain your widget
   *   `index.html` to contain an example invocation
   *   `widget.cts` to map the two together.
*  Host them by typing `python -m SimpleHTTPServer`

Now you can load those files in your web browser.

# Link your example to the Treesheet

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

# Now we'll make a simple alert box widget

In the `widget.html` page, let's make a simple alert box widget. Fill it with the following HTML

```html
<html>
  <head>
  </head>
  <body>
    <section id="alert-box-widget">
      <div class="alert-box-widget" style="border: 1px solid grey">
        <h1>Title</h1>
        <p style="color: red">Message</p>
      </div>
    </section>
  </body>
</html>
```

You'll notice a funny double-wrap that we did in there. 

```html
<section id="alert-box-widget">
  <div class="alert-box-widget">
  </div>
</section>
```

The outer has an ID and the inner has a class of the same name. This is a pattern that is good to follow for CTS widgets. The outer element let's you address the widget, *but it will not be copied into the invoker's page*. The inner element then, acts as the wrapper *from the perspective of the invoker*. We use a classname instead of an ID on the inner element because a page might invoke multiple copies of a widget.

# Write a Treesheet to map one to the other.

A treesheet maps CSS selectors on one page to CSS selectors on another page. There are different kinds of mappings. Here we'll use two:
*   `graft` which acts as a widget invocation
*   `is` which maps a single data value

```css
```