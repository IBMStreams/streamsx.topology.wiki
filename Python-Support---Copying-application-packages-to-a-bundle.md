# Copying application packages

Given the following structure:
```
tmp/
  a/
    __init__.py
    b/
      __init__.py
```

## Example 1 - Importing module `a`

a) Start a new python3 command-line session in `/home/<user>`

b) Importing `a` fails since `/tmp` is not in `sys.path`
```
>>> import a
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ImportError: No module named 'a
```
c) Append to `sys.path` and try again
```
>>> import sys
>>> sys.path.append('/tmp')
>>> import a
>>> a
<module 'a' from '/tmp/a/__init__.py'>
```
d) The Python API needs a way to find all imported application modules at the time of submit(), so application modules and packages can be copied into the Streams application bundle.  A possible way to do that is to extract information from `sys.modules`.  The attribute is a dictionary of (module_name, module_object) that have been loaded.
```
>>> sys.modules
{'genericpath': <module 'genericpath' from '/usr/local/lib/python3.5/genericpath.py'>, 'encodings.utf_8': <module 'encodings.utf_8' from '/usr/local/lib/python3.5/encodings/utf_8.py'>, 'atexit': <module 'atexit' (built-in)>, 'abc': <module 'abc' from '/usr/local/lib/python3.5/abc.py'>, '_collections_abc': <module '_collections_abc' from '/usr/local/lib/python3.5/_collections_abc.py'>, 'sys': <module 'sys' (built-in)>, '_weakrefset': <module '_weakrefset' from '/usr/local/lib/python3.5/_weakrefset.py'>, '_warnings': <module '_warnings' (built-in)>, 'sysconfig': <module 'sysconfig' from '/usr/local/lib/python3.5/sysconfig.py'>, '_weakref': <module '_weakref' (built-in)>, '_sysconfigdata': <module '_sysconfigdata' from '/usr/local/lib/python3.5/_sysconfigdata.py'>, 'codecs': <module 'codecs' from '/usr/local/lib/python3.5/codecs.py'>, 'zipimport': <module 'zipimport' (built-in)>, 'encodings': <module 'encodings' from '/usr/local/lib/python3.5/encodings/__init__.py'>, 'encodings.aliases': <module 'encodings.aliases' from '/usr/local/lib/python3.5/encodings/aliases.py'>, 'os': <module 'os' from '/usr/local/lib/python3.5/os.py'>, '_stat': <module '_stat' (built-in)>, '_sitebuiltins': <module '_sitebuiltins' from '/usr/local/lib/python3.5/_sitebuiltins.py'>, '__main__': <module '__main__' (built-in)>, '_codecs': <module '_codecs' (built-in)>, 'io': <module 'io' from '/usr/local/lib/python3.5/io.py'>, 'builtins': <module 'builtins' (built-in)>, 'posix': <module 'posix' (built-in)>, 'os.path': <module 'posixpath' from '/usr/local/lib/python3.5/posixpath.py'>, 'marshal': <module 'marshal' (built-in)>, 'site': <module 'site' from '/usr/local/lib/python3.5/site.py'>, '_frozen_importlib_external': <module '_frozen_importlib_external' (frozen)>, 'stat': <module 'stat' from '/usr/local/lib/python3.5/stat.py'>, 'posixpath': <module 'posixpath' from '/usr/local/lib/python3.5/posixpath.py'>, '_signal': <module '_signal' (built-in)>, 'encodings.latin_1': <module 'encodings.latin_1' from '/usr/local/lib/python3.5/encodings/latin_1.py'>, '_thread': <module '_thread' (built-in)>, 'a': <module 'a' from '/tmp/a/__init__.py'>, '_frozen_importlib': <module '_frozen_importlib' (frozen)>, '_imp': <module '_imp' (built-in)>, '_io': <module 'io' (built-in)>, 'errno': <module 'errno' (built-in)>}
```
e) We are only interested in application modules.  Somehow we need to filter out system modules.  Assuming we can do that, this leaves us with:
```
'a': <module 'a' from '/tmp/a/__init__.py'>
```
f) We need to determine if module `a` is an individual Python module or a package.  Searching the web, there is a not-so-straightforward algorithm for doing that.  In the basic case, we check module's `__package__` attribute.  It is not `None` or empty string, so we know `a` is a package.
```
>>> a.__package__
'a'
```
g) We need the path of the package so we can copy it to `<applicationDirectory>/opt/python/packages` in the bundle.  In the basic case, we extract information from the module's `__path__` attribute.
```
>>> a.__path__
['/tmp/a']
```
h) Result: Copy entire directory of `/tmp/a` to `<applicationDirectory>/opt/python/packages`

