# Introduction

This is a guide for people interested in developing new commands for sdb or work in its infrastructure.

# Directory Layout

```
$ tree
.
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
└── tests
    ├── __init__.py
    ├── integration
```


# Class Hierarchy - Infrastructure

# Class Hierarchy - Commands

# Creating A New Command

# Testing Your Changes

# Known Issues