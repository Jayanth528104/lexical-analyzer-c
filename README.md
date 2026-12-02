# Lexical Analyzer in C

A simple lexical analyzer (lexer) written in C. It reads a source file and
splits it into tokens, which is the first phase of a compiler.

## Features
- Recognizes keywords (`int`, `if`, `else`, `while`, `return`, ...)
- Recognizes identifiers and numeric constants
- Recognizes operators (`+ - * / = == < >` ...) and delimiters (`; , ( ) { }`)
- Ignores whitespace and comments (`//` and `/* */`)
- Reports invalid characters as lexical errors

## Tech Stack
- Language: C
- Compiler: GCC

## Getting Started

### Prerequisites
- GCC (or any C compiler)

### Build
```bash
gcc lexer.c -o lexer
```

### Run
```bash
./lexer input.c
```

## Example

**Input (`input.c`)**
```c
int a = 10;
if (a > 5) a = a + 1;
```

**Output**
```
KEYWORD      : int
IDENTIFIER   : a
OPERATOR     : =
NUMBER       : 10
DELIMITER    : ;
KEYWORD      : if
DELIMITER    : (
IDENTIFIER   : a
OPERATOR     : >
NUMBER       : 5
DELIMITER    : )
...
```

## Project Structure
```
lexical-analyzer-c/
├── lexer.c      # lexer source code
├── input.c      # sample input file
└── README.md
```

## How It Works
1. Read the input file character by character.
2. Skip whitespace and comments.
3. Group characters into a lexeme (word, number, or symbol).
4. Classify the lexeme as a keyword, identifier, number, operator, or delimiter.
5. Print the token, or report an error for invalid characters.

## Future Improvements
- Support string and character literals
- Track line numbers in error messages
- Feed the tokens to a parser

Author
M. K. Jayanth Kumar
C Programming | Embedded Systems Enthusiast

Developed as part of my C programming learning journey.
