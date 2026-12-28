# 条款 3　理解 decltype

说起 `decltype`，这是个古灵精怪的东西。对于给定的名字或表达式，`decltype` 能告诉你该名字或表达式的型别。一般来说，它告诉你的结果和你预测的是一样的。不过，偶尔它也会给出某个结果，让你抓耳挠腮，不得不去参考手册或在线 FAQ 页面求得一些启发。

先从一般案例讲起——就是那些不会引发意外的案例。与模板和 `auto` 的型别推导过程（参见[条款 1](./item-01.md) 和[条款 2](./item-02.md)）相反，`decltype` 一般只会鹦鹉学舌，返回给定的名字或表达式的确切型别而已：

```cpp
const int i = 0;              // decltype(i) 是 const int

bool f(const Widget& w);      // decltype(w) 是 const Widget&
                              // decltype(f) 是 bool(const Widget&)

struct Point {
  int x, y;                   // decltype(Point::x) 是 int
};                            // decltype(Point::y) 是 int

Widget w;                     // decltype(w) 是 Widget

if (f(w)) ...                 // decltype(f(w)) 是 bool

template<typename T>          // std::vector 的简化版
class vector {
public:
  ...
  T& operator[](std::size_t index);
  ...
};

vector<int> v;                // decltype(v) 是 vector<int>
...
if (v[0] == 0) ...            // decltype(v[0]) 是 int&
```

看到了吗？没有任何意外吧。

C++11 中，`decltype` 的主要用途大概就在于声明那些返回值型别依赖于形参型别的函数模板。举个例子，假设我们想要撰写一个函数，其形参中包括一个容器，支持方括号下标语法（即“&#91;&#93;”）和一个下标，并会在返回下标操作结果前进行用户验证。函数的返回值型别须与下标操作结果的返回值型别相同。

一般来说，含有型别 T 的对象的容器，其 `operator`&#91;&#93;会返回 T&。`std::deque` 就属于这种情况，而 `std::vector` 也几乎总是属于这种情况。只有 `std::vector`&lt;`bool`&gt; 对应的 `operator`&#91;&#93; 并不返回 `bool`&，而返回一个全新对象。至于这样处理的原因和具体处理结果，在[条款 6](./item-06.md) 中会有详细探讨。在此时此地，重要的在于容器的 `operator`&#91;&#93;的返回型别取决于该容器本身。

而 `decltype` 使得这样的意思表达简单易行。下面是我们撰写该模板的首次尝试，其中演示了使用 `decltype` 来计算返回值型别。这个模板还有改进空间，但我们后面再议此事：

```cpp
template<typename Container, typename Index>  // 能运作，但是
auto authAndAccess(Container& c, Index i)     // 函须改进
  -> decltype(c[i])
{
  authenticateUser();
  return c[i];
}
```

在函数名字之前使用的那个 `auto` 和型别推导没有任何关系。它只为说明这里使用了 C++11 中的返回值型别尾序语法（trailing `return` type syntax），即该函数的返回值型别将在形参列表之后（在“-&gt;”之后）。尾序返回值的好处在于，在指定返回值型别时可以使用函数形参。比如，在 `authAndAccess` 中，我们在指定返回值型别时就可以使用 c 和 i。如果我们还是使用传统的返回值型别先序语法，那 c 和 i 会由于还未声明，从而无法使用。

采用了这么一个声明形式以后，`operator`&#91;&#93;返回值是什么型别，`authAndAccess` 的返回值就是什么型别，和我们期望的结果一致。

C++11 允许对单表达式的 `lambda` 式的返回值型别实施推导，而 C++14 则将这个允许范围扩张到了一切 `lambda` 式和一切函数，包括那些多表达式的。对于 `authAndAccess` 这种情况来说，这就意味着在 C++14 中可以去掉返回值型别尾序语法，而只保留前导 `auto`。在那样的声明形式中，`auto` 确实说明会发生型别推导。具体地说，它说明编译器会依据函数实现来实施函数返回值的型别推导：

```cpp
template<typename Container, typename Index>  // C++14;
auto authAndAccess(Container& c, Index i)     // 不甚正确
{
  authenticateUser();
  return c[i];                                // 返回值型别是根据c[i]推导出来
}
```

[条款 2](./item-02.md) 解释说，编译器会对 `auto` 指定为返回型别的函数实现模板型别推导。而在上例中，这样就会留下隐患。一如前面讨论的那样，大多数含有型别 T 的对象的容器的 `operator`&#91;&#93;会返回 T&，但是[条款 1](./item-01.md) 解释说，模板型别推导过程中，初始化表达的引用性会被忽略。考虑一下，这会对客户代码产生怎样的影响：

