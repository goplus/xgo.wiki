XGo's domain-specific text literals provide a powerful way to embed specialized languages directly into your code with full syntax highlighting and type safety. This feature bridges the gap between general-purpose programming and domain-specific needs, making your code more expressive and maintainable.

## Overview

Domain-specific text literals allow you to write inline code in specialized formats—such as JSON, XML, regular expressions, or custom DSLs—without sacrificing the benefits of compile-time checking and editor support.

**Basic syntax:**

```go
result := domainTag`content`
```

**With parameters:**

```go
result := domainTag`> param1, param2
content
`
```

The `!` suffix forces error handling, causing a panic if parsing fails—useful for literals you expect to always be valid.

## Design Inspiration

This syntax is inspired by **Markdown's code blocks**. Just as Markdown uses triple backticks with a language identifier (` ```json`) to denote code blocks in a specific language, XGo's domain-specific literals use a similar pattern—a tag followed by backticks—to embed domain-specific content directly in your code. This familiar syntax makes the feature intuitive for developers already comfortable with Markdown while bringing the same clarity and language-specific semantics to your programming workflow.

## Core Benefits

- **Type Safety**: Catch errors at compile time rather than runtime
- **Syntax Highlighting**: Full editor support for embedded languages
- **Readability**: Keep domain-specific code inline where it's used
- **Maintainability**: Easier to update and refactor than string concatenation
- **Tooling Support**: Enables semantic understanding by XGo tools like formatters and IDEs

## Built-in Formats

XGo natively supports the following domain text literals. Except for `tpl`, all built-in DTLs are located under the `encoding` directory, with the directory name matching the DTL name.

### Text Processing Language (tpl)

A grammar-based alternative to regular expressions that emphasizes clarity and composability. Ideal for defining parsers and text processors.

```go
grammar := tpl`
expr = term % ("+" | "-")
term = INT % ("*" | "/")
`!

result := grammar.parseExpr("10+5*2", nil)
echo result
```

Learn more in the [TPL documentation](../tpl/README.md).

### JSON (`encoding/json`)

Parse and validate JSON structures inline. The result is a DOM that supports DQL query operations:

```go
config := json`{
	"server": "localhost",
	"port": 8080,
	"features": ["auth", "logging"]
}`!

echo config.port

// DQL queries work directly on the DOM
for feature in config.features.* {
	echo feature.$value
}

// Deep search for any "host" key anywhere in the structure
host := config.**.$host
```

### YAML (`encoding/yaml`)

Parse YAML documents inline. Like JSON, the result is a DOM that supports DQL queries:

```go
cfg := yaml`
server:
  host: localhost
  port: 8080
features:
  - auth
  - logging
`!

echo cfg.server.$port

for f in cfg.features.* {
	echo f.$value
}
```

### XML (`encoding/xml`)

Work with XML documents directly. The result is a DOM supporting DQL queries:

```go
doc := xml`

	
		localhost
		5432
	

`!

// Navigate with DQL
host := doc.configuration.database.host.$text
port := doc.configuration.database.port.$text
echo host, port

// Deep search
for node in doc.**.$port {
	echo node
}
```

### CSV (`encoding/csv`)

Define tabular data inline:

```go
data := csv`
name,age,city
Alice,30,NYC
Bob,25,SF
`!

for row in data.* {
	echo row.$name, row.$age, row.$city
}
```

### HTML (`encoding/html`)

Embed and parse HTML documents. No external import is required. The result is a DOM that supports full DQL traversal:

```go
page := html`

	
		Welcome
		Domain-specific literals in action
		
			XGo
			GitHub
		
	

`!

// Print all hyperlink URLs
for a in page.**.a {
	if url := a.$href; url != "" {
		echo url
	}
}

// Collect text from all paragraphs
texts := [p.text for p in page.**.p]

// Find a specific element by class
intro := page.**.*@($class == "intro")._one
echo intro.text
```

You can also parse an HTML file from disk:

```go
import "os"
import "github.com/goplus/xgo/dql/html"

doc := html.source(os.Args[1])

for a in doc.**.a {
	if url := a.$href; url != "" {
		echo url
	}
}
```

### Regular Expressions (`encoding/regexp` and `encoding/regexposix`)

