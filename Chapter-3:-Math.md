deathfruit provides a full suite of evaluation tools, like `eval`, `cmp` and `min`. In fact, deathfruit has the most tools for number evaluation then any other features it can do.

# min
`min` requires 2 arguments, x and y, they must be integers or deathfruit explodes.
```ruby
df min 1 2
```
What that code does, it prints the smaller number to the console
```text
[INFO] 01
[INFO] 02
[INFO] 04
1
```
Remember, `01` means checking arg count, `02` means collecting args, `04` means executing.
<br>
if the numbers are the same, `min` simply prints `=`

# eval
`eval` is basically `min`, except the fact that it returns the larger number
```ruby
df eval 1 2
```
that prints
```text
[INFO] 01
[INFO] 02
[INFO] 04
2
```
if they're the same, like min it prints `=`

# cmp
`cmp` works similarly to eval except rather than printing `x` or `y` depending on which is bigger, it prints either `>` `<` or `=`
```ruby
df cmp 1 2
```
will output
```text
[INFO] 01
[INFO] 02
[INFO] 04
<
```

# chalk
`chalk` is a simple calculator, supporting: addition, subtraction, division and multiplication!
```ruby
df chalk 1 + 1
```
that returns
```text
[INFO] 01
[INFO] 02
[INFO] 04
2
```
It's very similar for every other operation