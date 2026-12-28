# 条款 6　当 auto 推导的型别不符合要求时，使用带显式型别的初始化物习惯用法

[条款 5](./item-05.md) 解释了使用 `auto` 声明变量相对于显式指定型别而言，可以带来若干技术上的优势。但是有的情况下，你想往东，`auto` 型别推导的结果偏偏向西。举个例子，假设我有一个函数接受一个 `Widget` 并返回一个 `std::vector`&lt;`bool`&gt;，其中每一个 `bool` 元素都代表着 `Widget` 是否提供一种特定功能：

```cpp
std::vector<bool> features(const Widget& w);
```

再假设，这里面的第 5 个比特代表的意思是：`Widget` 是否具有高优先级。所以我们会写出下面的代码：

```cpp
Widget w;
…

bool highPriority = features(w)[5];  // w具有高优先级吗?
…

processWidget(w, highPriority);      // 按照w的优先级来处理之
```

这段代码没有什么问题，它会运行得很好。不过，只要我们做一个看似无害的改变，把 `highPriority` 从显式型别改成 `auto`，

```cpp
auto highPriority = features(w)[5];    // w 具有高优先级吗？
```

情况顿时急转直下。所有的代码仍然可以编译，但是其行为则变得不再可以预期了：

```cpp
processWidget(w, highPriority);  // 未定义行为！
```

正如注释所言，这个对 `processWidget` 的调用现在会导致未定义行为。但为什么会这样呢？答案有点儿出乎意料。在那段改用了 `auto` 的代码中，`highPriority` 的型别不再是 `bool` 了。尽管从概念上说，`std::vector`&lt;`bool`&gt; 应该持有的是 `bool` 型别的元素，但 `std::vector`&lt;`bool`&gt; 的 `operator`&#91;&#93;的返回值并不是容器中的一个元素的引用（对于其他所有形参型别而言，`std::vector::operator`&#91;&#93;都返回这样的值，单单 `bool` 是个例外）。它返回的是个 `std::vector`&lt;`bool`&gt;::reference 型别的对象（这是个嵌套在 `std::vector`&lt;`bool`&gt; 里面的类）。

之所以要弄出个 `std::vector`&lt;`bool`&gt;::reference，是因为 `std::vector`&lt;`bool`&gt; 做过特化，用了一种压缩形式表示其持有的 `bool` 元素，每个 `bool` 元素用一个比特来表示。这种做法给 `std::vector`&lt;`bool`&gt; 的 `operator`&#91;&#93;带来了一个问题，因为按理说 `std::vector`&lt;T&gt; 的 `operator`&#91;&#93;应该返回一个 T&，然而 C++ 中却禁止比特的引用。既然不能返回一个 `bool`&，`std::vector`&lt;`bool`&gt; 的 `operator`&#91;&#93;转而返回了一个表现得像 `bool`&的对象。而这个把戏若要成功，`std::vector`&lt;`bool`&gt;::reference 型别的对象就要在所有能用 bool&的地方保证它们也能用。实现这个效果的原理是，`std::vector`&lt;`bool`&gt;::reference 做了一个向 `bool` 的隐式型别转换（目标型别不是 `bool`&，而是 `bool`。如果要把 `std::vector`&lt;`bool`&gt;::reference 模拟 `bool`&的全部技术都解释明白，哪怕是要偏题了。所以，这里我只给出一点说明，那就是这个隐式型别转换不过是一堵更大的马赛克墙上的一块砖而已）。

且先记着这些，然后再看一遍原始代码中的这一句：

```cpp
bool highPriority = features(w)[5];  // 显式声明 highPriority的型别
```

这里，`features` 返回了一个 `std::vector`&lt;`bool`&gt; 对象，然后针对该对象执行 `operator`&#91;&#93;。尔后，`operator`&#91;&#93; 返回一个 `std::vector`&lt;`bool`&gt;::reference 型别的对象，该对象紧接着被隐式转换为一个初始化 `highPriority` 所需的 `bool` 对象。所以，`highPriority` 的值最终被设定为 `features` 所返回的 `std::vector`&lt;`bool`&gt; 对象的第 5 个比特，一如所愿。

对比一下用 `auto` 来声明 `highPriority` 时所发生的事：

```cpp
auto highPriority = features(w)[5];  // highPriority 的型别由推导而得
```

和前面一样，`features` 返回了一个 `std::vector`&lt;`bool`&gt; 对象，然后针对该对象执行 `operator`&#91;&#93;。尔后，`operator`&#91;&#93; 返回一个 `std::vector`&lt;`bool`&gt;::reference 型别的对象，可是从这里开始就不一样了，因为 `auto` 会把 `highPriority` 的型别推导成 `std::vector`&lt;`bool`&gt;::reference。这么一来，`highPriority` 的值就完全不可能会是 `features` 所返回的 `std::vector`&lt;`bool`&gt; 对象的第 5 个比特了。

