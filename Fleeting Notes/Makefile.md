---
tags:
  - dev/concepts
  - dev/tool/make
---
##### What
A Makefile is a file used by the `make` utility to automate build steps or common tasks in a project — like building binaries, running tests, formatting code, deploying resources, etc.
##### Why
Consistent way to execute common commands when :-
- Multi-setup setups
- Collaborating with team

### Cheatsheet
##### Automatic Variables

| Variable | Meaning                                            |
| -------- | -------------------------------------------------- |
| `$@`     | Name of the target                                 |
| `$<`     | First prerequisite                                 |
| `$^`     | All prerequisites (space-separated, no duplicates) |
| `$+`     | All prerequisites (including duplicates, in order) |
| `$*`     | Stem (target name without extension)               |
| `$(@D)`  | Directory of the target (`dirname`)                |
| `$(@F)`  | Filename of the target (`basename`)                |
| `$(<D)`  | Directory of the first prerequisite                |
| `$(<F)`  | Filename of the first prerequisite                 |
##### Built-in Functions

| Function                      | Description                                              |
| ----------------------------- | -------------------------------------------------------- |
| `$(addprefix prefix, list)`   | Adds `prefix` to each item in `list`                     |
| `$(addsuffix suffix, list)`   | Adds `suffix` to each item in `list`                     |
| `$(subst from,to,text)`       | Replaces `from` with `to` in `text`                      |
| `$(patsubst %.c,%.o, list)`   | Replace `.c` with `.o` in each item in `list`            |
| `$(wildcard *.go)`            | Lists all `.go` files in current directory               |
| `$(notdir list)`              | Strips directories, returns only filenames               |
| `$(dir list)`                 | Extracts directory path portion from each file in `list` |
| `$(basename list)`            | Strips file extensions from filenames in `list`          |
| `$(suffix list)`              | Extracts file extensions from filenames in `list`        |
| `$(sort list)`                | Sorts `list` and removes duplicates                      |
| `$(filter pattern, list)`     | Keeps words matching `pattern` from `list`               |
| `$(filter-out pattern, list)` | Removes words matching `pattern` from `list`             |