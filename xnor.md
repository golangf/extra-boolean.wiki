Checks if even no. of values are true.
[:package:](https://www.npmjs.com/package/@extra-boolean/xnor)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-boolean)
[:running:](https://npm.runkit.com/@extra-boolean/xnor)
[:vhs:](https://asciinema.org/a/337221)
[:moon:](https://www.npmjs.com/package/@extra-boolean/xnor.min)
[:scroll:](https://unpkg.com/@extra-boolean/xnor/)
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [xor], [xnor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```javascript
boolean.xnor([a], [b], [c], [d], [e], [f], [g], [h]);
// a: 1st boolean
// b: 2nd boolean
// c: 3rd boolean
// d: 4th boolean
// e: 5th boolean
// f: 6th boolean
// g: 7th boolean
// h: 8th boolean
```

```javascript
const boolean = require("extra-boolean");

boolean.xnor(true, true);
// true

boolean.xnor(false, true);
// false

boolean.xnor(true, true, false, false);
// true

boolean.xnor(true, true, true, false);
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
