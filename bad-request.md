# What do I do with a Bad Request error?

Bad Request: The browser (or proxy) sent a request that this server could not understand.

If you see this error message, what this usually means is that you tried to use a variable in your Python code that should have been sent via an HTML form, but wasn't.  Check for mis-namings between your HTML form variables and your Python variables.  To help you debug, you can put `print(request.form)` at the top of any Python function.