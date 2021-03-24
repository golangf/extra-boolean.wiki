Checks if antecedent ⇒ consequent (a ⇒ b).
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [Imply], [Nimply].<br>
> Similar: [Imply], [Eq].

<br>

```go
boolean.Imply(a, b)
// a: antecedent
// b: consequent
```

```go
import (
	boolean "github.com/golangf/extra-boolean"
)

boolean.Imply(false, false)
// true

boolean.Imply(false, true)
// true

boolean.Imply(true, true)
// true

boolean.Imply(true, false)
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Imp operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/imp-operator)
- [IMPLY gate](https://en.wikipedia.org/wiki/IMPLY_gate)
- [Material conditional](https://en.wikipedia.org/wiki/Material_conditional)

[Imply]: https://github.com/golangf/extra-boolean/wiki/Imply
[Nimply]: https://github.com/golangf/extra-boolean/wiki/Nimply
[Eq]: https://github.com/golangf/extra-boolean/wiki/Eq
