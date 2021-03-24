Checks if any value is false.
[:package:](https://www.npmjs.com/package/@extra-boolean/nand)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-boolean)
[:running:](https://npm.runkit.com/@extra-boolean/nand)
[:vhs:](https://asciinema.org/a/337221)
[:moon:](https://www.npmjs.com/package/@extra-boolean/nand.min)
[:scroll:](https://unpkg.com/@extra-boolean/nand/)
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [and], [nand].<br>
> Similar: [and], [or], [not], [xor].

<br>

```javascript
boolean.nand([a], [b], [c], [d], [e], [f], [g], [h]);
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

boolean.nand(true, false);
// true

boolean.nand(true, true);
// false

boolean.nand(true, true, false, true);
// true

boolean.nand(true, true, true, true);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [And operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/and-operator)
- [NAND gate](https://en.wikipedia.org/wiki/NAND_gate)

[and]: https://github.com/golangf/extra-boolean/wiki/and
[nand]: https://github.com/golangf/extra-boolean/wiki/nand
[or]: https://github.com/golangf/extra-boolean/wiki/or
[not]: https://github.com/golangf/extra-boolean/wiki/not
[xor]: https://github.com/golangf/extra-boolean/wiki/xor
