## Starting a Monte REPL with docker

We provide a [montelang](https://hub.docker.com/r/montelang/) images, `repl` and `monte-dev`, for use with [docker](https://www.docker.com/).
```
$ docker run -it montelang/repl

▲> 1+1
Result: 2
```

## Monte quick start with Nix

Once you [get nix](https://nixos.org/nix/download.html), you can subscribe to [the typhon-latest channel](http://selina.inze.house:3000/project/typhon/channel/latest) and install `mt`:

```
$ nix-channel --add http://selina.inze.house:3000/project/typhon/channel/latest
$ nix-channel --update
$ nix-env -i mt
$ nix-env -q
mt
```

Then you can start the REPL:

```
$ mt repl
...
▲> 1+1
Result: 2
```

Or run a script:

```
$ mt eval myscript.mt
```

### Keeping up to date

The usual approach would be `nix-env -u typhon`, but since the monte nix builds don't (yet: [#65](https://github.com/monte-language/typhon/issues/65)) have increasing versions, we need to add the `--leq` flag:

```
$ nix-channel --update
$ nix-env -u --leq typhon typhon-vm mt
```

### Why nix?

The [move to libuv](https://github.com/monte-language/typhon/commit/dad1f9712dcd7b8be949ef16ace78b64ea7fa4bb) took the project beyond pure rpython into C/C++ dependencies, and nix provides an elegant way to manage the dependency.


### How to get Nix on Ubuntu

Pick from the [nix downloads](https://nixos.org/nix/download.html) and install, for example, [nix_1.10-1_amd64.deb](http://hydra.nixos.org/build/25489739/download/1/nix_1.10-1_amd64.deb). Then, following the [installation instructions](https://nixos.org/nix/manual/#chap-installation):

```
$ sudo mkdir /nix
$ sudo chown $LOGNAME /nix
$ source /etc/profile.d/nix.sh
```

