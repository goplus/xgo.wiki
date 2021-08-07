## C++

```cpp
class Foo {
public:
  static Foo operator+(Foo a, Foo b) {
    ...
  }
  static Foo operator-(Foo a) {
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
  public static Foo operator-(Foo a) {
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
  operator fun unaryMinus(): Foo {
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

func -(a Foo) Foo {
  ...
}
```
