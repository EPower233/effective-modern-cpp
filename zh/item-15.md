# 条款 15　只要有可能使用 constexpr，就使用它

如果 C++11 中引入的新词要评出一个“最令人困惑”大奖，那么 `constexpr` 很可能获此殊荣。当它应用于对象时，其实就是一个加强版的 `const`；但应用于函数时，却有着相当不同的意义。将其中的困惑之处彻底解释明白是值得的，因为如果 `constexpr` 真的反映了你想表达的内容，那么这就是你肯定需要使用它的场合。

表面上看，`constexpr` 表示的是这样的值：它不仅是 `const`，而且在编译阶段就已知。可是这种说法并不全面，因为当 `constexpr` 应用在函数上时，就比它的名字所示的内容更加微妙了。为了不剧透，现在我只能把话说到这儿：关于 `constexpr` 函数的结果，你既不能断定它是 `const`，也不能假定其值在编译阶段就已知。最怪的是，这些都是有意设计的语言特性。也就是说，`constexpr` 函数不产生 `const` 或是编译阶段就已知的结果，这是一件好事！

但是，我们且先从 `constexpr` 对象讲起。这些对象，其实真的具备 `const` 属性；其实，真的是在编译阶段就已知（严格地说，它们的值是在翻译期间决定的，而翻译不仅包括编译，还包括链接。除非你是撰写 C++ 编译器或链接器的作者，否则这样的严格性对你而言并没有产生什么区别效应，也就是你可以毫无顾虑地认为 `constexpr` 对象是在编译期间决定的）。

在编译阶段就已知的值拥有种种特权。比如，它们可能被放置在只读内存里，尤其对于嵌人式系统开发工程师来说，这可是非常重要的语言特性。更广泛的应用场景里，在编译阶段就已知的常量整型值可以用在 C++ 要求整型常量表达式的语境中。这些语境包括数组的尺寸规格、整型模板实参（包括 `std::array` 型别对象的长度）、枚举量的值、对齐规格等。如果你需要使用一个变量来表示这些值，你当然会想把它们声明为，因为这么一来编译器就能保证它们具备一个编译期的值：

```cpp
int sz;                          // 非constexpr变量

…

constexpr auto arraySize1 = sz;  // 错误！sz的值在编译期未知

std::array<int, sz> data1;       // 错误！一样的问题

constexpr auto arraySize2 = 10;  // 没问题，10是个编译期常量
std::array<int, arraySize2> data2; // 没问题，arraySize2 是个 constexpr
```

请注意，`const` 并未提供和 `constexpr` 同样的保证，因为 `const` 对象不一定经由编译期已知值来初始化：

```cpp
int sz;                           // 仍是非constexpr变量

…

const auto arraySize = sz;        // 没问题，arraySize是sz的一个const副本

std::array<int, arraySize> data;  // 错误！arraySize的值非编译期可知
```

-言以蔽之，所有 `constexpr` 对象都是 `const` 对象，而并非所有的 `const` 对象都是 `constexpr` 对象。如果你想让编译器提供保证，让变量拥有一个值，用于要求编译期常量的语境，那么能达到这个目的的工具是 `constexpr`，而非 `const`。

而 `constexpr` 对象的使用场景中如果涉及 `constexpr` 函数，那就更加有意思了。这样的函数在调用时若传入的是编译期常量，则产出编译期常量。如果传入的是直至运行期才知晓的值，则产出运行期值。按这样的说法，好像你无法预知它们的行为，但这么理解是不对的。正确的理解方式是以下这样：

`constexpr` 函数可以用在要求编译期常量的语境中。在这样的语境中，若你传给一个 `constexpr` 函数的实参值是在编译期已知的，则结果也会在编译期间计算出来。如果任何一个实参值在编译期未知，则你的代码将无法通过编译。

在调用 `constexpr` 函数时，若传入的值有一个或多个在编译期未知，则它的运作方式和普通函数无异，亦即它也是在运行期执行结果的计算。这意味着，如果函数执行的是同样的操作，仅仅应用的语境一个是要求编译期常量的，一个是用于所有其他值的话，那就不必写两个函数。`constexpr` 函数就可以同时满足所有需求。

假设我们需要一种数据结构来持有某个实验的结果，而该实验可以采用多种途径进行。例如，在实验过程中，照明级别可以设定为高、低或关，风扇转速和温度等也一样。如果实验中有 n 种相关的环境条件，而每种有三个可能状态，那么一共会产生 3"种组合。这么一来，欲存储所有条件组合下的实验结果就需要足以放置 3”个值的空间。假定所有结果都是个 `int`，且 n 在编译期可知（或可计算），那么 `std::array` 就是一种合理的数据结构选择。不过，我们需要某种途径在编译期计算出 3"。C++ 标准库提供了 `std::pow`，它确实在数学上完成了我们需要的功能，但是对于我们的目标来说，它还存在两个问题。首先，`std::pow` 的工作对象是浮点型别，而我们需要的是一个整型结果。其次，`std::pow` 并不是 `constexpr` 的（换言之，即使向它传入的是编译期的值，它也不保证返回编译期的结果），所以我们不能使用它来指定 `std::array` 的尺寸。

