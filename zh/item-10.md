# 条款 10　优先选用限定作用域的枚举型别，而非不限作用域的枚举型别

先说一个通用规则，如果在一对大括号里声明一个名字，则该名字的可见性就被限定在括号括起来的作用域内。但这个规则不适用于 C++98 风格的枚举型别中定义的枚举量。这些枚举量的名字属于包含着这个枚举型别的作用域，这就意味着在此作用域内不能有其他实体取相同的名字：

```cpp
enum Color { black, white, red };  // black、white、red所在作用域
                                   // 和Color相同

auto white = false;                // 错误！white已在范围内被声明过了
```

这些枚举量的名字泄漏到枚举型别所在作用域的这一事实，催生了此类枚举型别的官方术语：不限范围的（unscoped）枚举型别。它们在 C++11 中的对等物，限定作用域的（scoped）枚举型别，却不会以这样的方式泄漏名字：

```cpp
enum class Color { black, white, red };  // black、white、red所在作用域
                                         // 被限定在Color内

auto white = false;                      // 没问题，范围内并无其他“white

Color c = white;                         // 错误！范围内并无名为“white”的枚举量

Color c = Color::white;                  // 没问题

auto c = Color::white;                   // 同样没问题（还符合条款5的建议）
```

由于限定作用域的枚举型别是通过“`enum` `class`”声明的，所以有时它们也被称为枚举类。

限定作用域的枚举型别带来的名字空间污染降低，已经是“应该优先选择它，而不是不限范围的枚举型别”的足够理由。但是限定作用域的枚举型别还有第二个压倒性优势：它的枚举量是更强型别的（strongly typed）。不限范围的枚举型别中的枚举量可以隐式转换到整数型别（并能够从此处进一步转换到浮点型别）。这么一来，下面这样的语义怪胎却成为完全合法的了：

```cpp
enum Color { black, white, red };       // 不限范围的枚举型别

std::vector<std::size_t>                // 函数，返回 x 的质因数
  primeFactors(std::size_t x);

Color c = red;
...
if (c < 14.5) {                // 将 Color 型别和 double 型别值比较（！）

  auto factors =               // 计算一个 Color 型别的质因数（！）
    primeFactors(c);
  ...
}
```

仅仅是把一个简简单单的 `class` 加到 `enum` 之后，就完成了从不限范围的枚举型别到限定作用域的枚举型别的变换，整个语义一下子就变得完全不同了。从限定作用域的枚举型别到任何其他型别都不存在隐式转换路径：

```cpp
enum class Color { black, white, red };  // 不限作用域的枚举型别

Color c = Color::red;                    // 同前，但现在要加上范围限定饰词
…

if (c < 14.5) {                          // 错误！不能将Color型别和double型别值比较
  auto factors =                         // 错误！不能将Color型别传入
    primeFactors(c);                     // 要求std::size_t型别形参的函数
  …
}
```

如果你真的想要实施一个从 `Color` 到另一型别的转换，那平时你想要怎么样扭曲型别来适应你的要求，就怎么做吧，实施一个强制型别转换即可：

```cpp
if (static_cast<double>(c) < 14.5) {            // 不自然的代码，但合法

  auto factors =                                // 合法性可疑，但是
    primeFactors(static_cast<std::size_t>(c));  // 能够通过编译
  …
}
```

乍看之下，限定作用域的枚举型别相对于不限范围的枚举型别还有第三个优点，那就是限定作用域的枚举型别可以进行前置声明，亦即其型别名字可以比其中的枚举量先声明：

```cpp
enum Color;        // 错误！

enum class Color;  // 没问题
```

这是一种误导了。C++11 中，不限范围的枚举型别也可以进行前置声明，但须得在完成一些额外工作之后。这些额外工作是由以下事实带来的：一切枚举型别在 C++ 里都会由编译器来选择一个整数型别作为其底层型别。对于像 `Color` 这样的不限范围的枚举型别：

```cpp
enum Color { black, white, red };
```

编译器会选择 `char` 作为其底层型别，因为只有三个值需要表示。但有些枚举型别取值范围就大得多，例如：

