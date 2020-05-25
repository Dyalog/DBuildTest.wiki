# DBuild: useful variables and tools

We don't want to "pollute" the namespace that we're building with your script, so all variables and functions discussed here will be assigned and live in the namespace where `DBuild` is executed in. You can refer to it in your code using `1⊃⎕RSI`. It is common practice in Dyalog to assign that to variable, i.e. `db←1⊃⎕RSI ⍝ DBuild's home`, and then refer
to it using that name, ie. `db.quiet`.

## Variables

### path

The `path`-variable contains the name of the folder that contains the currently active `.dyalogbuild`-file.

### quiet

This indicates if the `-quiet`-flag was used on the commandline of ]DBuild. You may use it optionally suppress/generate session-output-

### Classic 

Boolean indicating whether we're building on a Classic-Platform.