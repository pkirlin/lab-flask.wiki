# Templates

It is a big pain to write HTML code and Python code in the same file.  This is especially tiresome when the HTML code a route needs to return gets really long.  You can see it's already a pain in the previous lesson.  Flask has an easy solution, called templates, that lets us separate most of the HTML code into separate files from the Python application code.

## Making a HTML template

- Inside your app folder, make a sub-folder called `templates`.  It must be called this.  
- In Spyder, create an HTML file called `time.html`.  Add the following code:

```html
<html>
  <head>
    <title>Time</title>
  </head>
<body>
  <h1>What time is it?</h1>
  The current time is: {{timestring}}
</body>
</html>
```
- Save this file as `time.html` inside the `templates` subfolder.
So inside your `first` app folder, you should now have a file called `sample.py`, the `templates` subfolder, and then this
new HTML file inside `templates`.

- Change your import Flask line to `from flask import Flask, render_template`.
- Change your `time` route to the following:
```python
@app.route('/time')
def get_time():
  now = time.gmtime()
  timestring = time.strftime("%Y-%m-%d %H:%M:%S", now)
  return render_template("time.html", timestring=timestring)
```

- Save and reload the time webpage.