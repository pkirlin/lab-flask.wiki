# Writing blog entries and using SQL INSERT

Now that we know how to get information out of a database, in this lesson we will see how to add a Flask route for inserting information into a database.

Let's add a route for writing blog posts.  Let's look at the different steps here, broken down by what the client (web browser) is doing, and what the server (Python/Flask) is doing:
- Client: **Send** request to server for the blog post blank form.
- Server: **Receive** request for blank form. **Send** back blank form.
- Client: **Receive** blank form.  Users fills out form with blog entry details.  User submits form.  **Send** request to server with contents of the form.
- Server: **Receive** blog post data from form.  Add the blog post to the database.  **Send** a notification back to the client.
- Client: **Receive** notification from server that entry was posted.

This is two cycles of client-request/server-respond.  To distinguish these, we will call the first cycle "compose_entry" 
and the second cycle "add_entry."

Let's begin by making a new route:
```python
@app.route("/write", methods=['get', 'post'])
def write():
    # Step 1, display form
    if "step" not in request.form:     
        return render_template('write.html', step="compose_entry")
    
    # Step 2, add blog post to database.
    elif request.form["step"] == "add_entry":
        db = get_db()
        cursor = db.cursor()
        cursor.execute("insert into entries (title, content) values (%s, %s)",
                   [request.form['title'], request.form['content']])
        db.commit()
        return render_template("write.html", step="add_entry")
```

And let's add a new template, `write.html`:
```html
<html>
    <head>
        <title>Browse entries</title>
    </head>
<body>
    <h1>Write an entry</h1>
    {% if step=="compose_entry" %}
        <form action="{{ url_for('write') }}" method="post">
        Title: <input type="text" size="30" name="title"><br>
        Text: <textarea name="content" rows="5" cols="40"></textarea><br>
        <input type="hidden" name="step" value="add_entry">
        <input type="submit">
        </form>
    {% elif step == "add_entry" %}
        Your post has been submitted.
    {% endif %}
</body>
</html>
```

Let's analyze this in the order of the client/server requests.

- Client requests the `/write` route.  On the server, Flask runs the `write()` function.  No form has been submitted, so there's no "step" in request.form.  We render the `write.html` template with the `compose_entry` step.
- Over in the HTML template, we see the code for the `compose_entry` step displays a blank form.  Notice how we use a hidden field to tell the server what step to do next. The user fills out the form, presses submit, and we start another request...
- Back on the server, Flask runs `write()` again, but now the form has been submitted, so `request.form["step"] == "add_entry"` is true.  We get our database connection, run a SQL INSERT query (explained further below), commit the results, then render the template again, but with a different step.
- Back in the HTML template, our step is now `add_entry`, so we display a simple confirmation message.

Note that at this point, you should be able to add blog entries in the web browser by going to ...appspot.com/write, and they should then show up at ...appspot.com/browse.  

## Explanation of SQL INSERT

The SQL INSERT statement syntax is (we looked at it earlier, but here it is again):
```
INSERT INTO table_name (attrib1, attrib2, ...) VALUES (val1, val2, ...)
```
Take a look at our INSERT statement from the Flask code:
```
insert into entries (title, content) values (%s, %s)
```
- Note that we are leaving out the "id" attribute of entries because SQLite fills it in for us automatically, as well as the date attribute.  In general,
when using SQL INSERT, if you leave out a column, SQL will either insert a NULL or the "default value" for that attribute.  When you create a table, you can optionally specify a default value other than NULL.
- Also note that in the VALUES section, we are using `%s` symbols in place of literal strings for title and content.
When running a query with Python's `execute()` function, you may optionally pass a list as the second argument to this function.  The number of question marks must match the number of items in the list.  Notice how we make a list of the
form's title and content that were submitted from the client (`[request.form['title'], request.form['content']]`)
and we pass this as the second argument.

When this happens, SQLite will replace the `%s` part with corresponding entries from the list.  This is the appropriate way to get information from a form and use it in an SQL query.  **Never** use string concatenation or Python's string variable formatting/substitution to build an SQL query and from variables taken from a web form.  This leaves you open to an SQL injection attack.  See https://xkcd.com/327/.    Using the question mark substitution strategy "sanitizes" the values in the list passed to `execute()`.

## You try it

Since we have two routes now, one for browsing and one for editing, it would be nice if our website had a homepage from
which we could access both of these routes.  

### Step 1

Create a default route:
```python
@app.route("/")
def homepage():
    return render_template('home.html')  
```
Create a `home.html` webpage template with two hyperlinks.  One will take you go the `/browse` route, and the other
will take you to `/write`.  Do not manually link them to ...appspot.com/browse and ...appspot.com/write.  Instead, use `url_for` to retrieve those URLs.

Hint: use code like `<a href="{{ put something here }}">Browse entries</a>`

### Step 2
To the bottom of the browse template, add a hyperlink to this new `home.html` page you just created.  This way, after a user clicks "browse," they can go back to the homepage when they have read all the entries.  Again, use `url_for`.

