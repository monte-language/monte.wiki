This page is where to put ideas for Monte (the language, the kernel, the runtime, the ecosystem) which are not even yet started, so that we don't forget them.

# Language

## Specification

The specification doesn't yet exist. Monte's runtime semantics, desugaring, etc. are all specified by implementation. Not a great way to go about things.

# Runtime

## Primitive objects

### Elusive Eight

The Elusive Eight statistics primitives should be methods of doubles. This'll require effort since they're absent from libc/RPython/other languages of choice.

### Unittest

The ``unittest`` object in Typhon's universal scope is really awesome. Can we standardize it?

We should see if it's possible to create QuickCheck-style interactions with guards when testing.

# Tooling
## Syntax checker
## Type/guard checker
## Package/module manager