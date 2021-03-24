Checks if any value is false.
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [And], [Nand].<br>
> Similar: [And], [Or], [Not], [Xor].

<br>

```go
boolean.Nand[n](a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```go
import (
	boolean "github.com/golangf/extra-boolean"
)

boolean.Nand(true, false)
// true

boolean.Nand(true, true)
// false

boolean.Nand4(true, true, false, true)
// true

boolean.Nand4(true, true, true, true)
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [And operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/And-operator)
- [NAND gate](https://en.wikipedia.org/wiki/NAND_gate)

[And]: https://github.com/golangf/extra-boolean/wiki/And
[Nand]: https://github.com/golangf/extra-boolean/wiki/Nand
[Or]: https://github.com/golangf/extra-boolean/wiki/Or
[Not]: https://github.com/golangf/extra-boolean/wiki/Not
[Xor]: https://github.com/golangf/extra-boolean/wiki/Xor
