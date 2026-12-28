# Item 10: Prefer scoped enums to unscoped enums.

As a general rule, declaring a name inside curly braces limits the visibility of that name to the scope defined by the braces. Not so for the enumerators declared in C++98-style `enum`s. The names of such enumerators belong to the scope containing the `enum`, and that means that nothing else in that scope may have the same name:

```cpp
enum Color { black, white, red };   // black, white, red are
                                    // in same scope as Color

auto white = false;                 // error! white already
                                    // declared in this scope
```

The fact that these enumerator names leak into the scope containing their `enum` definition gives rise to the official term for this kind of `enum`: *unscoped*. Their new C++11 counterparts, *scoped* `enum`*s*, don’t leak names in this way:

```cpp
enum class Color { black, white, red };  // black, white, red
                                         // are scoped to Color

auto white = false;              // fine, no other
                                 // "white" in scope

Color c = white;                 // error! no enumerator named
                                 // "white" is in this scope

Color c = Color::white;          // fine

auto c = Color::white;           // also fine (and in accord
                                 // with Item 5's advice)
```

Because scoped `enum`s are declared via “`enum` `class`”, they’re sometimes referred to as `enum` *classes*.

The reduction in namespace pollution offered by scoped `enum`s is reason enough to prefer them over their unscoped siblings, but scoped `enum`s have a second compelling advantage: their enumerators are much more strongly typed. Enumerators for unscoped `enum`s implicitly convert to integral types (and, from there, to floating-point types). Semantic travesties such as the following are therefore completely valid:

```cpp
enum Color { black, white, red };        // unscoped enum

std::vector<std::size_t>                 // func. returning
  primeFactors(std::size_t x);           // prime factors of x

Color c = red;
…

if (c < 14.5) {                // compare Color to double (!)

  auto factors =               // compute prime factors
    primeFactors(c);           // of a Color (!)
  …
}
```

Throw a simple “`class`” after “`enum`”, however, thus transforming an unscoped `enum` into a scoped one, and it’s a very different story. There are no implicit conversions from enumerators in a scoped `enum` to any other type:

```cpp
enum class Color { black, white, red };  // enum is now scoped

Color c = Color::red;                    // as before, but
…                                        // with scope qualifier

if (c < 14.5) {                // error! can't compare
                               // Color and double
  auto factors =               // error! can't pass Color to
    primeFactors(c);           // function expecting std::size_t
  …
}
```

If you honestly want to perform a conversion from `Color` to a different type, do what you always do to twist the type system to your wanton desires—use a cast:

```cpp
if (static_cast<double>(c) < 14.5) {       // odd code, but
                                           // it's valid

  auto factors =                                // suspect, but
    primeFactors(static_cast<std::size_t>(c));  // it compiles
  …
}
```

It may seem that scoped `enum`s have a third advantage over unscoped `enum`s, because scoped `enum`s may be forward-declared, i.e., their names may be declared without specifying their enumerators:

```cpp
enum Color;               // error!

enum class Color;         // fine
```

This is misleading. In C++11, unscoped `enum`s may also be forward-declared, but only after a bit of additional work. The work grows out of the fact that every `enum` in C++ has an integral *underlying type* that is determined by compilers. For an unscoped `enum` like `Color`,

```cpp
enum Color { black, white, red };
```

compilers might choose `char` as the underlying type, because there are only three values to represent. However, some `enum`s have a range of values that is much larger, e.g.:

```cpp
enum Status { good = 0,
              failed = 1,
              incomplete = 100,
              corrupt = 200,
              indeterminate = 0xFFFFFFFF
            };
```

Here the values to be represented range from `0` to `0xFFFFFFFF`. Except on unusual machines (where a `char` consists of at least 32 bits), compilers will have to select an integral type larger than `char` for the representation of `Status` values.

To make efficient use of memory, compilers often want to choose the smallest underlying type for an `enum` that’s sufficient to represent its range of enumerator values. In some cases, compilers will optimize for speed instead of size, and in that case, they may not choose the smallest permissible underlying type, but they certainly want to be *able* to optimize for size. To make that possible, C++98 supports only `enum` definitions (where all enumerators are listed); `enum` declarations are not allowed. That makes it possible for compilers to select an underlying type for each `enum` prior to the `enum` being used.

But the inability to forward-declare `enum`s has drawbacks. The most notable is probably the increase in compilation dependencies. Consider again the `Status` `enum`:

```cpp
enum Status { good = 0,
              failed = 1,
              incomplete = 100,
              corrupt = 200,
              indeterminate = 0xFFFFFFFF
            };
```

This is the kind of `enum` that’s likely to be used throughout a system, hence included in a header file that every part of the system is dependent on. If a new status value is then introduced,

```cpp
enum Status { good = 0,
              failed = 1,
              incomplete = 100,
              corrupt = 200,
              audited = 500,
              indeterminate = 0xFFFFFFFF
            };
```

it’s likely that the entire system will have to be recompiled, even if only a single subsystem—possibly only a single function!—uses the new enumerator. This is the kind of thing that people *hate*. And it’s the kind of thing that the ability to forward-declare `enum`s in C++11 eliminates. For example, here’s a perfectly valid declaration of a scoped `enum` and a function that takes one as a parameter:

```cpp
enum class Status;                   // forward declaration

void continueProcessing(Status s);   // use of fwd-declared enum
```

The header containing these declarations requires no recompilation if `Status`’s definition is revised. Furthermore, if `Status` is modified (e.g., to add the `audited` enumerator), but `continueProcessing`’s behavior is unaffected (e.g., because `continueProcessing` doesn’t use `audited`), `continueProcessing`’s implementation need not be recompiled, either.

