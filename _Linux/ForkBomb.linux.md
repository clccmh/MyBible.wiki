    
The following is a forkbomb:

`:(){:|: &};:`

---

####How does this work?

`:()` defines a function called `:`

`{:|: &}` runs the function and sends its output back into the function

`;` separates the commands

`:` runs the function

Essentially you are creating a function that calls itself twice every call and doesnt have any way to terminate itself. It will keep doubling up until you run out of system resources.

