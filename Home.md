# Welcome!

## About
The zlang interpreter is a bit of a research project for me. In March 2020, I got into an argument with my engineering professor about why MATLAB was not a real language. He told me to "go make a better one," so I've spent the last year learning how assemblers, compilers, and interpreters worked. I wanted to create a compiler for z but I figured it would be easier to create an interpreter first, just to nail down the language I wanted to create. Thats what this project is. It's a stepping stone to the eventual compiled language!

## The interpreter
Currently, the language resembles a mashup of C, JavaScript, and Python. I attempted to pick out what I liked from each and smush them together!

```
// Variables
let x = 1;
let y = 2;
let z = x + y - x * y / x

// Conditionals
if (y > x) {
    print(y, "is greater than", x);
} else {
    if (y <= x) {
        print(y, "is less than or equal to", x);
    }
}

// Functions & closures
let newAdder = fn(num) {
    fn(x) {
        x + num;
    }
}
```