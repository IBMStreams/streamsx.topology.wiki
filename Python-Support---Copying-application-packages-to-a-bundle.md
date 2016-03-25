# Copying application packages

## Example - Importing a module inside a package

Given a user-supplied function to an operation, the Python API finds the function's module by using the `__module__` attribute.  In this example, `a.b.my_module` is the function's module.  The following outlines the steps used to determine what to copy into the Streams application bundle.

Given the following structure:
```
tmp/
  a/
    __init__.py
    b/
      __init__.py
      my_module.py  <== contains user-supplied function "my_func"
```

a) Start a new python3 command-line session in `/home/<user>`

b) Importing `a.b.my_module` fails since `/tmp` is not in `sys.path`
```
>>> import a.b.my_module
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ImportError: No module named 'a'
```
c) Append to `sys.path` and try again
```
>>> import sys
>>> sys.path.append('/tmp')
>>> import a.b.my_module
>>> a.b.my_module
<module 'a.b.my_module' from '/tmp/a/b/my_module.py'>
```
d) Using the module's `__name__` attribute, we know that the module belongs to a package because it contains a period.
```
>>> a.b.my_module.__name__
'a.b.my_module'
```
e) We need to determine the top-level directory of the package.  We look at the `__name__` string before the first period, which is `a`.  This is the name of the package whose directory we need to copy.
```
>>> a.b.my_module.__name__.split('.')[0]
'a'
```
f) We need the path of the package so we can copy it to `<applicationDirectory>/opt/python/packages` in the bundle.  We extract the information from the module's `__path__` attribute.
```
>>> sys.modules['a'].__path__
['/tmp/a']
```
g) Result: Copy entire directory of `/tmp/a` to `<applicationDirectory>/opt/python/packages`

