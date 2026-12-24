# Commit

## Frequency

- One commit per task step
- One commit per file

## Message

### Format

```
<Command>: <Subject, Description>
```

#### Command

```
<Type><Specifier[<Action><Modifier>]>
```

##### Type

- ` ` - Code
- `=` - Chore (minor/trivial tasks that don't affect code)
- `$` - Documentation
- `>` - Commands / Workflow

##### Specifier (Auxiliary Symbols)

###### Action

- `+` - Addition (including initial commits)
- `*` - Improvement (fixes to existing issues or improvements to functionality)
- `^` - Quality improvement (improvements to code representation or file structure)
- `-` - Removal

###### Modifier

- `?` - Experimental implementation
- `!` - Breaking change (affecting external usage)

#### Separator

`: `

- Require a space after the colon

#### Subject

- Up to 50 characters
- Lowercase by default
- Preserve the official capitalization of proper nouns, product names, and technical terms
- No period

#### Description

- No restrictions

### Example

```ini
$+: add `README.md` # docs
+: add arithmetic operations # feat
*: prevent division by 0 # fix
+: add linear functions # feat
*!: add a y-intercept to a linear function # fix
*: set default intercept # fix
+?: add memory feature # feat (experimental)
^: replace `if` with `switch` for arithmetic # refactor
^: split files # refactor
=*: fix comment typo # style
>+: add `-minify` option # build
>+: add caching # ci
```
