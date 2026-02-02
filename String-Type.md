Strings in XGo are sequences of characters used to represent text. They are one of the most commonly used data types in programming.

## String Basics

In XGo, strings are declared and used as follows:

```go
name := "Bob"
echo name.len  // 3
echo name[0]   // 66 (ASCII value of 'B')
```

String properties:
- `.len` returns the length of the string in bytes
- Indexing returns the byte value at that position

## String Literals and Escape Sequences

XGo supports various escape sequences for special characters:

```go
// Octal escape notation \### where # is an octal digit
echo "\141a"   // aa

// Unicode can be specified as \u#### where # is a hex digit
// It will be converted internally to its UTF-8 representation
echo "\u2605"  // ★
```

Common escape sequences:
- `\n` - newline
- `\t` - tab
- `\\` - backslash
- `\"` - double quote
- `\###` - octal character code
- `\u####` - Unicode character (4 hex digits)

## String Immutability

String values are immutable in XGo. Once created, you cannot modify individual characters:

```go failcompile
s := "hello 🌎"
s[0] = `H` // Error: not allowed
```

To modify a string, you must create a new one.

## String Indexing and Slicing

### Indexing

Indexing a string returns a `byte`, not a `rune` or another `string`:

```go
name := "Bob"
echo name[0]   // 66 (byte value)
echo name[1]   // 111
```

### Slicing

You can extract substrings using slice notation:

```go
name := "Bob"
echo name[1:3] // ob
echo name[:2]  // Bo
echo name[2:]  // b

s := "Hello, World!"
echo s[0:5]    // Hello
echo s[:5]     // Hello (start defaults to 0)
echo s[7:]     // World! (end defaults to string length)
echo s[-6:]    // World! (negative index counts from end)
```

Slicing syntax:
- `s[start:end]` - from index `start` to `end` (exclusive)
- `s[:end]` - from beginning to `end`
- `s[start:]` - from `start` to end of string
- `s[-n:]` - last `n` characters

## String Conversion

Strings can be easily converted to integers:

```go
s := "12"
a, err := s.int    // Returns value and error
b := s.int!        // Panics if s isn't a valid integer
```

Converting integers to strings:

```go
age := 10
echo "age = " + age.string  // age = 10
```

## String Operators

### Concatenation

Use the `+` operator to concatenate strings:

```go
name := "Bob"
bobby := name + "by"
echo bobby // Bobby

s := "Hello "
s += "world"
echo s // Hello world
```

### Type Consistency

XGo operators require values of the same type on both sides:

```go failcompile
age := 10
echo "age = " + age // Error: not allowed
```

You must convert `age` to a string:

```go
age := 10
echo "age = " + age.string  // age = 10
```

## String Interpolation

XGo supports string interpolation using `${expression}` syntax:

```go
age := 10
echo "age = ${age}"  // age = 10
```

Complex interpolation example:

```go
host := "example.com"
page := 0
limit := 20
echo "https://${host}/items?page=${page+1}&limit=${limit}"
// Output: https://example.com/items?page=1&limit=20

echo "$$"  // Outputs: $ (escaped dollar sign)
```

## String Methods

XGo provides built-in methods for common string operations:

### Case Conversion

```go
echo "Hello".toUpper()  // HELLO
echo "Hello".toLower()  // hello
echo "hello world".capitalize()  // Hello World
```

### String Repetition

```go
echo "Go+".repeat(3)  // Go+Go+Go+
```

### String Replacement

```go
echo "Hello".replaceAll("l", "L")  // HeLLo
```

### Joining and Splitting

```go
// Join a list of strings
fruits := ["apple", "banana", "cherry"]
echo fruits.join(",")  // apple,banana,cherry
echo fruits.join("")   // applebananacherry

// Split a string
subjects := "Math-English-Science-History"
echo subjects.split("-")  // [Math English Science History]
```

## Characters and Bytes

In XGo, strings can be traversed by character (`rune`) or by byte. This is especially important when working with non-ASCII characters like Chinese characters:

### Iterating by Character (Rune)

```go
s := "你好Go+"
for c in s {
    echo c
}
// Output:
// 你
// 好
// G
// o
// +
```

### Iterating by Byte

```go
s := "你好Go+"
for i := 0; i < len(s); i++ {
    echo s[i]
}
// Outputs byte values
// Non-ASCII characters will appear as multiple bytes (UTF-8 encoding)
```

### Important Notes

**⚠️ Warning:** When working with non-ASCII characters (such as Chinese, emojis, etc.), be aware that:
- One character may consist of multiple bytes
- `len(s)` returns the byte length, not the character count
- Indexing returns bytes, which may be part of a multi-byte character
- Use character iteration (`for c in s`) when you need to process individual characters

**Example:**

```go
s := "你好"
echo s.len     // 6 (bytes, not characters)
echo s[0]      // Byte value (part of first character)
```

<h5 align="right"><a href="#table-of-contents">⬆ back to toc</a></h5>

---

## Practice Exercise

Using the string methods learned above, create a program that:
1. Takes your name
2. Converts it to uppercase
3. Repeats it 3 times
4. Separates each repetition with a "-"

```go
name := "alice"
result := name.toUpper().repeat(3)
// Or using join:
names := [name.toUpper(), name.toUpper(), name.toUpper()]
echo names.join("-")  // ALICE-ALICE-ALICE
```