## Example 2 - Importing module `a.b`

a) Start a new python3 command-line session in `/home/<user>`.  Append `/tmp` to `sys.path`.  Import `a.b`
```
>>> import sys
>>> sys.path.append('/tmp')
>>> import a.b
```
b) Extract relevant application module information from `sys.modules`.  This time there are two modules loaded, `a`, and `a.b`.
```
'a.b': <module 'a.b' from '/tmp/a/b/__init__.py'>
'a': <module 'a' from '/tmp/a/__init__.py'>
```
c) Modules `a.b` and `a` are both packages:
```
>>> a.b.__package__
'a.b'
>>> a.__package__
'a'
```
d) Examine the paths for the packages:
```
>>> a.b.__path__
['/tmp/a/b']
>>> a.__path__
['/tmp/a']
```
e) Although it doesn't affect functionality, we don't need to copy both `/tmp/a` and `/tmp/a/b` to `<applicationDirectory>/opt/python/packages`.  Copying `/tmp/a` is sufficient.  Maybe we can look at each path and determine that the parent package `a` is sufficient.

f) Result: Copy entire directory of `/tmp/a` to `<applicationDirectory>/opt/python/packages`

## Example 3 - Importing module `b`
**[Dan: This seems to be an unrealistic case, the package structure is rooted at /tmp, thus I would expect most of the packages to make that assumption. Are there any examples of people doing this?]**

a) Start a new python3 command-line session in `/home/<user>`.  Append `/tmp/a` to `sys.path`.  Import `b`
```
>>> import sys
>>> sys.path.append('/tmp/a')
>>> import b
```
b) Extract relevant application modules from `sys.modules`:
```
'b': <module 'b' from '/tmp/a/b/__init__.py'>
```
c) Module `b` is a package:
```
>>> b.__package__
'b'
```
d) Examine the path of package `b`
```
>>> b.__path__
['/tmp/a/b']
```
e) Result: Copy entire directory of `/tmp/a/b` to `<applicationDirectory>/opt/python/packages`

## Example 4 - Importing modules `a` and `b`

**[Dan: This seems to be an unrealistic case, the package structure is rooted at /tmp, thus I would expect most of the packages to make that assumption. Are there any examples of people doing this?]**

a) Start a new python3 command-line session in `/home/<user>`.  Append both `/tmp` and `/tmp/a` to `sys.path`.  Import `a` and `b`.
```
>>> import sys
>>> sys.path.extend(['/tmp','/tmp/a'])
>>> import a, b
```
b) Extract relevant application module information from `sys.modules`:
```
'a': <module 'a' from '/tmp/a/__init__.py'>
'b': <module 'b' from '/tmp/a/b/__init__.py'>
```
c) Modules `a` and `b` are both packages:
```
>>> a.__package__
'a'
>>> b.__package__
'b'
```
d) Examine paths:
```
>>> a.__path__
['/tmp/a']
>>> b.__path__
['/tmp/a/b']
```
e) We could copy both `/tmp/a` and `/tmp/a/b` to `<applicationDirectory>/opt/python/packages`.  If we can find a way, an alternative is to copy just `/tmp/a`, and add both `<applicationDirectory>/opt/python/packages` and `<applicationDirectory>/opt/python/packages/a` to `sys.path`.