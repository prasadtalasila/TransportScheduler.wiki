Sigils are mechanisms provided by the language for working with textual representations. They start with the tilde (~) character which is followed by a letter (which identifies the sigil) and then a delimiter; optionally, modifiers can be added after the final delimiter.

## Regular expressions
The ```~r``` is used to create regular expressions.
```elixir
# A regular expression that matches strings which contain "foo" or "bar"
regex = ~r/foo|bar/ #~r/foo|bar/
"foo" =~ regex #true
"bat" =~ regex #false
```
Just like ```/``` to delimit a regular expression, sigils support 8 different delimiters-
* `~r/hello/`
* `~r|hello|`
* `~r"hello"`
* `~r'hello'`
* `~r(hello)`
* `~r[hello]`
* `~r{hello}`
* `~r<hello>`

For more information on other modifiers and the supported operations with regular expressions click [Regex Module](https://hexdocs.pm/elixir/Regex.html).
## Strings
The ```~s``` sigil is used to generate strings, like double quotes. It is useful when they string contains double quotes.
```elixir
~s(this is a string with "double" quotes, not 'single' ones) # "this is a string with \"double\" quotes, not 'single' ones"
```
## Char lists
The ```~c``` sigil is useful for generating char lists that contain single quotes.
```elixir
~c(this is a char list containing 'single quotes') # 'this is a char list containing \'single quotes\''
```
## Word lists
The ```~w``` sigil is used to generate lists of words (words are just regular strings). Inside the ```~w``` sigil, words are separated by whitespace.
```elixir
~w(foo bar bat) #["foo", "bar", "bat"]
```
It also accepts the c(char lists), s(strings), a(atoms) modifiers, which  specify the data type of the elements of the resulting list-
```elixir
~w(handbooks encyclopedia volume)a #[:handbooks, :encyclopedia, :volume]
~w(handbooks encyclopedia volume)s #["handbooks", "encyclopedia", "volume"]
~w(handbooks encyclopedia volume)c #['handbooks', 'encyclopedia', 'volume']
```