```cpp
enum Status { good = 0,
              failed = 1,
              incomplete = 100,
              corrupt = 200,
              indeterminate = 0xFFFFFFFF
            };
```

这里，需要表示的取值范围是从 0 到 0xFFFFFFFF。除非是在不常见的某些机型上（其中 `char` 包含至少 32 比特），编译器一般都会选择比 `char` 更大尺寸的整数型别来表示 `Status` 的取值。

为了节约使用内存，编译器通常会为枚举型别选用足够表示枚举量取值的最小底层型别。在某些情况下，编译器会用空间来换取时间，而在这样的情况下，它们可能会不选择只具备最小可容尺寸的型别，但是它们当然需要具备优化空间的能力。为了使这种设计成为可能，C++98 就只提供了枚举型别定义（即列出所有枚举量）的支持，枚举型别声明则不允许。这么一来，编译器就可能在枚举型别被使用前，逐个地确定其底层型别选择哪一种。

但是前置声明能力的缺失还是会造成一些弊端。其中最值得一提的大概就是它会增加编译依赖性了。再考虑一下 `Status` 枚举型别：

```cpp
enum Status { good = 0,
              failed = 1,
              incomplete = 100,
              corrupt = 200,
              audited = 500,
              indeterminate = 0xFFFFFFFF
            };
```

可能整个系统都会因此而需要重新编译，即使只有一个子系统（可能只是一个函数）用到了这个新的枚举量。这是人们讨厌的事情。而这种事情利用 C++11 中为枚举型别提供的前置声明能力即可破除。举例来说，下面是一个完全成立的限定作用域的枚举型别声明，还有一个形参取用的函数：

```cpp
enum class Status;                  // 前置声明

void continueProcessing(Status s);  // 取用前置声明的枚举型别
```

若头文件中包含了这些声明，则在 `Status` 定义发生了修订时，就不会要求重新编译。犹有进者，即使 `Status` 被修改了（例如，加了一个 `audited` 枚举量），但是 `continueProcessing` 的行为未受影响（例如，由于 `continueProcessing` 并未使用 `audited`），则 `continueProcessing` 的实现也同样无须重新编译。

可是如果编译器需要在枚举型别被使用以前就知晓其尺寸，为什么 C++11 中的枚举型别就可以进行前置声明，C++98 中就不行呢？答案倒也简单：限定作用域的枚举型别的底层型别是已知的；而对于不限范围的枚举型别，你可以指定这个底层型别。

默认地，限定作用域的枚举型别的底层型别是 `int`：

```cpp
enum class Status;  // 底层型别是int
```

如果默认型别不合你意，你可以推翻它：

```cpp
enum class Status: std::uint32_t;      // Status 的底层型别是 std::uint32_t
                                       // （该型别在 <cstdint> 中包含）
```

采用这两种方法中的任何一种，编译器都能知晓限定作用域的枚举型别中的枚举量尺寸。

如果要指定不限范围的枚举型别的底层型别，做法和限定作用域的枚举型别一样。这样做了以后，不限范围的枚举型别也能够进行前置声明了：

```cpp
enum Color: std::uint8_t;  // 不限范围的枚举型别的前置声明
                           // 底层型别是std::uint8_t
```

底层型别指定同样也可以在枚举型别定义中进行：

```cpp
enum class Status: std::uint32_t { good = 0,
                                   failed = 1,
                                   incomplete = 100,
                                   corrupt = 200,
                                   audited = 500,
                                   indeterminate = 0xFFFFFFFF
                                 };
```

说了这么多有关限定作用域的枚举型别的事实，比如避免名字空间污染，不会无意中进行隐式型别转换等，可能你听到这样的话会吃惊：在至少一种情况下，不限范围的枚举型别还是有用的：那就是当需要引用 C++11 中的 `std::tuple` 型别的各个域时。例如，假设我们要为一个社交网站准备一个元组来持有名字、电子邮件和声望值：

```cpp
using UserInfo =             // 型别别名，参见条款9
  std::tuple<std::string,    // 名字
             std::string,    // 电子邮件
             std::size_t> ;  // 声望值
```

注释说明了元组中的每个域代表着什么，但是如果你在另一个源文件中看到以下的代码，注释就没有什么太大作用：