在后一种情况下，`highPriority` 的值取决于 `std::vector`&lt;`bool`&gt;：:reference 的实现。有一种实现让对象含有一个指针，指涉到一个机器字（word），该机器字持有那个被引用的比特，再加上基于那个比特对应的字的偏移量。考虑一下，如果 `std::vector`&lt;`bool`&gt;::reference 真的是这样实现的话，`highPriority` 的初始化将会如何完成。

对 `features` 的调用会返回一个 `std::vector`&lt;`bool`&gt; 型别的临时对象。该对象没有名字，但为讨论方便，我称之为 `temp`。针对 `temp` 执行 `operator`&#91;&#93;，返回一个 `std::vector`&lt;`bool`&gt;::reference 型别的对象，该对象含有～个指涉到机器字的指针，该机器字在一个持有 `temp` 所管理的那样比特的数据结构中，还要加上在第 5 个比特所对应的机器字的偏移量。由于 `highPriority` 是 `std::vector`&lt;`bool`&gt;::reference 对象的一个副本，所以 `highPriority` 也含有一个指涉到 `temp` 中的机器字的指针，加上还要加上在第 5 个比特所对应的机器字的偏移量。在表达式结束处，`temp` 会被析构，因为它是一个临时对象。结果，`highPriority` 会含有一个空悬指针（dangling pointer），最终导致调用 `processWidget` 时出现的未定义行为：

```cpp
processWidget(w, highPriority);  // 未定义行为！
                                 // highPriority含有空悬指针
```

`std::vector`&lt;`bool`&gt;::reference 是个代理类的实例。所谓代理类，就是指为了模拟或增广其他型别的类。代理类的用途广泛。比如说，`std::vector`&lt;`bool`&gt;：:reference 就是为了制造 `std::vector`&lt;`bool`&gt; 的 `operator`&#91;&#93;返回了一个比特的引用的假象。再比如说，标准库中的智能指针（参见第 4 章）也是代理类，它们是为了将资源管理嫁接到裸指针之上。代理类的应用源远流长。事实情况是“代理”乃是软件设计模式万神殿中拥有最多信徒者之一。

有些代理类的设计让客户一望即知，这样的例子有 `std::shared_ptr` 和 `std::unique_ptr`。而其他一些代理类则设计得多少有些隐藏在背后的意思，`std::vector`&lt;`bool`&gt;：:reference 就是这样的“隐形”代理，它的同胞兄弟，`std::bitset` 相对应的 `std::bitset::reference` 也一样。

同样属于代理类阵营的，还有另外一些 C++ 库中的类，它们采用了一种叫做表达式模板的技术。一开始开发这种库是为了提高数值计算代码的效率。例如，给定一个类 `Matrix`，以及 `Matrix` 型别的对象 `m1`、`m2`、`m3` 和 `m4`,

```cpp
Matrix sum = m1 + m2 + m3 + m4;
```

如果 `Matrix` 对象的 `operator`+ 返回的是结果的代理，而非结果本身，则上述表达式的计算会高效得多。所以，两个 `Matrix` 对象的 `operator`+ 会返回一个代理类对象，比如 Sum&lt;`Matrix`，`Matrix`&gt;，而不是一个 `Matrix` 对象。和 `std::vector`&lt;`bool`&gt;::reference 与 `bool` 一样，从代理类到 `Matrix` 也会有一个隐式型别转换，从而允许 `sum` 使用位于“=右侧的表达式生成的代理对象进行初始化（这种对象的型别往往会对整个初始化表达式进行编码，生成像 Sum&lt;Sum&lt;Sum&lt;`Matrix`，`Matrix`&gt;，`Matrix`&gt;，`Matrix`&gt; 这样的型别，这显然是需要对使用它的客户屏蔽的）。

一个普遍的规律是，“隐形”代理类和 `auto` 无法和平共处。这种类的对象往往会设计成仅仅维持到单个语句之内存在，所以，如果要创建这种类的变量，往往就是违反了基本的库设计的假定前提。这就是 `std::vector`&lt;`bool`&gt;::reference 的情形，而我们也看到了，违反这样的假定前提会导致未定义行为。

所以，你要防止写出这样的代码：

```cpp
auto someVar = “隐形”代理型别表达式;
```

但如何才能知道代码中正在使用代理类呢？使用了它们的软件也未必会张扬其存在。它们天生隐形，至少概念上如此！还有，一旦发现了它们的踪影，是否真的就因此要放弃 `auto` 以及[条款 5](./item-05.md) 中描述的那么多好处呢？

让我们先回答“如何发现”的问题。尽管“隐形”的代理类设计出来的本意是在日常应用中进行低空飞行以避开程序员的雷达，使用它们的库往往会在文档中写明这一点。你对于自己使用的库作出的基础决定方面愈是熟悉，你就愈是不会对它们使用了代理的场合视而不见。

