A slice is a dynamically-sized, flexible view into the elements of an array. A slice consists of three components:

1. **Pointer** - Points to the first element of the slice in the underlying array
2. **Length** - The number of elements in the slice
3. **Capacity** - The number of elements from the beginning of the slice to the end of the underlying array

In XGo, a slice is a collection of data elements of the same type, providing a more concise syntax than Go.

## Creating Slices

### Using Slice Literals

XGo uses square brackets `[]` to create slice literals:

```go
// Basic slice creation
nums := [1, 2, 3, 4, 5]
names := ["Alice", "Bob", "Charlie"]
prices := [9.99, 19.99, 29.99]

// Empty slice
empty := []
```

### Using the make Function

```go
// Create a slice with specified length
s1 := make([]int, 5)        // length 5, initialized to 0
s2 := make([]int, 5, 10)    // length 5, capacity 10
s3 := make([]string, 3)     // length 3, initialized to empty strings
```

### Creating Slices from Arrays

```go
arr := [1, 2, 3, 4, 5]
slice := arr[1:4]  // [2, 3, 4]
```

## Accessing and Modifying Slice Elements

### Index Access

Indexes start from `0`:

```go
nums := [10, 20, 30, 40, 50]

echo nums[0]   // 10 - first element
echo nums[1]   // 20 - second element
echo nums[4]   // 50 - last element
echo nums[-1]  // If negative indexing is supported: 50 (last element)
```

### Modifying Elements

```go
nums := [1, 2, 3, 4, 5]
nums[0] = 100
nums[2] = 300

echo nums  // [100 2 300 4 5]
```

### Slice Operations (Slicing)

XGo supports flexible slicing syntax:

```go
nums := [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

echo nums[2:5]   // [2 3 4] - from index 2 to 5 (exclusive)
echo nums[:3]    // [0 1 2] - from start to index 3
echo nums[5:]    // [5 6 7 8 9] - from index 5 to end
echo nums[:]     // [0 1 2 3 4 5 6 7 8 9] - full slice (shallow copy)
echo nums[1:8:2] // If step is supported: [1 3 5 7]
```

## Type Inference and Type Conversion

### Automatic Type Inference

XGo automatically infers the type of slice literals:

```go
a := [1, 2, 3]          // []int
b := [1, 2, 3.4]        // []float64 - automatically promoted to float
c := ["Hi"]             // []string
d := ["Hi", 10]         // []any - mixed types
e := []                 // []any - empty slice
f := [true, false]      // []bool
```

### Explicit Type Conversion

```go
// Convert integer slice to float slice
a := []float64([1, 2, 3])     // []float64

// Create typed empty slices
b := []int()                   // []int
c := []string()                // []string
```

## Appending Elements

### XGo's `<-` Operator

XGo provides an intuitive `<-` operator for appending elements:

```go
// Append single element
nums := [1, 2, 3]
nums <- 4
echo nums  // [1 2 3 4]

// Append multiple elements
nums <- 5, 6, 7
echo nums  // [1 2 3 4 5 6 7]

// Append another slice
more := [8, 9, 10]
nums <- more...
echo nums  // [1 2 3 4 5 6 7 8 9 10]
```

### Comparison with Go

| XGo | Go |
|-----|-----|
| `a <- v` | `a = append(a, v)` |
| `a <- v1, v2, v3` | `a = append(a, v1, v2, v3)` |
| `a <- b...` | `a = append(a, b...)` |


## Slice Capacity and Length

```go
nums := [1, 2, 3, 4, 5]

// Get length
echo nums.len   // 5
echo len(nums)  // 5 (if len function is supported)

// Get capacity
echo nums.cap   // 5 (or greater, depending on implementation)
echo cap(nums)  // 5 (if cap function is supported)
```

### Capacity Growth Example

```go
s := []
echo "Initial: len =", s.len, "cap =", s.cap

s <- 1
echo "After appending 1: len =", s.len, "cap =", s.cap

s <- 2, 3, 4
echo "After appending 2,3,4: len =", s.len, "cap =", s.cap
```

