GoConvey comes with a lot of standard assertions you can use with the `so` parameter
that is passed into the top-level Convey.

### General Equality

	so(thing1, ShouldEqual, thing2)
	so(thing1, ShouldNotEqual, thing2)
	so(thing1, ShouldResemble, thing2)		// a deep equals for arrays and structs
	so(thing1, ShouldNotResemble, thing2)
	so(thing1, ShouldPointTo, thing2)
	so(thing1, ShouldNotPointTo, thing2)
	so(thing1, ShouldBeNil)
	so(thing1, ShouldNotBeNil)
	so(thing1, ShouldBeTrue)
	so(thing1, ShouldBeFalse)
	so(thing1, ShouldBeZeroValue)

### Numeric Quantity comparison

	so(1, ShouldBeGreaterThan, 0)
	so(1, ShouldBeGreaterThanOrEqualTo, 0)
	so(1, ShouldBeLessThan, 2)
	so(1, ShouldBeLessThanOrEqualTo, 2)
	so(1.1, ShouldBeBetween, .8, 1.2)
	so(1.1, ShouldNotBeBetween, 2, 3)
	so(1.1, ShouldBeBetweenOrEqual, .9, 1.1)
	so(1.1, ShouldNotBeBetweenOrEqual, 1000, 2000)
	so(1.0, ShouldAlmostEqual, 0.99999999, .0001)   // tolerance is optional; default 0.0000000001
	so(1.0, ShouldNotAlmostEqual, 0.9, .0001)

### Collections

	so([]int{2, 4, 6}, ShouldContain, 4)
	so([]int{2, 4, 6}, ShouldNotContain, 5)
	so(4, ShouldBeIn, ...[]int{2, 4, 6})
	so(4, ShouldNotBeIn, ...[]int{1, 3, 5})

### Strings

	so("asdf", ShouldStartWith, "as")
	so("asdf", ShouldNotStartWith, "df")
	so("asdf", ShouldEndWith, "df")
	so("asdf", ShouldNotEndWith, "df")
	so("asdf", ShouldContainSubstring, "sd")		// optional 'expected occurences' arguments?
	so("asdf", ShouldNotContainSubstring, "er")
	so("adsf", ShouldBeBlank)
	so("asdf", ShouldNotBeBlank)

### panic

	so(func(), ShouldPanic)
	so(func(), ShouldNotPanic)
	so(func(), ShouldPanicWith, "")		// or errors.New("something")
	so(func(), ShouldNotPanicWith, "")	// or errors.New("something")

### Type checking

	so(1, ShouldHaveSameTypeAs, 0)
	so(1, ShouldNotHaveSameTypeAs, "asdf")

### time.Time (and time.Duration)

	so(time.Now(), ShouldHappenBefore, time.Now())
	so(time.Now(), ShouldHappenOnOrBefore, time.Now())
	so(time.Now(), ShouldHappenAfter, time.Now())
	so(time.Now(), ShouldHappenOnOrAfter, time.Now())
	so(time.Now(), ShouldHappenBetween, time.Now(), time.Now())
	so(time.Now(), ShouldHappenOnOrBetween, time.Now(), time.Now())
	so(time.Now(), ShouldNotHappenOnOrBetween, time.Now(), time.Now())
	so(time.New(), ShouldHappenWithin, duration, time.Now())
	so(time.New(), ShouldNotHappenWithin, duration, time.Now())

Thanks to [github.com/jacobsa](https://github.com/jacobsa) for his excellent 
[oglematchers](https://github.com/jacobsa/oglematchers) library, which
is what many of these methods make use of to do their jobs.


### [[Next|Custom-Assertions]]

Next up, learn about [[building your own assertions|Custom-Assertions]].