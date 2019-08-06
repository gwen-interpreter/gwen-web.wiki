[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Gwen-Web User Guide
===================

See also: [Getting Started](https://github.com/gwen-interpreter/gwen-web/wiki/Getting-Started).

Command Line Interface
----------------------

```
Usage: install-dir/bin/gwen.sh|gwen.bat [options] [<features>]

  [options]
  --version
        Prints the implementation version
  --help
        Prints this usage text
  -b | --batch
        Batch/server mode
  -| | --parallel
        Parallel batch execution mode)
  -p <properties files> | --properties <properties files>
        Comma separated list of properties file paths
  -f <formats> | --formats <formats>
        Comma separated list of report formats to produce
         - Supported formats include: html,junit (default is html)
  -t <tags> | --tags <tags>
        Comma separated list of @include or ~@exclude tags
  -n | --dry-run
        Do not evaluate steps on engine (validate for correctness only)
  -i <input data file> | --input-data <input data file>
        Input data (CSV file with column headers)
  -m <meta files> | --meta <meta files>
        Comma separated list of meta file paths

  [<features>]
       Space separated list of feature files and/or directory paths
```

REPL Commands
-------------

The following commands are available within the [Gwen REPL console](https://github.com/gwen-interpreter/gwen-web/wiki/REPL-Console) (these can 
also be displayed in the REPL by typing `help` at the `gwen>` prompt).

```
Gwen REPL commands:

help
  Displays this help text
  
env [switch] ["filter"]
  Lists attributes in the current environment
    Only lists visible attributes if no options are specified
    switch :
      -a : to list all attributes in all scopes
      -f : to list all attributes in the feature (global) scope
    filter : literal string or regex filter expression

history
  Lists all previously entered commands

!<#>
  Executes a previously entered command (history bang operator)
    # : the history command number

Given|When|Then|And|But <step>
  Evaluates a step
    step : the step expression

exit|quit|bye
  Closes the REPL session and exits

<tab>
  Press tab key at any time for tab completion
```

Configuration Settings
----------------------

See [Runtime Settings](/gwen-interpreter/gwen-web/wiki/Runtime-Settings)
