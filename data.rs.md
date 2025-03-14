`data.rs` functions as a global data file. It's meant to hold simple data (usually a `&str` or `f`/`i`/`u32` constant) every module should have access to.

# `SyntaxElements`
`SyntaxElements` is a `struct` that holds the names of syntax elements and keywords (`{`, `}`, `;`, `+`, etc.) in the form of `HasmMap`s, where the key is the descriptor/name of the syntax element and the associated value being the actual keyword the compiler needs to detect in the script
```
"integer":  "int",
"addition": "+"
```
This allows other components to retrieve syntax elements by name and family so if the syntax elements change for whatever reason, the conversion is much more painless.  

## Syntactic Element Family Structure
Each family of syntax elements has its own `HashMap`. Currently, there are four families the compiler can detect:
- type_names: keywords for each variable type
    - `int`, `float`
- math_symbols: arithmetic symbols to perform basic math
    - `+`, `-`, `/`, `*`
- comparison_symbols (*WORK IN PROGRESS*): symbols that return a boolean value through comparing two conditions
    - `>`, `<`
- assignment_symbols: symbols used in declaring variables, functions, and code bodies
    - `=`, `{`, `}`, `;`, `(`, `)`

## Associated 