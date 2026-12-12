# despec

A standalone Rust CLI for shared design tokens and explicit source policies.
The installed binary needs no Node, npm, Dart, or Python runtime.

## Prebuilt binaries

Each release on the
[GitHub Releases page](https://github.com/t09tanaka/despec/releases) carries a
`despec-<target>.tar.gz` per platform (containing `despec`, `LICENSE`, and
`README.md`) and one `SHA256SUMS` file covering all of them. Releases made
before the release workflow attached assets have none; use a later version, or
build from source as described under Usage.

| OS / architecture     | Target                      |
|-----------------------|-----------------------------|
| macOS, Apple silicon  | `aarch64-apple-darwin`      |
| macOS, Intel          | `x86_64-apple-darwin`       |
| Linux, x86_64 (glibc) | `x86_64-unknown-linux-gnu`  |
| Linux, arm64 (glibc)  | `aarch64-unknown-linux-gnu` |

Download a fixed version, verify it against `SHA256SUMS`, and unpack it:

```sh
version=v0.6.0
target=x86_64-unknown-linux-gnu
base="https://github.com/t09tanaka/despec/releases/download/$version"
curl -fsSLO "$base/despec-$target.tar.gz"
curl -fsSLO "$base/SHA256SUMS"
grep " despec-$target.tar.gz\$" SHA256SUMS | shasum -a 256 -c - &&
  tar -xzf "despec-$target.tar.gz" despec &&
  ./despec --version
```

`shasum` ships with macOS and most Linux distributions. The `grep` keeps the
check to the one tarball you downloaded, so the other lines in `SHA256SUMS` do
not report missing files, and `shasum` fails when `grep` finds no line.

In GitHub Actions, cache the binary by version and runner platform so that only
a cache miss downloads and verifies it:

```yaml
- name: Cache despec
  id: despec-cache
  uses: actions/cache@v4
  with:
    path: ~/.local/despec
    key: despec-v0.6.0-${{ runner.os }}-${{ runner.arch }}
- name: Install despec
  if: steps.despec-cache.outputs.cache-hit != 'true'
  env:
    DESPEC_VERSION: v0.6.0
  shell: bash
  run: |
    set -euo pipefail
    case "$RUNNER_OS-$RUNNER_ARCH" in
      macOS-ARM64) target=aarch64-apple-darwin ;;
      macOS-X64) target=x86_64-apple-darwin ;;
      Linux-X64) target=x86_64-unknown-linux-gnu ;;
      Linux-ARM64) target=aarch64-unknown-linux-gnu ;;
      *) echo "No prebuilt despec for $RUNNER_OS-$RUNNER_ARCH" >&2; exit 1 ;;
    esac
    base="https://github.com/t09tanaka/despec/releases/download/$DESPEC_VERSION"
    tmp="$(mktemp -d)"
    curl -fsSL --retry 3 -o "$tmp/despec-$target.tar.gz" "$base/despec-$target.tar.gz"
    curl -fsSL --retry 3 -o "$tmp/SHA256SUMS" "$base/SHA256SUMS"
    (cd "$tmp" && grep " despec-$target.tar.gz\$" SHA256SUMS | shasum -a 256 -c -)
    mkdir -p ~/.local/despec
    tar -xzf "$tmp/despec-$target.tar.gz" -C ~/.local/despec despec
- run: echo "$HOME/.local/despec" >> "$GITHUB_PATH"
- run: despec --version
```

Keep the version in the cache key and in `DESPEC_VERSION` the same, and match
it to `required_version` in `.despec.toml`.

## Usage

Build with Rust 1.92 or newer: `cargo build --release --locked`.
Install locally with `cargo install --path . --locked`.
Run `despec init`, edit `.despec.toml`, then `despec generate` and `despec check`.
`init` refuses to overwrite an existing file. `--config PATH` selects another
TOML configuration; all paths resolve relative to its directory.

```toml
schema_version = 1
required_version = "0.6.0"

[outputs]
css = "generated/tokens.css"            # one destination
scss = ["web/_tokens.scss", "admin/_tokens.scss"] # or several, one per project
dart = "generated/tokens.dart"

[sources]
include = ["src/**/*.css", "src/**/*.scss", "lib/**/*.dart"]
exclude = ["src/vendor/**"]
baseline = "despec-baseline.json" # optional: existing hard-coded values, see below

[modes.dark]
css = ".dark" # or '[data-theme="dark"]', or "@media (prefers-color-scheme: dark)"

[tokens."accent.primary"]
type = "color"
value = "#123456"
modes = { dark = "#7ab8ff" }

[tokens."type.body.md"]
type = "typography"
value = { fontSize = { value = 16, unit = "px" }, lineHeight = 1.6 }

[rules.spacing] # optional: also report hard-coded spacing
allow = ["1px"]

[rules.radius]
classes = ["rounded", "rounded-*"] # forbid these class names too

[[exceptions]]
rule = "source.color-literal"
path = "src/brand.css"
literal = "#abcdef"
reason = "Third-party brand specification"
count = 1
# line = 12 # optional, one-based
```

The configuration is the single source of truth: no external JSON/YAML catalog.
Schema version and exact CLI version are required. Unknown configuration keys,
duplicate TOML keys, invalid tokens, output collisions, and unsafe output paths
fail before output writing. At least one output and token are required. A target
lists one path or several; every listed file is generated identically, checked for
staleness by itself, and excluded from source scanning.

Modes give color and shadow tokens alternative values, such as a dark theme.
Declare each mode under `[modes.<name>]` with a kebab-case name, then set its value
beside the default with `modes = { <name> = <value> }`. A mode value has the same
form as the token's `value`.
CSS reuses the default property names in a block after `:root`, under the mode's
`css` selector, so tokens without a mode value keep their default there. A `css`
starting with `@media`, `@supports`, or `@container` instead wraps `:root`. Mode
blocks follow `:root` in mode-name order, so the selector needs at least the
specificity of `:root` (a class or attribute selector; not `html` or `*`), and when
several modes apply at once the last in name order wins. `css` is required only
when a CSS output is configured; braces, semicolons, comments, and unbalanced
quotes or brackets are rejected. Sass and Dart have no cascade, so
mode values become separate declarations named with the mode as a suffix:
`$accent-primary-dark` and `accentPrimaryDark`. Only tokens with a mode value get
one, so Sass and Dart consumers fall back to the default name themselves. Referring to an undeclared mode,
declaring a mode no token uses, and mode values on other token types are errors;
suffixed names take part in output name collision checks.

`rgbChannels = true` on a color token also emits its channels for CSS, so Tailwind
v3 style opacity works in every browser: `--ds-accent-primary-rgb: 18 52 86;` beside
`--ds-accent-primary`, used as `rgb(var(--ds-accent-primary-rgb) / <alpha-value>)`.
Mode blocks override the channels too. Every value of the token, mode values
included, must be #RRGGBB, because an rgba alpha would be lost. Sass and Dart
outputs are unchanged; `-rgb` names take part in CSS collision checks.

Tokens support `color` (#RRGGBB or rgba), `dimension` (numeric value and unit),
`number`, `keyword`, `fontFamily`, `shadow` (none or pixel offsetX/offsetY/blur
and color), and `typography` (fontSize and lineHeight; optional fontWeight and
letterSpacing). Quote token names containing dots. Metadata such as description
is accepted. `targets = { css = "name", scss = "name", dart = "camelName" }`
overrides names; `scssDefault = true` emits Sass `!default`. CSS names get a
`--ds-` prefix. Dart emits TextStyle for pixel typography with supported weights
100, 200, …, 900. Letter spacing in `em` is multiplied by the token’s pixel
font size for Dart; CSS/SCSS retain `em`. Numeric and `px` letter spacing are
unchanged. Non-pixel font sizes, unsupported letter-spacing units or weights,
and non-finite conversion results fall back to a constant map. Absent optional fields
remain absent. Dollar signs in Dart strings are escaped. Font families cannot
contain statement delimiters or line breaks.

`generate` validates and renders all targets before staging files beside their
destinations, then replaces each destination. Invalid input leaves outputs
unchanged. Replacement is atomic per file, not a transaction across all files;
an I/O failure during replacement can leave a partially updated set.
`check` never writes. It checks generated contents and source rules.
`check --generated-only` explicitly skips source policies for generation-only
projects or compatibility testing; normal check fails on absent/empty scan scope or any include pattern selecting zero files.

`check --json` emits one object with `schema_version: 1`, `ok`, `scanned_files`,
and `diagnostics` containing `rule_id`, `path`, `message`, and optional `line`.
`source.*-literal` diagnostics also carry `literal`, the matched source text.
Exit status is 0 for success, 1 for findings/configuration/I/O failures, and 2
for invalid CLI syntax. Rule IDs are `config.invalid`, `token.invalid`,
`generated.stale`, `source.color-literal`, `source.<rule>-literal` for each
dimension rule below, `source.no-files`,
`source.scan-error`, `exception.unused`, `override.unused`, `baseline.increase`, `baseline.stale`,
`baseline.invalid`, `cli.invalid`, and `io.error`.

Source policies are deliberately lexical, not an AST analyzer. They detect
hex colors, numeric rgb/rgba/hsl/hsla functions, and Dart Color(0xAARRGGBB),
and CSS named colors such as `black` when `[rules.color]` sets `keywords = true`
(see [Named colors](#named-colors)).
C-style, line, and HTML comments are ignored; quoted strings are scanned.
Standalone CSS ID selectors such as `#abcdef {` are ignored; complex selectors
can still produce false positives. A `#` directly after a letter, digit, `_`,
`/`, or `&` is not a color, so `issue/#271`, `page#abc`, and `&#123;` are
skipped; inside a Tailwind arbitrary value such as `shadow-[0_1px_#000]` the `_`
stands for a space and the color still counts. A `#` after `?` or `=` is still a
color, so `isDark?#fff:#000` and `fill=#fff` are reported, and so is a query
string such as `?x=#fff`. This is a breaking change in 0.6.0: earlier versions
reported the skipped forms. Numeric color expressions
split over lines, language interpolation, aliases, and computed
colors are not fully analyzed. Keep existing language-specific AST guards.
Configure a meaningful explicit scope; generated files are skipped. Each include is walked from its fixed directory prefix to avoid traversing unrelated trees. Symlinks
are not followed. `.git`, `node_modules`, and `target` trees are excluded.
Exceptions require a reason and exact path/literal; counts must match exactly
(default 1). Unused or surplus exceptions fail checks. Do not turn every finding
into an exception to make a project pass; record existing ones in a baseline
instead.

### Baseline

A project adopting despec may already contain hundreds of hard-coded values. A
baseline records that existing debt so it can only shrink: `[sources] baseline`
names a JSON file (a relative path inside the configuration directory, not an
output or the configuration) that is never scanned. It records how many
`source.*-literal` findings remain per rule, path, and literal after exceptions
are applied, so an exception always wins over the baseline. A new hard-coded
value that is genuinely needed goes into `[[exceptions]]` with a reason, never
into the baseline.

```json
{
  "schema_version": 1,
  "entries": [
    {"rule": "source.radius-literal", "path": "src/card.css", "literal": "4px", "count": 1},
    {"rule": "source.spacing-literal", "path": "src/card.css", "literal": "12px", "count": 3}
  ]
}
```

`despec baseline` writes one entry per line, with the keys in the order `rule`,
`path`, `literal`, `count`, so a large baseline stays small and pull requests
that lower different entries rarely conflict. An empty baseline is
`"entries": []`. Entries are sorted by rule, path, and literal, each count is at
least 1, and the file ends with a newline. The file is read as ordinary JSON, so
the multi-line layout written before 0.6.0 (one key per line) is still accepted;
`despec baseline` converts it whenever it rewrites the file, for example after a
count drops, and leaves an unchanged file in either layout as it is. Line numbers are not recorded, so moving code within a
file does not invalidate the file. Paths are recorded, so renaming a file with
recorded entries reports them as new; review that only the rename changed, then
delete the baseline and run `despec baseline` again.

`despec baseline` creates the file from the current findings when it is absent.
When it exists, the file is rewritten only if no count grows and no new
(rule, path, literal) appears: lowered counts are written and entries that reach
zero are removed; an unchanged result leaves the file untouched. Any growth
writes nothing and reports every grown entry as `baseline.increase` (exit 1).
It also writes nothing while other source diagnostics remain, such as
`source.no-files` or `exception.unused`, because an incomplete scan would
otherwise erase entries. Without `[sources] baseline` it fails with
`config.invalid`.

`despec check` compares the findings with the baseline. Findings of an entry at
or below its count are not reported. When an entry exceeds its count, all of its
findings are reported with `(found N, baseline M)` appended. An entry whose count
dropped, including to zero, fails as `baseline.stale` at the baseline path until
`despec baseline` lowers it. A missing or malformed file, or another
`schema_version`, is `baseline.invalid`. When the scan reports `source.no-files`,
the comparison is skipped. `check --generated-only` ignores the baseline.

### Dimension rules

Colors are always checked. Seven dimension rules run only when their table is
present: `[rules.spacing]`, `[rules.gap]`, `[rules.border-width]`,
`[rules.outline]`, `[rules.shadow]`, `[rules.radius]`, and `[rules.font-size]`.
Their findings use rule IDs such as `source.spacing-literal` and work with
`[[exceptions]]` exactly like colors; an exception matches only its own rule, and
an exception for a dimension rule requires that rule's table. A
table accepts only `allow`, values to accept compared as written but
case-insensitively (`"16"` does not cover `"16.0"`), and `classes`, class-name
globs to forbid, and `overrides` (see [Per-path overrides](#per-path-overrides)).
`[rules.color]` accepts only `classes`, `keywords`, and `overrides`. Zero is always accepted,
with or without a unit. Unknown rule IDs and keys are configuration errors.

Detected forms, after comments are removed:

| Rule | CSS property (CSS, Sass, Vue, HTML, JSX/TSX) | Tailwind `-[...]` prefix | Flutter (`.dart`) |
|---|---|---|---|
| spacing | `margin`, `padding` and their `-top`/`-right`/`-bottom`/`-left`/`-inline`/`-block` (`-start`/`-end`) longhands | `m mx my mt mr mb ml ms me p px py pt pr pb pl ps pe space-x space-y` | `EdgeInsets` and `EdgeInsetsDirectional` `.all/.only/.symmetric/.fromLTRB/.fromSTEB` |
| gap | `gap`, `row-gap`, `column-gap`, `grid-gap` variants | `gap gap-x gap-y` | `SizedBox` `width:`/`height:`; `spacing:`, `runSpacing:`, `mainAxisSpacing:`, `crossAxisSpacing:` |
| border-width | `border`, its side and logical longhands, and their `-width` | `border` and `border-x/y/t/r/b/l/s/e` | `BorderSide` and `Border.all` `width:` |
| outline | `outline`, `outline-width`, `outline-offset` | `outline outline-offset ring ring-offset` | |
| shadow | offsets, blur, and spread in `box-shadow`, `text-shadow` | `shadow drop-shadow` | `BoxShadow` `blurRadius:`, `spreadRadius:`, and its `Offset(...)` |
| radius | `border-radius` and each corner | `rounded` and every side and corner | `BorderRadius.circular`, `Radius.circular`, `Radius.elliptical` |
| font-size | `font-size` | `text` with a length | `fontSize:` |

In a CSS declaration every nonzero number with a unit (`px`, `rem`, `em`, `%`,
viewport, container, and absolute units) is one finding, including later values of a
shorthand, `var()` fallbacks, `calc()` terms, and negative values; `literal` is the
number and unit, such as `12px`, with its sign (`allow = ["8px"]` does not cover
`-8px`). The property must start a line or follow
whitespace, `;`, `{`, or a quote (including a backtick). In CSS, SCSS, and Less
files the value ends at `;`, `}`, or a `{` opening a nested rule, so values wrapped
over several lines are checked and each number reports its own line. Elsewhere,
such as in indented `.sass`, style attributes, and embedded CSS, the value ends at `;`, `}`, a line
break, or a quote. A number directly after a letter, digit, `_`, `-`, `.`, `$`, or `#` is part of
a name and ignored. Tailwind classes may carry variants (`md:`), `!`, and a negative
`-`, which are removed from `literal` (`md:-mt-[4px]` reports `mt-[4px]`). A class
counts only when its value holds a nonzero unit number; it is accepted when `allow`
lists the class or every such number. `text-[...]` holding a color (`#fff`,
`rgb(...)`) or a non-`length` type hint is not a font size. In Dart, unitless
number literals at the top level of the listed arguments are reported, so names
such as `ds.space4` and nested calls such as `gap(4)` are not. `classes` applies to
files other than CSS, SCSS, Sass, Less, and Dart: words split at whitespace, quotes,
parentheses, braces, and commas, with variants, `!`, and `-` removed, are matched
against the globs, and `literal` is the class name. A word ending in `:` is an
object key, a type field, or a CSS property, never a class, so
`{ border: '1px solid' }` and `border: 1px` in a `<style>` block do not match
`border`; write keys that hold class names in quotes (`{ 'rounded-lg': on }`).
In CSS, SCSS, Sass, and Less files only the arguments of `@apply` are matched, and
other declarations are not. They end at `;` or `}` outside brackets, and also at a
line break in indented `.sass`, and `!important` is not a class. `@apply` in a `<style>` block
counts the same way, without the `;` that ends it. An arbitrary value such as
`@apply p-[12px]` that both checks find under the same rule is reported once.
This is a breaking change in 0.6.0: earlier versions removed the trailing `:` and
counted an unquoted key such as `{ rounded: on }`.

Not detected: camelCase style objects in JavaScript (`marginTop: 8`, `padding:
"8px"`), `line-height` and `letter-spacing`, custom property and Sass variable
definitions (`--card-padding: 12px`, `$gap: 12px`), media queries and other
properties such as `width`, and values assembled at run time or through
interpolation. Unrelated text can still match lexically, such as a word in prose that
equals a forbidden class name.

### Named colors

`[rules.color]` with `keywords = true` (default `false`) also reports the 148
named colors of CSS Color Module Level 4, compared case-insensitively, as
`source.color-literal` with the word as written (`White`). They are found in
three forms, after comments are removed:

- Words in the value of a CSS declaration in CSS, SCSS, Sass, Less, and in style
  attributes, `<style>` blocks, and strings in other files, for the properties
  `color` and every `*-color` longhand (`background-color`, `border-top-color`,
  `outline-color`, `text-decoration-color`, `caret-color`, `accent-color`,
  `column-rule-color`, `stop-color`, `-webkit-text-fill-color`, …), `background`, `border`
  and its side and logical longhands, `outline`, `box-shadow`, `text-shadow`,
  `fill`, `stroke`, `column-rule`, `text-decoration`, and `text-emphasis`. The
  property must start a line or follow whitespace, `;`, `{`, or a quote, and the
  value ends as for the dimension rules: at `;`, `}`, or a nested `{` in CSS,
  SCSS, and Less files, and also at a line break or a quote elsewhere.
- In files other than stylesheets and Dart, a `fill`, `stroke`, `color`, or
  `stop-color` attribute after whitespace whose quoted value is a single named
  color, such as `<rect fill="black">`. Bound attributes such as Vue `:fill="black"`
  are expressions and skipped.
- A Tailwind arbitrary value holding only a named color, optionally with the
  `color:` hint, for `bg`, `text`, `border` and its sides, `outline`, `ring`,
  `ring-offset`, `divide`, `decoration`, `placeholder`, `caret`, `accent`, `fill`,
  `stroke`, `shadow`, `from`, `via`, and `to`; `literal` is the class without
  variants, such as `bg-[white]` for `md:bg-[white]`.

`transparent`, `currentColor`, `inherit`, `initial`, `unset`, `revert`, and
`none` are not named colors. A word that is part of a longer name or follows
`$`, `.`, `#`, `@`, `%`, `/`, or `\`, or that precedes `.` or `(`, is not
counted, so `var(--ds-white)`, `$white`, `url(white.png)`, and `Colors.white` pass.
Selectors such as `.text-white` and Tailwind class names such as `text-white`
are not declarations; forbid such classes with `classes`. Sass variable and
custom property definitions are not checked, as for the dimension rules, and
neither are camelCase style objects or quoted values in JavaScript objects
(`{ color: "red" }`, `{ backgroundColor: 'red' }`). Dart
files are not checked for named colors. The words are matched lexically, so an
unquoted value in a JavaScript object such as `{ color: white }` is reported even
when `white` is a variable, and so are an assignment such as `color = "red"` and
prose that reads like a declaration.

Named colors share the rule ID of the other colors, so `[[exceptions]]` with
`rule = "source.color-literal"` and `literal = "black"` accepts one, and
`despec baseline` records them beside hex colors. Turning `keywords` on in a
project with a baseline reports the new findings as growth until `despec
baseline` is run again; delete the baseline first, because new entries are
never added to an existing one.

### Per-path overrides

One configuration may check several applications whose conventions differ: one
binds Tailwind's `rounded-lg` to a token and accepts it, another writes it by
hand. `[[rules.<id>.overrides]]` changes a rule's settings for some files:

```toml
[rules.radius]
classes = ["rounded", "rounded-{sm,md,lg,xl,2xl,3xl,full}"]

[[rules.radius.overrides]]
paths = ["apps/admin/**"]
classes = ["rounded-{xl,2xl,3xl,full}"]
```

`paths` is required: a nonempty list of globs relative to the configuration
directory, written and matched like `[sources] include`. An override may also set
`allow` and `classes`, and under `[rules.color]` `classes` and `keywords`. Each key
it sets replaces the rule's value for the matched files; lists are not merged,
and `classes = []` stops matching class names there. A key it leaves out keeps the
value from the rule's table. When several overrides of one rule match a file, the
first one in the configuration applies and the rest are ignored for that file; a
file that no override matches uses the table. Each rule is resolved separately, so
an override of `[rules.radius]` does not change `[rules.spacing]`. Findings keep
their rule IDs, so `[[exceptions]]` and the baseline work as for any other
finding.

An override needs its rule's table: `[[rules.radius.overrides]]` with neither a
`[rules.radius]` header, an inline `radius = { ... }` table under `[rules]`, nor
another `rules.radius` key is `config.invalid`,
because the rule would otherwise turn on for every file. Empty `paths`, a path
with `..` or a leading `/`, an invalid glob, and an unknown key are `config.invalid`
too. An override that applies to no scanned file, because its `paths` match none or
only files an earlier override already takes, is reported after the scan as
`override.unused` at `.despec.toml`, like `exception.unused`; while it remains,
`despec baseline` writes nothing.

### Breaking changes in 0.6.0

Three detection changes alter the counts of an existing project:

1. A `#` directly after a letter, digit, `_`, `/`, or `&` is no longer a color
   (see the source policies above), so fewer colors are reported.
2. A word ending in `:` is no longer a class, so an unquoted key such as
   `{ rounded: on }` no longer matches `classes`, and fewer classes are reported.
3. `classes` now matches the arguments of `@apply`: in CSS, Sass, and Less files,
   where it matched nothing before, and in markup and other files, where
   `@apply rounded-lg;` now matches `rounded-lg`, so more classes are reported.
   SCSS files, which were split into words like markup before, now match only
   `@apply` arguments too.

In a project with a baseline, run `despec baseline` after upgrading: lowered
counts make `despec check` fail with `baseline.stale` until the baseline is
lowered. New findings, which the third change can add, are never taken into an
existing baseline, so when there are any, delete the baseline and run
`despec baseline` again to record it from scratch.

## Development and releases

Run `cargo fmt --check`, `cargo test --locked`, and
`cargo clippy --locked --all-targets -- -D warnings`.
Tests cover legacy generated bodies, malformed input, nonwriting checks,
source scope, and exception behavior. Legacy reference outputs are test data;
only their first-line generation notice changes.

CI tests Linux and macOS. The release workflow builds the four targets listed
under Prebuilt binaries and smoke-tests `despec --version` on each target that
runs natively on its build machine. Pushing a `vX.Y.Z` tag builds that tag,
checks that it matches the `[package] version` in `Cargo.toml`, writes one
`SHA256SUMS` for all tarballs, and attaches the tarballs and `SHA256SUMS` to
the tag's GitHub Release, creating the release with generated notes if it does
not exist yet and replacing same-named assets if it does. Bump the version in
`Cargo.toml` before tagging; a mismatch fails the release job.

A manual run (`workflow_dispatch`) with the `tag` input set to an existing tag,
such as `v0.6.0`, builds that tag's source and attaches assets the same way,
which also fills in releases made before this workflow existed. A manual run
with `tag` left empty builds the selected branch and keeps the tarballs as
workflow artifacts only, as a dry run.
The project had no license declaration; this initial implementation adopts MIT.

Before a crates.io release, inspect `cargo package --list --locked` and run
`cargo publish --dry-run --locked`. In a worktree, first run `portool sync` and
`portool check`, then run these Cargo commands through `portool exec --`.
The package explicitly includes sources, tests, manifest, lockfile, README,
and license; generated local settings are excluded. A successful dry-run
validates packaging and compilation, not crate-name availability or publishing
permissions. Actual publication requires a separate authorized action.
