## Domain-Specific Text Literals

XGo supports domain-specific text literals, which allow you to embed domain-specific languages directly in your code with syntax highlighting and type safety. This feature is inspired by Markdown code blocks but designed for seamless integration with XGo code.

### Syntax

```go
domainTag`text content`
```

For domain text literals with arguments:

```go
domainTag`> arg1, arg2, ...
  text content
`
```

### Built-in Domain Text Formats

#### Text Processing Language (tpl)

A grammar-based language for text processing that offers a more readable and maintainable alternative to regular expressions. For more details, see [[tpl/README.md](https://claude.ai/tpl/README.md)](../tpl/README.md).

```go
cl := tpl`expr = INT % ("+" | "-")`!
echo cl.parseExpr("1+2-3", nil)
```

#### JSON

```go
echo json`{"a":1, "b":2}`
```

#### XML

```go
echo xml`<a>1</a>`
```

#### CSV

```go
echo csv`a,b`
```

#### HTML

```go
import "golang.org/x/net/html"

echo html`<html><body><h1>hello</h1></body></html>`
```

#### Regular Expressions

```go
re := regexp`^[a-z]+\[[0-9]+\]$`!
echo re.matchString("adam[23]")
```

### How It Works

Each domain text literal is essentially a function call to a `New()` function in the corresponding package. For example, `json`{...}`` is equivalent to calling `json.New(...)`.

### Extensibility

You can add support for custom domain text formats by creating a package with a global `func New(string)` function. This makes the system highly extensible for your specific needs.
