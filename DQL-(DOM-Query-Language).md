This proposal aims to introduce DQL (DOM Query Language) into XGo, a universal DOM query syntax. DQL provides a unified query interface applicable to various structured data formats and tree structures.

## Scope

DQL is designed as a universal query language, applicable to but not limited to:

- JSON
- YAML
- HTML
- XML
- Go AST
- XGo AST
- File System
- Other tree-structured data

## Quick Reference

The language involves the following core concepts:

* **NodeSet**: Node set (`ns NodeSet`). Both input and output of Query operations are NodeSet. The initial query node set typically contains only the root node, referred to as `doc NodeSet`.
* **Child**: Child nodes. Nodes form a tree structure through parent-child relationships. Child nodes can be accessed via `ns.name` syntax. Node names may contain `-`, accessed via `ns."elem-name"`. Wildcard syntax (`ns.*`) selects any child node. Use `ns.**.name` to query nodes named `name` at any level within the `ns` subtree. Index access `ns.index` for list/array nodes (e.g., `users.0` for the first user).
* **Select**: Node filtering. Syntax: `ns@cond`. Example: `user@($age! < 18)` filters all users under 18 years old. Conditions can be:
  - `fn(args)` // Function call returning bool
  - `(condExpr)` // Parenthesized expression
  - `name` or `"elem-name"` // Pass node name to select only nodes with that name
* **Attr**: Attributes (data carried by the node itself). Accessed via `ns.$name` syntax, which returns `(val, err)`. Supports XGo error handling operators: `$attr!` (panic if err), `$attr?:defVal` (use default value if err). Returns the attribute value from the **first node** in the NodeSet. For multiple nodes, use list comprehension: `[n.$attr! for n in ns]`. Attribute names may contain `-`, accessed via `ns.$"attr-name"`.
* **Method**: Methods (general mechanism for accessing node data beyond attributes). General syntax: `ns._method(args)`. In specific DOMs where method names don't conflict with child node names, the `_` prefix can be omitted (e.g., `node.text` instead of `node._text` in HTML DOM). Combined with XGo's feature of omitting `()` in function calls, `text` or `_text` becomes a special case (equivalent to `Text()` or `XGo_text()`). Examples include `text`, `value`, `count`, etc. (or `_text`, `_value`, `_count`, in general form). Methods operate on the **first node** in the NodeSet. If a child node name starts with `_`, use quotes to access it, e.g., `node."_text"` represents a child node named `_text`, while `node._text` calls the method.

## Core Concepts

### 1. NodeSet

**Definition**: `ns NodeSet`

- Both input and output of Query operations are NodeSet
- Initially, the node set typically contains only the root node (referred to as `doc NodeSet`)
- All query operations are performed on node sets

### 2. Child Nodes

**Syntax**: 

- **Basic access**: `ns.name`
  - Access child nodes through parent-child relationships
  
- **Index access**: `ns.index`
  - Access child nodes by index for list/array nodes
  - Example: `users.0` represents the first user (0-based indexing)
  - Similar semantics to name-based access, but for ordered collections
  
- **Names with hyphens**: `ns."elem-name"`
  - Use quotes when node names contain `-`
  
- **Wildcard**: `ns.*`
  - Select any child node
  
- **Deep query**: `ns.**.name`
  - Query nodes named `name` at any level within the `ns` subtree

**Notes**:
- Nodes form a tree structure through parent-child relationships
- Node names may contain `-` characters
- List/array nodes use index-based access with 0-based indexing

### 3. Select (Node Filtering)

**Syntax**: `ns@cond`

**Example**: 
```
user@($age! < 18)
```
Filters all users under 18 years old

**Condition Types**:

1. **Function call**: `fn(args)`
   - Function call that returns bool
   
2. **Expression**: `(condExpr)`
   - Conditional expression wrapped in parentheses
   
3. **Name matching**: `name` or `"elem-name"`
   - Pass node name instead of a bool expression
   - Selects only nodes with the corresponding name

### 4. Attr (Attributes)

**Syntax**: `ns.$name`

**Semantics**:
- `ns.$attr` returns `(val, err)` - the value of attribute `attr` from the **first node** in the NodeSet `ns`, along with an error if the attribute doesn't exist or cannot be accessed on that first node
- Data access always operates on the first node only, regardless of whether that node has the requested attribute
- If `ns` contains multiple nodes, only the first node is considered
- To get attributes from all nodes in the set, use list comprehension: `[n.$attr! for n in ns]`

**Error Handling**:
DQL integrates with XGo's error handling operators:
- `$attr!` - Panic if error occurs (equivalent to `panic if err`)
- `$attr?:defVal` - Return `defVal` if error occurs (equivalent to `defVal if err else val`)
- `$attr` - Return `(val, err)` tuple for manual handling

**Examples**:
```go
// Get the name attribute with error handling (from first node)
doc.users.*.$name       // Returns (val, err) from first node
doc.users.*.$name!      // Returns val from first node, panics if error
doc.users.*.$name?:"Unknown"  // Returns val from first node, or "Unknown" if error

// Get name attributes of all users
[user.$name! for user in doc.users.*]  // Panics on any error
[user.$name?:"N/A" for user in doc.users.*]  // Uses default for errors
```

**Notes**:
- Access data carried by the node itself
- Attribute names may contain `-`, use quotes in this case: `ns.$"attr-name"`
- Attributes are node metadata
- Always operates on the first node in the NodeSet, even if that node doesn't have the attribute
- Error handling is essential when attributes may not exist on the first node

