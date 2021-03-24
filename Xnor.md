Checks if even no. of values are true.
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [Xor], [Xnor].<br>
> Similar: [And], [Or], [Not], [Xor].

<br>

```go
boolean.Xnor[n](a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```go
import (
	boolean "github.com/golangf/extra-boolean"
)

boolean.Xnor(true, true)
// true

boolean.Xnor(false, true)
// false

boolean.Xnor4(true, true, false, false)
// true

boolean.Xnor4(true, true, true, false)
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Xor operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/Xor-operator)
- [XNOR gate](https://en.wikipedia.org/wiki/XNOR_gate)

[Xor]: https://github.com/golangf/extra-boolean/wiki/Xor
[Xnor]: https://github.com/golangf/extra-boolean/wiki/Xnor
[And]: https://github.com/golangf/extra-boolean/wiki/And
[Or]: https://github.com/golangf/extra-boolean/wiki/Or
[Not]: https://github.com/golangf/extra-boolean/wiki/Not
