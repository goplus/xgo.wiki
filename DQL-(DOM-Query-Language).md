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
* **Attr**: Attributes (data carried by the node itself). Two versions available (similar to `map[index]`):
  - **Dual-value**: `val, err := ns.$name` - explicit error handling
  - **Single-value**: `val := ns.$name` - defaults to zero value on error (equivalent to `$name?:zeroValue`)
  - Also supports error operators: `$attr!` (panic if err), `$attr?:defVal` (custom default)
  - Returns the attribute value from the **first node** in the NodeSet
  - For multiple nodes, use list comprehension: `[n.$attr for n in ns]`
  - Attribute names may contain `-`, accessed via `ns.$"attr-name"`
* **Method**: Methods (general mechanism for accessing node data beyond attributes). Two versions typically available:
  - **Dual-value**: `result, err := ns.method(args)` - explicit error handling
  - **Single-value**: `result := ns.method(args)` - defaults to zero value on error
  - **Exception**: Methods returning numeric types or other values where defaulting to zero could cause subtle bugs (e.g., `age < 18` might incorrectly pass when `age` errors to `0`) provide **only** the dual-value version
  - General syntax: `ns._method(args)` or `ns.method(args)` (in domain-specific contexts)
  - Methods operate on the **first node** in the NodeSet
  - For multiple nodes, use list comprehension: `[n.method(args) for n in ns]`
  - Examples include `text`, `value`, `count`, `int`, etc.
  - If a child node name starts with `_`, use quotes: `node."_text"` (child node) vs `node._text` (method)
* **Cache and Performance**: Standard cache control methods for optimizing lazy query evaluation:
  - `_all` / `all`: Materialize and cache all nodes. Use when the NodeSet will be accessed multiple times.
  - `_one` / `one`: Return only the first node with early termination. Use for existence checks or when only the first result is needed.
  - `_single` / `single`: Return exactly one node, or error if zero or multiple nodes exist. Use for uniqueness validation (returns `ErrNotFound` or `ErrMultipleEntities`).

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

**Two-Version Design** (similar to `map[index]`):

DQL provides two versions for attribute access:

1. **Dual-value version**: `val, err := ns.$attr`
   - Explicitly returns both value and error
   - Allows manual error handling
   
2. **Single-value version**: `val := ns.$attr`
   - Returns only the value (equivalent to `ns.$attr?:zeroValue`)
   - Defaults to the zero value of the attribute's type if error occurs
   - Convenient for cases where errors can be safely ignored

**Semantics**:
- Attribute access operates on the **first node** in the NodeSet `ns`
- If `ns` contains multiple nodes, only the first node is considered
- To get attributes from all nodes in the set, use list comprehension

**Error Handling Operators**:
In addition to the two standard versions, XGo's error handling operators can be used:
- `$attr!` - Panic if error occurs
- `$attr?:defVal` - Return custom default value if error occurs

**Examples**:
```go
// Single-value version (defaults to zero value on error)
name := doc.users.*.$name

// Dual-value version (explicit error handling)
name, err := doc.users.*.$name
if err != nil {
    // handle error
}

// With error operators
name := doc.users.*.$name!           // Panics on error
name := doc.users.*.$name?:"Unknown" // Custom default value

// Get name attributes of all users
names := [user.$name for user in doc.users.*]              // Uses zero value as default
names := [user.$name! for user in doc.users.*]             // Panics on any error
names := [user.$name?:"N/A" for user in doc.users.*]       // Custom default for errors
```

**Notes**:
- Access data carried by the node itself
- Attribute names may contain `-`, use quotes in this case: `ns.$"attr-name"`
- Attributes are node metadata
- Always operates on the first node in the NodeSet
- The single-value version provides convenience similar to Go's `map[key]` access pattern

### 5. Method

**Syntax**: `ns._method(args)` (general form) or `ns.method(args)` (in specific DOMs)

**Two-Version Design**:

Most methods provide two versions for result access:

1. **Dual-value version**: `result, err := ns.method(args)`
   - Explicitly returns both result and error
   - Allows manual error handling
   
2. **Single-value version**: `result := ns.method(args)`
   - Returns only the result (equivalent to `ns.method(args)?:zeroValue`)
   - Defaults to the zero value of the result's type if error occurs
   - Convenient for cases where errors can be safely ignored

**Important Exception - Methods Returning Numeric or Sensitive Types**:

Some methods **only** provide the dual-value version to prevent subtle bugs:

