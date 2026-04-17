# Puts and Gets 
### puts
deathfruit's input and output are extremly similar to `ruby`, to output text you simply do
```ruby
df puts "Hello, world!"
```
that will return:
```text
[INFO] 01
[INFO] 02
Hello world!
```
congrats, you just wrote your first deathfruit command!

Now what `[INFO] 01` means, is that deathfruit is now checking the argument count, since `puts` requires at least 2 arguments to run (`puts` and `str`) the start of the if statement would be `if args.len() > 2`, now `[INFO] 02` means "collecting the arguments", so it just needs to collect `&args[2]` which is the string to print,

### gets
gets is a function that requires 1 argument, that one being the prompt (but technically it requires 2 due to `gets` itself being an argument). to run it simply do
```ruby
df gets ">"
```
that should return
```text
[INFO] 01
[INFO] 02
[INFO] 04
>
```
Now, isn't that just `puts` with an extra `[INFO]`? Well no, now type say, `Hello world!` there and press `enter`. that will echo it back to you. But why echo it back to you? That is because deathfruit's `gets` command is made for piping, and that deathfruit also has **no variables**.

We know what `[INFO] 01` and `[INFO] 02` means, but what does `[INFO] 04` mean? well, `[INFO] 04` just means "executing...". Why is this included in `gets` but not `puts`? Well simply, `puts` should return output almost if not instantly, while with `gets` you could give it an empty argument by doing
```ruby
df gets ""
```
and then you won't know that it ran at all!