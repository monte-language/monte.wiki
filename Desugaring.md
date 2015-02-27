Just a clearing-house of spots to write down ideas for desugaring.

## To-methods

`to m(x, y) { expr }` -> `method m(x, y) { escape __return { expr; null } }`

Note that this requires the inner `expr` to have its return-exprs expanded into calls to `__return`. Ideally, a de Brujin index would be used to rename the ejectors to avoid name aliasing.

# Proposed

None of these following transformations are currently in the language.

## Scope analysis improvements

### Def scoping

`expr; def patt exit ej := value; anotherExpr` -> expr; { def patt exit ej := value; anotherExpr }`

Introduce a scope around all definitions done within sequences. The scope is positioned such that the return value of the sequence is still the same.

This transformation permits an implementation to transform definitions to let-style name bindings; definition expressions are the only pattern-matching syntax that would need such a transformation in order to do so.

## Guard removal

### Ignore guard removal

`def _ :guard exit ej := specimen` -> `guard.coerce(specimen, ej)`

`def _ := specimen` -> `null`

Ignore patterns can be entirely removed. If there are guards, then the guards can be applied.

### ~~Final guard removal~~

`def name :guard exit ej := specimen` -> `def name := guard.coerce(specimen, ej)`

~~This transformation eliminates guards on final slots by inlining the application of the guard to the specimen.~~

**REMOVED**: This does not correctly preserve guards for binding-based auditing.

### Var-slots

`var name :guard exit ej := specimen` -> `def &name := __makeVarSlot(guard, ej, specimen)`

This transformation eliminates variable bindings syntactically, replacing them with a call to a primitive object which cannot be implemented in Monte without variable bindings. It would probably need to be paired with an equivalent transformation on final slots, in order to make names appear uniform in access:

`def name := specimen` -> `def &name := __makeFinalSlot(specimen)`

A possible alternative to rewriting final slots would be to rewrite all accesses to this variable to treat it as a reified slot within its scope:

`name` -> `name.get()`

`name := value` -> `name.put(value)`

This transformation is done within Typhon during SmallCaps code generation.

## ~~Return value guards~~

`method m(x, y) :rv { expr }` -> `method m(x, y) { rv.coerce(expr) }`

~~This transformation eliminates return value guards.~~

**REMOVED**: Destroys information required for auditing.

## ~~Method argument guards~~

`method m(x :g) { expr }` -> `method m(_x) { def x := g.coerce(x); expr }`

~~This transformation eliminates method argument guards.~~

~~Note that a de Brujin renaming of the incoming name is necessary; for aesthetic and debugging purposes, it may be easier to rename `x` inside `expr` instead, and leave the "x" name as-is in the method signature.~~

**REMOVED**: Besides altering auditing, this complicates the semantics of method signatures like `method m(g, x :g)`.

# Experimental

These rules would change the semantics of Monte if adopted.

## Var-slots to def-slots

`var name := value` -> `def name := _var(value)`

`var name :guard := specimen` -> `def name := _var(value, guard)`

All subsequent accesses are rewritten:

`name := newValue` -> `name.put(newValue)`

`name` -> `name.get()`

This causes all variables to be changed to immutable references to instances of `_var`, a primitive which cannot be implemented in pure Monte which is capable of storing a single mutable reference.