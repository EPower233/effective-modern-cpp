# 条款 23　理解 std::move 和 std::forward

从讲述 `std::move` 和 `std::forward` 不做什么来开始这一章，不无裨益。须知，`std::move` 并不进行任何移动，`std::forward` 也不进行任何转发。<sup>译注 1</sup> 这两者在运行期都无所作为。它们不会生成任何可执行代码，连一个字节都不会生成。

`std::move` 和 `std::forward` 都是仅仅执行强制型别转换的函数（其实是函数模板）。`std::move` 无条件地将实参强制转换成右值，而 `std::forward` 则仅在某个特定条件满足时才执行同一个强制转换。就是这样。虽然这样的解释可能会引发一堆新的问题，但是，从根本意义上说，故事讲到这里就全部讲完了。

要把故事讲得更具体一些的话，请看看下面这个 C++11 中 `std::move` 的示例实现。它不完全符合标准的所有细节，但已经非常接近了：

```cpp
template <typename T>  // 位于名字空间std内
typename remove_reference<T>::type&& move(T&& param) {
  using ReturnType =                         // 别名声明
      typename remove_reference<T>::type&&;  // 参见条款9

  return static_cast<ReturnType>(param);
}
```

我在这段代码中突出标注了两处。一处是函数名字，因为返回值的型别规格实在长，我不想让它喧宾夺主。还有一处就是那个强制型别转换语句，这构成了函数的实质部分。如你所见，`std::move` 的形参是指涉到一个对象的引用（准确地说，是万能引用——参见[条款 24](./item-24.md)），它返回的是指涉到同一个对象的引用。

译注 1：英文单词“`move`”的字面意义是“移动”，“`forward`”的字面意义是“转发”。此处强调的是函数的行为与其字面意义不符，这一点无法翻译，只能注出。下同。

函数返回值的“&&”部分，暗示着 `std::move` 返回的是个右值引用。但是，如[条款 28](./item-28.md) 所言，如果 T 碰巧是个左值引用的话，那么「&&就成了左值引用。为了避免这种情况发生，它将型别特征（参见[条款 9](./item-09.md)）`std::remove_reference` 应用于 T，从而保证“&&"应用在一个非引用型别之上。这么一来，就可以确保 `std::move` 返回的是右值引用，而这一点十分重要，因为从该函数返回的右值引用肯定是右值。综上所述，`std::move` 将实参强制转换成了右值，而这就是该函数全部的所作所为。

多说一句，如果采用 C++14，`std::move` 就可以以更简明扼要的方式实现。有了函数返回值型别推导（参见[条款 3](./item-03.md)）和标准库中的别名模板 `std::remove_reference_t`（参见[条款 9](./item-09.md)），`std::move` 就可 L 这样撰写：

```cpp
template <typename T>           // C++14实现
decltype(auto) move(T&& param)  // 仍在名字空间std内
{
  using ReturnType = remove_reference_t<T>&&;
  return static_cast<ReturnType>(param);
}
```

看起来省力多了，不是吗？

由于 `std::move` 只做一件事，就是把实参强制转换成右值，就有人曾经提过建议，说该函数更好的命名可能会是 `rvalue_cast` 之类。即便有过这样的建议，现在定下来的命名已经是 `std::move`，我们就得记牢 `std::move` 要做什么，不做什么。它做的是强制型别转换，不做的是移动。

当然，右值是可以实施移动的，所以在一个对象上实施了 `std::move`，就是告诉编译器该对象具备可移动的条件。这就是 `std::move` 得名的原因：它简化了对象是否可移动的表述。

说实话，右值也仅在通常情况下能够移动。假设你在撰写一个用以表示注解的类。该类的构造函数取用了一个 `std::string` 型别的形参来构成注解，并将该形参复制到一个数据成员中。参阅了[条款 41](./item-41.md) 的内容以后，你声明了一个按值传递的形参：

```cpp
class Annotation {
public:
  explicit Annotation(std::string text);  // 待复制的形参，
                                          // 根据条款41的说法，选择按值传递
  …
};
```

但是 `Annotation` 的构造函数只需要读取 `text` 的值，而不需要修改。所以，遵循着由来已久的传统“只要有可能使用 `const` 就使用”，你修订了代码，把 `text` 声明为 `const`:

