Checks if antecedent ⇔ consequent (a ⇔ b).
[:package:](https://www.npmjs.com/package/@extra-boolean/eqv)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-boolean)
[:running:](https://npm.runkit.com/@extra-boolean/eqv)
[:vhs:](https://asciinema.org/a/337221)
[:moon:](https://www.npmjs.com/package/@extra-boolean/eqv.min)
[:scroll:](https://unpkg.com/@extra-boolean/eqv/)
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [eq], [neq].<br>
> Similar: [imply], [eq].

<br>

```go
boolean.Eqv(a, b)
// a: antecedent
// b: consequent
```

```go
import (
	boolean "github.com/golangf/extra-boolean"
)

boolean.Eqv(false, false)
// true

boolean.Eqv(true, true)
// true

boolean.Eqv(false, true)
// false

boolean.Eqv(true, false)
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Eqv operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/eqv-operator)
- [Logical biconditional](https://en.wikipedia.org/wiki/Logical_biconditional)
- [Logical equality](https://en.wikipedia.org/wiki/Logical_equality)

[imply]: https://github.com/golangf/extra-boolean/wiki/imply
[eq]: https://github.com/golangf/extra-boolean/wiki/eq
[neq]: https://github.com/golangf/extra-boolean/wiki/neq
