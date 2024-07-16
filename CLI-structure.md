
`command [arguments] [options]`<br>
exemple : `ls /home/dir --all`

`program command [arguments] [options]`<br>
exemple: `git commit -m "first commit"`

Commands are usually represented as **verbs** and programs as **nouns** (as they are usually a short version of the program's name).

### Arguments

* Arguments in a CLI allow users to **send data** to the application, sometimes in a command context.
* They are often called **positional** arguments because they are identified by their position, which means users must write the value for each argument in the **correct position.**
* They can be **required or not**. If they are not required, the command's behavior may vary in the absence of the parameter, often using a default value instead.

### Options

Options are named parameters that can be passed to a command and are represented by key-value pairs.
Unlike positional arguments, their position is not important.
Options are usually (not always) used to represent optional parameters. In most cases, if a parameter is required, a positional argument is the best way to go.
Some options have aliases, which are short versions of the same option, easier to type and remember. They're usually identified by a single dash prefix.
exemple : mycli -h
Options that don't require a value are often called Flags. They are boolean, meaning their presence indicates "true" and their absence "false".
exemple: git push --force
Resources
https://www.tutorialspoint.com/command-line-interpreters
https://techcult.com/what-is-a-command-line-interpreter/
https://www.pcmag.com/encyclopedia/term/command-line
https://dev.to/paulasantamaria/command-line-interfaces-structure-syntax-2533#11-structure