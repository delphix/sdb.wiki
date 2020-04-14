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

# Command Infrastructure

# Creating A New Command

# Testing Your Changes

# Known Issues