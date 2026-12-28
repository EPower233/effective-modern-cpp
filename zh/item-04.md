# 条款 4　掌握查看型别推导结果的方法

采用何种工具来查看型别推导结果，取决于你在软件开发过程的哪个阶段需要该信息。我们将研究三个可能的阶段：撰写代码阶段、编译阶段和运行时阶段。

## IDE 编辑器

IDE 中的代码编辑器通常会在你将鼠标指针悬停至某个程序实体，如变量、形参、函数等时，显示出该实体的型别。例如以下这段代码：

```cpp
const int theAnswer = 42;

auto x = theAnswer;
auto y = &theAnswer;
```

IDE 编辑器很可能会显示出，x 的型别推导结果是 `int`，而 y 则是 `const` `int`&#42;。

要让这种方法奏效，代码就多多少少要处于一种可编译的状态。因为让 IDE 提供此类信息的工作原理是让 C++ 编译器（或至少也是其前端）在 IDE 内执行一轮。如果该编译器不能在分析你的代码时得到足够的有用信息，自然也就无法显示出推导出了何种型别。

对于像 `int` 这样的平凡型别，从 IDE 能得到的信息大体良好。不过你很快就会看到，一旦较为复杂的型别现身，IDE 显示的信息就不太有用了。

## 编译器诊断信息

想要让编译器显示其推导出的型别，一条有效的途径是使用该型别导致某些编译错误。而报告错误的消息几乎肯定会提及导致该错误的型别。

例如，我们想要查看上例中的 x 和 y 推导而得的型别。我们先声明一个类模板，但不去定义它。像这样的代码就能够很好地完成任务：

```cpp
template<typename T>  // 只声明 TD而不定义；
class TD;             // TD是“型别显示类”（TypeDisplayer）的缩写
```

只要试图具现该模板，就会诱发一个错误消息，原因是找不到具现模板所需要的定义。如果想查看 x 和 y 的型别，且试用 x 和 y 的型别去具现 `TD` 即可：

```cpp
TD<decltype(x)> xType;  // 诱发包括x和y的型别的错误消息
TD<decltype(y)> yType;
```

这里我把变量的名字取为“变量名字+Type”的形式，因为这么一来错误消息就更有可能产生有助于我找到所追寻的信息。对于上述代码，我使用的编译器之一给出的诊断信息包含以下部分：

```cpp
error: aggregate 'TD<int> xType' has incomplete type and
    cannot be defined
error: aggregate 'TD<const int *> yType' has incomplete type
    and cannot be defined
```

另一个编译器给出了同样的信息，只是形式不同：

```cpp
error: 'xType' uses undefined class 'TD<int>'
error: 'yType' uses undefined class 'TD<const int *>'
```

除了格式各异以外，只要采用了这种手段，所有我测试过的编译器都产生出了包含有用型别信息的错误消息。

## 运行时输出

使用 `printf` 来显示型别信息（我可没有教你用 `printf` 哟），这种方法只有到了运行期才能使用，却可以对于型别输出的格式提供完全的控制。困难之处在于为你关心的型别创立一种适于显示的字符表示。你可能会想，“这有什么难的，不就是 `typeid` 和 `std::type_info::name` 吗？”沿着这个思路下去，查看 x 和 y 的推导型别的任务就落实成了以下代码：

```cpp
std::cout << typeid(x).name() << '\n';         // display types for
std::cout << typeid(y).name() << '\n';         // x and y
```

这种手段依赖于以下事实：针对某个对象，如 x 和 y 调用 `typeid`，就得到了一个 `std::type_info` 对象，而后者拥有一个成员函数 `name`。该函数产生一个代表型别的 C-style 的字符串（即一个 `const` `char`&#42;）。

对于 `std::type_info::name` 的调用不保证返回任何有意义的内容，但是各家的实现都会在这个返回内容上做些文章，使得它有一些用处。但这用处的大小就参差不齐了。例如，GNU 和 Clang 的编译器会报告结果说， x 的型别是“i”，而 y 的型别是“PKi”。如果你了解一下背景，那就可以读懂这样的结果：在这些编译器的输出中，“i”就表示“`int`”，“`PK`”就表示“pointer to konst `const`”（指涉到常量的指针）（这两种编译都支持一种叫做 c++filt 的工具，可以解读这种做过“混淆”的型别）。微软的编译器产生的输出就不那么神秘： x 的型别是“`int`”，而 y 的型别是“`int` `const`&#42;”

由于针对 x 和 y 的报告结果都正确，你可能会觉得型别报告的问题已经大功告成。不过且慢，再看一个较为复杂的例子：

```cpp
template<typename T>
void f(const T& param);           // f是打算调用的函数模板

std::vector<Widget> createVec();  // 工厂函数

const auto vw = createVec();      // 使用工厂函数返回值初始化vW

if (!vw.empty()) {
  f(&vw[0]);                      // 调用f
  …
}
```

这段代码涉及一个用户自定义型别（`Widget`）、一个 STL 容器（`std::vector`），还有一个 `auto` 变量（`vw`），在需要查看编译器进行型别推导的需求方面比较有代表性。例如，如果能了解一下究竟传递给模板型别形参 T 和 f 的函数形参 `param` 的是什么型别，那将是十分理想的。

在这个问题上放手一搏使用 `typeid`，十分直截了当。只需添加一些代码来显示你想查看的型别即可：

```cpp
template<typename T>
void f(const T& param)
{
  using std::cout;
  cout << "T =     " << typeid(T).name() << '\n';     // 显示 T

  cout << "param = " << typeid(param).name() << '\n'; // 显示 param 的型别
  ...
}
```