But if compilers need to know the size of an `enum` before it’s used, how can C++11’s `enum`s get away with forward declarations when C++98’s `enum`s can’t? The answer is simple: the underlying type for a scoped `enum` is always known, and for unscoped `enum`s, you can specify it.

By default, the underlying type for scoped `enum`s is `int`:

```cpp
enum class Status;                 // underlying type is int
```

If the default doesn’t suit you, you can override it:

```cpp
enum class Status: std::uint32_t;  // underlying type for
                                   // Status is std::uint32_t
                                   // (from <cstdint>)
```

Either way, compilers know the size of the enumerators in a scoped `enum`.

To specify the underlying type for an unscoped `enum`, you do the same thing as for a scoped `enum`, and the result may be forward-declared:

```cpp
enum Color: std::uint8_t;       // fwd decl for unscoped enum;
                                // underlying type is
                                // std::uint8_t
```

Underlying type specifications can also go on an `enum`’s definition:

```cpp
enum class Status: std::uint32_t { good = 0,
                                   failed = 1,
                                   incomplete = 100,
                                   corrupt = 200,
                                   audited = 500,
                                   indeterminate = 0xFFFFFFFF
                                 };
```

In view of the fact that scoped `enum`s avoid namespace pollution and aren’t susceptible to nonsensical implicit type conversions, it may surprise you to hear that there’s at least one situation where unscoped `enum`s may be useful. That’s when referring to fields within C++11’s `std::tuple`s. For example, suppose we have a tuple holding values for the name, email address, and reputation value for a user at a social networking website:

```cpp
using UserInfo =                 // type alias; see Item 9
  std::tuple<std::string,        // name
             std::string,        // email
             std::size_t> ;      // reputation
```

Though the comments indicate what each field of the tuple represents, that’s probably not very helpful when you encounter code like this in a separate source file:

```cpp
UserInfo uInfo;                  // object of tuple type
…

auto val = std::get<1>(uInfo);   // get value of field 1
```

As a programmer, you have a lot of stuff to keep track of. Should you really be expected to remember that field 1 corresponds to the user’s email address? I think not. Using an unscoped `enum` to associate names with field numbers avoids the need to:

```cpp
enum UserInfoFields { uiName, uiEmail, uiReputation };

UserInfo uInfo;                        // as before
…

auto val = std::get<uiEmail>(uInfo);   // ah, get value of
                                       // email field
```

What makes this work is the implicit conversion from `UserInfoFields` to `std::size_t`, which is the type that `std::get` requires.

The corresponding code with scoped `enum`s is substantially more verbose:

```cpp
enum class UserInfoFields { uiName, uiEmail, uiReputation };

UserInfo uInfo;                        // as before
…

auto val =
  std::get<static_cast<std::size_t>(UserInfoFields::uiEmail)>
    (uInfo);
```

The verbosity can be reduced by writing a function that takes an enumerator and returns its corresponding `std::size_t` value, but it’s a bit tricky. `std::get` is a template, and the value you provide is a template argument (notice the use of angle brackets, not parentheses), so the function that transforms an enumerator into a `std::size_t` has to produce its result *during compilation*. As [Item 15](./item-15.md) explains, that means it must be a `constexpr` function.

In fact, it should really be a `constexpr` function template, because it should work with any kind of `enum`. And if we’re going to make that generalization, we should generalize the return type, too. Rather than returning `std::size_t`, we’ll return the `enum`’s underlying type. It’s available via the `std::underlying_type` type trait. (See [Item 9](./item-09.md) for information on type traits.) Finally, we’ll declare it `noexcept` (see [Item 14](./item-14.md)), because we know it will never yield an exception. The result is a function template `toUType` that takes an arbitrary enumerator and can return its value as a compile-time constant:

```cpp
template<typename E>
constexpr typename std::underlying_type<E>::type
  toUType(E enumerator) noexcept
{
  return
    static_cast<typename
                std::underlying_type<E>::type>(enumerator);
}
```

In C++14, `toUType` can be simplified by replacing `typename` `std::underlying_type<E>::type` with the sleeker `std::underlying_type_t` (see [Item 9](./item-09.md)):

```cpp
template<typename E>                               // C++14
constexpr std::underlying_type_t<E>
  toUType(E enumerator) noexcept
{
  return static_cast<std::underlying_type_t<E>>(enumerator);
}
```

The even-sleeker `auto` return type (see [Item 3](./item-03.md)) is also valid in C++14:

```cpp
template<typename E>                               // C++14
constexpr auto
  toUType(E enumerator) noexcept
{
  return static_cast<std::underlying_type_t<E>>(enumerator);
}
```

Regardless of how it’s written, `toUType` permits us to access a field of the tuple like this:

```cpp
auto val = std::get<toUType(UserInfoFields::uiEmail)>(uInfo);
```

It’s still more to write than use of the unscoped `enum`, but it also avoids namespace pollution and inadvertent conversions involving enumerators. In many cases, you may decide that typing a few extra characters is a reasonable price to pay for the ability to avoid the pitfalls of an enum technology that dates to a time when the state of the art in digital telecommunications was the 2400-baud modem.

## Things to Remember

- C++98-style `enum`s are now known as unscoped `enum`s.

- Enumerators of scoped `enum`s are visible only within the `enum`. They convert to other types only with a cast.

- Both scoped and unscoped `enum`s support specification of the underlying type. The default underlying type for scoped `enum`s is `int`. Unscoped `enum`s have no default underlying type.

- Scoped `enum`s may always be forward-declared. Unscoped `enum`s may be forward-declared only if their declaration specifies an underlying type.
