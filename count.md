Counts no. of true values.
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-boolean)
[:running:](https://npm.runkit.com/@extra-boolean/count)
[:vhs:](https://asciinema.org/a/337221)
[:moon:](https://www.npmjs.com/package/@extra-boolean/count.min)
[:scroll:](https://unpkg.com/@extra-boolean/count/)
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Can be used to implement one-hot / one-cold detector.

<br>

```go
Count[n](a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```go
import (
	boolean "github.com/golangf/extra-boolean"
)

boolean.Count(true, true)
// 2

boolean.Count(true, false)
// 1

boolean.Count4(true, true, true, false)
// 3            ^     ^     ^

boolean.Count4(false, true, false, false)
// 1                   ^
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-bits: @DenQ](https://www.npmjs.com/package/count-bits)
- [popcnt32: @emilbayes](https://www.npmjs.com/package/popcnt32)
