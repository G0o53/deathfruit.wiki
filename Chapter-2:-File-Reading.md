Deathfruit includes multiple file reading commands, such as `find`, `read`... thats it? I swear we had more. Anyways
## find
`find` is a grep-like tool that requires 2 arguments, the path, and the string to search for
```ruby
df find "test.txt" "a"
```
if test.txt contains this
```text
e
e
e
a
```
then `find` will return `a`
<br>
if this is text.txt
```text
e
e
e
e
```
then `find` will return
```text
[WARN] 01
```
Now what does `find` do? Well put it simply, find searches a file for a substring, if a match is found, it prints the matching line and exits. What does `[WARN] 01` mean? Well, it just means "not found, exiting gracefully"

## read
`read` needs 2 arguments, the file, and the wanted line number.
The logic behind `read` is: Read each line's number until the wanted line number is the same, then print the line.
for example, if test.txt is
```text
a
b
c
```
then to get `c` as a result, you can do
```ruby
df read "test.txt" 3
```
and that will output `c`
Likewise if a match is not found, just like `find` it throws `[WARN] 01`