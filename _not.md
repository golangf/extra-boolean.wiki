Checks if value is false.
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [and], [or], [not], [xor].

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
- [Not operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/not-operator)
- [NOT gate](https://en.wikipedia.org/wiki/Inverter_(logic_gate))
- [Logical negation](https://en.wikipedia.org/wiki/Logical_negation)

[and]: https://github.com/golangf/extra-boolean/wiki/and
[or]: https://github.com/golangf/extra-boolean/wiki/or
[not]: https://github.com/golangf/extra-boolean/wiki/not
[xor]: https://github.com/golangf/extra-boolean/wiki/xor
