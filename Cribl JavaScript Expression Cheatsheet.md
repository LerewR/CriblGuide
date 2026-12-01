# JavaScript Expression Cheatsheet for Cribl Stream

Cribl Stream evaluates standard JavaScript in routes, filters and Eval; the first sections cover the language, and the last one covers Cribl-specific syntax and `C.*` helpers.

## Operators

Higher rows bind tighter; use parentheses whenever precedence isn't obvious.

| Group | Operators | Example → result |
| --- | --- | --- |
| Member / call | `a.b` `a[b]` `f()` `new X()` | `[1,2].length` → `2` |
| Unary | `!` `-` `+` `typeof` `void` `delete` | `typeof null` → `"object"` |
| Exponent (right-assoc) | `**` | `2 ** 3 ** 2` → `512` |
| Multiplicative | `*` `/` `%` | `7 % 3` → `1` |
| Additive | `+` `-` | `"a" + 1` → `"a1"` |
| Shift / bitwise | `<<` `>>` `>>>` `&` `^` `\|` | `5 & 3` → `1` |
| Relational | `<` `<=` `>` `>=` `in` `instanceof` | `"x" in {x:1}` → `true` |
| Equality | `===` `!==` `==` `!=` | `1 === "1"` → `false` |
| Logical AND / OR | `&&` `\|\|` | `0 \|\| "d"` → `"d"` |
| Nullish | `??` | `0 ?? 5` → `0` |
| Conditional | `a ? b : c` | `x > 0 ? "pos" : "neg"` |
| Assignment | `=` `+=` `&&=` `\|\|=` `??=` | `a ??= 10` |
| Comma | `,` | `(1, 2)` → `2` |

Prefer `===` over `==`. `??` can't be mixed with `&&` or `||` without parentheses.

## Modern expressions

| Pattern | Example | Result / note |
| --- | --- | --- |
| Optional chaining | `user?.address?.city` | `undefined` instead of throwing |
| Optional call / index | `fn?.()` `arr?.[0]` | Skips if `fn` / `arr` is nullish |
| Nullish default | `count ?? 0` | Only `null`/`undefined` fall through |
| Falsy default | `name \|\| "anon"` | Also replaces `0`, `""`, `false` |
| Template literal | `` `Hi ${name}, ${a + b}` `` | Any expression inside `${}` |
| Ternary | `ok ? "yes" : "no"` | Chain with care; nest sparingly |
| Spread (array) | `[...a, ...b]` | Shallow copy / concat |
| Spread (object) | `{...base, x: 1}` | Later keys win |
| Rest | `(first, ...rest) => rest` | Collects remaining args |
| Array destructuring | `const [a, , c] = arr` | Skips the second item |
| Object destructuring | `const {x, y: z = 5} = obj` | Rename `y` to `z`, default 5 |
| Short-circuit call | `ready && start()` | Runs only if `ready` is truthy |
| Exponent | `2 ** 10` | `1024` |
| Numeric separator | `1_000_000` | Readability only |
| Logical assignment | `opts.v ??= 1` | Assigns only if nullish |

## Truthy, falsy and coercion

Exactly eight values are falsy: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`. Everything else is truthy, including `"0"`, `[]`, `{}` and `"false"`.

| Expression | Result | Why |
| --- | --- | --- |
| `"5" + 1` | `"51"` | `+` concatenates if either side is a string |
| `"5" - 1` | `4` | `-` always converts to numbers |
| `[] + {}` | `"[object Object]"` | Both become strings |
| `null == undefined` | `true` | Special case of `==` |
| `null == 0` | `false` | `null` only equals `undefined` |
| `NaN === NaN` | `false` | Use `Number.isNaN(x)` |
| `typeof NaN` | `"number"` |  |
| `0.1 + 0.2` | `0.30000000000000004` | Floating point; compare with a tolerance |
| `+"42"` / `+""` | `42` / `0` | Unary `+` converts to number |
| `!!value` | boolean | Explicit truthiness check |
| `[10, 9, 1].sort()` | `[1, 10, 9]` | Default sort is by string |
| `parseInt("08px")` | `8` | Stops at the first non-digit |

## Cribl Stream specifics

In Cribl Stream, an expression is plain JavaScript evaluated against the current event, whose fields are available as bare variables. The same syntax runs in route filters, Functions' Filter boxes and Eval's value fields.

### Where expressions are used

| Place | Expression must return | Example |
| --- | --- | --- |
| Route filter | truthy = event matches | `sourcetype=='syslog' && host.startsWith('fw-')` |
| Function Filter box | truthy = Function runs on event | `severity >= 4` |
| Eval: field value | value to assign | `bytes_kb = bytes / 1024` |
| Eval: remove fields | field names or wildcards | `password`, `__*`, `tmp_*` |
| Drop Function filter | truthy = event dropped | `_raw.includes('healthcheck')` |
| Sampling / Suppress key | string or number | `` `${host}:${source}` `` |

### Event fields and special variables

| Syntax | Meaning |
| --- | --- |
| `host`, `source`, `sourcetype`, `index` | Common event fields, used bare |
| `_raw` | Original event text |
| `_time` | Epoch **seconds** (can be fractional); `Date.now()` is milliseconds, so use `Date.now()/1000` |
| `__e` | The whole event object, e.g. `__e['user-agent']` |
| `__e['a.b']` | Field whose name contains a dot, dash or space |
| `__inputId`, `__cribl_*` style fields | Internal metadata; fields starting with `__` are not sent to destinations |
| `C.vars.name` | Global variable defined in Cribl |

A field that isn't set is `undefined`, so guard with `?.` or `??` before calling methods: `(user ?? '').toLowerCase()`.

### Handy patterns

| Goal | Expression |
| --- | --- |
| Match a field by regex | `/^10\.\d+\.\d+\.\d+$/.test(src_ip)` |
| Case-insensitive contains | `_raw.toLowerCase().includes('error')` |
| Match any of several values | `['GET','POST'].includes(method)` |
| Status class | `status >= 500 && status < 600` |
| Safe default | `env = environment ?? 'unknown'` |
| Build a string | `` `${host}/${app}` `` |
| Negate a match | `!source.endsWith('.tmp')` |
| Field exists | `typeof user !== 'undefined'` or `user != null` |
| Lookup | `C.Lookup('users.csv','user').match(user)` |
| Hash a value | `C.Mask.md5(user)` |
| Base64 decode | `C.Decode.base64(payload)` |
| Parse a timestamp | `C.Time.strptime('%Y-%m-%d', date)` |

The `C.*` helpers (`C.Lookup`, `C.Mask`, `C.Crypto`, `C.Decode`, `C.Encode`, `C.Time`, `C.Net`, `C.Text`) are available in expressions. Exact function names and signatures vary by Cribl version, so confirm them in the expression editor's autocomplete or Cribl's expression docs before relying on them in production.

### Gotchas in Cribl

- Filters are evaluated per event; avoid heavy regex on `_raw` in route filters at high volume.
- Values extracted by Regex Extract or Parser are often strings: wrap with `Number(x)` or `+x` before comparing.
- In Eval, assigning `undefined` or `null` typically leaves or clears the field; use the remove-fields list to delete it.
- A route filter of `true` matches everything; put catch-all routes last and mind the Final flag.
