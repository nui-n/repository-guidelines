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

- `*` - Modification
- `^` - Quality improvement
- `+` - Addition (including initial commits)
- `-` - Removal

###### Modifier

- `?` - Experimental implementation
- `!` - Breaking change

#### Separator

`: `

- Require a space after the colon

#### Subject

- Up to 50 characters
- Lowercase
- No period

#### Description

- No restrictions

### Example

```ini
$+: add `README.md` # docs
+!: add arithmetic operations # feat
*: fix to prevent division by 0 # fix
+!: add linear functions # feat
*!: add a y-intercept to a linear function # fix
*: set default intercept # fix
+?: add memory feature # feat (experimental)
^: replace `if` with `switch` for arithmetic # refactor
^!: split into modules # refactor
=*: fix comment typo # style
>+: add `-minify` option # build
>+: add caching # ci
```
