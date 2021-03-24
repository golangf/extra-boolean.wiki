Checks if all values are false.
[:package:](https://www.npmjs.com/package/@extra-boolean/nor)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-boolean)
[:running:](https://npm.runkit.com/@extra-boolean/nor)
[:vhs:](https://asciinema.org/a/337221)
[:moon:](https://www.npmjs.com/package/@extra-boolean/nor.min)
[:scroll:](https://unpkg.com/@extra-boolean/nor/)
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [or], [nor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```javascript
boolean.nor([a], [b], [c], [d], [e], [f], [g], [h]);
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

boolean.nor(false, false);
// true

boolean.nor(true, false);
// false

boolean.nor(false, false, false, false);
// true

boolean.nor(false, false, true, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Or operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/or-operator)
- [NOR gate](https://en.wikipedia.org/wiki/NOR_gate)

[or]: https://github.com/golangf/extra-boolean/wiki/or
[nor]: https://github.com/golangf/extra-boolean/wiki/nor
[and]: https://github.com/golangf/extra-boolean/wiki/and
[not]: https://github.com/golangf/extra-boolean/wiki/not
[xor]: https://github.com/golangf/extra-boolean/wiki/xor
