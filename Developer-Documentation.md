# Introduction

This is a guide for people interested in developing new commands for sdb or work in its infrastructure.

# Directory Layout

```
├── LICENSE
├── README.md
├── setup.py
├── debian
│   └── ... sdb debian packaging logic ...
├── sdb
│   ├── __init__.py
│   ├── ... sdb internals and command infrastructure code stays in this directory ...
│   |
│   ├── internal
│   │   ├── __init__.py
│   │   ├── cli.py       <---- command line interface logic
│   │   └── repl.py      <---- REPL logic
│   |
│   └── commands         <---- All SDB commands go in here
│       |
│       ├── __init__.py
│       ├── ... generic commands applicable to all/most cases go here ...
│       ├── internal
│       │   ├── __init__.py
│       │   └── ... generic helper methods for all commands ...
│       |
│       ├── linux
│       │   ├── __init__.py
│       │   ├── ... linux kernel specific commands ...
│       │   └── internal
│       │         └── ... linux-specific command helper methods ...
│       |
│       |
│       └── ... one directory per kernel module, userland application, etc...
│           ├── __init__.py
│           ├── ... module/application-specific commands go here ...
│           └── internal
│                 └── ... module/application-specific command helper methods ...
|
|
└── tests                       <----- Test-suite code
    ├── __init__.py
    |
    ├── integration             <----- Regression tests against an archived crash dump
    │   ├── __init__.py
    │   ├── infra.py                  <---- Regression test infrastructure code
    │   ├── gen_regression_output.py  <---- Generates the data output in ./data/regression_output
    │   ├── data
    │   │   └── regression_output
    │   │       └── machine-generated regression test files
    │   ├── test_core_generic.py      <---- test cases for core sdb commands
    │   ├── test_linux_generic.py     <---- test cases for linux-specific commands
    │   └── test_<...module/application..>_generic.py
    │
    └── unit
        ├── __init__.py
        └── ... soon to be deprecated/replaced unit tests based on mocked values ...
```

# Internal Architecture

The debugger builds upon the [drgn](https://github.com/osandov/drgn/) debugging library, which exposes the following functionality:
* An API that reads memory from a live kernel, running process, OS crash dumps, and application core dumps.
* An Object Model where objects (e.g. variables, functions, etc..) from the target can be represented as Python Objects (`drgn.Object`s) containing things like type information, addresses and values in memory, etc..

If you haven't already, its highly recommended for sdb developers to fire up the drgn REPL and get more familiar with the API that it provides. It is a common practice for developers writing new sdb commands to first write a script in drgn and then mold it into an sdb command.

The heart of sdb is in the following five files:
1. `error.py`: This Python module is a simple hierarchy of error classes that groups common errors together and standardize the presentation of errors in the sdb CLI/REPL. Examples of errors defined there are the most frequent  `CommandError`, most frequently used when writing new commands, or the more rarely used `CommandNotFound` which is thrown when an unknown command is typed by the user in the REPL.
2. `target.py`: An abstraction over most of the `drgn` API, that provides convenience methods for getting information related to the target being debugged like type queries, creation of objects, and information on the type of the target (e.g. is it a live target or a dump?).
3. `command.py`: This Python module provides the primitive definitions for developers to start writing their own commands (more about that Command Infrastructure Section below). It also contains a few internal structures (the table of all available sdb commands for example) and their respective logic (e.g. method to register new commands in sdb's runtime).
4. `pipeline.py`: This Python module contains all the logic for parsing and evaluating a pipeline of commands passed to it as a string from the CLI or the REPL.
5. `__init__.py`: The init file for the sdb Python package, which imports all four of the above files and exposes sdb's API to commands (in the `command` subdirectory) and external consumers (e.g. any file outside of the sdb repo that does `import sdb`). Consumers are discouraged to import anything else directly (`import sdb.pipeline` for example) as this may introduce cyclic dependencies in the future.

The above files are important for developers doing work in the sdb infrastructure and its interface with drgn, but if your goal is to mainly write a few commands for a module or an application you probably don't need to care about them all that much. Looking at the API exposed by `__init__.py` should be helpful enough.

# Command Infrastructure

# Creating A New Command

# Testing Your Changes

# Known Issues