Checks if odd no. of values are true.
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [Xor], [Xnor].<br>
> Similar: [And], [Or], [Not], [Xor].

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
- [Xor operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/Xor-operator)
- [XOR gate](https://en.wikipedia.org/wiki/XOR_gate)
- [Exclusive or](https://en.wikipedia.org/wiki/Exclusive_or)
- [Is there no XOR operator for booleans in golang?](https://stackoverflow.com/q/23025694/1413259)

[Xor]: https://github.com/golangf/extra-boolean/wiki/Xor
[Xnor]: https://github.com/golangf/extra-boolean/wiki/Xnor
[And]: https://github.com/golangf/extra-boolean/wiki/And
[Or]: https://github.com/golangf/extra-boolean/wiki/Or
[Not]: https://github.com/golangf/extra-boolean/wiki/Not
