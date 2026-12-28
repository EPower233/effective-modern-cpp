# 条款 22　使用 Pimpl 习惯用法时，将特殊成员函数的定义放到实现文件中

假如曾经有过和过长构建时间的抗争经历，你就应该熟悉 Pimpl 习惯用法（“Pimpl"意为“pointer to implementation”，即指涉到实现的指针）。这种技巧就是把某类的数据成员用一个指涉到某实现类（或结构体）的指针替代，尔后把原来在主类中的数据成员放置到实现类中，并通过指针间接访问这些数据成员。例如，考虑某 `Widget` 类如下：

```cpp
class Widget {        // 位于头文件“widget.h”内
public:
  Widget();
  …
private:
  std::string name;
  std::vector<double> data;
  Gadget g1, g2, g3;  // Gadget是某种用户自定义型别
};
```

因为 `Widget` 的数据成员属于 `std::string`、`std::vector` 和 `Gadget` 等多种型别，这些型别所对应的头文件必须存在，`Widget` 才能通过编译，这就说明 `Widget` 的客户必须 #`include`&lt;`string`&gt;、&lt;`vector`&gt;，以及 gadget.h。这些头文件增加了 `Widget` 的客户的编译时间，此外，它们也使得这些客户依赖于这些头文件的内容。假如某个头文件的内容发生了改变，则 widget 的客户必须重新编译。标准头文件&lt;`string`&gt; 和&lt;`vector`&gt; 不会经常改变，但 gadget.h 却有可能会经常修订。

把 C++98 中的 Pimpl 习惯用法在这里实施，可以用一个指涉到已声明但未定义的结构的裸指针来替换 `Widget` 的数据成员：

```cpp
class Widget {  // 仍位于头文件“widget.h”内
public:
  Widget();
  ~Widget();    // 析构函数变得必要，见下
  …

private:
  struct Impl;  // 声明实现结构体
  Impl *pImpl;  // 以及指涉到它的指针
};
```

由于 `Widget` 不再提及 `std::string`，`std::vector` 和 `Gadget` 型别，`Widget` 客户不再需要 #`include` 这些型别的头文件。这会使编译速度提升，同时也意味着即使这些头文件的内容发生了改变，`Widget` 的客户也不会受到影响。

一个已声明但未定义的型别称为非完整型别。`Widget`::`Impl` 就是这样的型别。针对非完整型别，可以做的事情极其有限，但是声明一个指涉到它的指针就是其中之一。Pimpl 习惯用法正是利用了这一点。

Pimpl 习惯用法的第一部分，是声明一个指针型别的数据成员，指涉到一个非完整型别，第二部分是动态分配和回收持有从前在原始类里的那些数据成员的对象，而分配和回收代码则放在实现文件中。例如，对于 widget 而言，这部分代码就位于 widget.cpp 内：

```cpp
#include "widget.h"  // 位于实现文件“widget.cpp”内
#include "gadget.h"
#include <string>
#include <vector>
struct Widget::Impl {                  // Widget::Impl 的实现
  std::string name;                    // 包括此前在 Widget 中的数据成员
  std::vector<double> data;
  Gadget g1, g2, g3;
};

Widget::Widget()               // 为本 Widget 对象分配数据成员所需内存
: pImpl(new Impl)
{}

Widget::~Widget()              // 为本 Widget 对象析构数据成员
{ delete pImpl; }
```

这里，我把 #`include` 指令展示出来，是为了说明对 `std::string`、`std::vector` 和 `Gadget` 所对应的头文件的总体依赖仍然存在。然而，这些依赖已经从 widget.h（对 `Widget` 客户可见并由他们使用）转移到了 widget.cpp 中（因而只对 `Widget` 实现者可见并被使用）。我也已经高亮标注了动态分配和回收 `Impl` 对象的代码。由于当 `Widget` 被析构时需要回收该对象，所以就要求 `Widget` 具备一个析构函数。

但是我展示的是 C++98 的代码，它们散发着上一个千年的腐朽气息。其中使用了裸指针、裸 `new` 运算符和裸 `delete` 运算符，一切都是如此地……赤裸裸。本章的主旨在于优先选用智能指针，而非裸指针。如果我们需要的是在 `Widget` 构造函数里动态分配一个 `Widget`::`Impl` 对象，同时在 `Widget` 析构时自动释放该对象，那么 `std::unique_ptr` （参见[条款 18](./item-18.md)）正是我们所需要的工具。用 `std::unique_ptr` 替代指涉到 `Impl` 的裸指针以后，头文件的代码就会长成这样：

