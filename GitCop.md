## FYI
The commit description should be in the following format:
~~~~
%{type}(%{scope}): %{description}
~~~~
The **description** field should be in lower case only and the **total commit description** must not exceed **72** characters. If necessary, more lines can be added with extra information that can contain upper case characters.

***
An incorrect **type** will result in GitCop sending a warning message like:

Invalid type. Valid types are **feat, fix, docs, style, refactor, perf, test, chore, revert, cleanup, format**
***

Example of a valid commit description:
~~~~
fix(Stock.Attachments): added option to add attachments on new stocks
~~~~
[more detail here](https://github.com/Gazler/changex/blob/master/CONTRIBUTING.md)

