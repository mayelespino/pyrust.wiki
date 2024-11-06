# pyrust

Pyrust will be comprised of __mylutils__  and some diagnostics programs, variations of __diagnostics.py__.

## MYUTILS.PY

__mylutils__ is a python package, written in Rust, that reads the same system files that utilities like PS, TOP and others read. Many of them are in the __/proc__ folder.

## DIAGNOSTICS.PY

This will be a python program that uses __the mylutils package__.  The __diagnostics.py__ will call the functions in __mylutils__ to perform some basic diagnostics. This can evolved into a few versions:

- a salt module version.
- a version that can be run on the command line.
- a version to run inside a container or a VM.

Each version will differ on what functions of __mylutils__ they call and how they use them to perform their diagnostics.

__diagnostics.py__ will also read from __prometheus__ node exporters. 

