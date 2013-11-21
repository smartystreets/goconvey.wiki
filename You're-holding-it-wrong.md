TODO:

- `:=` instead of `=` to initialize state
- More than one level of `Convey()` in for loop
- Never, never, never call `panic(nil)`, because GoConvey can't recover the error (it thinks the `Convey` passed) see [issue 98](https://github.com/smartystreets/goconvey/issues/98)