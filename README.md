# template

[![BloodPkg](https://bloodpkg.org/badge/sv1ffff/template.svg)](https://bloodpkg.org/pkg/sv1ffff/template/)

Fills text templates with data, and tells you where a template is broken.

Parse a template once, render it as often as you like. Sections repeat over
lists, inverted sections cover the empty case, values are escaped unless you
ask for them raw, and a template that does not parse comes back with the line
and column of the problem.

```
line 2, column 1: the section items is never closed
line 5, column 8: the template asks for user.name and the data does not have it
```

## Install

```sh
blood pkg add template
```

## Use it

This program fills an order message from JSON and prints it. It runs as
written, in a package whose `entry` is `template.main`.

```blood
namespace template

pub fn main() -> u8 needs { std.sys.Stdio } fails { std.sys.IoError } {
    let source = "Hello {{name}},\n\n{{#orders}}- {{item}} x{{qty}}\n{{/orders}}\nTotal: {{total}}\n"
    let data = Data.from_json_text("{\"name\":\"Sara\",\"orders\":[{\"item\":\"tea\",\"qty\":2},{\"item\":\"coffee\",\"qty\":1}],\"total\":\"120 EGP\"}")
    let t = Template.parse(source) ?? Template.empty()
    let out = std.io.StdoutWriter.new()
    out.write_str(t.render(data))?
    out.flush()?
    0
}
```

That prints:

```
Hello Sara,

- tea x2
- coffee x1

Total: 120 EGP
```

## The syntax

| In the template | What it does |
| --- | --- |
| `{{name}}` | prints the value, escaped for HTML |
| `{{user.city}}` | walks a dotted path |
| `{{.}}` | prints the current item, inside a list section |
| `{{{name}}}` or `{{&name}}` | prints the value as it is, no escaping |
| `{{#name}}...{{/name}}` | repeats the body for a list, or switches to the value for a map |
| `{{^name}}...{{/name}}` | renders the body only when the value is false or empty |
| `{{! note }}` | a comment, dropped from the output |

Escaping covers the five characters that break HTML: `&`, `<`, `>`, `"`, `'`.
Text in other scripts, Arabic included, passes through untouched.

## Two ways to render

```blood
t.render(data)          // a name the data does not have prints as nothing
t.render_strict(data)   // ...and is reported instead
```

`render_strict` fails with the faults it found, so a typo in a template is
caught in a test instead of shipping an empty line to a customer:

```blood
let outcome: Result<str, Faults> = try t.render_strict(data)
if outcome is .Err(found) {
    for f in found.list {
        std.io.print(Fault.describe(f))
    }
}
```

## Where a template is broken

`Template.parse` fails with `Faults`, each one carrying the line, the column,
a stable rule name and a message:

```blood
let outcome: Result<Template, Faults> = try Template.parse(source)
if outcome is .Err(found) {
    for f in found.list {
        f.line      // 2
        f.column    // 1
        f.rule      // "unclosed_section", "mismatched_close", "unclosed_tag", "empty_tag"
        f.message   // "the section items is never closed"
        f.describe() // "line 2, column 1: the section items is never closed"
    }
}
```

`Faults.describe()` returns every fault on its own line, ready to log.

## Data

`Data` is what a template renders against:

```blood
Data.of_text("Sara")
Data.of_bool(true)
Data.list_of(items)
Data.map_of(entries)
Data.missing()
Data.from_json_text(body)   // from JSON, numbers become text
Data.from_json(parsed)      // from a std.json.Value you already have
```

A section body sees the item it is repeating, so a list of maps gives
`{{item}}` and `{{qty}}` inside the body, and a list of plain values gives
`{{.}}`.

A value is false when it is missing, `false`, empty text, an empty list or an
empty map. Everything else is true.

## Tests

```sh
blood test
```

Twenty-five tests, no network, nothing on disk. They cover the syntax, the
escaping, nesting, Arabic text and Arabic names, every parse fault with its
exact line and column, strict rendering, and JSON input.

## Limits

- No partials or includes. A template is one piece of text.
- No lambdas, no custom delimiters, no whitespace control. The five rules in
  the table are the whole language.
- Escaping is for HTML only. For a JSON or a shell context, render raw and
  escape in that context yourself.
- Numbers arrive as text, because a template only prints them. Do arithmetic
  before you build the data.
- A list prints as nothing if it is used as a variable rather than a section.

## License

MIT. See LICENSE.