```go
// Methods returning integers, floats, or other types where zero-default is dangerous
val, err := ns.int      // ✓ Correct - explicit error handling required
val := ns.int           // ✗ Error - single-value version not available
val := ns.int?:0        // ✓ Correct - explicit default value required

// Why? To prevent silent failures like:
age := ns.int           // If this silently returned 0 on error...
if age < 18 {           // ...this condition would incorrectly pass!
    // Wrong logic executed
}

// Correct approaches:
age, err := ns.int
if err != nil {
    // handle missing/invalid age
}

age := ns.int?:100      // Or use explicit safe default
if age < 18 {
    // Now logic is correct
}
```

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
- Common methods: `text`, `value`, `count`, `int`, `float`, `bool`, etc. (or `_text`, `_value`, `_count`, `_int`, `_float`, `_bool` in general form)

**Special Cases**:
- If a child node name starts with `_`, quotes are required for access
- Example: `node."_text"` represents a child node named `_text`
- While `node._text` represents calling the `_text` method on the node
- Method calls can omit parentheses: `node.text` is equivalent to `node.Text()`
- The choice between `method` and `_method` depends on the specific DOM implementation

### 6. Cache and Query Performance

**Lazy Evaluation Background**:

DQL queries use **lazy evaluation** - a NodeSet doesn't immediately execute the query operations applied to it. Instead, it stores a query plan that is executed only when the nodes are actually accessed (e.g., when iterating, accessing attributes, or calling methods).

**Benefits of Lazy Evaluation**:
- **Memory efficient**: NodeSets are lightweight query descriptors, not materialized node collections
- **Composition friendly**: Complex queries can be built incrementally without overhead
- **Optimization potential**: Query engines can analyze and optimize the entire query plan before execution

**The Trade-off**:

When a NodeSet is used multiple times, the entire query chain is re-executed each time:

```go
users := doc.users.*@($age > 18)

// Each of these causes a full re-execution of the query
names := [u.$name for u in users]    // Execution #1: scan, filter, iterate
ages := [u.$age for u in users]      // Execution #2: scan, filter, iterate
emails := [u.$email for u in users]  // Execution #3: scan, filter, iterate
```

For complex queries (especially deep queries with `**`) or large datasets, this repeated execution can become a performance bottleneck.

**Standard Cache Control Methods**:

To optimize query performance, DQL provides three standard methods for cache control and query termination. These methods are available in two forms:
- General form: `_all`, `_one`, `_single` 
- Domain-specific form: `all`, `one`, `single` (when no naming conflicts exist)

#### `_all` / `all` - Materialize and Cache

```go
cached := ns._all       // or ns.all in domain-specific contexts
cached, err := ns._all  // dual-value version
```

**Purpose**: Execute the query immediately, materialize all matching nodes, and cache the results in the returned NodeSet.

**Semantics**:
- Returns a new NodeSet containing all nodes that match the query
- The returned NodeSet is fully materialized - subsequent operations on it don't re-execute the original query
- The original NodeSet `ns` remains lazy; only the returned NodeSet is cached

**When to use**:
- The NodeSet will be traversed or accessed multiple times
- Multiple attributes/methods will be extracted from the same set of nodes
- The query is expensive (e.g., deep queries with `**`) and results are reused
- You're working with a reasonably sized result set that fits comfortably in memory

**Examples**:
```go
// Without cache - inefficient for multiple accesses
users := doc.users.*@($active == true)
for name in [u.$name for u in users] {      // Query execution #1
    println(name)
}
for email in [u.$email for u in users] {    // Query execution #2
    sendEmail(email)
}

// With cache - query executes once
users := doc.users.*@($active == true)._all
for name in [u.$name for u in users] {      // Uses cached nodes
    println(name)
}
for email in [u.$email for u in users] {    // Uses cached nodes
    sendEmail(email)
}

// Cache expensive deep queries
targets := doc.**.*@hasClass("widget")._all
// Now can efficiently access multiple attributes
ids := [t.$id for t in targets]
values := [t.$value for t in targets]
```

#### `_one` / `one` - Early Termination

```go
first := ns._one       // or ns.one in domain-specific contexts
first, err := ns._one  // dual-value version
```

**Purpose**: Return a NodeSet containing only the first matching node, with query evaluation stopping as soon as that first node is found.

**Semantics**:
- Returns a new NodeSet containing at most one node (the first match)
- Query evaluation terminates immediately after finding the first match
- If no nodes match, returns an empty NodeSet (not an error)
- Particularly efficient for large datasets or expensive queries where you only need one result

