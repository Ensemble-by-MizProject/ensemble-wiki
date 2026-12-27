[Home](../../README.md) / [Plugins](README.md) / Language Syntax

# `.er` Language Syntax Reference

| Field | Value |
|---|---|
| Audience | Plugin authors, compiler/linter contributors, AI agents generating `.er` code |
| Source Crates | `crates/ensemble-plugin-engine` (`lexer.rs`, `parser.rs`, `evaluator.rs`, `value.rs`, `guard.rs`, `manager.rs`) |
| Applies To | All `.er` scripts executed by Ensemble Desktop and `ensemble-plugin-scan-ci@v1` |

The `.er` language is a compact, indentation-scoped, Python-inspired scripting language parsed and executed directly by `crates/ensemble-plugin-engine`. It is intentionally **not** full Python: unsupported syntax and unsafe keywords are rejected at lex/parse time.

## File Structure and Header Metadata

Every `.er` file must be valid UTF-8, non-empty, contain no NUL bytes, and stay at or below **256 KB** for distribution. `PluginManager::parse_header_metadata` reads `# @<key>: <value>` comments from the **first 25 lines** of the file (stopping at the first non-empty, non-comment line):

```python
# @name: AO3 Pacing Coach
# @version: 1.0.0
# @author: Ensemble-by-MizProject
# @description: Flags long paragraphs with read-only overlays and linter hints.
```

| Header Key | Accepted Alias | Required for Release | Rule |
|---|---|---|---|
| `# @name:` | `# name:` | Yes | Non-empty human-readable title |
| `# @version:` | `# version:` | Yes | Strict SemVer `MAJOR.MINOR.PATCH` (no leading zeros, no `v` prefix) matching `plugin-manifest.json` and release tag without `v` |
| `# @author:` | `# author:` | Yes | Maintainer or organization name |
| `# @description:` | `# description:` | Yes | Concise plain-text summary |

Regular `#` comments are supported both on comment-only lines and trailing at the end of a line.

## Indentation and Blocks

- Blocks follow a colon (`:`) and newline, using an indented block (`<INDENT>`) terminated by dedent (`<DEDENT>`).
- Spaces count as `1` column each. Tabs (`\t`) count as `4` columns each. Do not mix tabs and spaces.
- Unindenting to a column that does not match any outer level raises `IndentationError: unindent does not match any outer indentation level`.
- Inside `()`, `[]`, and `{}`, newlines do not terminate statements or trigger indentation checks (`paren_depth > 0`).
- Blank lines and comment-only lines are skipped before indentation calculation.

## Keywords

Only these 17 keywords are recognized by `ScriptLexer`:

| Category | Keywords |
|---|---|
| Functions | `def`, `return` |
| Conditionals | `if`, `elif`, `else` |
| Loops | `for`, `in`, `while`, `break`, `continue` |
| No-op | `pass` |
| Logical | `and`, `or`, `not` |
| Literals | `True`, `False`, `None` |

## Blocked Words and Dunder Identifiers

The lexer and parser enforce compile-time security blocks with `SecurityError:`:

| Blocked Token | Rule | Exact Error Message |
|---|---|---|
| Any identifier starting with `__` | Forbidden everywhere (standalone and after `.`) | `SecurityError: double-underscore identifier '<name>' is forbidden in sandboxed scripts` (lexer) or `SecurityError: access to double-underscore ('<name>') is forbidden` (parser member access) |
| `import`, `from`, `exec`, `eval`, `compile`, `globals`, `locals`, `getattr`, `setattr`, `delattr` | Forbidden everywhere | `SecurityError: '<word>' is forbidden in sandboxed Ensemble plugins` |
| `open` | Forbidden as a standalone identifier; allowed **only** after `.` (for example `browser.open(...)`) | `SecurityError: 'open' is forbidden in sandboxed Ensemble plugins` |
| Standalone `!` | Not allowed (only `!=` is valid); use `not` | `SyntaxError: unexpected character '!' (use 'not' instead)` |