## Copying Slices

### Shallow Copy

```go
original := [1, 2, 3]
shallow := original
shallow[0] = 100

echo original  // [100 2 3] - original slice is also modified
```

### Deep Copy

```go
original := [1, 2, 3, 4, 5]

// Method 1: Using slice operation
deep1 := original[:]

// Method 2: Using copy function (if supported)
deep2 := make([]int, original.len)
copy(deep2, original)

// Method 3: Manual copy
deep3 := []
for v in original {
    deep3 <- v
}
```

## Multi-dimensional Slices

```go
// 2D slice (matrix)
matrix := [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

echo matrix[0]     // [1 2 3]
echo matrix[1][2]  // 6

// Create dynamic 2D slice
rows := 3
cols := 4
grid := []

for i := 0; i < rows; i++ {
    row := []
    for j := 0; j < cols; j++ {
        row <- i * cols + j
    }
    grid <- row
}

echo grid  // [[0 1 2 3] [4 5 6 7] [8 9 10 11]]
```

## Common Operation Examples

### Iterating Over Slices

```go
nums := [10, 20, 30, 40, 50]

// Method 1: Using index
for i := 0; i < nums.len; i++ {
    echo nums[i]
}

// Method 2: Using range (if supported)
for i, v in nums {
    echo "Index:", i, "Value:", v
}

// Method 3: Iterating over values only
for v in nums {
    echo v
}
```

### Filtering Slices

```go
nums := [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
evens := []

for v in nums {
    if v % 2 == 0 {
        evens <- v
    }
}

echo evens  // [2 4 6 8 10]
```

### Map Operation

```go
nums := [1, 2, 3, 4, 5]
squared := []

for v in nums {
    squared <- v * v
}

echo squared  // [1 4 9 16 25]
```

### Finding Elements

```go
nums := [10, 20, 30, 40, 50]
target := 30
found := false
index := -1

for i, v in nums {
    if v == target {
        found = true
        index = i
        break
    }
}

if found {
    echo "Found", target, "at index", index
} else {
    echo target, "not found"
}
```

### Reversing a Slice

```go
nums := [1, 2, 3, 4, 5]
reversed := []

for i := nums.len - 1; i >= 0; i-- {
    reversed <- nums[i]
}

echo reversed  // [5 4 3 2 1]
```

### Removing Duplicates

```go
nums := [1, 2, 2, 3, 3, 3, 4, 5, 5]
unique := []
seen := {}  // assuming map support

for v in nums {
    if !seen[v] {
        unique <- v
        seen[v] = true
    }
}

echo unique  // [1 2 3 4 5]
```

### Merging Multiple Slices

```go
a := [1, 2, 3]
b := [4, 5, 6]
c := [7, 8, 9]

merged := []
merged <- a...
merged <- b...
merged <- c...

echo merged  // [1 2 3 4 5 6 7 8 9]
```

### Deleting Elements

```go
nums := [1, 2, 3, 4, 5]

// Delete element at index 2 (value 3)
index := 2
nums = nums[:index] + nums[index+1:]  // if slice concatenation is supported

echo nums  // [1 2 4 5]

// Or manually build
result := []
for i, v in nums {
    if i != index {
        result <- v
    }
}
```

### Summing Elements

```go
nums := [1, 2, 3, 4, 5]
sum := 0

for v in nums {
    sum += v
}

echo sum  // 15
```

### Finding Maximum and Minimum

```go
nums := [34, 12, 67, 23, 89, 45]

max := nums[0]
min := nums[0]

for v in nums {
    if v > max {
        max = v
    }
    if v < min {
        min = v
    }
}

echo "Max:", max  // 89
echo "Min:", min  // 12
```

### Checking if Slice Contains Element

```go
nums := [10, 20, 30, 40, 50]
target := 30
contains := false

for v in nums {
    if v == target {
        contains = true
        break
    }
}

echo contains  // true
```

### Partitioning a Slice