**When to use**:
- You only need the first result from a potentially large set
- Checking for existence: "Does at least one matching node exist?"
- Getting a representative sample from a collection
- Early exit from expensive deep queries once a match is found

**Examples**:
```go
// Existence check - stops as soon as one is found
if doc.users.*@($role == "admin")._one {
    println("At least one admin exists")
}

// Get first match efficiently from deep query
target := doc.**.*@hasClass("error")._one
if target {
    location := target.$location
    println("First error found at:", location)
}

// Without _one, this would scan ALL products even though we only use the first
firstMatch := doc.products.*@($price < 100)._one
name := firstMatch.$name

// Combining with attribute access
// Note: Even without _one, attributes access first node only,
// but _one is still beneficial for early termination of the query itself
email := doc.users.*@($verified == true)._one.$email
```

**Performance benefit**:
```go
// Without _one: might scan millions of nodes to build the full NodeSet
result := doc.**.*@condition  // Scans entire tree
value := result.$attr          // But only uses first node

// With _one: stops at first match
result := doc.**.*@condition._one  // Stops after finding first match
value := result.$attr              // Same result, much faster
```

#### `_single` / `single` - Enforce Uniqueness Constraint

```go
unique := ns._single       // or ns.single in domain-specific contexts  
unique, err := ns._single  // dual-value version (recommended)
```

**Purpose**: Return a NodeSet containing exactly one node, or return an error if the constraint is violated.

**Semantics**:
- If query matches exactly one node: returns NodeSet containing that node
- If query matches zero nodes: returns `ErrNotFound` error
- If query matches multiple nodes: returns `ErrMultipleEntities` error
- Provides data integrity validation through query semantics

**When to use**:
- Working with unique identifiers (IDs, primary keys, etc.)
- Expecting exactly one match and want to catch violations early
- Validating data integrity and consistency
- Preventing silent logic errors from unexpected multiple matches
- Configuration or settings where exactly one value must exist

**Examples**:
```go
// Database-like unique ID lookup
user, err := doc.users.*@($id == 12345)._single
if err == ErrNotFound {
    return errors.New("user not found")
} else if err == ErrMultipleEntities {
    return errors.New("data corruption: duplicate user IDs")
}

// Using panic operator for cases where violation is a programming error
config := doc.config.*@($key == "api_endpoint")._single!
endpoint := config.$value

// Ensure exactly one primary configuration exists
primary, err := doc.settings.*@($primary == true)._single
if err != nil {
    log.Fatal("Configuration error: ", err)
}

// Validation in data processing
func getUniqueOwner(doc NodeSet) (owner string, err error) {
    ownerNode, err := doc.metadata.*@($role == "owner")._single
    if err != nil {
        return "", err
    }
    return ownerNode.$name, nil
}
```

**Comparison with alternatives**:
```go
// Without _single - silently uses first, may hide bugs
owner := doc.metadata.*@($role == "owner")
name := owner.$name  // If multiple owners exist, which one? Bug hidden!

// With _single - catches the issue
owner := doc.metadata.*@($role == "owner")._single!
name := owner.$name  // Panics if multiple owners, forces you to handle it
```

**Performance and Usage Guidelines**:

1. **Chain cache methods at the end of query pipeline**:
   ```go
   // ✓ Good - apply filters first, then cache
   results := doc.users.*@($age > 18)@($country == "US")._all
   
   // ✗ Less efficient - caches too much, then filters
   results := doc.users.*._all@($age > 18)@($country == "US")
   ```

2. **Choose the right method for your use case**:
   ```go
   // Need all results multiple times → _all
   users := doc.users.*._all
   processNames([u.$name for u in users])
   processEmails([u.$email for u in users])
   
   // Need just first result → _one
   first := doc.products.*@($featured == true)._one
   
   // Need exactly one result → _single
   admin := doc.users.*@($role == "admin")._single!
   ```

3. **Memory vs CPU trade-offs**:
   ```go
   // Small result sets: _all is usually fine
   admins := doc.users.*@($role == "admin")._all  // Probably <10 users
   
   // Large result sets: consider if you really need _all
   allUsers := doc.users.*._all  // Millions of users? May not want to cache
   
   // For large sets used once: no cache needed
   for user in doc.users.* {  // Stream processing, no cache
       process(user)
   }
   ```

