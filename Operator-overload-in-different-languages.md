## C++

```cpp
class Foo {
public:
  static Foo operator+(Foo a, Foo b) {
    ...
  }
}
```

## C#

```c#
public class Foo {
  public static Foo operator+(Foo a, Foo b) {
    ...
  }
}
```

## Kotlin

```kotlin
class Foo {
  operator fun plus(other Foo): Foo {
    ...
  }
}
```

## Python

```python
class Foo:
  def __add__(self, other):
    ...
```

## Go+

```go
type Foo struct {...}

func (a Foo) + (b Foo) Foo {
  ...
}
```
