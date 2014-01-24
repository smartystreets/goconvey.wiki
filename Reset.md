When your Conveys have some set-up involved, you may need to tear down after or between tests. Use `Reset()` to clean up in those cases. A Convey's Reset() runs at the end of each `Convey()` within that same scope.

For example:

```go
Convey("These Conveys will be reset after each execution by the reset function below", c, nil)

Convey("Another Convey in the same scope...", c, nil)

Reset(c, func() {
    db.Close()
})
```