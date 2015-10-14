The *How To Monte* section of the [typhon README](https://github.com/monte-language/typhon) doesn't seem to keep up with development.

## Monte quick start with Nix

Once you [get nix](https://nixos.org/nix/download.html), you can subscribe to [the typhon-latest channel](http://selina.inze.house:3000/project/typhon/channel/latest) and install the typhon VM and standard library ("mast") for monte:

```
$ nix-channel --add http://selina.inze.house:3000/project/typhon/channel/latest
$ nix-channel --update
$ nix-env -i typhon-vm
$ nix-env -i typhon
$ nix-env -q
typhon
typhon-vm
```

Then you can start the REPL:

```
$ monte
...
Importing: /nix/store/p70gba9ly586ngv7bl2i1k7bkjaq5fbv-typhon/mast/lib/tubes/pumpTube.ty
▲> 1+1
Result: 2
```

### Keeping up to date

The usual approach would be `nix-env -u typhon`, but since the monte nix builds don't (yet) have increasing versions, we need to add the `--leq` flag:

```
$ nix-channel --update
$ nix-env -u --leq typhon typhon-vm
```

### Why nix?

The move to libuv took the project beyond pure rpython into C/C++ dependencies, and nix provides an elegant way to manage the dependency (e.g. dad1f9712dcd7b8be949ef16ace78b64ea7fa4bb of Sep 1).


### How to get Nix on Ubuntu

Pick from the [nix downloads](https://nixos.org/nix/download.html) and install, for example, [nix_1.10-1_amd64.deb](http://hydra.nixos.org/build/25489739/download/1/nix_1.10-1_amd64.deb). Then, following the [installation instructions](https://nixos.org/nix/manual/#chap-installation):

```
$ sudo mkdir /nix
$ sudo chown $LOGNAME /nix
$ source /etc/profile.d/nix.sh
```

## Adventures with Monte and Typhon

@dckc managed to get started from scratch on July 25, 2015. These are some problems he hit and some solutions for them.

Be sure you can install the dependencies from `requirements.txt`. You should see:

```
Successfully installed Twisted rpython zope.interface pytest py
```

### PyPy bitness mismatch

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

### typhon import errors look different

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
