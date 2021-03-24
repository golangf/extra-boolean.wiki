Checks if value is false.
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [And], [Or], [Not], [Xor].

<br>

```go
boolean.Not(a)
// a: a boolean
```

```go
import (
	boolean "github.com/golangf/extra-boolean"
)

boolean.Not(false)
// true

boolean.Not(true)
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Not operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/Not-operator)
- [NOT gate](https://en.wikipedia.org/wiki/Inverter_(logic_gate))
- [Logical negation](https://en.wikipedia.org/wiki/Logical_negation)

[And]: https://github.com/golangf/extra-boolean/wiki/And
[Or]: https://github.com/golangf/extra-boolean/wiki/Or
[Not]: https://github.com/golangf/extra-boolean/wiki/Not
[Xor]: https://github.com/golangf/extra-boolean/wiki/Xor
