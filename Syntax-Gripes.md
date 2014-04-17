Monte's syntax is mostly inherited from E and needs a lot more thought put into it.

* Javadoc-style syntax for docstrings seems ridiculous. We should have something nice instead.
* Compared to Python, a lot of gratuitous parens are required in if/while/etc statements. The intent was to have parens around expressions and lack of parens around patterns. Is this possible to make consistent enough to keep?
* Using : for result-value guards ends up with 'def foo(x :int) :float:' which looks dumb.
* 'def' is overloaded to create functions as well as bind final variables. Should functions be 'fn' instead?