Define regex patterns with improved readability. XGo supports both standard and POSIX regex:

```go
pattern := regexp`^[a-z]+\[[0-9]+\]$`!

if pattern.matchString("item[42]") {
	echo "Match found"
}

// POSIX variant
posixPattern := regexposix`[[:alpha:]]+`!

matches := posixPattern.findAllString("hello world 123", -1)
echo matches
```

### Go AST (`encoding/golang`)

Parse Go source code inline into an AST DOM. This allows you to inspect and query the syntax tree using DQL:

```go
src := golang`
package main

import "fmt"

func main() {
	fmt.Println("Hello, World!")
}
`!

// Find all import paths
for spec in src.**.importSpec {
	echo spec.$path
}

// Find all function declarations
for fn in src.**.funcDecl {
	echo fn.$name
}

// Find all call expressions
for call in src.**.callExpr {
	echo call.fun.$name
}
```

### XGo AST (`encoding/xgo`)

Parse XGo source code inline into an AST DOM. Useful for tools that inspect or transform XGo code:

```go
src := xgo`
x, y := "Hi", 123
echo x
print y
`!

// Find all expression statements
stmts := src.shadowEntry.body.list.*@(self.class == "ExprStmt")

// Extract function names from call expressions
for fn in stmts.x@(self.class == "CallExpr").fun@(self.class == "Ident") {
	echo fn.$name
}

// Deep search for all string literals
for lit in src.**.*@(self.class == "BasicLit" && $kind == "STRING") {
	echo lit.$value
}
```

### File System (`encoding/fs`)

Walk and query the file system using DQL. Unlike other DTLs, `fs` produces a **NodeSet directly** rather than a single-root DOM, making it immediately iterable:

```go
// fs`.` is a NodeSet containing the current directory
for e in fs`.`.**.file.match("*.xgo") {
	echo e.path
}

// Walk a specific directory
for e in fs`/path/to/project`.**.file.match("*.go") {
	echo e.path, e.size
}

// Find all subdirectories
for d in fs`.`.**.dir {
	echo d.path
}

// Collect all XGo source file names
names := [f.$name for f in fs`.`.**.file@match("*.xgo", $name)]

// Filter by multiple criteria
for f in fs`.`.**.file {
	if f.$size.int?:0 > 1024 {
		echo f.path, "is larger than 1KB"
	}
}
```

Note that `fs\`.`` is the entry point and represents a NodeSet containing the specified path, so you can immediately chain DQL operations like `.**`, `.file`, `.dir`, and `.match(...)` on it without any conversion.

## DOM and DQL Integration

Many DTLs produce a **DOM** (Document Object Model) when parsed: `json`, `yaml`, `xml`, `golang`, `xgo`, and `html` all fall into this category. While these DOMs are not DQL `NodeSet` types per se, they behave as single-root NodeSets for the purposes of DQL queries. This means you can use DQL traversal operations directly on any DTL result without explicit conversion:

```go
// Works on JSON DOM
doc := json`{"users": [{"name": "Alice"}, {"name": "Bob"}]}`!
for user in doc.users.* {
	echo user.$name
}

// Works on XML DOM
cfg := xml``!
for item in cfg.root.* {
	echo item.$id
}

// Works on XGo AST DOM
src := xgo`x := 42; echo x`!
for node in src.** {
	echo node.class
}
```

The special case is `fs`, whose literal result is already a NodeSet (not a single-root DOM), so it supports the full DQL interface including enumeration without any wrapping.

Supported DQL operations on DTL DOMs include:

| Operation | Syntax |
|---|---|
| Direct child | `dom.name` |
| All direct children | `dom.*` |
| All descendants named `x` | `dom.**.x` |
| All descendants | `dom.**.*` |
| Index access | `dom[n]` |
| Filter by name | `dom@name` |
| Filter by expression | `dom@(expr)` |
| Attribute access | `dom.$attr` |
| Method call | `dom.method()` |

For full DQL documentation, see [DQL - DOM Query Language](./dql/README.md).

## Implementation Details

Domain text literals compile to function calls to the corresponding package's `New()` function. For example:

```go
json`{"key": "value"}`
// Compiles to:
json.New(`{"key": "value"}`)
```

This design keeps the feature simple while allowing seamless integration with existing Go packages. The `domainTag` represents a package that must have a global `func New(string)` function with any return type.

## Creating Custom Formats

Extend XGo with your own domain-specific languages by implementing a package with a global `New(string)` function:

```go
// Package sql provides SQL query literals
package sql

