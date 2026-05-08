# Dodo Language Support

Official Visual Studio Code support for **Dodo**, a modern structured programming language built around expressive, readable, and type-safe syntax.

Dodo introduces unique language constructs such as:

- **Intents** → type contracts and coercion rules
- **Intentfaces** → behavioral requirements
- **Flocks** → object structures
- **Nests** → functions and methods
- Built-in validation, sorting, searching, and file operations

---

## Features

### Syntax Highlighting

Full syntax highlighting for `.dodo` files, including:

- Keywords (`intent`, `flock`, `nest`, `let`, `set`)
- Type constraints (`~SafeNum`)
- Operators
- Numbers
- Strings
- Comments
- Function declarations
- Object definitions

---

### Bracket Matching

Automatic pairing and matching for:

- `{}`
- `[]`
- `()`
- `""`

---

### File Recognition

Dodo files are automatically detected via:

```dodo
.dodo
```

---

### Custom File Icons

Includes dedicated Dodo file icons for quick recognition in the explorer.

---

## Example

```dodo
intent SafeNum {
    accepts: [float]
    coerce: string -> float if numeric : warn
}

nest add(a ~SafeNum, b ~SafeNum) {
    return a + b
}

print add(5, 10)
```

---

## Requirements

No additional setup required.

Simply install the extension and open any `.dodo` file.

---

## Extension Settings

This extension currently does not contribute custom settings.

Future versions may include:

- Dodo formatter options
- Custom linting rules
- Semantic token customization
- Dodo runtime integration

---

## Known Issues

Current limitations:

- No IntelliSense yet
- No autocomplete
- No formatter
- No debugger integration

These are planned for future releases.

---

## Release Notes

### 0.0.1

Initial release featuring:

- Syntax highlighting
- Language recognition
- Bracket matching
- File icons

---

## About Dodo

Dodo is an experimental programming language focused on:

- Readability
- Structural clarity
- Safe type coercion
- Expressive object modeling

Example constructs:

- `intent`
- `intentface`
- `flock`
- `nest`

---

**Build structured. Build expressive. Build with Dodo.**