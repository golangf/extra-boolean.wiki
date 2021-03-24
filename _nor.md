Checks if all values are false.
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [Or], [Nor].<br>
> Similar: [And], [Or], [Not], [Xor].

<br>

```go
boolean.Nor[n](a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```go
import (
	boolean "github.com/golangf/extra-boolean"
)

boolean.Nor(false, false)
// true

boolean.Nor(true, false)
// false

boolean.Nor4(false, false, false, false)
// true

boolean.Nor4(false, false, true, false)
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Or operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/Or-operator)
- [NOR gate](https://en.wikipedia.org/wiki/NOR_gate)

[Or]: https://github.com/golangf/extra-boolean/wiki/Or
[Nor]: https://github.com/golangf/extra-boolean/wiki/Nor
[And]: https://github.com/golangf/extra-boolean/wiki/And
[Not]: https://github.com/golangf/extra-boolean/wiki/Not
[Xor]: https://github.com/golangf/extra-boolean/wiki/Xor