GNU 和 Clang 编译器产生的可执行文件会输出以下结果：

```cpp
T =     PK6Widget
param = PK6Widget
```

我们已经知道，在这些编译器的输出中，`PK` 的意思是“指涉到常量的指针”，所以唯一神秘的部分就是数字 6 了。其实这个数字的意思是紧随其后的类名（`Widget`）的字符数。所以这个编译器告诉我们，T 和 `param` 的型别都是 `const` `Widget`&#42;。

微软编译器的结果也一样：

```cpp
T =     class Widget const *
param = class Widget const *
```

三个彼此独立的编译器不约而同地给出了相同结果，这给人以信息正确的印象。不过，再仔细观察一下就会发现问题。在模板 f 中，`param` 被声明成型别 `const T&`。如果是这样，T 和 `param` 居然型别一样，这不奇怪吗？如果 T 是 `int`，那 `param` 的型别就该是 `const` `int`&才是，完全不应该是同一个型别。

很不幸的是，`std::type_info::name` 并不可靠。就拿上例来说，三种编译器报告的型别都不正确。犹有进者，这种不正确的结果是符合标准要求的，因为标准规格上说，`std::type_info::name` 中处理型别的方式就仿佛是向函数模板按值传递形参一样。这么一来，根据[条款 1](./item-01.md)，若该型别是个引用型别，其引用性将被忽略；而如果移除了引用性以后，该型别还带有 `const`（或 `volatile`）饰词，则其常量性和挥发性同样会被移除。这就是为什么 `param` 的型别本该是 `const` `Widget`&#42;`const`&，却被报告成 `const` `Widget`&#42;：首先，该型别的引用性被移除，尔后返回的指针型别的常量性也被消灭。

同样不幸的是，IDE 显示的型别信息也不可靠，至少在实用性方面不可靠。同样是上面这个例子，有一个 IDE 编辑器把 T 的型别显示成这样（我没有做任何修饰）：

```cpp
const
std::_Simple_types<std::_Wrap_alloc<std::_Vec_base_types<Widget,
std::allocator<Widget> >::_Alloc>::value_type>::value_type *
```

同一个编辑器把 `param` 的型别显示成这样：

```cpp
const std::_Simple_types<...>::value_type *const &
```

这个没有 T 的型别看起来那么吓人，但是中间的“..”意义你不会懂，直到有一天你意识到原来 IDE 通过它来表达的意思是“此处略去属于 T 型别的一部分的任何东西”，反正不管怎么样，在处理这样的代码方面，你的开发环境总是做得更出色。

如果你天生觉得依靠库比依靠运气来得好，那你会倍感欣慰，因为 `std::type_info::name` 和 IDE 跌倒的地方，Boost 的 TypeIndex 库（常写作 Boost.TypeIndex）的设计却能站稳。虽然说该库不是标准 C++ 的一部分，但 IDE 和像 `TD` 这样的模板也不是。Boost 库（可以从 boost.com 获取）的好处还不止于此，它跨平台、开源，并且其许可即使在有着最偏执的法务的团队也能照用不误。这么一来，Boost 库和那些依赖标准库的代码有几乎同样的可移植性。

以下介绍我们的函数 f 是如何在使用 Boost.TypeIndex 的条件下产生精确的型别信息的：

```cpp
#include <boost/type_index.hpp>

template<typename T>
void f(const T& param)
{
  using std::cout;
  using boost::typeindex::type_id_with_cvr;

  // 显示 T 的型别
  cout << "T =     "
       << type_id_with_cvr<T>().pretty_name()
       << '\n';

  // 显示 param 的型别
  cout << "param = "
       << type_id_with_cvr<decltype(param)>().pretty_name()
       << '\n';
  ...
}
```

这种方法的工作原理是函数模板 boost::typeindex::type&#95;id&#95;with&#95;cvr 接受一个型别实参（我们想要获取信息的型别），而且不会移除 `const`、`volatile` 和引用饰词（这也是该模板的名字中为什么含有 `with_cvr` 字样），该函数模板返回一个 boost::typeindex::type&#95;index 对象，它利用成员函数 `pretty_name` 产生一个包含人类可读的型别表示的 `std::string`。

有了这样一个 f 的实现，再重新考量那个使用 `typeid` 时产生了错误的 `param` 型别信息的调用：

```cpp
std::vector<Widget> createVec();  // I厂函数

const auto vw = createVec();      // 使用工厂函数返回值初始化vw

if (!vw.empty()) {
  f(&vw[0]);                      // 调用f
  …
}
```

在使用 GNU 和 Clang 编译器的情况下，Boost.TypeIndex 产生了以下的（精确）输出：

```cpp
T =     Widget const*
param = Widget const* const&
```

微软编译器取得的结果本质上完全相同：

```cpp
T =     class Widget const *
param = class Widget const * const &
```

这种近似稳定性固然美好，但是重要之处在于，请记住无论是 IDE 编辑器、编译器错误消息，还是像 Boost.TypeIndex 这样的库都仅仅是你弄明白你的编译器推导所得型别的辅助工具。它们都十分有用，但是说到底，理解[条款 1](./item-01.md)～[条款 3](./item-03.md) 的型别推导知识这一点无可替代。

## 要点速记

- 利用 IDE 编辑器、编译器错误消息和 Boost.TypeIndex 库常常能够查看到推导而得的型别。有些工具产生的结果可能会无用，或者不准确。所以，理解 C++ 型别推导规则是必要的。
