Checks if ith value is true.
[:package:](https://www.npmjs.com/package/@extra-boolean/select)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-boolean)
[:running:](https://npm.runkit.com/@extra-boolean/select)
[:vhs:](https://asciinema.org/a/337221)
[:moon:](https://www.npmjs.com/package/@extra-boolean/select.min)
[:scroll:](https://unpkg.com/@extra-boolean/select/)
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

<br>

```go
boolean.Select[n](i, a, b, ...)
// i: index
// a: 1st boolean
// b: 2nd boolean
```

```go
import (
	boolean "github.com/golangf/extra-boolean"
)

boolean.Select(0, true, false)
// true            ^

boolean.Select(1, true, false)
// false                  ^

boolean.Select4(1, true, true, false, false)
// true                   ^

boolean.Select4(2, true, true, false, false)
// false                         ^
```

<br>
<br>


## References

- [mux: @thi.ng/dlogic](https://docs.thi.ng/umbrella/dlogic/modules.html#mux)
- [Multiplexer](https://en.wikipedia.org/wiki/Multiplexer)
