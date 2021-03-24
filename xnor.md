Checks if even no. of values are true.
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [xor], [xnor].<br>
> Similar: [and], [or], [not], [xor].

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
- [Xor operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/xor-operator)
- [XNOR gate](https://en.wikipedia.org/wiki/XNOR_gate)

[xor]: https://github.com/golangf/extra-boolean/wiki/xor
[xnor]: https://github.com/golangf/extra-boolean/wiki/xnor
[and]: https://github.com/golangf/extra-boolean/wiki/and
[or]: https://github.com/golangf/extra-boolean/wiki/or
[not]: https://github.com/golangf/extra-boolean/wiki/not