```cpp
class Widget {  // 位于头文件“widget.h”内
public:
  Widget();
  …

private:
  struct Impl;
  std::unique_ptr<Impl> pImpl;  // 使用智能指针而非裸指针
};
```

而实现文件则如此这般：

```cpp
#include "widget.h"  // 位于实现文件“widget.cpp”内
#include "gadget.h"
#include <string>
#include <vector>
struct Widget::Impl {                  // 同前
  std::string name;
  std::vector<double> data;
  Gadget g1, g2, g3;
};

Widget::Widget()                       // 根据条款 21
: pImpl(std::make_unique<Impl>())      // 使用 std::make_unique
{}                                     // 创建 std::unique_ptr
```

你可能会注意到，`Widget` 的析构函数不复存在了。那是因为，我们无须再为其撰写代码。当 `std::unique_ptr` 被析构时，它会自动析构它所指涉到的对象，因此我们不需要自己析构任何东西。这也正是智能指针吸引人的地方之一：它们消除了手动释放资源的要求。

这段代码本身能够通过编译，但遗憾的是甚至最平凡的客户代码都通不过编译：

```cpp
#include "widget.h"

Widget w;  // 错误!
```

具体产生的错误信息，依赖你使用的编译器种类。但错误信息文本通常会提及诸如在非完整型别上实施了 `sizeof` 或 `delete` 运算符，而这些属于不可以实施于该种型别的操作之列。

使用 `std::unique_ptr` 来实现 Pimpl 习惯用法会导致惨败，这让人十分震惊，原因是：① `std::unique_ptr` 号称可以支持非完整型别；② Pimpl 习惯用法是 `std::unique_ptr` 最广泛应用的场景之一。幸运的是，使这些代码正常运作起来十分容易，只需对于问题的产生原因有个基本的了解即可。

该问题是由 w 被析构时（例如，离开作用域时）所生成的代码引起的。在那一时刻，析构函数被调用，在使用了 `std::unique_ptr` 的类定义里，我们未声明析构函数，因为无须为其撰写代码。根据编译器生成特种成员函数的基本规则（参见[条款 17](./item-17.md)），编译器为我们生成了一个析构函数。在该析构函数内，编译器会插入代码来调用 `Widget` 的数据成员 `pImpl`。`pImpl` 是个 `std::unique_ptr`&lt;`Widget`::`Impl`&gt; 型别的对象，即一个使用了默认析构器的 `std::unique_ptr`。默认析构器是在 `std::unique_ptr` 内部使用 `delete` 运算符来针对裸指针实施析构的函数。然而，在实施 `delete` 运算符之前，典型的实现会使用 C++11 中的 `static_assert` 去确保裸指针未指涉到非完整型别。这么一来，当编译器为 `Widget` w 的析构函数产生代码时，通常就会遇到一个失败的 `static_assert`，从而导致了错误信息的产生。这个错误信息和 w 被析构的位置有关，因为 `Widget` 的析构函数与其他编译器产生的特种成员函数一样，基本上隐式 `inline` 的。

这个编译错误通常会标示在 w 生成的那一代码行，因为正是这行源代码的显式创建对象导致了后来的隐式析构。

为解决这一问题，只需保证在生成析构 `std::unique_ptr`&lt;`Widget`::`Impl`&gt; 代码处，`Widget`::`Impl` 是个完整型别即可。只要型别的定义可以被看到，它就是完整的。而 `Widget`::`Impl` 的定义位于 widget.cpp 中的。因此，成功编译的关键在于让编译器看到 `Widget` 的析构函数的函数体（即，编译器将要生成代码来析构 `std::unique_ptr` 型别的数据成员之处）的位置在 widget.cpp 内部的 `Widget`::`Impl` 定义之后。

这个实现起来就简单了。在 widget.h 内声明 widget 的析构函数，但不要在那里定义它：

```cpp
class Widget {  // 同前，位于头文件“widget.h”内
public:
  Widget();
  ~Widget();    // 仅声明
  …

private:        // 同前
  struct Impl;
  std::unique_ptr<Impl> pImpl;
};
```

