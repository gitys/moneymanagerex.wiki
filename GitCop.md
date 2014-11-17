FYI
If commit description does not sutisfy mask:
~~~~
%{type}(%{scope}): %{description}
~~~~
gitcop will send warning message like:
~~~~
Invalid type. Valid types are feat, fix, docs, style, refactor, perf, test, chore, revert
~~~~

for example, valid commit description:
~~~~
fix(Stock.Attachments): added option to add attachments on new stocks
~~~~
[more detail here](https://github.com/Gazler/changex/blob/master/CONTRIBUTING.md)

