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
        db.execute("insert into entries (date, title, content) values (datetime('now'), ?, ?)",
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