在 widget.cpp 内定义之，位置在 `Widget`::`Impl` 定义之后：

```cpp
#include "widget.h"           // 同前，位于实现文件 “widget.cpp” 内
#include "gadget.h"
#include <string>
#include <vector>

struct Widget::Impl {         // 同前，Widget::Impl
  std::string name;
  std::vector<double> data;
  Gadget g1, g2, g3;
};

Widget::Widget()              // 同前
: pImpl(std::make_unique<Impl>())
{}

Widget::~Widget()             // ~Widget 的定义
{}
```

这段代码运作如期，打字也最少。但如果你想强调，由编译器生成的析构函数会做正确的事情，而声明它的唯一理由只是想要使得其定义出现在 `Widget` 的实现文件中，那么你可以在析构函数的函数体后写上“=`default`”来表达该定义：

```cpp
Widget::~Widget() = default;  // 效果同上
```

使用了 Pimpl 习惯用法的类，自然支持移动操作，因为编译器生成的移动操作完全符合预期，即针对 `std::unique_ptr` 执行移动操作。可是[条款 17](./item-17.md) 解释过，在 `Widget` 中声明析构函数的举动会阻止编译器产生移动操作，所以假如你需要支持移动操作，就必须自己声明该函数。既然编译器产生的版本是正确的，你很有可能会尝试如下实现：

```cpp
class Widget {                                // 仍位干头文件“widget.h”内
public:
  Widget();
  ~Widget();

  Widget(Widget&& rhs) = default;             // 想法正确
  Widget& operator=(Widget&& rhs) = default;  // 代码错误！

  …

private:                                      // 同前
  struct Impl;
  std::unique_ptr<Impl> pImpl;
};
```

这种手法会导致和类中没有声明析构函数一样的问题，产生该问题的基本原因也相同。编译器生成的移动赋值操作需要在重新赋值前析构 `pImpl` 指涉到的对象，但在 `Widget` 的头文件里 `pImpl` 指涉到的是个非完整型别。`move` 构造函数出问题的原因有所不同，这里的问题在于，编译器会在 `move` 构造函数内抛出异常的事件中生成析构 `pImpl` 的代码，而对 `pImpl` 析构要求 `Impl` 具备完整型别。

由于产生原因一如此前，修复手法也是如法炮制，把移动操作的定义移入实现文件里：

```cpp
class Widget {              // 仍位于头文件“widget.h”内
public:
  Widget();
  ~Widget();

  Widget(Widget&& rhs);     // 仅声明
  Widget& operator=(Widget&& rhs);

  …

private:                    // 同前
  struct Impl;
  std::unique_ptr<Impl> pImpl;
};

#include <string>           // 仍位于实现文件“widget.cpp”内
…

struct Widget::Impl { … };  // 同前

Widget::Widget()            // 同前
: pImpl(std::make_unique<Impl>())
{}

Widget::~Widget() = default;                        // 同前

Widget::Widget(Widget&& rhs) = default;             // 在这里
Widget& Widget::operator=(Widget&& rhs) = default;  // 放置定义
```

Pimpl 习惯用法是一种可以在类实现和类使用者之间减少编译依赖性的方法，但从概念上说，Pimpl 习惯用法并不能改变类所代表的事物。最初的 `Widget` 类包含了 `std::string`，`std::vector` 以及 `Gadget` 型别数据成员，如果假设 `Gadget` 类像 `std::string` 和 `std::vector` 一样可以复制，那么自然 `Widget` 类也支持复制操作。我们需要自己撰写这些函数，原因是：①编译器不会为像 `std::unique_ptr` 那样的只移型别生成复制操作；②即使编译器可以生成，其生成的函数也只能复制 `std::unique_ptr`（即，实施的是浅复制)，而我们希望的则是复制指针所指涉到的内容（即，实施深复制）。

根据目前已经熟悉的规矩，我们在头文件里声明这些函数，并在实现文件里实现它们：

