We need to figure out what kinds of data structures should back our collections.

First we need to determine Const structures. All Flex structures can be modeled as mutable wrappers around persistent Const structures, and all Const structures are persistent with ``ConstList.with/1``, ``ConstList.with/2``, ``ConstSet.with/1``, ``ConstSet.without/1``, ``ConstMap.with/2``, etc.