4. **Optimization patterns**:
   ```go
   // Pattern: Existence check without materialization
   hasAdmins := doc.users.*@($role == "admin")._one  // Stops at first match
   if hasAdmins { ... }
   
   // Pattern: Get unique item safely
   setting := doc.config.*@($key == key)._single!
   
   // Pattern: Batch processing with cache
   activeUsers := doc.users.*@($active == true)._all
   sendNotifications(activeUsers)
   updateMetrics(activeUsers)
   logActivity(activeUsers)
   ```

5. **Error handling with _single**:
   ```go
   // Explicit error handling
   node, err := ns._single
   if err != nil {
       // Handle ErrNotFound or ErrMultipleEntities
   }
   
   // Using panic operator when violation is a bug
   node := ns._single!
   
   // Using default operator (though unusual for _single)
   node := ns._single?:defaultNode
   ```

**Performance Summary**:

| Scenario | Without Cache | With `_all` | With `_one` | With `_single` |
|----------|---------------|-------------|-------------|----------------|
| Single access | O(n) | O(n) | O(1) avg | O(n) |
| Multiple accesses | O(k×n) | O(n) | O(1) avg | O(n) |
| Memory usage | O(1) | O(n) | O(1) | O(1) |
| Early termination | No | No | Yes | No* |

*`_single` must scan enough to verify uniqueness (finds at most 2 nodes to distinguish between 1 and >1)

**Best Practices**:

- Use lazy evaluation (no cache) for single-pass processing
- Use `_all` when the same NodeSet is accessed multiple times
- Use `_one` for existence checks and first-match scenarios  
- Use `_single` when uniqueness is a requirement, not just an optimization
- Consider memory constraints when caching large result sets
- Profile your queries to identify performance bottlenecks before optimizing

## Syntax Rules Summary

| Operation | Syntax | Description |
|-----------|--------|-------------|
| Child node access | `ns.name` | Access normal child nodes |
| Index access | `ns.index` | Access child nodes by index (0-based) |
| Special character nodes | `ns."elem-name"` | Node names with `-` or other special characters |
| Wildcard | `ns.*` | Select all child nodes |
| Deep query | `ns.**.name` | Query at any level |
| Node filtering | `ns@cond` | Conditional filtering of nodes |
| Attribute (single) | `val := ns.$name` | Access attribute (defaults to zero value on error) |
| Attribute (dual) | `val, err := ns.$name` | Access attribute with explicit error handling |
| Attribute with panic | `ns.$name!` | Access attribute, panic if error |
| Attribute with default | `ns.$name?:defVal` | Access attribute, use `defVal` if error |
| Special attributes | `ns.$"attr-name"` | Attributes with special characters |
| Method (single)* | `result := ns.method(args)` | Call method (defaults to zero value on error, *not available for numeric returns) |
| Method (dual) | `result, err := ns.method(args)` | Call method with explicit error handling |
| Method with panic | `ns.method(args)!` | Call method, panic if error |
| Method with default | `ns.method(args)?:defVal` | Call method, use `defVal` if error |
| Cache all nodes | `ns._all` or `ns.all` | Materialize and cache all matching nodes |
| Get first node | `ns._one` or `ns.one` | Return first node with early termination |
| Get single node | `ns._single` or `ns.single` | Return exactly one node (error if 0 or >1) |
| Special child nodes | `ns."_text"` | Access child node named `_text` |

*Note: Single-value method syntax is not available for methods returning numeric or other sensitive types to prevent subtle bugs.

## Query Examples

### Example 1: JSON Query

```go
// Select all users
doc.users.*

// Select first user by index
doc.users.0

// Get first user's name
name := doc.users.*.$name                    // Single-value (defaults to zero value)
name, err := doc.users.*.$name               // Dual-value (explicit error)
name := doc.users.*.$name!                   // Panic on error
name := doc.users.*.$name?:"Unknown"         // Custom default

// Get third user's name specifically
name := doc.users.2.$name

// Get all users' names (list comprehension)
names := [user.$name for user in doc.users.*]              // Uses zero value as default
names := [user.$name! for user in doc.users.*]             // Panics on any error
names := [user.$name?:"N/A" for user in doc.users.*]       // Custom default

// Get user age (numeric - must use dual-value or error operator)
age, err := doc.users.*.$age.int             // ✓ Correct
age := doc.users.*.$age.int                  // ✗ Error - not available
age := doc.users.*.$age.int?:0               // ✓ Correct - explicit default

// Select users under 18 (safe because we use explicit default)
young_users := doc.users.*@($age.int?:100 < 18)

// Select users named john
johns := doc.users.*@($name == "john")

// Get ages of all young users
ages := [user.$age.int?:0 for user in doc.users.*@($age.int?:100 < 18)]
```