## Literals and Data Types

`ScriptValue` represents 8 runtime variants:

| Type | Literal Syntax | Truthiness (`is_truthy`) | Display String (`str(x)`) |
|---|---|---|---|
| `None` | `None` | `False` | `"None"` |
| `Bool` | `True`, `False` | Its boolean value | `"True"` or `"False"` |
| `Number` | `42`, `3.14` (IEEE-754 `f64`, decimal digits only, no hex/scientific/underscores) | `n != 0.0 && !n.is_nan()` | Integer format when whole and `|n| < 1e15`, else float display |
| `String` | `"hello"` or `'hello'` (single-line only; escapes: `\n`, `\t`, `\r`, `\\`, `\"`, `\'`) | `!s.is_empty()` | Raw string contents |
| `List` | `[1, "a", True]` (trailing comma allowed) | `!list.is_empty()` | `["item", ...]` (strings quoted) |
| `Dict` | `{"key": "value"}` (trailing comma allowed; keys coerced via `as_string()`) | `!dict.is_empty()` | `{"key": value, ...}` (ordered by key via `BTreeMap`) |
| `NativeFunc` | Provided by runtime namespaces and built-ins | `True` | `"<native function name>"` |
| `UserFunc` | Defined with `def name(a, b):` | `True` | `"<function name>"` |

Note on strings:
- Multiline strings and triple quotes (`"""..."""`) are **not** supported. A raw newline inside quotes raises `SyntaxError: unterminated string literal`.
- Unknown escape sequences `\x` emit `x` literally.
- f-strings (`f"{x}"`) are **not** supported. Use string concatenation with `+` and `str(...)`.

## Operators and Precedence

Listed from lowest precedence to highest precedence (matching `ScriptParser` recursive descent):

| Precedence | Operator(s) | Meaning / Behavior |
|---|---|---|
| 1 (lowest) | `or` | Short-circuit logical OR; returns the first truthy operand, else the right operand |
| 2 | `and` | Short-circuit logical AND; returns the first falsy operand, else the right operand |
| 3 | `==`, `!=` | Equality / inequality (numbers compare within `1e-12`; different types are never equal) |
| 4 | `<`, `>`, `<=`, `>=`, `in` | Relational comparison (lexicographical for two strings, numeric otherwise); `in` checks substring in `String`, element equality in `List`, or key existence in `Dict` |
| 5 | `+`, `-` | `+` concatenates if either side is `String`, merges two `List` values, or adds numbers; `-` subtracts numbers |
| 6 | `*`, `/`, `%` | `*` repeats a `String` when left is `String` and right is `Number` (clamped `>= 0`), else multiplies numbers; `/` divides `f64` (traps `ZeroDivisionError` on `0.0`); `%` computes integer remainder `(l as i64) % (r as i64)` (traps `ZeroDivisionError` on `0`) |
| 7 | `not x`, `-x` | Unary logical negation (returns `Bool`) and numeric negation (returns `Number`) |
| 8 (highest) | `f(args)`, `a[i]`, `a.m` | Call, subscript (supports negative indices for `List` and `String`), and member access |

Assignment statements (not expressions) support **only**:
- `=` (simple assignment)
- `+=` (string concat if either side is `String`, else numeric add)
- `-=` (numeric subtract)

Valid assignment targets:
- Variable name (`x = 1`)
- Subscript (`items[0] = "a"`, `d["k"] = 2`)
- Dict member (`d.k = 2`)

## Statements and Control Flow

