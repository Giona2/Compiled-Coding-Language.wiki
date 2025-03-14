The `main.rs` file is the most simplistic file in this project, as it's designed only to tell the other modules what to do, in what order, and what information it should work with.

# Steps of Operation
## The Optimizer
It first calls the `optimizer` which formats the raw text into a formatted, flattened list that separates each important word/char into their own element in the list
```custom
int i = 0 ;
```
and
```custom
int i=0;
```
would both become
```rust
vec!["int", "i", "=", "0", ";"]
```
## The Tokenizer
The output from the `optimizer` (the flattened, formatted list) is given to the `tokenizer` to convert the script into a series of tokens.

## The Assembler
Then, the token tree taken from the `tokenizer` is given to the `assembler` who converts each token into its assembly equivalent. The output of the `assembler` is a `Vec<String>` representing each line/instruction in the outputted assembly script.

## Assembling the Outputted Assembly Script
Finally, the list of lines/instructions is used to create the final assembly file. This file will then be compiled using `NASM` and `ld` to get the final executable