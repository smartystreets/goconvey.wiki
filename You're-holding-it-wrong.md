When a customer emailed Steve Jobs about bad reception on the iPhone 4, [Jobs replied and basically told him](http://www.engadget.com/2010/06/24/apple-responds-over-iphone-4-reception-issues-youre-holding-th/), you're holding it wrong.

Similarly, here are some of the wrong ways to "hold" GoConvey, some of which are not very obvious.

### &bull; `:=` instead of `=` to initialize state

Remember, top-level Conveys are executed once for each nested Convey. _TODO: Explanation_

### &bull; More than one level of `Convey()` in loop

Something like this:

```go
Convey("Level 1", t, func(c Context, so Assertion) {
    for i := 0; i < 3; i++ {
        Convey("Level 2", c, func() {
            Convey("Level 3", c, func() {
                so(true, ShouldBeTrue)
            })
        })
    }
})
```

won't produce as many assertions as you think. _TODO: Explanation_

### &bull; Calling `panic(nil)`

Never, never, never call `panic(nil)` because GoConvey can't recover the error (it thinks the `Convey` passed) see [issue 98](https://github.com/smartystreets/goconvey/issues/98) and especially [this Stack Overflow question](http://stackoverflow.com/questions/19662527/how-to-detect-panicnil-and-normal-execution-in-deferred-function-go).