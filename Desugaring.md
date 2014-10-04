Just a clearing-house of spots to write down ideas for desugaring.

## To-methods

`to m(x, y) { expr }` -> `method m(x, y) { escape __return { expr; null } }`

Note that this requires the inner `expr` to have its return-exprs expanded into calls to `__return`. Ideally, a de Brujin index would be used to rename the ejectors to avoid name aliasing.

# Proposed

None of these following transformations are currently in the language.

## Final guard application

`def name :guard := specimen` -> `def name := guard.coerce(specimen, null)`

`def name :guard exit ej := specimen` -> `def name := guard.coerce(specimen, ej)`

This transformation eliminates guards on final slots by inlining the application of the guard to the specimen.

## Var-slots

`var name :guard exit ej := specimen` -> `def &name := __makeVarSlot(guard, ej, specimen)`

This transformation eliminates variable bindings syntactically, replacing them with a call to a primitive object which cannot be implemented in Monte without variable bindings. It would probably need to be paired with an equivalent transformation on final slots, in order to make names appear uniform in access:

`def name := specimen` -> `def &name := __makeFinalSlot(specimen)`

A possible alternative to rewriting final slots would be to rewrite all accesses to this variable to treat it as a reified slot within its scope:

`name` -> `name.get()`

`name := value` -> `name.put(value)`

## Return value guards

`method m(x, y) :rv { expr }` -> `method m(x, y) { rv.coerce(expr) }`

This transformation eliminates return value guards entirely.