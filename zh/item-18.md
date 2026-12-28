# 条款 18　使用 std::unique_ptr 管理具备专属所有权的资源

每当你需要使用智能指针时，`std::unique_ptr` 基本上应是手头首选。可以认为在默认情况下 `std::unique_ptr` 和裸指针有着相同的尺寸，并且对于大多数的操作（包括提领），它们都是精确地执行了相同的指令。这就意味着你甚至在内存和时钟周期紧张的场合下使用 `std::unique_ptr`。如果裸指针对你来说足够小并且足够快，那么 `std::unique_ptr` 几乎可以肯定也能满足你的要求。

`std::unique_ptr` 实现的是专属所有权语义。一个非空的 `std::unique_ptr` 总是拥有其所指涉到的资源。移动一个 `std::unique_ptr` 会将所有权从源指针移至目标指针（源指针被置空）。`std::unique_ptr` 不允许复制，因为如果复制了一个 `std::unique_ptr`，就会得到两个指涉到同一资源的 `std::unique_ptr`，而这两者都认为自己拥有（因此应当析构）该资源。因而，`std::unique_ptr` 是个只移型别。在执行析构操作时，由非空的 `std::unique_ptr` 析构其资源。默认地，资源的析构是通过对 `std::unique_ptr` 内部的裸指针实施 `delete` 完成的。

`std::unique_ptr` 的一个常见用法是在对象继承谱系中作为工厂函数的返回型别。假设我们有一个以 `Investment` 为基类的投资型别的继承谱系（例如股票、债券、不动产等）。

```cpp
class Investment { … };

class Stock :
  public Investment { … };

class Bond :
  public Investment { … };

class RealEstate :
  public Investment { … };
```

<div id="fig-zh-item-18-investments" class="book-figure">

![Investment 及其三个派生类](/figures/effective-modern-cpp/zh/investments.svg)

</div>

这种继承谱系的工厂函数通常会在堆上分配一个对象并且返回一个指涉到它的指针，并当不再需要该对象时，由调用者负责删除之。这堪称 `std::unique_ptr` 的完美匹配，因为调用者需要对工厂函数返回的资源负责（亦即，对该资源拥有专属所有权），而当 `std::unique_ptr` 被析构时，又会自动对其所指涉到的对象实施 `delete`。`Investment` 继承谱系的工厂函数应声明如下：

```cpp
template<typename... Ts>     // 返回 std::unique_ptr
std::unique_ptr<Investment>  // 指涉到根据指定实参创建的对象
makeInvestment(Ts&&... params);
```

调用者可以在单个作用域内像这样来使用返回的 `std::unique_ptr`:

```cpp
{
  …
  auto pInvestment =              // pInvestment的型别是
    makeInvestment( arguments );  // std::unique_ptr<Investment>
                                  // *pInvestment 在此析构

  …

}
```

然而，即使所有权不断流转，调用者也能使用 `std::unique_ptr`，例如当一个由工厂函数返回的 `std::unique_ptr` 被移动至一个容器中，该容器的元素又被移动到某对象的数据成员中，而稍后该对象又被析构这样的场景。在这种情况下，该对象的 `std::unique_ptr` 数据成员将随着对象主体的析构而被析构，从而引发工厂函数返回的资源也被析构。如果所有权链由于异常或其他非典型控制流（例如，函数提早返回或循环中出现了 `break` 语句）而中断时，具管托管资源所有权的 `std::unique_ptr` 最终将调用该资源的析构函数注 1，因而，其托管资源终将被析构。

默认地，析构通过 `delete` 运算符实现，但是在析构过程中 `std::unique_ptr` 可以被设置为使用自定义析构器（custom deleter）：析构资源时所调用的任意函数（或函数对象，包括那些由 `lambda` 表达式产生的）。如果由 `makeInvestment` 创建的对象不应被直接删除，而是应该先写入一条日志，那么 `makeInvestment` 可以像下面这样实现（代码之后就会附上解释，所以你不必担心看上去有些部分的动机不够明显）。

```cpp
auto delInvmt = [](Investment* pInvestment)        // 一个作为自定义析构器的
                {                                  // lambda表达式
                  makeLogEntry(pInvestment);
                  delete pInvestment;
                };

template<typename... Ts>                           // 改进的返回型别
std::unique_ptr<Investment, decltype(delInvmt)>
makeInvestment(Ts&&... params)
{
  std::unique_ptr<Investment, decltype(delInvmt)>  // 待返回的指针
    pInv(nullptr, delInvmt);
  if ( /* 应创建一个 Stock 型别的对象 */ )
  {
    pInv.reset(new Stock(std::forward<Ts>(params)...));
  }

  else if ( /* 应创建一个 Bond 型别的对象 */ )
  {
    pInv.reset(new Bond(std::forward<Ts>(params)...));
  }
  else if ( /* 应创建一个 RealEstate 型别的对象 */ )
  {
    pInv.reset(new RealEstate(std::forward<Ts>(params)...));
  }

  return pInv;
}
```

