# Templates

It is a big pain to write HTML code and Python code in the same file.  This is especially tiresome when the HTML code a route needs to return gets really long.  You can see it's already a pain in the previous lesson.  Flask has an easy solution, called templates, that lets us separate most of the HTML code into separate files from the Python application code.

## Making a HTML template

- Inside your app folder, make a sub-folder called `templates`.  It must be called this.  
- In Spyder, create an HTML file called `main.html`.  Add the following code:

```html
<html>
  <head>
    <title>My blog</title>
  </head>
<body>
  <h1>What time is it?</h1>
  The current time is: {{timestring}}
</body>
</html>
```

So inside your `first` app folder, you should now have a file called `sample.py`, the `templates` subfolder, and then 