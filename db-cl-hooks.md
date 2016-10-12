# Adding command-line hooks to Flask

Running sqlite3 from the command-line can be clunky, especially if the sqlite3 command isn't installed on the computer in question.  A more common way to initialize the database is to add a command-line hook into the Flask app's Python code.

Let's get started by creating the Python code for the app.  Inside the `blog` folder, make a new Python file called `blog.py` (this is the file that will hold all of our Python code).  Your directory structure should now be:

```
blog/
  +--- blog.py
  +--- schema.sql
  +--- templates/
```

Inside `blog.py`, put:
```python
# Blog Flask application

import os
import sqlite3
from flask import Flask, request, render_template, g

# Create the application
app = Flask(__name__)

#####################################################
# Database handling 
  
def connect_db():
    """Connects to the database."""
    debug("Connecting to DB.")
    conn = sqlite3.connect(os.path.join(app.root_path, 'blog.db'))
    conn.row_factory = sqlite3.Row
    return conn
    
def get_db():
    """Opens a new database connection if there is none yet for the
    current application context.
    """
    if not hasattr(g, 'sqlite_db'):
        g.sqlite_db = connect_db()
    return g.sqlite_db
    
@app.teardown_appcontext
def close_db(error):
    """Closes the database automatically when the application
    context ends."""
    debug("Disconnecting from DB.")
    if hasattr(g, 'sqlite_db'):
        g.sqlite_db.close()

######################################################
# Command line utilities 
        
def init_db():
    db = get_db()
    with app.open_resource('schema.sql', mode='r') as f:
        db.cursor().executescript(f.read())
    db.commit()

@app.cli.command('initdb')
def init_db_command():
    """Initializes the database."""
    print("Initializing DB.")
    init_db()
    
    
#####################################################
# Debugging

def debug(s):
    """Prints a message to the screen (not web browser) 
    if FLASK_DEBUG is set."""
    if app.config['DEBUG']:
        print(s)
```

Let's go through this section by section.

### What is the `g` object?

Look at the `import Flask` line; we are now importing something called `g`.  What is that?

Remember how multiple users may be accessing your Flask app simultaneously?  The `g` object is a place to store "global-ish" variables.  *Global variables* are the usual mechanism in programming languages to have a variable be shared among all your functions without having to explicitly pass it as an argument.  Flask applications that use databases typically want all functions to be able to share the same database connection object, to prevent having to open and close the database repeatedly.  However, if multiple users are accessing the app at once, each one needs their own database connection!  So we need some sort of variable that is a compromise between a *global variable* (which all website users would share, which we can't use for database connections), and a *local variable* (which all website users would have their own copy of, but then we have to pass it around to teach function, which gets old).  Therefore, Flask apps have a special object called `g` (for global) that allows you to store variables that are *global only to the current website user*.  In the Flask documentation, this is sometimes called the *application context.*