注 1：这条规则有若干例外情况，大部分源自非正常程序终止。如果一个异常传播开去，影响到某个线程的主函数（例如，初始化该程序的线程的 `main` 函数），或者违反了 `noexcept` 异常规格（参见[条款 14](./item-14.md)），则局部对象可能不会析构。而如果调用了 `std::abort` 或某个退出函数（即 `std::_Exit`、`std::exit` 或 `std::quick_exit`）的话，局部对象肯定不会析构。

我马上会解释这段代码如何运作，但首先考虑一下如果你是调用者，事情看起来会是怎样。假定你将 `makeInvestment` 的调用结果存储在 `auto` 变量中，则你可以欣然忽略正在使用的资源需要在析构时加以特殊处理这一事实。实际上，你真的应该喜出望外，因为通过使用 `std::unique_ptr`，你无需为资源何时被析构费心，更不必自行提供析构在程序的所有可能路径中都会执行的保证。`std::unique_ptr` 会自动完成所有工作。从客户角度来看，`makeInvestment` 的接口十分美好。

一旦理解了以下这些内容，就会发现这段代码不仅接口美好，实现也很不错：

`delInvmt` 是由 `makeInvestment` 所返回的对象的自定义析构器。所有的自定义删除函数都接受一个指涉到欲析构对象的裸指针，然后采取必要措施析构该对象。本例中所采取的措施是调用 `makeLogEntry` 并实施 `delete`。使用 `lambda` 表达式来创建 `delInvmt` 很方便的，正如我们很快将看到的，它也比撰写一个常规函数效率更高。

当要使用自定义析构器时，其型别必须被指定为 `std::unique_ptr` 的第二个实参的型别。本例中即为 `delInvmt` 的型别，这也是为何 `makeInvestment` 的返回型别是 `std::unique_ptr`&lt;`Investment`，`decltype`(`delInvmt`)&gt; 的原因（关于 `decltype`，参考[条款 3](./item-03.md)）。

`makeInvestment` 的基本策略是创建一个空的 `std::unique_ptr`，使其指涉到适当型别的对象，然后将其返回。为了将自定义析构器 `delInvmt` 和 `pInv` 关联起来，我们将 `delInvmt` 作为传给构造函数的第二个实参。

将一个裸指针（例如，使用 `new` 运算符的结果）赋给 `std::unique_ptr` 的尝试，不会通过编译，因为这会形成从裸指针到智能指针的隐式型别转换。这种隐式型别转换大有问题，因此 C++11 中的智能指针将这种操作禁止了。这就是为什么需要使用 `reset` 来指定让 `pInv` 获取从使用 `new` 对算符产生的对象的所有权。

对每一次 `new` 运算符的调用结果，我们都使用 `std::forward` 将实参完美转发给 `makeInvestment`（参见[条款 25](./item-25.md)）。这可以使得所创建对象的构造函数能够获得调用者提供的所有信息。

自定义析构器接受一个型别为 `Investment`&#42;的形参，不管在 `makeInvestment` 内部实际创建的对象型别是什么（例如 `Stock`，`Bond` 或 `RealEstate`），它终究会在 `lambda` 表达式中作为一个 `Investment`&#42;对象被删除。这意味着我们会通过一个基类指针来删除一个派生类对象。为此，基类 `Investment` 必须具备一个虚析构函数：

```cpp
class Investment {
public:
  …
  virtual ~Investment();  // 必备的设计组件！
  …
};
```

而在 C++14 中，由于有了函数返回型别推导（参见[条款 3](./item-03.md)），就使得 `makeInvestment` 可以通过以下更加简单的、封装性更好的手法实现：

```cpp
template<typename... Ts>
auto makeInvestment(Ts&&... params)                     // C++14
{
  auto delInvmt = [](Investment* pInvestment)
                  {                                     // 现在自定义析构器位于
                    makeLogEntry(pInvestment);          // makeInvestment 内部了
                    delete pInvestment;
                  };

  std::unique_ptr<Investment, decltype(delInvmt)>
    pInv(nullptr, delInvmt);                            // 同前

  if ( … )                                              // 同前
  {
    pInv.reset(new Stock(std::forward<Ts>(params)...));
  }
  else if ( … )                                         // 同前
  {
    pInv.reset(new Bond(std::forward<Ts>(params)...));
  }
  else if ( … )                                         // 同前
  {
    pInv.reset(new RealEstate(std::forward<Ts>(params)...));
  }
  return pInv;                                          // 同前
}
```

