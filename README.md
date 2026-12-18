# bats-assert-data

[![Tests](https://github.com/jakub-bochenski/bats-assert-data/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/jakub-bochenski/bats-assert-data/actions/workflows/test.yml)

`bats-assert-data` is a helper library providing JSON, YAML and TOML assertions for [Bats][bats].
Each assertion evaluates expressions against structured input with a program that reads its format, so a test states what the data must hold instead of comparing text.
It complements [`bats-assert`][bats-assert], from which it is derived, and follows its conventions: an assertion returns `1` on failure and `0` on success, and on failure prints a diagnostic, [formatted][bats-support-output] for readability, to stderr.

## Install

This project requires [`bats-support`][bats-support] for output formatting.
The JSON assertions additionally require [`jq`](https://jqlang.org/) on `PATH`.
YAML and TOML assertions require an explicitly declared [mikefarah yq](https://github.com/mikefarah/yq) or [kislyuk yq](https://github.com/kislyuk/yq) installation on `PATH`.
The kislyuk implementation also requires jq, and uses `tomlq` for TOML.
Both implementations install a program named `yq`; to use one that isn't the `yq` on `PATH`, set `BATSLIB_YQ` (and, for kislyuk TOML, `BATSLIB_TOMLQ`) to its program.
Loading the library requires none of these programs; each assertion checks for its program when called.

Install it like the other Bats libraries, for example as a Git submodule, and load it after `bats-support`:

```bash
load 'test_helper/bats-support/load'
load 'test_helper/bats-assert-data/load'
```

Read the [shared documentation][bats-docs] for the other ways to install and load Bats libraries.

## Usage

This project provides the following functions:

 - [assert_json](#assert_json) / [refute_json](#refute_json) Assert JSON matches every (or none of the) given jq expressions.
 - [assert_json_output](#assert_json_output) / [refute_json_output](#refute_json_output) Apply JSON assertions to captured output.
 - [bats_require_yq](#assert_yaml--refute_yaml) Declare the yq implementation the YAML and TOML assertions use.
 - [assert_yaml](#assert_yaml--refute_yaml) / [refute_yaml](#assert_yaml--refute_yaml) Assert YAML matches every (or none of the) given expressions.
 - [assert_toml](#assert_toml--refute_toml) / [refute_toml](#assert_toml--refute_toml) Apply expressions to TOML.
 - [assert_yaml_output](#assert_yaml_output--refute_yaml_output) / [refute_yaml_output](#assert_yaml_output--refute_yaml_output) Apply YAML assertions to captured output.
 - [assert_toml_output](#assert_toml_output--refute_toml_output) / [refute_toml_output](#assert_toml_output--refute_toml_output) Apply TOML assertions to captured output.

The `*_output` forms read `$output` from the most recent Bats `run`.

## Full Assertion API

### `assert_json`

Fail if the JSON input does not match every given jq expression.
The syntax is `assert_json <json> [--slurp] <expression> [<expression> ...]`.
JSON assertions require jq as their only additional dependency.

```bash
@test 'assert_json()' {
  assert_json '{"name":"example","items":[1,2]}' \
    '.name == "example"' '.items | length == 2'
}
```

Each expression is evaluated independently with `jq -e` against the same input.
Wrap an expression beginning with `-` in parentheses so jq treats it as a program.
The last result determines whether an expression matches: `false`, `null` and no output are nonmatches; all other values, including `0` and `""`, match.
Evaluation stops at the first failed expression.
On failure, the expression, JSON input and jq output are displayed on stderr.

```
-- json does not match --
expression : .n == 2
json       : {"n":1}
output     : false
--
```

Multiline input or results use the library's multiline diagnostic format.
Missing jq, invalid JSON, invalid expressions and jq runtime errors fail the assertion with an error diagnostic rather than counting as nonmatches.
At least one expression is required.

With `--slurp`, the entire input stream is collected into one array before evaluating each expression.
An empty stream becomes an empty array.

```bash
assert_json $'{"n":1}\n{"n":2}' --slurp 'map(.n) == [1,2]'
```

### `refute_json`

Fail if the JSON input matches any given jq expression.
The syntax is `refute_json <json> [--slurp] <expression> [<expression> ...]`.
Options, jq requirements and matching rules are the same as for `assert_json`.
Every expression must produce a nonmatch for the refutation to succeed.
A missing jq or a jq error fails the refutation too.

```bash
refute_json '{"name":"example"}' '.name == "missing"' '.deleted == true'
```

A matching expression produces a `json matches` diagnostic with the expression, JSON input and jq output.
Evaluation stops at the first matching expression or error.

### `assert_json_output`

Apply `assert_json` to `$output` from the most recent Bats `run`.
The syntax is `assert_json_output [--slurp] <expression> [<expression> ...]`.

```bash
@test 'assert_json_output()' {
  run printf '%s\n' '{"name":"example"}'
  assert_json_output '.name == "example"'
}
```

This checks the captured output as JSON; use `assert_success` separately to check the command's exit status.

### `refute_json_output`

Apply `refute_json` to `$output` from the most recent Bats `run`.
The syntax is `refute_json_output [--slurp] <expression> [<expression> ...]`.

```bash
@test 'refute_json_output()' {
  run printf '%s\n' '{"name":"example"}'
  refute_json_output '.name == "missing"'
}
```

Both output forms accept `--slurp` and report jq errors in the same way as the explicit input forms.

### `assert_yaml` / `refute_yaml`

Fail if the YAML input does not match every given expression (`assert_yaml`), or matches any given expression (`refute_yaml`).
The syntax is `assert_yaml <yaml> [--slurp] <expression> [<expression> ...]`, with the same arguments for `refute_yaml`.
Declare which implementation the tests use before calling these assertions, for example in `setup`:

```bash
setup() {
  bats_require_yq kislyuk
}

@test 'YAML configuration' {
  assert_yaml 'name: example' '.name == "example"'
  refute_yaml 'name: example' '.name == "missing"'
}
```

Use `bats_require_yq mikefarah` instead for mikefarah's implementation.
There is no default implementation.
The assertions run `yq` from `PATH`, or the program `BATSLIB_YQ` names when it is set; kislyuk TOML assertions likewise run `tomlq`, or `BATSLIB_TOMLQ`.
The declared implementation is checked against that program's version either way:

```bash
setup() {
  bats_require_yq kislyuk
  export BATSLIB_YQ="$HOME/.venv/yq/bin/yq" BATSLIB_TOMLQ="$HOME/.venv/yq/bin/tomlq"
}
```

The two expression languages differ; see the [mikefarah documentation](https://mikefarah.gitbook.io/yq/) and the [kislyuk documentation](https://kislyuk.github.io/yq/).
Each expression is passed unchanged to the declared program with the original input, using its `-e` matching semantics.
At least one expression is required, and evaluation stops at the first failed assertion or program error.
Missing, unknown or mismatched declarations, missing programs, invalid input and expression errors fail both assertion directions with diagnostics.
An exit status that can mean either a nonmatch or an error is checked by evaluating the same expression on the same input without `-e`.
Warnings on stderr are kept separate from expression results.
Failures show the original input, expression and result or error on stderr:

```
-- yaml does not match --
expression : .n == 2
yaml       : n: 1
output     : false
--
```

`--slurp` selects kislyuk's `--slurp` (collect documents into an array) or mikefarah's `eval-all` (evaluate across all documents).
The expression still goes to that program unchanged:

```bash
bats_require_yq kislyuk
assert_yaml $'n: 1\n---\nn: 2' --slurp 'length == 2'

bats_require_yq mikefarah
assert_yaml $'n: 1\n---\nn: 2' --slurp '[.] | length == 2'
```

### `assert_toml` / `refute_toml`

Apply the same assertions to original TOML input with `assert_toml <toml> [--slurp] <expression> [<expression> ...]` or `refute_toml`.
The declaration, expression handling and error behavior are the same as for YAML.
Mikefarah yq reads TOML with its input-format option; kislyuk uses `tomlq` from its yq package.

```bash
bats_require_yq mikefarah
assert_toml 'name = "example"' '.name == "example"'
refute_toml 'name = "example"' '.name == "missing"'
```

### `assert_yaml_output` / `refute_yaml_output`

Apply `assert_yaml` or `refute_yaml` to `$output` from the most recent Bats `run`.
The syntax is `assert_yaml_output [--slurp] <expression> [<expression> ...]`, with the same arguments for `refute_yaml_output`.

```bash
bats_require_yq kislyuk
run printf '%s\n' 'name: example'
assert_yaml_output '.name == "example"'
refute_yaml_output '.name == "missing"'
```

### `assert_toml_output` / `refute_toml_output`

Apply `assert_toml` or `refute_toml` to `$output` from the most recent Bats `run`.
The syntax is `assert_toml_output [--slurp] <expression> [<expression> ...]`, with the same arguments for `refute_toml_output`.

```bash
bats_require_yq mikefarah
run printf '%s\n' 'name = "example"'
assert_toml_output '.name == "example"'
refute_toml_output '.name == "missing"'
```

All output forms use the declared implementation and report input or expression errors like the explicit input forms.
Use `assert_success` separately to check the command's exit status.

## Development

The tests need Bats 1.5.0 or newer, `bats-support` and `bats-assert`; `BATS_LIB_PATH` names the directory holding the two libraries:

```bash
BATS_LIB_PATH=/path/to/libraries bats test
```

A test that needs a program that isn't installed skips itself; the YAML and TOML tests run against whichever `yq` is first on `PATH`.
CI runs the suite on Linux and macOS, once with each yq implementation.

## License

[CC0 1.0 Universal](LICENSE), like `bats-assert`.

<!-- REFERENCES -->

[bats]: https://github.com/bats-core/bats-core
[bats-assert]: https://github.com/bats-core/bats-assert
[bats-docs]: https://bats-core.readthedocs.io/
[bats-support-output]: https://github.com/bats-core/bats-support#output-formatting
[bats-support]: https://github.com/bats-core/bats-support
