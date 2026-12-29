# 条款 2　理解 auto 型别推导

如果你已经读完了有关模板型别推导的[条款 1](./item-01.md)，那么你已经基本上了解有关 `auto` 型别推导的一切必要知识了。因为，除了一个奇妙的例外情况以外，`auto` 型别推导就是模板型别推导。这怎么可能？和模板型别推导打交道的是模板、函数和形参，而 `auto` 和它们秋毫无犯。

事实固然如此，但不影响上面的结论成立。在模板型别推导和 `auto` 型别推导可以建立起一一映射，它们之间也确实存在双向的算法变换。

[条款 1](./item-01.md) 中，我们用来解释模板型别推导的函数模板形如：

```cpp
template<typename T>
void f(ParamType param);
```

而一次调用则形如：

```cpp
f(expr);  // 以某表达式调用f
```

在 f 的调用语句中，编译器会利用 `expr` 来推导 T 和 `ParamType` 的型别。

当某变量采用 `auto` 来声明时，`auto` 就扮演了模板中的 T 这个角色，而变量的型别饰词则扮演的是 `ParamType` 的角色。说来话长，不如看看下面的例子：

```cpp
auto x = 27;
```

在这个例子中， x 的型别饰词就是 `auto` 自身。而在下例的声明中，

```cpp
const auto cx = x;
```

型别饰词成了 `const` `auto`，再看下例，

```cpp
const auto& rx = x;
```

型别饰词又成了 `const` `auto`&。在上述这些例子中，若要推导 x、`cx` 和 `rx` 的型别，编译器的行为就仿佛对应于每个声明生成了一个模板和一次使用对应的初始化表达式针对该模板的调用似的：

```cpp
template<typename T>  // 为推导 x 的型别而生成的概念性模板（译注 1）
void func_for_x(T param);

func_for_x(27);       // 概念性调用语句：推导得出的param的型别
                      // 就是 x 的型别

template<typename T>  // 为推导cx的型别而生成的概念性模板
void func_for_cx(const T param);

func_for_cx(x);       // 概念性调用语句：推导得出的param的型别
                      // 就是cx的型别

template<typename T>  // 为推导rx的型别而生成的概念性模板
void func_for_rx(const T& param);
func_for_rx(x);  // 概念性调用语句：推导得出的param的型别
                 // 就是rx的型别
```

译注 1：所谓概念性模板、概念性语句，意指仅仅是概念上等价，而并不是说编译器真的生成了该模板和语句。

如我所言，为 `auto` 推导型别，除了在一个例外情况下（马上就要讨论这种情况），和为模板推导型别一模一样。

[条款 1](./item-01.md) 根据 `ParamType` 的特征，即一般形式的函数模板中 `param` 的型别饰词，将模板型别推导分成三种情况。而在采用 `auto` 进行变量声明中，型别饰词取代了 `ParamType`，所以也存在三种情况：

情况 1：型别饰词是指针或引用，但不是万能引用。

情况 2：型别饰词是万能引用。

情况 3：型别饰词既非指针也非引用。

情况 1 和情况 3，我们已经在前面的例子中见过：

```cpp
auto x = 27;         // 情况3（x既非指针也非引用）

const auto cx = x;   // 情况3（cx同样既非指针也非引用）

const auto& rx = x;  // 情况1（rx是个引用，但不是万能引用）
```

情况 2 的运作也和你的期望一致：

```cpp
auto&& uref1 = x;   // x的型别是int，且是左值，
                    // 所以uref1的型别是int&

auto&& uref2 = cx;  // cx的型别是constint，且是左值，
                    // 所以uref2的型别是constint&

auto&& uref3 = 27;  // 27的型别是int，且是右值，
                    // 所以uref3的型别是int&&
```

[条款 1](./item-01.md) 以一段数组和函数名字如何在非引用型别饰词的前提下退化成指针的讨论收官。同样的结论也适用 `auto` 型别推导：

```cpp
const char name[] =          // name的型别是constchar[13]
  "R. N. Briggs";

auto arr1 = name;            // arr1的型别是constchar*

auto& arr2 = name;           // arr2的型别是constchar（&)[13]

void someFunc(int, double);  // someFunc是个函数，型别是void(int，double)

auto func1 = someFunc;       // func1的型别是void（*)(int，double)
auto& func2 = someFunc;  // func2的型别是void（&)（int，double）
```

如你所见，`auto` 型别推导和模板型别推导的运作是类似的，它们不过是硬币的正反两面。

只有一处不同。我们先观察一下，若要声明一个 `int`，并将其初始化为值 27，C++98 中有两种可选语法：

```cpp
int x1 = 27;
int x2(27);
```

而 C++11 为了支持统一初始化（uniform initialization），增加了下面的语法选项：

```cpp
int x3 = { 27 };
int x4{ 27 };
```

共计四种语法，然而结果却殊途同归：得到一个值为 27 的 `int`。

但正同[条款 5](./item-05.md) 所述，采用 `auto` 声明变量，相比采用固定型别声明变量更具优势，所以将上面变量声明中的 `int` 替换成 `auto` 好了。直截了当的文本替换就得到了下面这段代码：

```cpp
auto x1 = 27;
auto x2(27);
auto x3 = { 27 };
auto x4{ 27 };
```

