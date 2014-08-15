We need to figure out what kinds of data structures should back our collections.

Requirements:
* Persistence. In this day and age, our immutable structures should be persistent.
* Deterministic. Extensionally, if we have two collections `c1` and `c2`, and `c1 == c2`, then for all verbs `v` and arguments `*args`, `c1.v(*args) == c2.v(*args)`, and so forth for further messages sent to the results of those sends, ad infinitum. This means that things like iteration order should be predictable.

First we need to determine Const structures. All Flex structures can be modeled as mutable wrappers around persistent Const structures, and all Const structures are persistent with `ConstList.with/1`, `ConstList.with/2`, `ConstSet.with/1`, `ConstSet.without/1`, `ConstMap.with/2`, etc.

# ConstList

ConstList would seem to be the easiest of these to plan for, but even here, there are several possibilities:

operation | array | list | deque
----------|-------|------|-------
last/0    | O(1)  | O(n) | O(1)
with/1    | O(n)  | O(n) | O(1)
with/2    | O(n)  | O(n) | O(n)