Go does not use traditional exceptions for error handling. It uses `errors`.
Functions return error objects to indicate that a problem has occured. There
are plenty of [articles](https://blog.golang.org/error-handling-and-go) out 
there describing how this works in detail, so I won't go into that here.

### Always Check for Errors
Because of the way this works, it can be tempting to simply ignore errors, 
because unlike, say, Java, Go does not force you to handle them. For better or
worse, this is how it works. So take care that you always check the value of
error objects returned by functions and methods that you call. If the
`error != nil`, then you need to respond to it in some way. You have two options:
1) return the error, or 2) don't return the error.

Which option you choose depends on the context in which the error arises. However,
it's important to note that returning the error doesn't mean you don't still handle
it. For example, before returning the error, you may which to log something
about the error. You'll also want to consider prefixing a string to the error
with information that might be useful upstream before returning it. 
