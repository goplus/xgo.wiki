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

### 5. Text

**Syntax**: `ns._text`

**Notes**:
- Access typical data carried by nodes other than Attr
- Names starting with `_` are reserved for data access other than Attr
- Text is just one example; there can be other similar data types

**Special Cases**:
- If a child node name starts with `_`, quotes are required for access
- Example: `node."_text"` represents a child node named `_text`
- While `node._text` represents accessing the text content of the node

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
| Text access | `ns._text` | Access node text content |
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

// Get text content of element
doc.body.div._text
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

## Next Steps

1. Refine syntax specification details
2. Design and implement parser
3. Implement adapters for various data formats
4. Write test cases and documentation
5. Gather community feedback and iterate

## Conclusion

DQL provides XGo with a unified, powerful, and flexible query interface that simplifies operations on various structured data, improving development efficiency and code readability.