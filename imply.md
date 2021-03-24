Checks if antecedent ⇒ consequent (a ⇒ b).
[:package:](https://www.npmjs.com/package/@extra-boolean/imply)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-boolean)
[:running:](https://npm.runkit.com/@extra-boolean/imply)
[:vhs:](https://asciinema.org/a/337221)
[:moon:](https://www.npmjs.com/package/@extra-boolean/imply.min)
[:scroll:](https://unpkg.com/@extra-boolean/imply/)
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Similar: [imply], [nimply].<br>
> Similar: [imply], [eq].

<br>

```javascript
boolean.imply(a, b);
// a: antecedent
// b: consequent
```

```javascript
const boolean = require("extra-boolean");

boolean.imply(false, false);
// true

boolean.imply(false, true);
// true

boolean.imply(true, true);
// true

boolean.imply(true, false);
// false
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/boolean.htm)
- [Imp operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/imp-operator)
- [IMPLY gate](https://en.wikipedia.org/wiki/IMPLY_gate)
- [Material conditional](https://en.wikipedia.org/wiki/Material_conditional)

[imply]: https://github.com/golangf/extra-boolean/wiki/imply
[nimply]: https://github.com/golangf/extra-boolean/wiki/nimply
[eq]: https://github.com/golangf/extra-boolean/wiki/eq
