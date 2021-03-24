Checks if antecedent ⇏ consequent (a ⇏ b).
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [Imply], [Nimply].<br>
> Similar: [Imply], [Eq].

<br>

```go
boolean.Nimply(a, b)
// a: antecedent
// b: consequent
```

```go
import (
	boolean "github.com/golangf/extra-boolean"
)

boolean.Nimply(true, false)
// true

boolean.Nimply(true, true)
// false

boolean.Nimply(false, true)
// false

boolean.Nimply(false, false)
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Imp operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/imp-operator)
- [NIMPLY gate](https://en.wikipedia.org/wiki/NIMPLY_gate)

[Imply]: https://github.com/golangf/extra-boolean/wiki/Imply
[Nimply]: https://github.com/golangf/extra-boolean/wiki/Nimply
[Eq]: https://github.com/golangf/extra-boolean/wiki/Eq
