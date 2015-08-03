Welcome to the monte wiki!

## Feedback

If you have issues, please open them. Doc/spec issues on the monte repo, Typhon and stdlib issues on the typhon repo.

[[Getting Started]]

## Getting Started

See *How To Monte* in the [typhon README](https://github.com/monte-language/typhon)

### Adventures with Monte and Typhon

@dckc managed to get started from scratch on July 25, 2015. These are some problems he hit and some solutions for them.

Be sure you can install the dependencies from `requirements.txt`. You should see:

```
Successfully installed Twisted rpython zope.interface pytest py
```

#### PyPy bitness mismatch

On Ubuntu 12.04 with PyPy 2.4.0:
```
python -m rpython -O2 main

AssertionError: Mixed configuration of the word size of the machine:
	the underlying Python was compiled with maxint=2147483647,
	but the C compiler says that 'void *' is 8 bytes
```

Try [the pypy ppa](https://launchpad.net/~pypy/+archive/ubuntu/ppa).

Don't forget to install `pypy-dev` or you'll get:

```
twisted/runner/portmap.c:10:20: fatal error: Python.h: No such file or directory
```

#### typhon import errors look different

If `./mt-typhon -l boot script.ty` loses thus:

```
<testRemoveUnusedBareNouns> PASS
Importing: script.ty
RPython traceback:
  File "implement.c", line 4067, in entryPoint
  File "typhon_importing.c", line 208, in obtainModule
  ...
Fatal RPython error: IOError
Aborted (core dumped)
```

Note that it was importing `script.ty` and it got an IOError. This happens if `script.mt` has not been compiled.

Likewise, don't ask typhon to execute a monte source file directly:

```
$ ./mt-typhon -l mast ../airbrus/airbrus.mt
Importing: ../airbrus/airbrus.mt
<LoadFailed object at 0x832d80>
```
