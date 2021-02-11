# Variables

Making variables in z is similar to variables in JavaScript. We use the `let` keyword to assign a value to a name. Due to limitations in my technical expertise, variable names can only include letters and are case sensitive.

There are a few datatypes in z so far. These include 64-bit integers, booleans, strings, and arrays. There is also a `null` type but that is not yet user accessible. To check the data type of a variable, we can use the built in function `type`. Lets assign some variables!

### Integers:
```
▷ let x = 10
▷ type(x)
INTEGER
```

### Booleans:
```
▷ let b = true
▷ type(b)
BOOLEAN
```

### Strings:
```
▷ let s = "I am a string!"
▷ type(s)
STRING
```

### Arrays:
```
▷ let a = [1, 2, 3, 4]
▷ type(a)
ARRAY
```

All of the included data types support being printed stringified with the `str` function and printed with the `print` function. Strings also support concatenation with the `+` operator.

```
▷ str(x) + " " + str(b) + " " + s + " " + str(a)
10 true string [1, 2, 3, 4]
```

Notice how we didn't need to convert `s` to a string for concatenation because it already was a string.