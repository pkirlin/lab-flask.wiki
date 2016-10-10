## Input and output 

Clearly, input and output in Flask work differently than what we're used to.  The Python `print()` function is not useful for sending information to a webpage, though it works very well for debugging (it prints things to the command line, so you can still use it).  

Furthermore, the input() statement is 100% useless.  We certainly don't want to pause the webserver and wait for the user
to type something in, because Python would be waiting for input from the command line, not in the web browser.
So we need something different: forms.