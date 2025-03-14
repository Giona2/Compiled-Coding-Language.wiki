The `main.rs` file is the most simplistic file in this project, as it's designed only to tell the other modules what to do, in what order, and what information it should work with.

# Steps of Operation
## 1. The Optimizer
It first calls the `optimizer` which formats the raw text into a formatted list that separates each important word/char into their own element in the list
```rust
vec![]
```