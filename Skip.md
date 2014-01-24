Sometimes it's nice to ignore or skip an entire scope or some assertions here and there. This is easy with GoConvey.



### Skipping `Convey` registrations

Changing a `Convey()` to `SkipConvey()` prevents the `func()` passed into that call from running. This also has the consequence of preventing any nested `Convey` registrations from running. The reporter will indicate that the registration was skipped.

```go
SkipConvey("Important stuff", c, func() {			// This func() will not be executed!
    Convey("More important stuff", c, func() {
        so("asdf", ShouldEqual, "asdf")
    })
})
```

Using `SkipConvey()` has nearly the same effect as commenting out the test
entirely. However, this is preferred over commenting out tests to avoid the
usual "declared/imported but not used" errors. Usage of `SkipConvey()` is
intended for temporary code alterations.




### Unimplemented `Convey` registrations

When composing `Convey` registrations, sometimes it's convenient to use `nil` instead of an actual `func()`. Not only does this skip the scope, but it provides an indication in the report that the registration is not complete, and that it's likely your code is missing some test coverage.

```go
Convey("Some stuff", c, func() {

    // This will show up as 'skipped' in the report
    Convey("Should go boink", c, nil)

}
```



### Skipping `So` assertions

We used to support a `SkipSo()` function for skipping individual assertions. As of 
version 2.0 this is no longer supported. Just comment out the line in question
with an optional "TODO" note.


### End of tutorial

Congrats, you made it! Now `go test`!