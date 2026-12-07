Let's start with something that's too simple to even think about it

```cpp
int f(double d)
```

What is the type of `f` and `&f`?

If I tell out what my first thoughts were I'll probably be fired

Well it turns out functions have type, somehow never thought of that, I know signature of `int f(double d)` is `f(double)`

## 1. Function has a type?

```cpp
static_assert(std::is_same_v<decltype(f), int(double)>); // passes
static_assert(std::is_same_v<decltype(&f), int(*)(double)>) // passes
```

- `f` is neither pointer nor reference, it is a function and it's type is `int(double)`.
- `&f` is just a pointer to the function, so it's type is `int(*)(double)`.

Note: type is not same as signature, all of `int f(double d)`, `int g(double d)` amd `int h(double d)` have same type `int(double)`
but all of their signature is different as it contains the name of the function

## 2. Then why does this compile without `&`

```cpp
int (*ptr)(double) = f // compiles
```

Because the function decays into it's own pointer just like array decays into pointer of it's first element

## 3. Can I assign to `&f`

```cpp
&f = nullptr; // Invalid
```

It won't compile because `&f` is pointer but it's an rvalue, we can't have rvalues to the left of the equality

## 4. But references to functions do exist

```cpp
int(&ref)(double) = f;  // compiles

static_assert(is_same_v<decltype(ref), decltype(f)>); // fails
static_assert(is_same_v<decltype(ref), int(&)(double)>); // passes
```

Note: decltype of a reference contains the `&`

## Summary

| expression | type |
|---|---|
| `f` | `int(double)` |
| `&f` | `int (*)(double)` |
| `int (&r)(double) = f;` then `r` | `int (&)(double)` |
| `auto p = f;` then `p` | `int (*)(double)` (decay) |