```cpp
class Annotation {
public:
  explicit Annotation(const std::string text)
  …
};
```

为了避免付出将 `text` 复制入数据成员的过程产生的复制操作成本，你按照[条款 41](./item-41.md) 的建议，对 `text` 实施了 `std::move`，从而产生了一个右值：

```cpp
class Annotation {
public:
  explicit Annotation(const std::string text)
      : value(std::move(text))  // 将text“移动入”value；
        { … }                   // 这段代码实际的所作所为和乍看之下有所不同！

        …

private:
  std::string value;
};
```

这段代码顺利地通过了编译。这段代码顺利地完成了链接。这段代码顺利地跑了起来。这段代码把数据成员 `value` 设置成了 `text` 的内容。这段代码近乎完美地实现了你想像中一切，唯一美中不足的是，`text` 并非是被移动，它还是被复制入 `value` 的。没错，`text` 已经被 `std::move` 强制转换成为一个右值。但是，`text` 是被声明为 `const` `std::string` 的，所以在强制转换之前，是个左值 `const` `std::string`，而强制转换的结果是个右值 `const` `std::string`，经过这番折腾以后常量性保留了下来。

考虑一下，当编译器需要决定调用哪一个 `std::string` 的构造函数时，会面临什么情景。选项有两个：

```cpp
class string {                // std::string实际上是个 typedef,
public:                       // 代表std::basic_string<char>
  string(const string& rhs);  // 复制构造函数
  string(string&& rhs);       // 移动构造函数
  …
};
```

在 `Annotation` 的构造函数的成员初始化列表中，`std::move`（`text`）的结果是个 `const` `std::string` 型别的右值。这个右值无法传递给 `std::string` 的移动构造函数，因为移动构造函数只能接受非常量 `std::string` 型别的右值引用作为形参。可是，这样一个右值却可以传递给复制构造函数，因为指涉到常量的左值引用允许绑定到一个常量右值型别的形参。因此，成员初始化最终会调用的是 `std::string` 的复制构造函数，即使 `text` 已经被转换成了一个右值！这种行为对于维持常量正确性至关重要，因为将值移出对象通常会改动该对象，所以语言不应该允许常量对象传递到有可能改动它们的函数（例如移动构造函数）。

从本例中，可以习得两点经验：首先，如果想取得对某个对象执行移动操作的能力，则不要将其声明为常量，因为针对常量对象执行的移动操作将一声不响地变换成复制操作；其次，`std::move` 不仅不实际移动任何东西，甚至不保证经过其强制型别转换后的对象具备可移动的能力。关于针对任意对象实施过 `std::move` 的结果，唯一可以确定的是，该结果会是个右值。

`std::forward` 的身世与 `std::move` 类似，只是 `std::move` 会无条件地将其实参强制转换为右值型别不同，`std::forward` 仅在特定条件下才实施这样的强制型别转换。换言之，`std::forward` 是一个有条件强制型别转换。为了理解这强制型别转换何时实施，何时不实施，回忆一下 `std::forward` 的典型使用场景。其中最常见的，就是某个函数模板取用了万能引用型别为形参，随后将其传递给另一个函数：

```cpp
void process(const Widget& lvalArg);  // 处理左值
void process(Widget&& rvalArg);       // 处理右值

template <typename T>          // 把param传递给process
void logAndProcess(T&& param)  // 的函数模板
{
  auto now =  // 取得当前时间
      std::chrono::system_clock::now();

  makeLogEntry("Calling 'process'", now);
  process(std::forward<T>(param));
}
```

考虑两种调用 `logAndProcess` 的情形，一种向其传入左值，一种向其传入右值：

```cpp
Widget w;

logAndProcess(w);             // 调用时传人左值
logAndProcess(std::move(w));  // 调用时传入右值
```

在 `logAndProcess` 内，形参 `param` 被传递给函数 `process`。而 `process` 依据形参是左值还是右值型别进行了重载，所以我们很自然地会期望，当调用 `logAndProcess` 时若传入的是个左值，则该左值可以在被传递给 `process` 函数仍被当作一个左值；而当调用 `logAndProcess` 时若传入的是个右值，则调用是 `process` 取用右值型别的那个重载版本。

