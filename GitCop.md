FYI
If your commit description does not satisfy this mask:
~~~~
%{type}(%{scope}): %{description}
~~~~
gitcop will send a warning message like:
~~~~
Invalid type. Valid types are: feat, fix, docs, style, refactor, perf, test, chore, revert
~~~~

example of a valid commit description:
~~~~
fix(Stock.Attachments): added option to add attachments on new stocks
~~~~
[more detail here](https://github.com/Gazler/changex/blob/master/CONTRIBUTING.md)

