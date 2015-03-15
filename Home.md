# Allui
Allui is a python program to generate simple user interfaces using shell scripts.  Graphical user interfaces are defined using command line parameters.  Allui is similar in purpose to my other project, gtkshell, but meant to provide a much easier interface and smaller feature set.  Allui is ideal for displaying program output, user prompts, and rapid application development.  

## How to Use
Allui usage follows:

`usage: AllUI [-h] [-l LABEL] [-b BUTTON] [-e NAME] [-c MAX] [--exit]`
             `[--version] [-f]`

`Generate a GUI`

`optional arguments:`

  `-h, --help            show this help message and exit`

  `-l LABEL, --label LABEL`

  `-b BUTTON, --button BUTTON`

                        `Define a button which executes the specified shell`
                        `command. Put the button label definition after a '#'`
                        `comment character.`

  `-e NAME               Add entry, return "NAME:<contents>" on submit`

  `-c MAX                Add new row, set MAX as max columns`

  `--exit                Button click makes program exit`

  `--version             show program's version number and exit`

  `-f                    Show file selection dialog, print filename on`
                        `selection`


## Examples
### Confirmation dialog
`allui --exit -c 1 -l 'Delete all files?' -c 2 -b 'echo Y # Yes' -b 'echo N # No'`