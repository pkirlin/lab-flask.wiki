# Your first Flask app
In this first application, we will make sure Flask is working correctly.

- Make a new folder somewhere to hold all your Flask applications.  Call it something like ```flask-apps```.
- In that folder, make a sub-folder called ```first```.
- Start up Spyder and create a new file called ```app.py```.
- Inside this file, put the following code:

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello, World!'
```
    
- Let's go through this line by line.
  - Import the flask package.
  - Make a new flask application and put it into the `app` variable.
  - We create a new route using the `@app.route` syntax.  This special syntax is called a /decorator/ in Python.
This route decorator associates a URL (in this case, the root of the site, `/`) with a
Python function that will be run whenever that URL is accessed.  Any function connected via the route decorator must
`return` a string with HTML code.  In this case, the HTML code has no tags, so it's very simple.