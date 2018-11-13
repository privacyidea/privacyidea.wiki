# Python 3 migration

## prerequisites
What should be done in advance

The automatic conversion scripts do work but they seem to add some redundant code. A manual postprocessing is necessary.

### necessary changes
* relative imports (`from . import base`)
* literal values (`os.chmod(file, 0o0600)` instead of `os.chmod(file, 0600)`)
* according to the [portingguide](https://portingguide.readthedocs.io/en/latest/dicts.html#changed-key-order), the order of dictionary items can not be guaranteed. Thus we need to fix the usage for signatures etc.

### unicode vs. byte-strings
difficult...

### thoughts
* i don't think we need `from __future__ import absolute_import` in every file (or not at all). There is some debate about it on [stackoverflow](https://stackoverflow.com/questions/33743880/what-does-from-future-import-absolute-import-actually-do).
* according to [python-future.org](https://python-future.org) some idioms are inefficient or require extra memory on Python 2 (especially working with dictionaries). Maybe we should test the impact somehow.

### packages for python3
* [`ConfigParser`](https://python-future.org/compatible_idioms.html#configparser): renamed/packaged as `configparser` (`from configparser import ConfigParser`)
* [`smpplib`](https://pypi.org/project/smpplib/): does not work with python3 (and wasn't updated since 2010)
  * possible alternatives:
    * [`python-smpp`](https://pypi.org/project/python-smpp/)
    * [`smpplib2`](https://pypi.org/project/smpplib2/) (seems to be the easiest choice)
    * [`python3-smpplib`](https://pypi.org/project/python3-smpplib/)
    * [`github: python-smpplib`](https://github.com/podshumok/python-smpplib) (still under development, unfortunately not in `pypi`)

## roadmap
1. update test code for python 3 but keep it working with python 2
   * remove all print statements (we avoid the `from __future__ import print_function` and it should not be in the tests anyway.
2. update all relative imports
3. update all imports (`urlencode`, `quote`)
4. fix dictionary access (list, iterator)
5. update unicode conversion (`unicode()` -> `six.text_type()`)
6. fix all usages of `str()` and string literals without explicit type (`b'Hallo'`, `u'Hallo'`)
7. update dictionary access/iteration (`for k, v in six.iteritems(ui)`, `if key in ui`)


## links
* https://portingguide.readthedocs.io
* https://python-future.org/compatible_idioms.html
