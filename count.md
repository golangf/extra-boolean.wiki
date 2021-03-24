Counts no. of true values.
[:package:](https://www.npmjs.com/package/@extra-boolean/count)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-boolean)
[:running:](https://npm.runkit.com/@extra-boolean/count)
[:vhs:](https://asciinema.org/a/337221)
[:moon:](https://www.npmjs.com/package/@extra-boolean/count.min)
[:scroll:](https://unpkg.com/@extra-boolean/count/)
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

> Can be used to implement one-hot / one-cold detector.

<br>

```javascript
boolean.count([a], [b], [c], [d], [e], [f], [g], [h]);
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

boolean.count(true, true);
// 2

boolean.count(true, false);
// 1

boolean.count(true, true, true, false);
// 3           ^     ^     ^

boolean.count(false, true, false, false);
// 1                  ^
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-bits: @DenQ](https://www.npmjs.com/package/count-bits)
- [popcnt32: @emilbayes](https://www.npmjs.com/package/popcnt32)
