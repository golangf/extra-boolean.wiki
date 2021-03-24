Checks if all values are true.
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [and], [nand].<br>
> Similar: [and], [or], [not], [xor].

<br>

```go
And[n](a, b, ...)
// a: 1st boolean
// b: 2nd boolean
```

```go
import (
	boolean "github.com/golangf/extra-boolean"
)

boolean.And(true, true)
// true

boolean.And(true, false)
// false

boolean.And4(true, true, true, true)
// true

boolean.And4(true, false, true, true)
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [And operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/and-operator)
- [AND gate](https://en.wikipedia.org/wiki/AND_gate)
- [Logical conjunction](https://en.wikipedia.org/wiki/Logical_conjunction)

[and]: https://github.com/golangf/extra-boolean/wiki/and
[nand]: https://github.com/golangf/extra-boolean/wiki/nand
[or]: https://github.com/golangf/extra-boolean/wiki/or
[not]: https://github.com/golangf/extra-boolean/wiki/not
[xor]: https://github.com/golangf/extra-boolean/wiki/xor