- **Conditionals**: `if cond:`, optional `elif cond:`, optional `else:`.
- **For loops**: `for var in iterable:`. Iterates over `List` items, `String` characters, or `Dict` keys. Passing any other type traps with `TypeError: object is not iterable in 'for' loop`.
- **While loops**: `while cond:`. Guarded by the 150,000 AST step cap and 250 ms pure-CPU timeout (bounded outbound HTTP I/O wait is tracked separately up to 30 seconds and 10 HTTP calls per invocation).
- **Loop control**: `break`, `continue`, `pass`.
- **Return**: `return` (returns `None`) or `return expr`.
- **Functions**: `def name(param1, param2):`. Parameters are **positional only** and exact-arity checked (`TypeError: <name>() takes N positional arguments but M were given`). No default parameter values, no `*args`, no `**kwargs`, no keyword arguments in calls.
- **Scoping**: Functions create a local `Environment` chained to the global environment. Variable assignment updates an existing binding in the current or enclosing environment, or defines it in the current scope if not found.

## Decorators

Decorators may only appear directly above top-level `def` statements (`SyntaxError: expected 'def' after decorator` otherwise). Multiple decorators may be stacked on one function. Unknown decorators trap at runtime with `SyntaxError: unknown decorator '@<name>'`.

| Decorator | Optional Argument | Hook Signature | Triggered When |
|---|---|---|---|
| `@on_chapter_change` | None | `def fn(chapter_idx):` or `def fn():` | Active chapter changes (`chapter_idx` passed only if function declares 1 parameter) |
| `@on_toolbar_click("Label")` | Button label string (defaults to function name) | `def fn():` | User clicks the plugin button in the editor toolbar |
| `@on_context_menu("Label")` | Menu label string (defaults to function name) | `def fn():` | User selects the entry from the editor context menu |
| `@on_message` | None | `def fn(source_id, topic, payload):` (0 to 3 params accepted; runtime passes up to 3 strings matching arity) | Another plugin calls `plugins.send_message(target_id, topic, payload)` |

Note: Widget callbacks registered via `ui.add_button` and `ui.add_file_picker` are regular `def` functions invoked by name. They receive `widget_id` as 1 string argument if the function declares 1 parameter, or 0 arguments otherwise.

## Built-In Methods

Only the following methods exist on primitive/container types. Accessing any other attribute on a non-dict (or missing key on a dict) raises `AttributeError:`.

| Receiver Type | Method | Behavior |
|---|---|---|
| `str` | `.upper()` | Returns uppercase copy |
| `str` | `.lower()` | Returns lowercase copy |
| `str` | `.strip([chars])` | Trims leading and trailing whitespace, or any character in optional `chars` string |
| `str` | `.lstrip([chars])` | Trims leading whitespace, or any character in optional `chars` string |
| `str` | `.rstrip([chars])` | Trims trailing whitespace, or any character in optional `chars` string |
| `str` | `.split([sep])` | Splits on whitespace when called with no args, or on literal `sep` string (empty `sep` returns `[self]`) |
| `str` | `.join(list)` | Joins a `List` of values coerced via `str(...)` using `self` as separator |
| `str` | `.find(sub)` | Returns 0-based Unicode char index of `sub`, or `-1` if not found |
| `str` | `.count(sub)` | Returns non-overlapping occurrence count of `sub` |
| `str` | `.replace(old, new)` | Replaces all occurrences of `old` with `new` (requires 2 args; empty `old` returns unchanged copy) |
| `str` | `.startswith(prefix)` | Returns `Bool` (`False` if 0 args) |
| `str` | `.endswith(suffix)` | Returns `Bool` (`False` if 0 args) |
| `list` | `.append(item)` | Appends exactly 1 item in place; returns `None` |
| `list` | `.pop([index])` | Removes and returns last item, or item at optional `index` (supports negative indices; traps `IndexError:`) |
| `dict` | `.keys()` | Returns `List` of string keys |
| `dict` | `.values()` | Returns `List` of values |
| `dict` | `.items()` | Returns `List` of `[key, value]` two-element lists |
| `dict` | `.get(key, [default])` | Returns stored value, or `default`, or `None` |

Dict values can also be read and written using dot notation (`info.title`), provided the key exists (for reads) and is not a keyword or `__` identifier.

## Type Coercion Rules

