# Using forms with Flask

So far we have no way to get any input from the user.  We can't use Python's `input()` function because that is tied
to the keyboard or standard input.  What we will do is use HTML forms to display fields that the user can type into.

There are a number of complications that will come into play here.  The first one deals with the way web browsers and web
servers exchange information.  This is done through what are called "requests" or "transactions."  When a web browser connects
to a web server, it makes a "request" of that server by saying something like "Give me the webpage at URL `/time`".  Then
the web server sends the HTML code of that webpage back to the browser (or HTML code for an error message) and the browser
displays it.  If the browser reloads the page, or visits another page, that will generate a second request and a second
response.  

Normally, when we use HTML forms, we will need two complete rounds of request-response to generate something useful.  
The reason is that the first request the web browser makes will be for the server to send back the HTML code with the (blank) form.  Then the user fills out the form, presses the Submit button, and then a second request is made to the server, including the contents of the form, and a second response is generated, this time usually by processing the form
and sending back some kind of webpage indicating the result.

This is analogous to going to Rhodes Express and filling out paperwork there.  First you walk up to the desk and ask
for a specific form (Request #1).  The form is handed back to you, blank (Response #1).  You then fill out the form
and hand it in (Request #2).  The person behind the desk then response in an appropriate way, for instance, by saying "We will process this form ASAP," or "This form is filled out incorrectly" (Response #2). 
 
The second complication is that HTTP (Hypertext Transfer Protocol), the set of standards that web browsers and web servers use to talk to each other, is *stateless*.  That means that by default, when your web browser makes multiple requests of a web server, there is no way to maintain a set of variables automatically between the first and second request-response cycles.  It's like having a conversation with a person where you have to constantly remind them the subject that you are talking about.  

There are a number of technologies that have been developed to get around this problem (cookies is the best known one), and we will see how to use them later.  For now, just remember that every time you want to send information to the web server, it will have forgotten any previous information you sent.

## Our first form

We will see how to create a form that lets the user generate random numbers between 1 and a number they choose.

First we will create the HTML template.  Make a new HTML template or edit your old one for `random.html`:

```html
<html>
  <head>
    <title>Random</title>
  </head>
<body>
  <h1>Random numbers are fun!</h1>
  {% if number is not defined %}
    <form action="{{ url_for('pick_number') }}" method="post">
    Pick an upper limit: <input type="text" name="upperlim">
    <input type="submit" value="Generate Number">
    </form>
  {% else %}
    Your random number is: {{number}}
  {% endif %}
</body>
</html>
```

Edit your Python code.  First change the Flask import line to 
```
from flask import Flask, render_template, request
```
Next, change the random route:

```python
@app.route("/random", methods=['get', 'post'])
def pick_number():
  if "upperlim" not in request.form:
    return render_template("random.html")
  else:
    upper = int(request.form['upperlim'])
    n = random.randint(1, upper + 1)
    return render_template("random.html", number=n)
```






