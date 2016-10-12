# Adding command-line hooks to Flask

Running sqlite3 from the command-line can be clunky, especially if the sqlite3 command isn't installed on the computer in question.  A more common way to initialize the database is to add a command-line hook into the Flask app's Python code.

Let's get started by creating the Python code for the app.  Inside the `blog` folder, make a new Python file called `blog.py` (this is the file that will hold all of our Python code).  Your directory structure should now be:

```
blog/
  +--- blog.py
  +--- templates/
```