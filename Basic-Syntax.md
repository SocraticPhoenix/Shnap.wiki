# Comments
Shnap has two types of comments, line comments and multi-line comments. A comment may begin with `//` and continues to the end of the line, or it may begin with `/*` and continue until the next `*/`. The parser does not recognize comments as tokens - they are preprocessed out, which means the can be inserted between identifiers or in other places other languages wouldn't allow.

# Invocation
One core element of Shnap is invoking functions. The syntax for invocation is `<expression>(<params>)`. Since all functions are objects, the invocation succeeds if <expression> returns a function. There are many builtin functions, which an be seen [here](builtins), but some of the post important ones include `import`, `importFrom`, `print` and `println`.

# Variables
### Scope
The Shnap scope rules are slightly complex... Every block of code has it's own scope, which has a parent scope (unless it is the top-level scope of a script or module). 
When a variable is set in a scope, one of two things happens:
1. If the parent scope, or it's parent, etc. has a variable of the same name, the variable is set in that scope
2. Otherwise, the variable is set in the current scope

There are some predefined variables in any scope:
1. `this` refers to the script or object the scope is within
2. `thisFunc` refers to the function the scope is within

When a variable is accessed in a scope, it attempts to get the variable from the current scope, then the parent scope, then it's parent, etc. If a variable could not be found, `void` is returned.

#### Variable Pushing
Variable names can start with any number of `^`'s, which is the variable pusher. The `^` character explicitly refers the variable to the parent scope of the current scope. That means it allows you to set variables in the parent scope from lower scopes, for example, consider the pseudo-code:
```
condition = true
if condition {
    ^value = 1
} else {
    ^value = 2
}
println(value)
```
This code will execute successfully, printing 1.

### Getting a variable
The syntax for getting a is `<varname>` or `<object>.<varname>`.

### Setting a variable
The syntax for setting a variable is `<object>.<varname> = <value>` or `<varname> = <value>`. The value returned from this operation is <value>. Furthermore, any binary [operator](operators) can be placed directly before = to transform the expression to `<varname> = <varname> <op> <value>`. In this case, the value returned is <varname> <op> <value>.

# Examples:
```
fib = importFrom("math", "fib")
math = import("math")
num = -52
val = num + 22
val += num

println(val)
println(math.abs(num))
println(math.abs) //prints the function object returned associated with math.abs
```