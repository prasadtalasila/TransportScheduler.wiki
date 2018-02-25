Initially to be used for User Preferences processing.
The regex information from sigils page can be brought here.

The [Regex](https://hexdocs.pm/elixir/Regex.html) module provides regular expressions for Elixir. Regex is based on PCRE(Perl Compatible Regular Expressions) and built on top of Erlang's [:re](www.erlang.org/doc/man/re.html) module.

Regular expressions in Elixir can be created using the sigils `~r` or `~R`:
```elixir
~r/foo/ # A simple regular expression that matches foo anywhere in the string
```
A Regex is represented internally as the `Regex` struct. Therefore, `%Regex{}` can be used whenever there is a need to match on them.
```elixir
%Regex{opts: binary(), re_pattern: term(), source: binary()}
```
```elixir
regex = ~r/foo/
Regex.opts(regex) # ""
Regex.re_pattern(regex) # {:re_pattern, 0, 0, 0, <<69, 82, 67, 80, 77, 0, 0, 0, 0, 0, 0, 0, 81, ...>>}
Regex.source(regex) # "foo"
```
Some of the commonly used functions are as follows-
* `compile(source, options \\ "")` - compiles the regular expression. It returns `{:ok, regex}` in case of success and `{:error, reason}` otherwise.
```elixir
Regex.compile("foo") # {:ok, ~r"foo"}

Regex.compile("*foo") #{:error, {'nothing to repeat', 0}}
```

* `escape(string)` - escapes a string to be literally matched in a regex.
```elixir
Regex.escape(".") # "\\."
Regex.escape("\\what if") # "\\\\what\\ if"
```

* `match?(regex, string)` - returns a boolean indicating whether there was a match or not.
```elixir
Regex.match?(~r/foo/, "foo") # true
Regex.match?(~r/foo/, "bar") # false
```

* `named_captures(regex, string, options \\ [])` - returns the given captures as a map or `nil` if no captures are found.
```elixir
Regex.named_captures(~r/c(?<foo>d)/, "abcd") # %{"foo" => "d"}

Regex.named_captures(~r/a(?<foo>b)c(?<bar>d)/, "abcd") # %{"bar" => "d", "foo" => "b"}

Regex.named_captures(~r/a(?<foo>b)c(?<bar>d)/, "efgh") # nil
```

* `regex?(term)` - Returns `true` if the given term is a regex, otherwise false.
```elixir
Regex.regex?(~r/foo/) # true

Regex.regex?(0) # false
```

* `replace(regex, string, replacement, option \\[])` - Returns a new binary where all the matches are replaced by the replacement (can be a string or a function). 

Note: `:global` - when `false`, replaces only the first occurrence.

```elixir
Regex.replace(~r/d/, "abc", "d") # "abc"

Regex.replace(~r/b/, "abc", "d") # "adc"

Regex.replace(~r/a(b|d)c/, "abcadc", fn _, x -> "[#{x}]" end) # "[b][d]"
```

### References
1. [Hexdocs on RegEx std library](https://hexdocs.pm/elixir/Regex.html)
1. Ch 7: Regular Expressions and Grep, pages 58 to 80, [Advanced UNIX Programming](https://www.dropbox.com/s/289crghpjziklas/AUP_lectures.pdf?dl=1)