type Query struct {
	text string
}

func New(query string) (*Query, error) {
	// Validate and parse SQL
	if err := validateSQL(query); err != nil {
		return nil, err
	}
	return &Query{text: query}, nil
}
```

**Usage:**

```go
import "myproject/sql"

query := sql`
SELECT id, name, email 
FROM users 
WHERE active = true
`!
```

## Beyond Syntactic Sugar

Domain text literals offer more than just convenient syntax. They enable XGo tooling to understand the semantics of these embedded texts rather than treating them as ordinary strings. This semantic understanding enables:

- **Code formatters** like `xgo fmt` to format both XGo code and supported domain texts simultaneously
- **IDE plugins** to provide syntax highlighting and advanced features for recognized domain texts
- **Static analysis tools** to validate domain-specific content at build time
- **Documentation generators** to extract and document embedded domain content

## Best Practices

1. **Use the `!` suffix for static literals** that should always be valid—this catches errors early
2. **Handle errors explicitly for dynamic content** that might fail validation
3. **Keep literals focused** on their domain—avoid mixing concerns
4. **Leverage syntax highlighting** by configuring your editor for the embedded languages
5. **Document custom formats** clearly to help other developers understand their usage
6. **Use `_all` for repeated DQL queries** over the same DOM to avoid redundant parsing

## Error Handling

Without the `!` suffix, domain literals return an error that you can handle:

```go
query, err := sql`SELECT * FROM ${table}`
if err != nil {
	return fmt.Errorf("invalid query: %w", err)
}
```

With the `!` suffix, invalid literals cause a panic:

```go
// This panics if the JSON is malformed
data := json`{"invalid": }`!
```

---

## Historical Background

The journey of domain text literals in XGo began with a [community proposal in early 2024](https://github.com/goplus/xgo/issues/1770) suggesting adding JSX syntax support to XGo. While JSX has gained widespread adoption in frontend development, particularly in React-based applications, the immediate benefits of building JSX syntax directly into XGo weren't immediately clear, causing the proposal to be temporarily shelved.

The turning point came when XGo needed to support [TPL (Text Processing Language)](../tpl/README.md) syntax for the [XGo Mini Spec](spec-mini.md) project. This necessity prompted a reconsideration of how XGo should handle domain-specific notations more broadly.

### The Philosophy Behind Domain Text Literals

A common understanding in programming language design suggests that **Domain-Specific Languages (DSLs)** often struggle to compete with general-purpose languages. However, this perspective overlooks the fact that numerous domain languages exist and thrive in specialized contexts:

- **Interface description**: HTML, JSX
- **Configuration and data representation**: JSON, YAML, CSV
- **Text syntax representation**: EBNF-like grammar (including TPL syntax), regular expressions
- **Document formats**: Markdown, DOCX, HTML

What distinguishes these domain languages is that they aren't Turing-complete. They lack the full capabilities of general-purpose languages, such as I/O operations, function definitions, and comprehensive flow control structures.

Rather than competing with general-purpose languages, these domain languages typically complement them. Most mainstream programming languages either officially support or have community-built libraries to interact with these domain languages.

This complementary relationship led to the term "**Domain Text Literals**" rather than "**Domain-Specific Languages**", emphasizing their role as specialized text formats that can be embedded within general-purpose code.

### Syntax Evolution

After considerable deliberation on how XGo should support domain text literals, inspiration came from Markdown's code block syntax. Initially, there was consideration to make XGo's domain text syntax identical to Markdown's. However, this would have prevented XGo code from being embedded as a domain text within Markdown documents, potentially reducing interoperability between XGo and Markdown. After careful consideration, the current syntax was chosen to ensure optimal compatibility while maintaining the familiar, intuitive pattern that developers already know from Markdown.

---

Domain-specific text literals make XGo uniquely suited for projects that need to work with multiple specialized formats. By treating domain-specific languages as first-class citizens, XGo helps you write cleaner, safer, and more maintainable code.
