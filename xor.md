Checks if odd no. of values are true.
[:package:](https://www.npmjs.com/package/@extra-boolean/xor)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-boolean)
[:running:](https://npm.runkit.com/@extra-boolean/xor)
[:vhs:](https://asciinema.org/a/337221)
[:moon:](https://www.npmjs.com/package/@extra-boolean/xor.min)
[:scroll:](https://unpkg.com/@extra-boolean/xor/)
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [xor], [xnor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```go
boolean.Xor(a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```go
import (
	boolean "github.com/golangf/extra-boolean"
)

boolean.Xor(true, false)
// true

boolean.Xor(true, true)
// false

boolean.Xor4(true, true, true, false)
// true

boolean.Xor4(true, true, true, true)
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Xor operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/xor-operator)
- [XOR gate](https://en.wikipedia.org/wiki/XOR_gate)
- [Exclusive or](https://en.wikipedia.org/wiki/Exclusive_or)

[xor]: https://github.com/golangf/extra-boolean/wiki/xor
[xnor]: https://github.com/golangf/extra-boolean/wiki/xnor
[and]: https://github.com/golangf/extra-boolean/wiki/and
[or]: https://github.com/golangf/extra-boolean/wiki/or
[not]: https://github.com/golangf/extra-boolean/wiki/not
