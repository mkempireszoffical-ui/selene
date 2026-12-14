# Configuration
selene is meant to be easily configurable. You can specify configurations for the entire project as well as for individual lints.

Configuration files are placed in the directory you are running selene in and are named **selene.toml**. As the name suggests, the configurations use the [Tom's Obvious, Minimal Language (TOML)](https://github.com/toml-lang/toml) format. It is recommended you quickly brush up on the syntax, though it is very easy.

## Changing the severity of lints
You can change the severity of lints by entering the following into selene.toml:

```toml
[lints]
lint_1 = "<severity>"
lint_2 = "<severity>"
...
```

Where `<severity>` is one of the following:

- `"allow"` - Don't check for this lint
- `"warn"` - Warn for this lint
- `"deny"` - Error for this lint

Note that "deny" and "warn" are effectively the same, only warn will give orange text while error gives red text, and they both have different counters.

## Configuring specific lints
You can configure specific lints by entering the following into selene.toml:

```toml
[config]
lint1 = ...
lint2 = ...
...
```

Where the value is whatever the special configuration of that lint is. You can learn these on the lints specific page in the [list of lints](../lints/index.md). When a lint has options, that value is a table. Booleans are written `true` or `false`, strings are quoted, numbers are bare, and lists of strings use square brackets. The lint decides which of those a field accepts.

For example, if we wanted to allow empty if branches if the contents contain comments, then we would write:

```toml
[config]
empty_if = { comments_count = true }
```

A string option is one quoted value. [`unused_variable`](../lints/unused_variable.md) `ignore_pattern` is a [regular expression](https://en.wikipedia.org/wiki/Regular_expression), and the value you set replaces the default `"^_"`. To ignore names that start with `_` and names that start with `conky_`, join both alternatives in that pattern:

```toml
[config]
unused_variable = { ignore_pattern = "^_|^conky_" }
```

A list of patterns, such as `["^_", "^conky_"]`, fails to load. [`shadowing`](../lints/shadowing.md) and [`unscoped_variables`](../lints/unscoped_variables.md) use the same `ignore_pattern` string, and they also default to `"^_"`. [`global_usage`](../lints/global_usage.md) takes an optional `ignore_pattern` string. Leaving it out exempts no names.

Numbers are unquoted. [`high_cyclomatic_complexity`](../lints/high_cyclomatic_complexity.md) stays off until its severity is `"warn"` or `"deny"`, and `maximum_complexity` is an integer (the default threshold, used when this table is omitted, is `40`):

```toml
[lints]
high_cyclomatic_complexity = "warn"

[config]
high_cyclomatic_complexity = { maximum_complexity = 20 }
```

[`deprecated`](../lints/deprecated.md) `allow` is a list of strings:

```toml
[config]
deprecated = { allow = ["table.getn", "table.*"] }
```

[`multiple_statements`](../lints/multiple_statements.md) `one_line_if` is one of `"allow"`, `"deny"`, or `"break-return-only"`:

```toml
[config]
multiple_statements = { one_line_if = "deny" }
```

[`restricted_module_paths`](../lints/restricted_module_paths.md) `restricted_paths` is a table of module paths to the message selene should report:

```toml
[config.restricted_module_paths.restricted_paths]
"OldLibrary.Utils.deprecatedFunction" = "Use NewLibrary.Utils.modernFunction instead."
```

Lints with no options, such as [`undefined_variable`](../lints/undefined_variable.md), are set only under `[lints]`. A table for one of them under `[config]` is rejected.

## Setting the standard library
Many lints use standard libraries for either verifying their correct usage or for knowing that variables exist where they otherwise wouldn't.

By default, selene uses Lua 5.1, though if we wanted to use the Lua 5.2 standard library, we would write:

```toml
std = "lua52"
```

...at the top of selene.toml. You can learn more about the standard library format on the [standard library guide](./std.md). The standard library given can either be one of the builtin ones (currently only `lua51` and `lua52`) or the filename of a standard library file in this format. For example, if we had a file named `special.toml`, we would write:

```toml
std = "special"
```

### Chaining the standard library

We can chain together multiple standard libraries by simply using a plus sign (`+`) in between the names.

For example, if we had `game.toml` and `engine.toml` standard libraries, we could chain them together like so:

```toml
std = "game+engine"
```

### Excluding files from being linted
It is possible to exclude files from being linted using the exclude option:

```toml
exclude = ["external/*", "*.spec.lua"]
```