```cpp
std::deque<int> d;
…
authAndAccess(d, 5) = 10;  // 验证用户、并返回 d[5],
                           // 然后将其赋值为10；
                           // 这段代码无法通过编译
```

此处，d&#91;5&#93;返回的是 `int`&，但是对 `authAndAccess` 的返回值实施 `auto` 型别推导将剥去引用饰词，这么一来返回值型别就成了 `int`。作为函数的返回值，该 `int` 是个右值，所以上述代码其实是尝试将 10 赋给一个右值 `int`。这在 C++ 中属于被禁止的行为，所以代码无法通过编译。

欲让 `authAndAccess` 如我们期望般运作，就要对其返回值实施 `decltype` 型别推导，即指定 `authAndAccess` 的返回值型别与表达式 c&#91;i&#93;返回的型别完全一致。C++ 的监护人们，由于预见到在进行某些型别推导时需要采用 `decltype` 型别推导规则，在 C++14 中通过 `decltype`（`auto`）饰词解决了这个问题。乍看上去自相矛盾（怎么会又是 `decltype` 又是 `auto` 呢），其实完全合情合理：`auto` 指定了欲实施推导的型别，而推导过程中采用的是 `decltype` 的规则。总而言之，我们可以这样撰写 `authAndAccess`：

```cpp
template<typename Container, typename Index>  // C++14；能够运作，
decltype(auto)                                // 但仍函须改进
authAndAccess(Container& c, Index i)
{
  authenticateUser();
  return c[i];
}
```

现在，`authAndAccess` 的返回值型别真的和 c&#91;i&#93;返回的型别一致了。具体地说，一般情况下 c&#91;i&#93;返回 T&，`authAndAccess` 也会返回 T&。而对于少见情况，c&#91;i&#93;返回一个对象型别，`authAndAccess` 也会亦步亦趋地返回对象型别。

`decltype(auto)`并不限于在函数返回值型别处使用。在变量声明的场合上，若你也想在初始化表达式处应用 `decltype` 型别推导规则，也可以照样便宜行事：

```cpp
Widget w;

const Widget& cw = w;

auto myWidget1 = cw;            // auto型别推导：
                                // myWidget1的型别是Widget

decltype(auto) myWidget2 = cw;  // decltype型别推导：
                                // myWidget2的型别是const Widget&
```

不过，我知道现在还有两个烦恼萦绕在你的脑际。一个是我前面说过的对 `authAndAccess` 的改进，这个我还一直憋着没说呢。现在，就说一说这个问题。

再看一遍 C++14 版本的 authAndAccess:

```cpp
template<typename Container, typename Index>
decltype(auto) authAndAccess(Container& c, Index i);
```

容器的传递方式是对非常量的左值引用（lvalue-reference-to-non-const），因为返回该容器的某个元素的引用，就意味着允许客户对容器进行修改。不过这也意味着无法向该函数传递右值容器。右值是不能绑定到左值引用的（除非是对常量的左值引用，与本例情况不符）。

必须承认，向 `authAndAccess` 传递右值容器属于罕见情况。一个右值容器，作为一个临时对象，一般而言会在包含了调用 `authAndAccess` 的语句结束处被析构，而这就是说，该容器中某个元素的引用（这是 `authAndAccess`“一般情况下会返回的）会在创建它的那个语句结束时被置于空悬状态。但即使如此，向 `authAndAccess` 传递一个临时对象仍然可能是合理行为。客户可能就是想要制作该临时容量的某元素的一个副本，请看下例：

```cpp
std::deque<std::string> makeStringDeque();  // 工厂函数
                                            // 制作makeStringDeque返回的deque的第5个元素的副本

auto s = authAndAccess(makeStringDeque(), 5);
```

容器的传递方式是对非常量的左值引用（lvalue-reference-to-non-const），因为返回该容器的某个元素的引用，就意味着允许客户对容器进行修改。不过这也意味着无法向该函数传递右值容器。右值是不能绑定到左值引用的（除非是对常量的左值引用，与本例情况不符）。

如果要支持这种用法，就得修订 `authAndAccess` 的声明，以同时接受左值和右值。重载是个办法（一个重载版本声明一个左值引用形参，另一个重载版本声明一个右值引用形参），但这么一来就需要维护两个函数。避免这个后果的一个方法是让 `authAndAccess` 采用一种既能够绑定到左值也能够绑定到右值的引用形参，而[条款 24](./item-24.md) 给出了解释，说明这正是万能引用大显身手之处。这么一来，`authAndAccess` 就可以这样声明：

```cpp
template<typename Container, typename Index>  // c现在是个
decltype(auto) authAndAccess(Container&& c,   // 万能引I用了
                             Index i);
```