文档若不够，头文件来凑。源代码想要完全掩盖住代理对象是不太可能的。代理对象大多数是由客户意欲调用的函数所返回的，所以函数签名往往会反映出它们的存在。例如，以下是 `std::vector`&lt;`bool`&gt;::reference 的规格：

```cpp
namespace std {                                  // 摘自 C++ 标准

  template <class Allocator>
  class vector<bool, Allocator> {
  public:
    ...
    class reference { ... };

    reference operator[](size_type n);
    ...
  };
}
```

假设你已经知道 `std::vector`&lt;T&gt; 的 `operator`&#91;&#93;在通常情况下返回的是 T&，本例中非同寻常的返回值型别就是一个此处使用了代理类的提醒。仔细观察你所用的接口，也可以揭示代理类的存在。

实际情况下，很多程序员只会在跟踪神秘的编译问题或调试不正确的单元测试结果时才会发现使用了代理类。无论代理类是如何被人发现的，只要是问题出在 `auto` 被决断成了代理型别，而非它意欲代理的那个型别，解决方案都不必放弃 `auto`。`auto` 本身并不是问题。问题在于 `auto` 没有推导成为你想推导出来的型别。解决方案应该是强制进行另一次型别转换。这种方法我称为带显式型别的初始化物习惯用法。

带显式型别的初始化物习惯用法要求使用 `auto` 声明变量，但针对初始化表达式进行强制型别转换，转换成你想要 `auto` 推导出来的型别。例如，下面是如何使用这种习惯用法来强制让 `highPriority` 成为一个 `bool`：

```cpp
auto highPriority = static_cast<bool>(features(w)[5]);
```

此处，`features`（w)&#91;5&#93;仍然一如既往地返回一个 `std::vector`&lt;`bool`&gt;::reference 对象，但是强制型别转换将这个表达式的型别转换成了 `bool`，从而 `auto` 就将 `highPriority` 推导成了该型别。在运行时阶段，`std::vector`&lt;`bool`&gt;::`operator`&#91;&#93;返回的 `std::vector`&lt;`bool`&gt;::reference，执行了其支持的向 `bool` 的强制型别转换，而作为强制型别转换过程的一部分，那个仍然有效的、指涉到 `features` 返回的 `std::vector`&lt;`bool`&gt; 的指针也被提领了。这就避免了此前我们遭遇的未定义行为。尔后，下标 5 被应用到了该指针指涉到的比特，如此浮现出来的 bool 值就被用来初始化 `highPriority`.

在 `Matrix` 这个例子中，使用带显式型别的初始化物习惯用法以后，代码就会写成这样：

```cpp
auto sum = static_cast<Matrix>(m1 + m2 + m3 + m4);
```

这种习惯用法的应用并不限于会产生代理型别别的初始化物。它同样可以应用于你想要强调你意在创建一个型别有异于初始化表达式型别的变量的场合，例如，假设你有一个计算某容差值的函数。

```cpp
double calcEpsilon();  // 返回容量差
```

`calcEpsilon` 显然返回一个 `double`，但是假如你了解对于你的应用程序来说，`float` 的精度已经够用，另外你也在乎 `float` 和 `double` 之间的尺寸差异。你可以声明一个 `float` 变量来存储 `calcEpsilon` 的结果。

```cpp
float ep = calcEpsilon();  // 进行从double到float的隐式型别转换
```

但这样的写法难以表明“我故意降低了函数的返回值精度”，而一个采用了带显式型别的初始化物习惯用法的声明却可以做到：

```cpp
auto ep = static_cast<float>(calcEpsilon());
```

如果你需要故意把浮点表达式存储为整型，也可以采用相似的理念。假定你需要某个计算带有随机访问迭代器的容器（例如一个 `std::vector`、`std::deque` 或 `std::array`）中的某个元素的下标，而给到你的是一个 `double` 型别的、在 0.0 和 1.0 之间的值来表示和容器起始处有多远（0.5 表示容器的中间位置）。进一步假定你有信心计算出来的结果下标值在 `int` 范围内可以容纳。如果用 c 来表示容器，用 d 来表示这个 `double` 值，你可以这样来计算下标：

```cpp
int index = d * c.size();
```

但这种写法会让你故意将右侧的 `double` 强制转换成 `int` 的事实显得含含糊糊。而采用带显式型别的初始化物习惯用法就可以让事情变得显而易见了：

```cpp
auto index = static_cast<int>(d * c.size());
```

## 要点速记

- “隐形”的代理型别可以导致 `auto` 根据初始化表达式推导出“错误的”型别。

- 带显式型别的初始化物习惯用法强制 `auto` 推导出你想要的型别。