```go
nums := [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
evens := []
odds := []

for v in nums {
    if v % 2 == 0 {
        evens <- v
    } else {
        odds <- v
    }
}

echo evens  // [2 4 6 8 10]
echo odds   // [1 3 5 7 9]
```

### Flattening Nested Slices

```go
nested := [[1, 2], [3, 4], [5, 6]]
flat := []

for subslice in nested {
    flat <- subslice...
}

echo flat  // [1 2 3 4 5 6]
```

## XGo vs Go Comparison

### Creating Slices

| Operation | XGo | Go |
|-----------|-----|-----|
| Literal | `[1, 2, 3]` | `[]int{1, 2, 3}` |
| Empty slice | `[]` | `[]int{}` or `make([]int, 0)` |
| Specified length | `make([]int, 5)` | `make([]int, 5)` |

### Appending Elements

| Operation | XGo | Go |
|-----------|-----|-----|
| Single element | `a <- 4` | `a = append(a, 4)` |
| Multiple elements | `a <- 5, 6, 7` | `a = append(a, 5, 6, 7)` |
| Another slice | `a <- b...` | `a = append(a, b...)` |

### Accessing Properties

| Operation | XGo | Go |
|-----------|-----|-----|
| Length | `nums.len` | `len(nums)` |
| Capacity | `nums.cap` | `cap(nums)` |

### Type Inference

| XGo | Go |
|-----|-----|
| `[1, 2, 3]` → `[]int` | `[]int{1, 2, 3}` |
| `[1, 2.5]` → `[]float64` | Requires explicit type |
| `["Hi", 10]` → `[]any` | `[]interface{}{"Hi", 10}` |

### Code Comparison Examples

**Creating and appending:**

```go
// XGo
nums := [1, 2, 3]
nums <- 4, 5, 6

// Go
nums := []int{1, 2, 3}
nums = append(nums, 4, 5, 6)
```

**Type inference:**

```go
// XGo - automatic type inference
mixed := ["hello", 123, 45.6]  // []any

// Go - requires explicit type
mixed := []interface{}{"hello", 123, 45.6}
```

**Accessing length:**

```go
// XGo
size := nums.len

// Go
size := len(nums)
```

## Best Practices

### 1. Pre-allocate Capacity

When you know the approximate size of a slice, pre-allocating capacity improves performance:

```go
// Bad practice
result := []
for i := 0; i < 10000; i++ {
    result <- i
}

// Good practice
result := make([]int, 0, 10000)
for i := 0; i < 10000; i++ {
    result <- i
}
```

### 2. Use Slices Instead of Arrays

Slices are more flexible than arrays and should be preferred:

```go
// Recommended
func process(items []int) {
    // Process slice
}

// Not recommended
func process(items [5]int) {
    // Process fixed-size array
}
```

### 3. Avoid Slice Memory Leaks

When creating a small slice from a large slice, the underlying array is still retained:

```go
// May cause memory leak
func getFirstThree(data []int) []int {
    return data[:3]  // Still references the entire underlying array
}

// Better approach
func getFirstThree(data []int) []int {
    result := make([]int, 3)
    copy(result, data[:3])
    return result
}
```

### 4. Use Meaningful Variable Names

```go
// Bad
s := [1, 2, 3]

// Good
scores := [85, 92, 78]
userIds := [101, 102, 103]
```

### 5. Check Bounds

```go
nums := [1, 2, 3]

// Bad - may cause runtime error
echo nums[10]

// Good - check bounds
index := 10
if index >= 0 && index < nums.len {
    echo nums[index]
} else {
    echo "Index out of bounds"
}
```

### 6. Use the `<-` Operator for Chaining

```go
// Leverage XGo's concise syntax
result := []
result <- processA()...
result <- processB()...
result <- processC()...
```

### 7. Avoid Modifying Slices During Iteration

```go
// Bad - may cause unexpected behavior
for i, v in nums {
    if v % 2 == 0 {
        nums <- v * 2  // Modifying during iteration
    }
}

// Good - create new slice
result := []
for v in nums {
    if v % 2 == 0 {
        result <- v * 2
    }
}
```

