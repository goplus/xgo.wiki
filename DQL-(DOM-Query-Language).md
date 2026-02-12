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
* **Select**: Node filtering. Syntax: `ns@cond`. Example: `user@($age < 18)` filters all users under 18 years old. Conditions can be:
  - `fn(args)` // Function call returning bool
  - `(condExpr)` // Parenthesized expression
  - `name` or `"elem-name"` // Pass node name to select only nodes with that name
* **Attr**: Attributes (data carried by the node itself). Accessed via `ns.$name` syntax. Attribute names may contain `-`, accessed via `ns.$"attr-name"`.
* **Method**: Methods (general mechanism for accessing node data beyond attributes). General syntax: `ns._method`. In specific DOMs where method names don't conflict with child node names, the `_` prefix can be omitted (e.g., `node.text` instead of `node._text` in HTML DOM). Combined with XGo's feature of omitting `()` in function calls, `text` or `_text` becomes a special case (equivalent to `text()` or `_text()`). Examples include `text`, `value`, `count`, `type`, etc. (or `_text`, `_value`, `_count`, `_type` in general form). If a child node name starts with `_`, use quotes to access it, e.g., `node."_text"` represents a child node named `_text`, while `node._text` calls the method.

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
user@($age < 18)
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

**Notes**:
- Access data carried by the node itself
- Attribute names may contain `-`, use quotes in this case: `ns.$"attr-name"`
- Attributes are node metadata

### 5. Method

**Syntax**: `ns._method` (general form) or `ns.method` (in specific DOMs)

**Notes**:
- Methods are a general mechanism for accessing node data beyond attributes
- In the general form, all methods are accessed with the `_method` syntax pattern
- Names starting with `_` are reserved for method access in the general case
- **Domain-specific optimization**: In specific DOMs where method names don't conflict with child node names, the `_` prefix can be omitted
  - Example: In HTML DOM, use `node.text` instead of `node._text` to access text content
  - This makes queries more natural and concise when the context is clear
- Combined with XGo's feature of omitting `()` in function calls, `text` or `_text` becomes a special case (equivalent to `text()` or `_text()`)
- Examples of methods: `text`, `value`, `count`, `type`, etc. (or `_text`, `_value`, `_count`, `_type` in general form)

**Special Cases**:
- If a child node name starts with `_`, quotes are required for access
- Example: `node."_text"` represents a child node named `_text`
- While `node._text` represents calling the `_text` method on the node
- Method calls can omit parentheses: `node.text` is equivalent to `node.text()`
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
| Attribute access | `ns.$name` | Access node attributes |
| Special attributes | `ns.$"attr-name"` | Attributes with special characters |
| Method access | `ns._method` or `ns.method` | Call node methods (general or domain-specific) |
| Special child nodes | `ns."_text"` | Access child node named `_text` |

## Query Examples

### Example 1: JSON Query
```
// Select all users
doc.users.*

// Select first user by index
doc.users.0

// Select third user's name
doc.users.2.$name

// Select users under 18
doc.users.*@($age < 18)

// Get name attribute of a specific user
doc.users.john.$name

// Deep query all email fields
doc.**.email
```

### Example 2: XML/HTML Query
```
// Select all div elements
doc.*.div

// Select elements with class "container"
doc.*@($class == "container")

// Get text content via method (no _ prefix in HTML DOM)
doc.body.div.text

// Call other methods
doc.body.div.value

// In HTML DOM, these work without _ prefix since there's no conflict
```

### Example 3: File System Query
```
// List all files
root.*

// Find all .go files
root.**.*@(name("*.go"))

// Get file size
root.dir.file.$size
```

## Implementation Considerations

1. **Type Safety**: Ensure type safety of query results
2. **Performance Optimization**: Optimize deep queries and large node sets
3. **Error Handling**: Provide clear error messages and debugging support
4. **Extensibility**: Support custom functions and operators
5. **Compatibility**: Integration with existing XGo syntax and toolchain
6. **Domain-Specific Adaptations**: Allow DOM implementations to optimize method syntax (e.g., using `text` instead of `_text` in HTML DOM when there's no naming conflict)

## Next Steps

1. Refine syntax specification details
2. Design and implement parser
3. Implement adapters for various data formats
4. Write test cases and documentation
5. Gather community feedback and iterate

## Conclusion

DQL provides XGo with a unified, powerful, and flexible query interface that simplifies operations on various structured data, improving development efficiency and code readability.