### Example 2: XML/HTML Query

```go
// Select all div elements
doc.**.div

// Get text content via method
text := doc.body.div.text                    // Single-value (first div only)
text, err := doc.body.div.text               // Dual-value (first div only)
texts := [div.text for div in doc.body.div]  // All divs (with zero value default)

// Get attribute from first matching element
href := doc.**.a.$href                       // Single-value (defaults to zero value)
href, err := doc.**.a.$href                  // Dual-value (explicit error)
href := doc.**.a.$href!                      // Panic on error
href := doc.**.a.$href?:"#"                  // Custom default

// Get attributes from all matching elements
hrefs := [a.$href for a in doc.**.a]         // Uses zero value as default
hrefs := [a.$href! for a in doc.**.a]        // Panics on any error
hrefs := [a.$href?:"#" for a in doc.**.a]    // Uses "#" as default

// Call method (operates on first node only)
parent := doc.**.a.parentN(3)

// Count method (numeric - must use dual-value or error operator)
count, err := doc.**.div.count               // ✓ Correct
count := doc.**.div.count                    // ✗ Error - not available
count := doc.**.div.count?:0                 // ✓ Correct - explicit default

// In HTML DOM, these work without _ prefix since there's no conflict
```

### Example 3: File System Query

```go
// List all files
root.**.file

// List all directories
root.**.dir

// Find all .go files
root.**.file@match("*.go", $name)

// Get names of all .go files
names := [f.$name for f in root.**.file@match("*.go", $name)]
names := [f.$name! for f in root.**.file@match("*.go", $name)]
names := [f.$name?:"unknown" for f in root.**.file@match("*.go", $name)]

// Get file sizes (numeric - requires explicit handling)
size, err := root.**.file.$size.int
size := root.**.file.$size.int?:0
sizes := [f.$size.int?:0 for f in root.**.file]
```

## Implementation Considerations

1. **Type Safety**: Ensure type safety of query results
2. **Performance Optimization**: 
   - Implement lazy evaluation for memory efficiency
   - Optimize deep queries and large node sets
   - Provide cache control methods (`_all`, `_one`, `_single`) for performance tuning
   - Support early termination in `_one` queries
   - Consider query plan optimization before execution
3. **Error Handling**: 
   - Provide two versions for most attribute and method accesses
   - For methods returning numeric or sensitive types, provide only dual-value version to prevent subtle bugs
   - Integrate seamlessly with XGo's error handling operators (`!` and `?:`)
   - Provide clear error messages and debugging support
   - Define standard error types (`ErrNotFound`, `ErrMultipleEntities`) for `_single`
4. **Extensibility**: Support custom functions and operators
5. **Compatibility**: Integration with existing XGo syntax and toolchain
6. **Domain-Specific Adaptations**: Allow DOM implementations to optimize method syntax (e.g., using `text` instead of `_text` in HTML DOM when there's no naming conflict)
7. **First-node Semantics**: All data access operations (attributes and methods) operate exclusively on the first node in the NodeSet. This provides consistent, predictable behavior and requires explicit iteration (e.g., list comprehension) when multi-node access is needed.
8. **Error Propagation**: Ensure proper error propagation in list comprehensions and nested queries
9. **Version Safety**: Clearly document which methods provide single-value versions and which don't, to prevent runtime errors and subtle bugs
10. **Cache Strategy**: 
    - Implement efficient caching mechanisms for `_all`
    - Ensure `_one` truly terminates early in query execution
    - Validate uniqueness constraints efficiently in `_single`
    - Consider memory limits and provide guidelines for large datasets

## Conclusion

DQL provides XGo with a unified, powerful, and flexible query interface that simplifies operations on various structured data, improving development efficiency and code readability. 

Key design features:

- **Two-version design** for attributes and methods (similar to Go's `map[index]`) provides both convenience and safety, while selective availability of single-value versions for numeric methods prevents subtle bugs
- **First-node semantics** for all data access operations ensures predictable behavior and encourages explicit handling of multi-node scenarios through list comprehensions
- **Lazy evaluation** minimizes memory overhead while enabling efficient query composition
- **Cache control methods** (`_all`, `_one`, `_single`) give developers fine-grained control over performance trade-offs, supporting use cases from streaming processing to batch operations with validation

The combination of expressive syntax, performance optimization options, and safety-focused error handling makes DQL suitable for a wide range of structured data processing tasks across different domains.
