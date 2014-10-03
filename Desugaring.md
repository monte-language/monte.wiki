Just a clearing-house of spots to write down ideas for desugaring.

## To-methods

`to m(x, y) { expr }` -> `method m(x, y) { escape __return { expr; null } }`

Note that this requires the inner `expr` to have its return-exprs expanded into calls to `__return`. Ideally, a de Brujin index would be used to rename the ejectors to avoid name aliasing.

## Return value guards

`method m(x, y) :rv { expr }` -> `method m(x, y) { rv.coerce(expr) }`

This transformation eliminates return value guards entirely.