```cpp
UserInfo uInfo;                 // std::tuple型别对象
…

auto val = std::get<1>(uInfo);  // 取用域1的值
```

作为程序员，你要跟进的事项很多。你真的应该记住域 1 对应用户的电子邮件吗？我并不这么认为。而采用一个不限范围的枚举型别和域序数关联就可以消解这种记忆需要：

```cpp
enum UserInfoFields { uiName, uiEmail, uiReputation };

UserInfo uInfo;                         // 同前
...

auto val = std::get<uiEmail>(uInfo);    // 啊！取得电子邮件对应的域了
```

以上代码能够运作，有赖于 `UserInfoFields` 向 `std::size_t` 的隐式型别转换，转换结果就是 `std::get` 要求的型别。

而采用限定作用域的枚举型别版本的对应代码就啰嗦多了：

```cpp
enum class UserInfoFields { uiName, uiEmail, uiReputation };

UserInfo uInfo;  // 同前
…

auto val =
  std::get<static_cast<std::size_t>(UserInfoFields::uiEmail)>
    (uInfo);
```

要想不那么啰嗦，就得写个函数，以枚举量为形参并返回其对应的 `std::size_t` 型别的值，这样做会不太好办。`std::get` 是个模板，而你传入的值是一个模板形参（请注意这里用的是尖括号而非小括号），所以这个将枚举量变换成 `std::size_t` 型别值的函数必须在编译期就计算出结果。[条款 15](./item-15.md) 会说明，这就意味着必须使用 `constexpr` 函数。

其实，光 `constexpr` 函数还不够，因为它需要配合任何枚举型别，因此还得用 `constexpr` 函数模板。还有，如果我们做了这样的泛化，那返回值也需要泛化才行。这样就不能返回 `std::size_t`，而需要返回枚举型别的底层型别才行。这个型别可以通过 `std::underlying_type` 型别特征取得（有关型别特征的信息，参见[条款 9](./item-09.md)）。最后，我们还得把它声明为 `noexcept`（参见[条款 14](./item-14.md)），因为我们知道它从不会生成异常。如此这般的结果是一个名为 `toUType` 的函数模板，取用任意枚举量并以编译期常量形式返回其值：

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

C++14 中，`toUType` 可以作以下简化：把 `typename` `std::underlying_type`&lt;E&gt;::type 替换成时髦的 `std::underlying_type_t`（参见[条款 9](./item-09.md)）:

```cpp
template<typename E>                            // C++14
constexpr std::underlying_type_t<E>
  toUType(E enumerator) noexcept
{
  return static_cast<std::underlying_type_t<E>>(enumerator);
}
```

更时髦的 `auto` 返回值（参见[条款 3](./item-03.md)）在 C++14 中也合法：

```cpp
template<typename E>  // C++14
constexpr auto
  toUType(E enumerator) noexcept
{
  return static_cast<std::underlying_type_t<E>>(enumerator);
}
```

无论这个函数模板怎样写就，`toUType` 让我们可以用下面的方式来访问元组中的一个域：

```cpp
auto val = std::get<toUType(UserInfoFields::uiEmail)>(uInfo);
```

即使这样写，使用限定作用域的枚举型别还是比不限范围的枚举型别打的字要多，可是，它还是避免了名字空间污染和无意进行的涉及枚举量的隐式型别转换。在众多情况下，你可能会同意，多打一些字尚算是一种合理的代价，付出这样的代价所获得的能力，是避免了枚举型别技术带来的陷阱。毕竟在这种技术刚发明出来的时代，最尖端的数据通信还在用 2400 波特率的调制解调器呢。

## 要点速记

- C++98 风格的枚举型别，现在称为不限范围的枚举型别。

- 限定作用域的枚举型别仅在枚举型别内可见。它们只能通过强制型别转换以转换至其他型别。

- 限定作用域的枚举型别和不限范围的枚举型别都支持底层型别指定。限定作用域的枚举型别的默认底层型别是 `int`，而不限范围的枚举型别没有默认底层型别。

- 限定作用域的枚举型别总是可以进行前置声明，而不限范围的枚举型别却只有在指定了默认底层型别的前提下才可以进行前置声明。
