# Simple forms for input

In this lesson, we will see how to use HTML forms to capture input from the user.  We will create a webpage with
a form that lets the user type in a number, and the webpage will generate a random number between 1 and that number.

The biggest concept to grasp here is that this cannot be done within one "run" of our Flask app.  We need one webpage request to show the HTML form, and a second one to process it and show the response.  The way we will handle this is with a single route that can "detect" if we are in the first step or the second step.