在本模板中，我们对于操作的容器型别并不知情，同时对下标对象型别也一样不知情。对未知型别的对象采用按值传递有着诸多风险：非必要的复制操作带来的性能隐患、对象截切（slicing）问题带来的行为异常（参见[条款 41](./item-41.md)），还有同行的嘲笑等，但是在容器下标这个特定问题上，遵循标准库中给出的下标值示例（例如 `std::string`、`std::vector` 和 `std::deque` 的 `operator`&#91;&#93;)应该是合理的，所以这里坚持使用了按值传递。

不过，我们需要更新该模板的实现，以使它与[条款 25](./item-25.md) 所教导我们的内容相符：对万能引用要应用 `std::forward`：

```cpp
template<typename Container, typename Index>  // C++14 最终版
decltype(auto)
authAndAccess(Container&& c, Index i)
{
  authenticateUser();
  return std::forward<Container>(c)[i];
}
```

这个版本可以实现我们想要的一切，但它要求使用 C++14 编译器。如果你没有，就得使用本模板的 C++11 版本。它和 C++14 版本几乎一样，只是你需要自行指定返回值型别：

```cpp
template<typename Container, typename Index>  // C++11 最终版
auto
authAndAccess(Container&& c, Index i)
-> decltype(std::forward<Container>(c)[i])
{
  authenticateUser();
  return std::forward<Container>(c)[i];
}
```

另一个你可能会有的烦恼就是我在本条款一开始指出的，`decltype` 几乎总会生成你期望的型别，但它偶尔也会吓到你。实在地讲，除非你是重度的库实现者，你一般不太会遭遇这些规则的例外情况。

想要彻底理解 `decltype` 的行为，就需要熟悉若干特殊情况。其中的大部分都太过艰涩，在本书中也不适合完全展开，但是只看一例则可以更深入地理解 `decltype` 及其使用。

将 `decltype` 应用于一个名字之上，就会得出该名字的声明型别。名字其实是左值表达式，但如果仅有一个名字，`decltype` 的行为保持不变。不过，如果是比仅有名字更复杂的左值表达式的话，decltype 就保证得出的型别总是左值引用。换言之，只要一个左值表达式不仅是一个型别为 T 的名字，它就得出一个 T&型别。这种行为一般而言没有什么影响，因为绝大多数左值表达式都自带一个左值引用饰词。例如，返回左值的函数总是返回左值引用。

但这种行为还是会导致一个值得注意的后果，请看表达式：

```cpp
int x = 0;
```

其中 x 是一个变量名字，所以 `decltype`(x）的结果是 `int`。但是如果把名字 x 放入一对小括号中，就得到了一个比仅有名字更复杂的表达式“(x)”。作为一个名字， x 是个左值，而在 C++ 的定义中，表达式（x)也是一个左值，所以 `decltype`((x)）的结果就成了 `int`&。仅仅是把一个名字放入一对小括号，就改变了 `decltype` 的推导结果！

在 C++11 中，知道了这个，其实也就是满足一下猎奇心理而已，但如果和 C++14 对 `decltype(auto)`的支持这么联合一下，一个看似无关紧要的返回值写法上的小改动，就会影响到函数的型别推导结果：

```cpp
decltype(auto) f1()
{
  int x = 0;
  …
  return x;    // decltype(x)是int，所以 f1 返回的是int
}

decltype(auto) f2()
{
  int x = 0;
  …
  return (x);  // decltype((x)）是int&，所以 f2 返回的是 int&
}
```

请注意，问题不仅仅在于 `f2` 和 `f1` 有着返回值型别的不同，更重要的是 `f2` 返回了一个局部变量的引用！这种代码会把你送上未定义行为的快车——你永远不想乘坐的那种列车。

主要的教训在于，使用 `decltype(auto)`时需要极其小心翼翼。看似是用以推导型别表达式的写法这样无关紧要的细节，却影响着 `decltype`（`auto`）得出的结果。为了保证推导所得的型别和你期望的一致，请使用[条款 4](./item-04.md) 讲述的技术。

同时，请勿因此丢掉了大局观。没错，`decltype`（无论是单独使用，还是和 `auto` 配合使用）时不时地会得出意外的型别推导结果，但那说到底并非正常情形。在正常情形下，`decltype` 产生的型别就和你期望的一致。

以上的说法在 `decltype` 应用于名字时尤其成立，因为在那种情况下，`decltype` 的行为可谓名副其实：它得出的就是该名字的声明型别（declared type）。

## 要点速记

- 绝大多数情况下，`decltype` 会得出变量或表达式的型别而不作任何修改。

- 对于型别为 T 的左值表达式，除非该表达式仅有一个名字，`decltype` 总是得出型别 T&。

- C++14 支持 `decltype`(`auto`)，和 `auto` 一样，它会从其初始化表达式出发来推导型别，但是它的型别推导使用的是 `decltype` 的规则。