幸运的是，我们可以撰写出所需的 `pow` 函数。后面我会展示如何撰写，但现在我们先来看看它要如何被声明和使用：

```cpp
constexpr                                   // pow是个constexpr函数
int pow(int base, int exp) noexcept         // 且不会抛出异常
{                                           // 实现见后
  …
}

constexpr auto numConds = 5;                // 条件数量

std::array<int, pow(3, numConds)> results;  // results有
                                            // 3^numConds个元素
```

回忆一下，`pow` 前面写的那个 `constexpr` 并不表明 `pow` 要返回一个 `const` 值，它表明的是如果 `base` 和 `exp` 是编译期常量，`pow` 的返回结果就可以当一个编译期常量使用；如果 `base` 和 `exp` 中有一个不是编译期常量，则 `pow` 的返回结果就将在执行期计算。这么一来就意味着，`pow` 不仅可以用在诸如编译期计算之物 `std::array` 的尺寸这样的语境，还可以用于执行期语境，例如：

```cpp
auto base = readFromDB("base");  // 在执行期取得这些值
auto exp = readFromDB("exponent");
auto baseToExp = pow(base, exp); // pow 函数在执行期被调用
```

由于 `constexpr` 函数必须在传入编译期常量时能够返回编译期结果，它们的实现就必须加以限制。而在 C++11 和 C++14 中，这样的限制还有所不同。

在 C++11 中，`constexpr` 函数不得包含多于一个可执行语句，即一条 `return` 语句。这个限制听上去限制极大，但其实没有那么大，因为我们还有两条技巧可以用来拓展 `constexpr` 函数的表达力。首先，条件运算符？：可以用于需要使用 `if`-else 语句；其次，用到循环的地方可以用递归代替。所以，`pow` 可以像下面这样实现：

```cpp
constexpr int pow(int base, int exp) noexcept
{
  return (exp == 0 ? 1 : base * pow(base, exp - 1));
}
```

这么写虽然可以运作，但是除非是忠实的函数式程序员，不会有人觉得这样的写法很漂亮。C++14 中，限制条件大大地放宽了，所以下面这样的实现也成为可能了：

```cpp
constexpr int pow(int base, int exp) noexcept    // C++14
{
  auto result = 1;
  for (int i = 0; i < exp; ++i) result *= base;

  return result;
}
```

`constexpr` 函数仅限于传入和返回字面型别（literal type），意思就是这样的型别能够持有编译期可以决议的值。在 C++11 中，所有的内建型别，除了 `void`，都符合这个条件。但是用户自定义型别同样可能也是字面型别，因为它的构造函数和其他成员函数可能也是 `constexpr` 函数。

```cpp
class Point {
public:
  constexpr Point(double xVal = 0, double yVal = 0) noexcept
  : x(xVal), y(yVal)
  {}

  constexpr double xValue() const noexcept { return x; }
  constexpr double yValue() const noexcept { return y; }
  void setX(double newX) noexcept { x = newX; }
  void setY(double newY) noexcept { y = newY; }

private:
  double x, y;
};
```

此处，`Point` 的构造函数被声明成了 `constexpr` 函数，由于传入它的实参在编译期可知，构造出来的 `Point` 对象的数据成员，其值也是在编译期可知的。如此初始化出来的 `Point` 对象，也自然具备了 `constexpr` 属性。

```cpp
constexpr Point p1(9.4, 27.7);  // 没问题，在编译期“运行”
                                // constexpr构造函数

constexpr Point p2(28.8, 5.3);  // 同样没问题
```

类似地，访问器 `xValue` 和 `yValue` 也可以声明为 `constexpr`，原因在于，若它们是通过一个在编译期已知其值的 `Point` 对象，即一个 `constexpr` `Point` 对象来调用的话，数据成员 x 和 y 的值就可以在编译期获知。从而，就能够撰写出这样的 `constexpr` 函数，它调用 `Point` 的访问器并使用其返回结果来初始化 `constexpr` 对象：

```cpp
constexpr
Point midpoint(const Point& p1, const Point& p2) noexcept
{
  return { (p1.xValue() + p2.xValue()) / 2,    // 调用 constexpr
           (p1.yValue() + p2.yValue()) / 2 };  // 成员函数
}

constexpr auto mid = midpoint(p1, p2);         // 使用constexpr函数的结果
                                               // 来初始化constexpr对象
```

