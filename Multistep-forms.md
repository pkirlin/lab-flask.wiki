# Multistep forms - in two different ways!

In the previous section, you saw how to use hidden variables to save application state (basically, variables) across multiple webpage requests and responses.  Now, we will use our new knowledge to re-write our random number generator
using a multistep form.  In other words, we will have one page that asks for the lower limit, then a separate page that
asks for the upper limit, then a third page that generates the random number.  In the real world, there's no particular reason to break it up this way, but you will see a new technique to manage what "step" of the form you are on.

When creating multistep forms, one way to break up the steps is to have a different route and/or HTML template for each step.  Try making three HTML templates: 

**random1.html**