但是，所有函数形参皆为左值，`param` 亦不例外。是故，所有 `logAndProcess` 内对 `process` 的调用都会是取用了左值型别的那个重载版本。为了避免这种结果，就需要一种机制，当且仅当用来初始化 `param` 的实参（即传递给 `logAndProcess` 的实参）是个右值的条件下，把 `param` 强制转换成右值型别。这恰恰就是 `std::forward` 所做的一切。这就是为何说 `std::forward` 是有条件强制型别转换：仅当其实参是使用右值完成初始化时，它才会执行向右值型别的强制型别转换。

你可能会疑惑，`std::forward` 何以知晓其实参是否通过右值完成初始化。例如，在上述代码中，`std::forward` 是如何分辨 `param` 是通过左值还是右值完成了初始化的呢？一句话：该信息是被编码到 `logAndProcess` 的模板形参 T 中的。该形参被传递给 `std::forward` 后，随即由后者将编码了信息恢复出来。具体的原理细节参见[条款 28](./item-28.md)。

既然 `std::move` 和 `std::forward` 归根结底都不过是强制型别转换，唯一不同就在于 `std::move` 始终实施强制型别转换，而 `std::forward` 仅仅有时会实施。这么一来，你不免会问，是否可以弃用 `std::move` 而只用 `std::forward`。从纯粹技术的视角，答案是肯定的：有 `std::forward` 就足够了，`std::move` 并不是必不可少的。当然如果这么说的话，这两个函数没有一个是必不可少的，因为我们可以在要用的地方自行撰写这些强制型别转换嘛。但是，我希望你们能够同意说如果真这么干，实在有点，，令人生厌。

`std::move` 的诱人之处在于：一是方便，二是减少错误可能，三是更加清晰。考虑一个类，我们打算用它进行移动构造函数的调用次数的跟踪。所需要的全部设施，就是一个随着移动构造操作而递增的静态计数器罢了。假设类中的唯一非静态数据成员是个 `std::string` 型别的对象，以下是个实现移动构造函数的经典途径（即利用 `std::move`) :

```cpp
class Widget {
public:
  Widget(Widget&& rhs) : s(std::move(rhs.s)) { ++moveCtorCalls; }

  …

private:
  static std::size_t moveCtorCalls;
  std::string        s;
};
```

如果采用 `std::forward` 来实现相同的行为，代码看起来会长成这样：

```cpp
class Widget {
public:
  Widget(Widget&& rhs)                       // 离经叛道
      : s(std::forward<std::string>(rhs.s))  // 结果错误
  {
    ++moveCtorCalls;
  }  // 的实现

  …
};
```

首先要注意，`std::move` 只取用一个函数实参（`rhs`.s），而 `std::forward` 则既须取用一个函数实参（`rhs`.s），又须取用一个模板型别实参（`std::string`）；其次要注意，传递给 `std::forward` 的实参型别应当是个非引用型别，因为习惯上它编码的所传递实参应该是个右值（参见[条款 28](./item-28.md)）。这两项合起来，就意味着一是 `std::move` 在调用时比 `std::forward` 需要打的字更少；再是省去了需要传递一个型别实参且由它编码的须是个右值型别的麻烦。同时，采用 `std::move` 也消除了传递了错误型别的可能性（例如 `std::string`&，这会导致数据成员 s 被复制构造而非移动构造）。

更为重要的是，使用 `std::move` 所要传达的意思是无条件地向右值型别的强制型别转换，而使用 `std::forward` 则想说明仅仅对绑定到右值的引用实施向右值型别的强制型别转换。这是两个非常不同的行为。前者是典型地为移动操作做铺垫，而后者仅仅是传递（转发）一个对象到另一个函数，而在此过程中无论该对象原始型别具备左值性（lvalueness）和右值性（rvalueness），都保持原样。这两个行为是如此不同，因而最好使用两个不同函数（以及函数名字）来区分这两者。

## 要点速记

- `std::move` 实施的是无条件的向右值型别的强制型别转换。就其本身而言，它不会执行移动操作。

- 仅当传入的实参被绑定到右值时，`std::forward` 才针对该实参实施向右值型别的强制型别转换。

- 在运行期，`std::move` 和 `std::forward` 都不会做任何操作。
