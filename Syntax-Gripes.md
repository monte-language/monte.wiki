Monte's syntax is mostly inherited from E and needs a lot more thought put into it.

* Javadoc-style syntax for docstrings seems ridiculous. We should have something nice instead.
* Compared to Python, a lot of gratuitous parens are required in if/while/etc statements. The intent was to have parens around expressions and lack of parens around patterns. Is this possible to make consistent enough to keep?
* Using : for result-value guards ends up with 'def foo(x :int) :float:' which looks dumb.
* 'def' is overloaded to create functions as well as bind final variables. Should functions be 'fn' instead?

## Mythmon

I have a file on in my notes directory called "language.txt". This is me projecting some of my desires for that fictional language into Monte.

### Function declaration
Like Dash pointed out above, having `def x := ...` and `def foo():` is a little confusing. My suggestion would be to do something like

    def fooFrobber := fn (foo):
        return foo.frob()

In other words, the only definition of functions is anonymous declaration (just like how strings or integers have anonymous literals), and then we can find those to names like `fooFrobber`. This also has the advantage of removing the confusing no-op name in constructions like this (whether these constructions are good is a different bikeshed)

    test.ejects(def _(ej, fail) {
        somethingThatShouldEject(ej)
        fail("It didn't eject.")
    })

### Object constructions 
Code like below feels awkward to me

    def makePokerHand(twosWild :bool):
        def wildCard := if (twosWild) {2} else {null}
        var cards :[:Card] := []

        return object self:
            to score() :int:
                ...

            to addCard(card :Card):
                cards with= card

            to addCards(someCards :[:Card]):
                for card in someCards:
                    self.addCard(card)


I think writing the above as something more like this would make me happier. (using the fn suggestion from above too)

    def PokerHand := constructor (self, twoswild :bool):
        def wildCards := if (twosWild) {2} else {null}
        var cards :[:Card] := []

        to score() :int:
            ...

        to addCard(card :Card):
            cards with= card

        to addCards(cards :[:Card]):
            for card in cards:
                self.addCard(card)

I think that these two should be semantically identical, but that the second has a few differences:

* It has fewer indentations, which I think is good.
* It's fewer lines and less typing, while providing the same information.
* It adds a new keywords "constructor", which is kind of like fn, but it binds a "self" object, kind of like Python class methods. This would simply be the name of the object that is constructed, and would be in scope inside the object's methods, just like in `return object self:`.
* A constructor can have both `var`/`def` lines as well as `to` lines.
* `defs` and `vars` are still private, sill isolated like in the `makePokerHand` example, because the two exapmles are semantically identical.

### Better anonymous blocks

We can already do something like

    assert.ejects(def _(ej, fail) {
        frobinate(ej)
        fail("it didn't eject.")
    })

This makes some oddly named function for the sole purpose of passing it to a function. It would be better I think to have better syntax for this use case. How about something inpsired by Ruby and Rust?

    assert.ejects({ |ej, fail|
        frobinate(ej)
        fail("it didn't eject.")
    })

Or, one that I like even better: Lets define a syntax solely for passing a code block as the final argument of a function call

    assert.ejects() |ej, fail|:
        frobinate(ej)
        fail("it didn't eject.")

This lets me do one of my favorite things: defining the syntax in itself. Here I will add a construct that Monte is clearly lacking [^1]: unless. As you can see here, the `|...|` thing is optional if empty.

    def unless := fn (cond, block):
        if (!cond):
            block()

    unless (itsSunny):
        bringARainJacket()

[^1]: I don't think Monte needs an unless construct. Ruby only had so many good ideas.