我之前介绍过，在使用默认析构器（即 `delete` 运算符）的前提下，你可以合理地认为 `std::unique_ptr` 和裸指针尺寸相同。自定义析构器现身以后，情况便有所不同了。若析构器是函数指针，那么 `std::unique_ptr` 的尺寸一般会增加一到两个字长（word）。而若析构器是函数对象，则带来的尺寸变化取决于该函数对象中存储了多少状态。无状态的函数对象（例如，无捕获的 `lambda` 表达式）不会浪费任何存储尺寸。这意味着当一个自定义析构器既可以用函数，又可以用无捕获的 `lambda` 表达式来实现时，`lambda` 表达式是更好的选择：

```cpp
auto delInvmt1 = [](Investment* pInvestment)            // 使用无状态 lambda 表达式
                 {                                      // 作为自定义析构器
                   makeLogEntry(pInvestment);
                   delete pInvestment;
                 };

template<typename... Ts>                          // 返回值尺寸
std::unique_ptr<Investment, decltype(delInvmt1)>  // 与Investment*相同
makeInvestment(Ts&&... args);
void delInvmt2(Investment* pInvestment)  // 使用函数
                                         // 作为自定义析构器
{
  makeLogEntry(pInvestment);
  delete pInvestment;
}

template<typename... Ts>  // 返回值尺寸等于
std::unique_ptr<Investment,             // Investment*的尺寸
                void (*)(Investment*)>  // 加上至少函数指针的尺寸！
makeInvestment(Ts&&... params);
```

析构器采用带有大量状态的函数对象实现，可能使得 `std::unique_ptr` 对象增加可观尺寸。因此，假如你发现某个自定义析构器使得 `std::unique_ptr` 大到不可接受，可能就是时候改变一下设计了。

工厂函数不仅是 `std::unique_ptr` 的惯常用例，它更广泛地用作实现 Pimpl 习惯用法的机制。后者代码并不复杂，但有时也不是十分直截了当，所以我推荐你参阅[条款 22](./item-22.md)，它专门讨论了这个主题。

`std::unique_ptr` 以两种形式提供，一种是单个对象（`std::unique_ptr`&lt;T&gt;），另一种是数组（`std::unique_ptr`&lt;T&#91;&#93;&gt;）。这样区分的结果是，对于 `std::unique_ptr` 指涉到的对象种类不会产生二义性。`std::unique_ptr` 的 API 也被设计成与使用形式相匹配。比如单个对象形式不提供索引运算符（`operator`&#91;&#93;），而数组形式则不提供提领运算符（`operator`&#42;和 `operator`-&gt;）。

`std::unique_ptr` 数组形式的存在，作为一种知识上的了解就够了。因为，`std::array`、`std::vector` 和 `std::string` 这些数据结构几乎总是比裸数组更好。我能想到的唯一 `std::unique_ptr`&lt;T&#91;&#93;&gt; 的合理使用场景是使用了一个 C 风格的 API,它返回了堆上的裸指针，且指定了其指涉对象的所有权。

`std::unique_ptr` 是 C++11 中表达专属所有权的方式，但它还有一个十分吸引人的特性，就是 `std::unique_ptr` 可以方便高效地转换成 `std::shared_ptr`:

```cpp
std::shared_ptr<Investment> sp =  // 将std::unique_ptr型别的对象
  makeInvestment( arguments );    // 转换为std::shared_ptr型别
```

正是这一特性使得 `std::unique_ptr` 如此适合作为工厂函数的返回型别。工厂函数并不知道调用者是对其返回的对象采取专属所有权语义好，还是共享所有权（例如，`std::shared_ptr`）更合适。通过返回一个 `std::unique_ptr`，工厂函数就向调用者提供了最高效的智能指针，但它也不会阻止调用者把返回值转换成更具弹性的其他兄弟型别的智能指针（关于 `std::shared_ptr`，请参考[条款 19](./item-19.md)）。

## 要点速记

- `std::unique_ptr` 是小巧、高速的、具备只移型别的智能指针，对托管资源实施专属所有权语义。

- 默认地，资源析构采用 `delete` 运算符来实现，但可以指定自定义删除器。有状态的删除器和采用函数指针实现的删除器会增加 `std::unique_ptr` 型别的对象尺寸。

- 将 `std::unique_ptr` 转换成 `std::shared_ptr` 是容易实现的。
