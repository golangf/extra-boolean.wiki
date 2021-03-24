Converts string to boolean.
[:package:](https://www.npmjs.com/package/@extra-boolean/parse)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-boolean)
[:running:](https://npm.runkit.com/@extra-boolean/parse)
[:vhs:](https://asciinema.org/a/337221)
[:moon:](https://www.npmjs.com/package/@extra-boolean/parse.min)
[:scroll:](https://unpkg.com/@extra-boolean/parse/)
[:newspaper:](https://pkg.go.dev/github.com/golangf/extra-boolean#section-documentation)
[:blue_book:](https://github.com/golangf/extra-boolean/wiki/)

<br>

```javascript
boolean.parse(s);
// s: a string
```

```javascript
const boolean = require("extra-boolean");

boolean.parse("1");
boolean.parse("truthy");
boolean.parse("not off");
// true

boolean.parse("not true");
boolean.parse("inactive");
boolean.parse("disabled");
// false
```

<br>
<br>


## References

- [boolean: @thenativeweb](https://www.npmjs.com/package/boolean)
- [normalize-bool: @watson](https://www.npmjs.com/package/normalize-bool)
