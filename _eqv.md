Checks if antecedent ⇔ consequent (a ⇔ b).
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [Eq], [Neq].<br>
> Similar: [Imply], [Eq].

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
- [Eqv operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/Eqv-operator)
- [Logical biconditional](https://en.wikipedia.org/wiki/Logical_biconditional)
- [Logical equality](https://en.wikipedia.org/wiki/Logical_equality)

[Imply]: https://github.com/golangf/extra-boolean/wiki/Imply
[Eq]: https://github.com/golangf/extra-boolean/wiki/Eq
[Neq]: https://github.com/golangf/extra-boolean/wiki/Neq