### 8. Use Slice Slicing for Efficiency

```go
// Bad - creates unnecessary copies
first := []
for i := 0; i < 5; i++ {
    first <- nums[i]
}

// Good - use slicing
first := nums[:5]
```

### 9. Clear Slices Properly

```go
// To clear a slice while keeping capacity
nums = nums[:0]

// To create a completely new empty slice
nums = []
```

### 10. Document Slice Modifications

```go
// Good - clearly documents that the function modifies the input
// processInPlace modifies the input slice directly
func processInPlace(data []int) {
    for i := 0; i < data.len; i++ {
        data[i] *= 2
    }
}

// Good - clearly documents that the function returns a new slice
// processNew returns a new slice without modifying the input
func processNew(data []int) []int {
    result := make([]int, data.len)
    for i, v in data {
        result[i] = v * 2
    }
    return result
}
```

## Performance Considerations

### Slice Growth

When a slice's capacity is exceeded, Go allocates a new underlying array:

```go
s := []
echo s.cap  // 0

s <- 1
echo s.cap  // Usually 1

s <- 2
echo s.cap  // Usually 2

s <- 3
echo s.cap  // Usually 4 (doubles)

s <- 4, 5
echo s.cap  // Usually 8 (doubles again)
```

### Memory Efficiency

```go
// Inefficient - multiple reallocations
inefficient := []
for i := 0; i < 1000; i++ {
    inefficient <- i
}

// Efficient - single allocation
efficient := make([]int, 0, 1000)
for i := 0; i < 1000; i++ {
    efficient <- i
}
```

## Common Pitfalls

### 1. Slice vs Array Confusion

```go
// Array - fixed size
arr := [3]int{1, 2, 3}  // Note: [3]int, not []int

// Slice - dynamic size
slice := [1, 2, 3]      // XGo syntax
```

### 2. Unintended Sharing

```go
a := [1, 2, 3]
b := a       // b references same underlying array
b[0] = 100

echo a  // [100 2 3] - a is also modified!

// To avoid this, make a copy
c := make([]int, a.len)
copy(c, a)
c[0] = 200
echo a  // [100 2 3] - a is not affected
```

### 3. Slice of Slices

```go
// Careful with slice of slices
matrix := []
row := [1, 2, 3]

matrix <- row
matrix <- row  // Both rows reference the same underlying array!

row[0] = 100
echo matrix  // [[100 2 3] [100 2 3]] - both rows are modified!

// Better approach
matrix := []
matrix <- [1, 2, 3]
matrix <- [1, 2, 3]  // Each row is independent
```

## Advanced Patterns

### Slice as Stack

```go
stack := []

// Push
stack <- 1
stack <- 2
stack <- 3

// Pop
if stack.len > 0 {
    top := stack[stack.len - 1]
    stack = stack[:stack.len - 1]
    echo "Popped:", top
}
```

### Slice as Queue

```go
queue := []

// Enqueue
queue <- 1
queue <- 2
queue <- 3

// Dequeue
if queue.len > 0 {
    front := queue[0]
    queue = queue[1:]
    echo "Dequeued:", front
}
```

### Sliding Window

```go
nums := [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
windowSize := 3

for i := 0; i <= nums.len - windowSize; i++ {
    window := nums[i:i + windowSize]
    echo "Window:", window
}
// Output:
// Window: [1 2 3]
// Window: [2 3 4]
// Window: [3 4 5]
// ...
```

## Summary

XGo's slices provide a more concise and intuitive syntax compared to Go, with key improvements including:

1. **Simplified Literal Syntax** - Using `[]` instead of `{}`
2. **Automatic Type Inference** - No need for explicit type specification
3. **Intuitive Append Operation** - Using the `<-` operator
4. **Property Access** - Using `.len` and `.cap` instead of functions

These improvements make XGo code more concise and readable while maintaining the same performance characteristics and underlying implementation as Go.