### Step 3
In the `write.html` template, add a hyperlink to the homepage that *only* appears after a blog entry has been submitted.  In other words, don't display it at the same time as the blank form; only have it show up on the notification page that says "Your post has been submitted."

How to do it is below (but try yourself first!):
.

.

.

.

.

.

.

.

.

.

.

.

.

.

.

.

Here are all the files we have created so far:

blog.py:
```python
# Blog Flask application

import os
import psycopg2
import psycopg2.extras
from flask import Flask, request, render_template, g

# PostgreSQL IP address
IP_ADDR = "YOUR IP ADDRESS"

# Create the application
app = Flask(__name__)

####################################################
# Routes

@app.route("/")
def homepage():
    return render_template("home.html")

@app.route("/dump")
def dump_entries():
    db = get_db()
    cursor = db.cursor()
    cursor.execute('select id, date, title, content from entries order by date')
    rows = cursor.fetchall()
    output = ""
    for r in rows:
        debug(str(dict(r)))
        output += str(dict(r))
        output += "\n"

@app.route("/browse")
def browse():
    db = get_db()
    cursor = db.cursor()
    cursor.execute('select id, date, title, content from entries order by date')
    rowlist = cursor.fetchall()
    return render_template('browse.html', entries=rowlist)

@app.route("/write", methods=['get', 'post'])
def write():
    # Step 1, display form
    if "step" not in request.form:     
        return render_template('write.html', step="compose_entry")
    
    # Step 2, add blog post to database.
    elif request.form["step"] == "add_entry":
        db = get_db()
        cursor = db.cursor()
        cursor.execute("insert into entries (title, content) values (%s, %s)",
                   [request.form['title'], request.form['content']])
        db.commit()
        return render_template("write.html", step="add_entry")

#####################################################
# Database handling 
  
def connect_db():
    """Connects to the database."""
    debug("Connecting to DB.")
    conn = psycopg2.connect(host=IP_ADDR, user="postgres", password="rhodes", dbname="blogdb", 
        cursor_factory=psycopg2.extras.DictCursor)
    return conn
    
def get_db():
    """Opens a new database connection if there is none yet for the
    current application context.
    """
    if not hasattr(g, 'pg_db'):
        g.pg_db = connect_db()
    return g.pg_db
    
@app.teardown_appcontext
def close_db(error):
    """Closes the database automatically when the application
    context ends."""
    debug("Disconnecting from DB.")
    if hasattr(g, 'pg_db'):
        g.pg_db.close()

######################################################
# Command line utilities 
        
def init_db():
    db = get_db()
    with app.open_resource('schema.sql', mode='r') as f:
        db.cursor().execute(f.read())
    db.commit()

@app.cli.command('initdb')
def init_db_command():
    """Initializes the database."""
    print("Initializing DB.")
    init_db()

def populate_db():
    db = get_db()
    with app.open_resource('populate.sql', mode='r') as f:
        db.cursor().execute(f.read())
    db.commit()

@app.cli.command('populate')
def populate_db_command():
    """Populates the database with sample data."""
    print("Populating DB with sample data.")
    populate_db()
    
    
#####################################################
# Debugging

def debug(s):
    """Prints a message to the screen (not web browser) 
    if FLASK_DEBUG is set."""
    if app.config['DEBUG']:
        print(s)
```

home.html:
```html
<html>
    <head>
        <title>Blog</title>
    </head>
<body>
    <h1>Blog Homepage</h1>
    <ul>
        <li><a href="{{ url_for('browse') }}">List all entries</a>
        <li><a href="{{ url_for('write') }}">Write a new entry</a>
    </ul>
</body>
</html>
```
browse.html:
```html
<html>
    <head>
        <title>Browse entries</title>
    </head>
<body>
    <h1>Browse entries</h1>
    {% if entries|length > 0 %}
        <ul>
        {% for entry in entries %}
            <li><b>{{ entry.title }}</b> ({{ entry.date }})
            <p>
            {{ entry.content }}
            <hr>
        {% endfor %}
        </ul>
    {% else %}
        This blog is empty.
    {% endif %}
    <a href="{{ url_for('homepage') }}">Back to homepage</a>
</body>
</html>
```
write.html:
```html
<html>
    <head>
        <title>Browse entries</title>
    </head>
<body>
    <h1>Write an entry</h1>
    {% if step=="compose_entry" %}
        <form action="{{ url_for('write') }}" method="post">
        Title: <input type="text" size="30" name="title"><br>
        Text: <textarea name="content" rows="5" cols="40"></textarea><br>
        <input type="hidden" name="step" value="add_entry">
        <input type="submit">
        </form>
    {% elif step == "add_entry" %}
        Your post has been submitted.
        <p>
        <a href="{{ url_for('homepage') }}">Back to homepage</a>
    {% endif %}
</body>
</html>
```