这些声明都能通过编译，但结果却与一开始并不全部相同。前面两个语句确实仍然声明了一个型别为 `int`、值为 27 的变量，而后面两个语句，却声明了这么一个变量，其型别为 `std::initializer_list`&lt;`int`&gt;，且含有单个值为 27 的元素！

```cpp
auto x1 = 27;      // 型别是int，值是27
auto x2(27);       // 同上
auto x3 = { 27 };  // 型别是std::initializer_list<int>，值是{27}
auto x4{ 27 };     // 同上
```

这是有关 `auto` 的一条特殊的型别推导规则所致。当用于 `auto` 声明变量的初始化表达式是使用大括号括起时，推导所得的型别就属于 `std::initializer_list`。这么一来，如果型别推导失败（例如，大括号里的值型别不一），则代码就通不过编译：

```cpp
auto x5 = { 1, 2, 3.0 };  // 错误！
                          // 推导不出std::initializer_list<T>中的T
```

这是有关 `auto` 的一条特殊的型别推导规则所致。当用于 `auto` 声明变量的初始化表达式是使用大括号括起时，推导所得的型别就属于 `std::initializer_list`。这么一来，如果型别推导失败（例如，大括号里的值型别不一），则代码就通不过编译：正如注释所指出的那样，这种情况下型别推导会失败，但是重点在于，要意识到这里发生了两种型别推导。第一种源于 `auto` 的使用：`x5` 的型别需要推导。而 `x5` 的初始化表达式是用大括号括起的，所以 `x5` 必须推导为一个 `std::initializer_list`。但 `std::initializer_list` 是个模板，它要根据某个型别 T 产生实例型别 `std::initializer_list`&lt;T&gt;，而这就意味着 T 的型别也必须被推导出来。而这后一次推导就落人了第二种型别推导，即模板型别推导的范畴了。在本例中，该推导会失败，因为大括号括起的初始化表达式中的值型别不一。

对于大括号初始化表达式的处理方式，是 `auto` 型别推导和模板型别推导的唯一不同之处。当采用 `auto` 声明的变量使用大括号初始化表达式进行初始化时，推导所得的型别是 `std::initializer_list` 的一个实例型别。但是，如果向对应的模板传入一个同样的初始化表达式，型别推导就会失败，代码将不能通过编译：

```cpp
auto x = { 11, 23, 9 };  // x的型别是std::initializer_list<int>

template<typename T>     // 带有形参的模板
void f(T param);         // 与×的声明等价的声明式

f({ 11, 23, 9 });        // 错误！无法推导T的型别
```

所以，`auto` 和模板型别推导真正的唯一区别在于，`auto` 会假定用大括号括起的初始化表达式代表一个 `std::initializer_list`，但模板型别推导却不会。

不过，你若指定该模板中 `param` 的型别为 `std::initializer_list`&lt;T&gt;，则在 T 的型别未知时，模板型别推导机制会推导出 T 应有的型别：

```cpp
template<typename T>
void f(std::initializer_list<T> initList);

f({ 11, 23, 9 });  // T的型别推导为int
                   // 从而initList的型别std：:initializer_list<int>
```

你可能会奇怪，为什么 `auto` 型别推导为大括号括起的初始化表达式设立了这么一条特殊规则，而模板型别推导却没有。我自己也奇怪。实话实说，对此我找不到一个有说服力的解释。但规则就是规则，它意味着当你采用 `auto` 来声明变量，而且初始化表达式是用大括号括起的话，推导得到的型别总是 `std::initializer_list`。极其重要的是，如果你想要拥抱统一初始化的哲学——就是说，会自然而然地把初始化值括在大括号里的话，那么务请牢记这条规则。C++11 程序设计中的一个经典错误，就是明明把变量声明成了一个 `std::initializer_list`，其实本意却并非如此。正是由于这个陷阱的存在，很多程序员都只在必要的时候才会使用大括号括起的初始化表达式（至于什么是必要的时候，请参见[条款 7](./item-07.md)）。

关于 C++11，上面所说的就是全部了。但是关于 C++14，还有别的话要说。C++14 允许使用 `auto` 来说明函数返回值需要推导（参见[条款 3](./item-03.md)），而且 C++14 中的 `lambda` 式也会在形参声明中用到 `auto`。然而，这些 `auto` 用法是在使用模板型别推导而非 `auto` 型别推导。所以，带有 `auto` 返回值的函数若要返回一个大括号括起的初始化表达式，是通不过编译的：

```cpp
auto createInitList()
{
  return { 1, 2, 3 };  // 错误：无法为{1，2，3}完成型别推导
}
```

同样地，用 `auto` 来指定 C++14 中 `lambda` 式的形参型别时，也不能使用大括号括起的初始化表达式：

```cpp
std::vector<int> v;
...

auto resetV =
  [&v](const auto& newValue) { v = newValue; }; // C++14

...

resetV({ 1, 2, 3 });                            // 错误！无法为 { 1, 2, 3 } 完成型别推导
```

## 要点速记

- 在一般情况下，`auto` 型别推导和模板型别推导是一模一样的，但是 `auto` 型别推导会假定用大括号括起的初始化表达式代表一个 `std::initializer_list`,但模板型别推导却不会。

- 在函数返回值或 `lambda` 式的形参中使用 `auto`，意思是使用模板型别推导而非 `auto` 型别推导。