### 5. Method

**Syntax**: `ns._method(args)` (general form) or `ns.method(args)` (in specific DOMs)

**Semantics**:
- Methods operate on the **first node** in the NodeSet `ns`
- If `ns` contains multiple nodes, only the first node's method is called
- To call methods on all nodes, use list comprehension: `[n.method(args) for n in ns]`

**Notes**:
- Methods are a general mechanism for accessing node data beyond attributes
- In the general form, all methods are accessed with the `_method` syntax pattern
- Names starting with `_` are reserved for method access in the general case
- **Domain-specific optimization**: In specific DOMs where method names don't conflict with child node names, the `_` prefix can be omitted
  - Example: In HTML DOM, use `node.text` instead of `node._text` to access text content
  - This makes queries more natural and concise when the context is clear
- Combined with XGo's feature of omitting `()` in function calls, `text` or `_text` becomes a special case (equivalent to `Text()` or `XGo_text()`)
- Examples of methods: `text`, `value`, `count`, etc. (or `_text`, `_value`, `_count` in general form)

**Special Cases**:
- If a child node name starts with `_`, quotes are required for access
- Example: `node."_text"` represents a child node named `_text`
- While `node._text` represents calling the `_text` method on the node
- Method calls can omit parentheses: `node.text` is equivalent to `node.Text()`
- The choice between `method` and `_method` depends on the specific DOM implementation

## Syntax Rules Summary

| Operation | Syntax | Description |
|-----------|--------|-------------|
| Child node access | `ns.name` | Access normal child nodes |
| Index access | `ns.index` | Access child nodes by index (0-based) |
| Special character nodes | `ns."elem-name"` | Node names with `-` or other special characters |
| Wildcard | `ns.*` | Select all child nodes |
| Deep query | `ns.**.name` | Query at any level |
| Node filtering | `ns@cond` | Conditional filtering of nodes |
| Attribute access | `ns.$name` | Access node attributes (first node only, returns `(val, err)`) |
| Attribute with panic | `ns.$name!` | Access attribute from first node, panic if error |
| Attribute with default | `ns.$name?:defVal` | Access attribute from first node, use `defVal` if error |
| Special attributes | `ns.$"attr-name"` | Attributes with special characters |
| Method access | `ns._method(args)` or `ns.method(args)` | Call node methods on first node (general or domain-specific) |
| Special child nodes | `ns."_text"` | Access child node named `_text` |

## Query Examples

### Example 1: JSON Query

```go
// Select all users
doc.users.*

// Select first user by index
doc.users.0

// Get first user's name (with error handling)
doc.users.*.$name       // Returns (val, err) from first node in the set
doc.users.*.$name!      // Returns val from first node, panics if error
doc.users.*.$name?:"Unknown"  // Returns val from first node or "Unknown" if error

// Get third user's name specifically
doc.users.2.$name!

// Get all users' names (list comprehension with error handling)
[user.$name! for user in doc.users.*]
[user.$name?:"N/A" for user in doc.users.*]

// Select users under 18
doc.users.*@($age!.int! < 18)

// Select users named john
doc.users.*@($name! == "john")

// Get ages of all users under 18
[user.$age! for user in doc.users.*@($age!.int! < 18)]
```

### Example 2: XML/HTML Query

```go
// Select all div elements
doc.**.div

// Get text content via method (operates on first div only)
doc.body.div.text! // only get text of first div
[div.text! for div in doc.body.div] // get text of all div

// Get attribute from first matching element (with error handling)
doc.**.a.$href       // Returns (val, err) from first node
doc.**.a.$href!      // Returns val from first node, panics if error
doc.**.a.$href?:"#"  // Returns val from first node or "#" if error

// Get attributes from all matching elements
[a.$href! for a in doc.**.a]  // Panics on any error
[a.$href?:"#" for a in doc.**.a]  // Uses "#" as default

// Call method (operates on first node only)
doc.**.a.parentN(3)

// In HTML DOM, these work without _ prefix since there's no conflict
```

### Example 3: File System Query

```
// List all files
root.**.file

// List all directories
root.**.dir

// Find all .go files
root.**.file@match("*.go", $name!)

// Get names of all .go files (with error handling)
[f.$name! for f in root.**.file@match("*.go", $name!)]
[f.$name?:"unknown" for f in root.**.file@match("*.go", $name!)]
```

## Implementation Considerations

1. **Type Safety**: Ensure type safety of query results
2. **Performance Optimization**: Optimize deep queries and large node sets
3. **Error Handling**: Provide clear error messages and debugging support. Integrate seamlessly with XGo's error handling operators (`!` and `?:`)
4. **Extensibility**: Support custom functions and operators
5. **Compatibility**: Integration with existing XGo syntax and toolchain
6. **Domain-Specific Adaptations**: Allow DOM implementations to optimize method syntax (e.g., using `text` instead of `_text` in HTML DOM when there's no naming conflict)
7. **First-node Semantics**: All data access operations (attributes and methods) operate exclusively on the first node in the NodeSet. This provides consistent, predictable behavior and requires explicit iteration (e.g., list comprehension) when multi-node access is needed.
8. **Error Propagation**: Ensure proper error propagation in list comprehensions and nested queries

## Conclusion

DQL provides XGo with a unified, powerful, and flexible query interface that simplifies operations on various structured data, improving development efficiency and code readability. The first-node semantics for all data access operations ensures predictable behavior and encourages explicit handling of multi-node scenarios through list comprehensions.