这很让人激动。这就意味着，对象 `mid`，尽管在其初始化过程中涉及了构造函数、访问器、还有个非成员函数的调用，却仍可以在只读内存中得以创建！这就意味着，你可以将一个诸如 `mid.xValue() * 10` 的表达式运用到模板形参中，或是指定枚举量的表达式中！注 6 这就意味着，传统上那条划在编译期完成的工作和运行期完成的工作之间相当严格的界线已经开始变得模糊。并且，有些传统上会在运行期完成的工作已经可以迁至编译期完成。迁过去的代码越多，你的软件就会运行得越快（不过，编译会用更久）。

由于 `constexpr` 函数必须在传入编译期常量时能够返回编译期结果，它们的实现就必须加以限制。在 C++11 中，有两个限制使得 `Point` 的成员函数 `setX` 和 `setY` 无法声明为 `constexpr`。首先，它们修改了操作对象，可是在 C++11 中，`constexpr` 函数都隐式地被声明为 `const` 的了。<sup>译注 4</sup> 其次，它们的返回型别是 `void`，而在 C++11 中，`void` 并不是个字面型别。不过这两个限制在 C++14 中都被解除了，所以在 C++14 中，就连设置器也可以声明为 `constexpr`。

注 6：因为 `Point`::`xValue` 返回的是 `double`，`mid`.`xValue()`&#42;10 的型别也是 `double`。而浮点型别固然不能用于具现模板，或指定枚举值，但却可以用作一个更大表达式的一部分来生成整数型别。例如，`static_cast`&lt;`int`&gt;(`mid`.`xValue()`&#42;10)就可以用于具现模板，以及指定枚举值了。

```cpp
class Point {
public:
  ...

  constexpr void setX(double newX) noexcept     // C++14
  { x = newX; }

  constexpr void setY(double newY) noexcept     // C++14
  { y = newY; }

  ...

};
```

所以这就使得人们能够写出下面这样的代码：

```cpp
// 返回p相对于原点的中心对称点（C++14)
constexpr Point reflection(const Point& p) noexcept
{
  Point result;              // 创建---个非const的Point对象

  result.setX(-p.xValue());  // 设置其x和y成员的值
  result.setY(-p.yValue());

  return result;             // 返回result的副本
}
```

而客户代码可以是这样：

```cpp
constexpr Point p1(9.4, 27.7);  // 同上
constexpr Point p2(28.8, 5.3);
constexpr auto mid = midpoint(p1, p2);

constexpr auto reflectedMid =   // reflectedMid的值为
  reflection(mid);              // (-19.1 -16.5),
                                // 且在编译期就已知
```

本条款给出的建议是：只要有可能使用 `constexpr`，就使用它。看到这里，我希望你已经清楚地了解了原因。比起非 `constexpr` 对象或 `constexpr` 函数而言，`constexpr` 对象或是 `constexpr` 函数可以用在一个作用域更广的语境中。通过在所有可能的情况下运用 `constexpr`，你也就将代码中对象和函数能够使用的情景范围拓展至最大了。

译注 4：这里说的并非函数返回值的 `const` 属性，而是指成员函数的 `const` 饰词，这意味着该成员函数不能修改其操作对象（严格地说是不能修改其非 `mutable` 数据成员）。

需要重点提请注意的是，`constexpr` 是对象和函数接口的组成部分。`constexpr` 实际上宣告的是：“但凡任何 C++ 要求在此使用一个常量表达式的语境，皆可以用我。”一旦你把一个对象或函数声明成了 `constexpr`，客户就可以将其用于这种语境。而万一你后来又感觉你对 `constexpr` 的运用不当，然后移除了它，这个动作就可以导致无穷无尽的客户代码被拒绝编译（仅仅是向函数体里出于调试或性能调优的目的而增添一条 I/o 语句就可能导致这么个局面，因为通常来说，`constexpr` 函数里是不允许有 I/O 语句的）。“只要有可能使用 `constexpr`，就使用它”这句话中的“只要有可能”的含义就是你是否有一个长期的承诺，将由 `constexpr` 带来的种种限制施加于相关的函数和对象之上。

## 要点速记

- `constexpr` 对象都具备 `const` 属性，并由编译期已知的值完成初始化。

- `constexpr` 函数在调用时若传入的实参值是编译期已知的，则会产出编译期结果。

- 比起非 `constexpr` 对象或 `constexpr` 函数而言，`constexpr` 对象或是 `constexpr` 函数可以用在一个作用域更广的语境中。
