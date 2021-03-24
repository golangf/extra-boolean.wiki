Checks if any value is true.
[:package:](https://www.npmjs.com/package/@extra-boolean/or)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-boolean)
[:running:](https://npm.runkit.com/@extra-boolean/or)
[:vhs:](https://asciinema.org/a/337221)
[:moon:](https://www.npmjs.com/package/@extra-boolean/or.min)
[:scroll:](https://unpkg.com/@extra-boolean/or/)
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [or], [nor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```go
boolean.Or[n](a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```go
import (
	boolean "github.com/golangf/extra-boolean"
)

boolean.Or(true, false)
// true

boolean.Or(false, false)
// false

boolean.Or4(false, true, false, true)
// true

boolean.Or4(false, false, false, false)
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Or operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/or-operator)
- [OR gate](https://en.wikipedia.org/wiki/OR_gate)
- [Logical disjunction](https://en.wikipedia.org/wiki/Logical_disjunction)

[or]: https://github.com/golangf/extra-boolean/wiki/or
[nor]: https://github.com/golangf/extra-boolean/wiki/nor
[and]: https://github.com/golangf/extra-boolean/wiki/and
[not]: https://github.com/golangf/extra-boolean/wiki/not
[xor]: https://github.com/golangf/extra-boolean/wiki/xor
