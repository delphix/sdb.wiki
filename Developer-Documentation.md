# Introduction

This is a guide for people interested in developing new commands for sdb or work in its infrastructure.

# Directory Layout

```
├── LICENSE
├── README.md
├── setup.py
├── debian
│   └── ... <sdb debian packaging logic> ...
├── sdb
│   ├── __init__.py
│   ├── ... <sdb infrastructure code> ...
│   ├── internal
│   │   ├── __init__.py
│   │   ├── cli.py       <---- command line interface logic
│   │   └── repl.py      <---- REPL logic
│   └── commands         <---- All SDB commands go in here
│       ├── __init__.py
│       ├── ... <core sdb commands> ... <---- generic commands applicable to all/most cases go here
│       ├── internal
│       │   ├── __init__.py
│       │   └── ... <generic helper methods> ...
│       ├── linux
│       │   ├── __init__.py
│       │   ├── ... <linux kernel specific commands> ...
│       │   └── internal
│       └── ... one directory per kernel module, userland application, etc... see "linux" example directory
│           ├── __init__.py
│           ├── ... module/application-specific commands go here ...
│           └── internal
└── tests                       <----- Test-suite code
    ├── __init__.py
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
    ├── __pycache__
    │   └── __init__.cpython-36.pyc
    └── unit
        ├── __init__.py
        └── ... soon to be deprecated/replaced unit tests based on mocked values ...
```

# Class Hierarchy - Infrastructure

# Class Hierarchy - Commands

# Creating A New Command

# Testing Your Changes

# Known Issues