- `as_number()`: `Number` returns itself; `Bool` returns `1.0` (`True`) or `0.0` (`False`); `String` trims and parses as `f64` (defaults to `0.0` on failure); all other types return `0.0`.
- `as_string()`: `String` returns itself; all other types use `to_display_string()`.
- `is_truthy()`: `None`, `False`, `0`, `NaN`, `""`, `[]`, and `{}` are falsy; everything else is truthy.
- String `+` coercion: if **either** operand of `+` or `+=` is a `String`, both operands are converted via `as_string()` and concatenated.
- Equality (`==` / `!=`): strict by type. `1 == True` is `False`; `"1" == 1` is `False`; `Number` values match when `|a - b| < 1e-12`.

## Unsupported Python Features (Quick Check)

| Python Feature | Supported in `.er`? | `.er` Alternative |
|---|---|---|
| `import` / `from` | No (`SecurityError`) | Use built-in global namespaces |
| f-strings (`f"{a}"`) | No (`SyntaxError`) | `"value: " + str(a)` |
| Triple-quoted strings | No (`SyntaxError`) | Single-line string with `\n` |
| Slices (`s[1:4]`) | No (`SyntaxError`) | Loop with index or `str.split()` |
| `try` / `except` | No (`SyntaxError`) | Check return dicts (`res.get("ok")`), `json.try_parse(raw, default)`, and `None` explicitly |
| `class`, `lambda`, `with` | No (`SyntaxError`) | Use `dict` records and `def` functions |
| `**`, `//`, `*=`, `/=` | No (`SyntaxError`) | Use `*`, `int(a / b)`, `x = x * 2` |
| Keyword args (`fn(x=1)`) | No (`SyntaxError`) | Positional arguments only |
| Default params (`def f(a=1):`) | No (`SyntaxError`) | Write explicit arguments |

## Do and Don't

| Do | Don't |
|---|---|
| Use 4 spaces per indentation level consistently. | Mix tabs and spaces or use hanging indents outside `()[]{}`. |
| Use `not cond`, `and`, `or`, `!=`. | Write `!cond`, `&&`, or `||`. |
| Check `val == None` or `if not val:` before indexing dicts or calling methods. | Assume optional API fields or clipboard reads are non-null. |
| Pass exact positional argument counts to user functions. | Use keyword arguments or default parameter syntax. |

## Common Errors and Recovery

| Error Prefix / Message | Cause | Recovery |
|---|---|---|
| `SecurityError: double-underscore identifier ...` | Identifier or member starts with `__` | Rename the identifier without leading `__`. |
| `SecurityError: '<word>' is forbidden ...` | Used `import`, `exec`, `eval`, bare `open`, etc. | Remove blocked word; use approved namespace APIs (`browser.open`, `files.read_text`). |
| `SyntaxError: unexpected character '!' (use 'not' instead)` | Used `!x` instead of `not x` | Replace `!x` with `not x`. |
| `IndentationError: unindent does not match ...` | Inconsistent indent width | Standardize indentation to 4 spaces. |
| `Execution aborted: instruction step limit exceeded` | Loop ran past 150,000 AST steps | Bound loop iterations and avoid nested scans over huge chapters. |
| `Execution aborted: time limit exceeded (250ms max)` | Execution exceeded 250 ms wall-clock cap | Simplify work per hook call or process less text per trigger. |
| `Execution aborted: maximum recursion depth (64) exceeded` | Deep or infinite recursion | Convert recursion to an iterative `for` or `while` loop. |
| `Memory Allocation Failure: script exceeded the 8192 KB memory cap!` | Allocated values exceeded 8 MB default limit | Release temporary strings/lists; avoid repeatedly duplicating chapter HTML. |

## Related Pages

- [Plugins Overview](README.md)
- [API Reference](api-reference.md)
- [Examples](examples.md)
- [Do and Don't](dos-and-donts.md)
- [Security Threat Model and Boundaries](../security/threat-model-and-boundaries.md)