```cpp
class Widget {                         // 仍位于头文件 “widget.h” 内
public:
  …                                    // 其他函数，同前

  Widget(const Widget& rhs);           // 仅声明
  Widget& operator=(const Widget& rhs);

private:                               // 同前
  struct Impl;
  std::unique_ptr<Impl> pImpl;
};

#include "widget.h"                    // 同前，位于实现文件 “widget.cpp” 内
…

struct Widget::Impl { ... };           // 同前

Widget::~Widget() = default;           // 其他函数，同前

Widget::Widget(const Widget& rhs)              // 复制构造函数
: pImpl(std::make_unique<Impl>(*rhs.pImpl))
{}

Widget& Widget::operator=(const Widget& rhs)   // 复制赋值运算符
{
  *pImpl = *rhs.pImpl;
  return *this;
}
```

两种函数的实现都符合常规，在每一种情况中，每种情况下，我们都是从源对象（`rhs`）到目的对象（&#42;`this`）简单地复制了 `Impl` 的结构体的内容。我们并未逐项地复制每个字段，而是利用了编译器为 `Impl` 类创建的复制操作会自动逐项复制这些字段的特性。总之，我们通过采用 `Widget`::`Impl` 的编译器生成的复制操作实现了 `Widget` 的复制操作。值得注意的是，在此复制构造函数中，我们还遵循了[条款 21](./item-21.md) 的建议：尽量使用 `std::make_unique` 而非直接使用 `new` 表达式。

为达到实现 pimpl 习惯用法的目的，应该选用的是 `std::unique_ptr` 智能指针，因为在对象内部（例如，在 `Widget` 内部）的 `pImpl` 指针拥有相应的实现对象（例如，`Widget`::`Impl` 对象）的专属所有权。值得指出的是，如果我们在这里使用 `std::shared_ptr` 而非 `std::unique_ptr` 来实现 `pImpl`，则本条款的建议不再适用。在这个前提下，无须在 `Widget` 中声明析构函数。而由于没有用户自定义的析构函数，编译器会很乐意生成移动操作并精确地按我们想要的方式运作。给定 widget.h 中的代码如下：

```cpp
class Widget {                  // 位于头文件“widget.h”内
public:
  Widget();                     // 不再有析构函数或移动操作的声明
  …
private:
  struct Impl;
  std::shared_ptr<Impl> pImpl;  // 使用l std::shared_ptr
                                // 而非 std::unique_ptr
};
```

使用 #`include` 指令包含 widget.h 以后的客户代码如下：

```cpp
Widget w1;

auto w2(std::move(w1));  // 针对w2实施移动构造

w1 = std::move(w2);      // 针对w2实施移动赋值
```

一切编译和运行结果都如所期：`w1` 会被默认构造，其值被移动到 `w2`，然后该值又被移回 `w1`，最后 `w1` 和 `w2` 都被析构（从而导致指涉到的 `Widget`::`Impl` 类对象被析构）。

`std::unique_ptr` 和 `std::shared_ptr` 这两种智能指针在实现 `pImpl` 指针行为时的不同，源自它们对于自定义析构器的支持的不同。对于 `std::unique_ptr` 而言，析构器型别是智能指针型别的一部分，这使得编译器会产生更小尺寸的运行期数据结构以及更快速的运行期代码。如此高效带来的后果是，欲使用编译器生成的特种函数（例如，析构函数或移动操作），就要求其指涉到的型别必须是完整型别。而对于 `std::shared_ptr` 而言，析构器的型别并非智能指针型别的一部分，这就需要更大尺寸的运行时期数据结构以及更慢一些的目标代码，但在使用编译器生成的特种函数时，其指涉到的型别却并不要求是完整型别。

就 Pimpl 习惯用法而言，并不需要在 `std::unique_ptr` 和 `std::shared_ptr` 的特性之间作出权衡，因为 `Widget` 和 `Widget`::`Impl` 这样的类之间的关系是专属所有权，所以在此处 `std::unique_ptr` 就是完成任务的合适工具。话说回来，还是需要了解，在其他情景下—存在共享所有权的情景下（从而 `std::shared_ptr` 成为合适的设计选项），就大可不必忍受 `std::unique_ptr` 所带来的必须自行撰写一系列函数定义的煎熬。

## 要点速记

- Pimpl 惯用法通过降低类的客户和类实现者之间的依赖性，减少了构建遍数。

- 对于采用 `std::unique_ptr` 来实现的 `pImpl` 指针，须在类的头文件中声明特种成员函数，但在实现文件中实现它们。即使默认函数实现有着正确行为，也必须这样做。

- 上述建议仅适用于 `std::unique_ptr`，但并不适用 `std::shared_ptr`。
