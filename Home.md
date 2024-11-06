# PYRUST

Pyrust will be comprised of __mylutils__  and some diagnostics programs, variations of __diagnostics.py__.

## MYUTILS PACKAGE (PKG)

__mylutils__ is a python package, written in Rust, that reads the same system files that utilities like PS, TOP and others read. Many of them are in the __/proc__ folder.

## DIAGNOSTICS.PY

This will be a python program that uses __the mylutils package__.  The __diagnostics.py__ will call the functions in __mylutils__ to perform some basic diagnostics. This can evolved into a few versions:

- a salt module version.
- a version that can be run on the command line.
- a version to run inside a container or a VM.

Each version will differ on what functions of __mylutils__ they call and how they use them to perform their diagnostics.

__diagnostics.py__ will also read from __prometheus__ node exporters. 

# Would you like to get involved?

Please consider contributing to this open source project, consider the following documents:

- [Contributing](https://github.com/mayelespino/pyrust/blob/main/CONTRIBUTING.md)
- [Contributor Covenant Code of Conduct](https://github.com/mayelespino/pyrust/blob/main/CODE_OF_CONDUCT.md)
- [GNU General Public License v3.0](https://github.com/mayelespino/pyrust/blob/main/LICENSE)

if you have any questions please contact:

- <mayel.espino@gmail.com>

