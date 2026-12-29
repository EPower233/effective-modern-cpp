# 条款 12　为意在改写的函数添加 override 声明

C++ 中的面向对象编程世界是围绕着类、继承和虚函数的基础上演化出来的。在这个世界中最基本的理念就是：在派生类中虚函数实现，会改写基类中对应虚函数的实现。在这个前提下，一旦意识到虚函数改写这件事有多么容易出错，就不免令人沮丧。语言的这个部分设计的，怎么说呢，简直到了向墨菲定律致敬的地步。<sup>译注 2</sup>

由于“改写”（`override`）和“重载”（overload）读起来很像，尽管这是两个毫不相干的概念，我们还是要澄清，正是虚函数改写，使得通过基类接口调用派生类函数成为了可能：

```cpp
class Base {
public:
  virtual void doWork();        // 基类中的虚函数
  …
};

class Derived: public Base {
public:
  virtual void doWork();        // 改写了Base：:dowork
                                // （“virtual”在这里可写可不写）
  …
};

std::unique_ptr<Base> upb =     // 创建基类指针，指涉到派生类对象
  std::make_unique<Derived>();  // std::make_unique的相关信息
                                // 请参见条款21
…

upb->doWork();                  // 通过基类指针调用doWork；
                                // 结果匙派生类函数被调用
```

而如果要这个改写动作真的发生，有一系列要求必须满足：

基类中的函数必须是虚函数。

基类和派生类中的函数名字必须完全相同（析构函数例外）。

译注 2：墨菲定律（Murphy's Law），意思是一件事情只要可能出错，那就一定会出错。

基类和派生类中的函数形参型别必须完全相同。

基类和派生类中的函数常量性（constness）必须完全相同。

基类和派生类中的函数返回值和异常规格必须兼容。

而除了这些限制，也就是 C++98 给出的限制，C++11 又加了一条。

基类和派生类中的函数引用饰词（reference qualifier）必须完全相同。成员函数引用饰词是 C++11 中鲜为人知的语言特性，所以如果你从来没有听说过这个概念也不必惊。它们是为了实现限制成员函数仅用于左值或右值。带有引用饰词的成员函数，不必是虚函数：

```cpp
class Widget {
public:
  …
  void doWork() &;      // 这个版本的doWork仅在*this是左值时调用

  void doWork() &&;     // 这个版本的doWork仅在*this是右值时调用
};

…

Widget makeWidget();    // 工厂函数（返回右值）

Widget w;               // 普通对象（左值）

…

w.doWork();             // 以左值调用Widget：:dowork
                        // (即 Widget::dowork &)

makeWidget().doWork();  // 以右值调用Widget：:doWork
                        // (目] Widget::dowork &&)
```

后面我会针对带有引用饰词的成员函数做更多讨论，但目前只需记住，如果基类中的虚函数带有引用饰词，则派生类要对该函数进行改写版本必须也带有完全相同的引用饰词。如果不然，那么这些声明了的函数在派生类依然存在，只是它们不会改写基类中的任何函数。

对于改写有着这么多的要求，这就意味着小的错误可以造成大的偏差。包含着改写方面错误的代码通常都是合法的，但表达的意思却并不符合程序员的初衷。这么一来，就不能依赖编译器来告知你做错事情了。举例来说，下面的代码完全合法，而且乍看之下也合情合理，但是它里面连一个虚函数改写动作都没有，没有任何一个派生类中的函数是和基类函数绑定的。你能找到每种情况下的问题所在吗？也就是说，这些派生类函数中的每一个，是由于什么原因没有达到改写基类中同名函数的目的？

```cpp
class Base {
public:
  virtual void mf1() const;
  virtual void mf2(int x);
  virtual void mf3() &;
  void mf4() const;
};

class Derived: public Base {
public:
  virtual void mf1();
  virtual void mf2(unsigned int x);
  virtual void mf3() &&;
  void mf4() const;
};
```

要不要一些提示？

`Base` 中的 `mf1` 是声明为 `const` 的，而在 `Derived` 中的没有。

`Base` 中的 `mf2` 的形参型别是 `int`，而 `Derived` 中的则是 `unsigned` `int`。

`Base` 中的 `mf3` 带有左值引用饰词，而 `Derived` 中的则带有右值引用饰词。

`Base` 中的 `mf4` 未声明为虚函数。

你可能会想，“嘿，在实践中，这些都会触发编译器警告的，所以我不用担心啊。”也许确实如此，但也许并非如此。在我用以校验的编译器中，有两个对于以上代码一声不地就接受了，并且这还是在所有警告选项都打开的前提下（其他编译器确实给出了其中一些问题的警告，但也不全）。

由于对于声明派生类中的改写，保证正确性很重要，而出错又很容易，C++11 提供了一种方法来显式地标明派生类中的函数是为了改写基类版本：为其加上 `override` 声明。如果把这一点应用于上例，就得到了下面这样的派生类：

```cpp
class Derived: public Base {
public:
  virtual void mf1() override;
  virtual void mf2(unsigned int x) override;
  virtual void mf3() && override;
  virtual void mf4() const override;
};
```

这个版本显然不可能通过编译，因为一旦写成这样，编译器就会吹毛求疵地检视所有与改写相关的问题。而这正符合你的本意，也是为什么你把所有意在改写的函数加上 `override` 声明的理由。

加了 `override` 声明并且能够通过编译的代码，是下面这样的（假定目标是让 `Derived` 中的所有函数都能改写 `Base` 中的虚函数）：

```cpp
class Base {
public:
  virtual void mf1() const;
  virtual void mf2(int x);
  virtual void mf3() &;
  virtual void mf4() const;
};

class Derived: public Base {
public:
  virtual void mf1() const override;
  virtual void mf2(int x) override;
  virtual void mf3() & override;
  void mf4() const override;  // 加个“virtual”没同题，但也没必要
};
```

请注意，在这个例子中，为了让代码运作，有一处是把 `Base` 中的 `mf4` 声明成虚函数。大多数改写相关的错误都是在派生类中，但在基类上出问题也是完全可能的。

为所有意在改写的派生类函数上加 `override` 声明，好处并不止让编译器在你想要改写的函数实际上并未改写时提醒你，它还可以在你打算更改基类中虚函数的签名时，衡量一下波及的影响面。如果派生类中到处都加了 `override` 声明，则你可以直接改掉签名并重新编译，你就能看到你自己造成了多大破坏（数一数多少派生类无法编译就知道了），从而决定是否在这样的麻烦之下值得去做这么一个签名更改。离开了 `override` 声明，你就只能指望拥有一个完备的单元测试集了。因为，正如我们所看到的那样，那些本意是要改写实际上却并未改写基类函数的派生类虚函数，不一定能触发编译器警告。

C++ 一向就有关键字，而 C++11 又加了两个语境关键字（contextual keyword）:`override` 和 `final`。注 2 它们的特色是，语言保留这两个关键字，但仅在特定语境下保留。对于 `override` 的情况而言，它仅于出现在成员函数声明的末尾时才有保留意义。这就意味着，如果你有一些遗留代码，其中已经用过 `override` 这个名字的话，你不必为了升级到 C++11 而改名：

```cpp
class Warning {     // C++98中可能的遗留代码
public:
  …
  void override();  // 在（++98和（++11都合法（意义也相同）
  …
};
```

注 2：将 `final` 应用于虚函数，会阻止它在派生类中被改写。`final` 也可以被应用于一个类，在这种情况下，该类会被禁止用作基类。

有关 `override` 的事情就说完了，但有关成员函数引用饰词的事情还没说完。我保证过后面提供有关它们的更多信息，这里就是后面。

如果我们想撰写一个函数，仅接受传入左值实参，则我们会声明一个非 `const` 左值引用形参：

```cpp
void doSomething(Widget& w);  // 仅接受左值的Widgets型别
```

如果我们想撰写一个函数，仅接受传入右值实参，则我们会声明一个右值引用形参：

```cpp
void doSomething(Widget&& w);  // 仅接受右值的Widgets型别
```

成员函数引用饰词的作用就是针对发起成员函数调用的对象，即&#42;`this`，加一些区分度。这和在成员函数声明末尾加一个 `const` 的情形一模一样：后者表明发起成员函数调用的对象，即&#42;`this`，应为 `const`。

对于带引用饰词的成员函数的需要并不常见，但也是有可能会出现的。举例来说，假设我们的 widget 类中有个 `std::vector` 型别的数据成员，我们提供一个访问器函数让客户能对这个数据成员直接访问：

```cpp
class Widget {
public:
  using DataType = std::vector<double>;  // 关于此处的“using”参见条款9
  …

  DataType& data() { return values; }
  …

private:
  DataType values;
};
```

这个设计很难说得上什么封装性，但我们先抛开这个问题不谈，考虑一下客户代码那里会怎么做：

```cpp
Widget w;
…

auto vals1 = w.data();  // 把w.values复制到vals1
```

`Widget`::`data` 的返回值型别是一个左值引用（更准确地说，是个 `std::vector`&lt;`double`&gt;&），并且因为左值引用定义为左值，我们实际上是使用一个左值来初始化 `vals1` 的。这么一来，`vals1` 就是以 w.`values` 为基础进行复制构造的，一如注释所言。

现在假设我们有个创建 `Widget` 型别对象的工厂函数，

```cpp
Widget makeWidget();
```

而我们又想使用 `makeWidget` 返回的那个 `Widget` 里面的 `std::vector` 型别对象来初始化一个变量：

```cpp
auto vals2 = makeWidget().data();  // 把Widget中的values复制到vals2
```

再一次，`Widget`::`data` 返回一个左值引用；再一次，左值引用对应一个左值；所以，再一次，新对象（`vals2`）以 `Widget` 中的 `values` 为基础进行复制构造。不过，这一次，`Widget` 是 `makeWidget` 返回的一个临时对象（即一个右值），所以复制其中的 `std::vector` 型别对象纯属浪费时间之举。比较好的做法是移动而非复制，但是，因为 `data` 返回的是左值引用，C++ 语言规则会要求编译器生成执行复制的代码（这里有一点点可实施优化的回旋余地，称为“准规则”，但如果你指望编译器帮你找到利用这些旁门左道的路子，可不是高明的做法）。

那么，真正需要的其实是某种解决办法，可以指定让 `data` 在右值 `Widget` 上调用时，结果成为一个右值。而运用引用饰词来对 `data` 的 `Widget` 的左值和右值型别进行重载，就实现了这种解决办法：

```cpp
class Widget {
public:
  using DataType = std::vector<double>;
  ...

  DataType& data() &           // 对于左值 Widgets 型别，返回左值
  { return values; }

  DataType data() &&           // 对于右值 Widgets 型别，返回右值
  { return std::move(values); }
  ...

private:
  DataType values;
};
```

请注意 `data` 的不同重载版本返回型别的不同。左值引用型别的重载版本，返回的是左值引用（即一个左值）；而右值引用型别的重载版本，则返回的是一个临时对象（即一个右值）。这就意味着，客户代码的行为现在符合我们的预期了：

```cpp
auto vals1 = w.data();             // 调用Widget::data的左值重载版本
                                   // vals1采用复制构造完成初始化

auto vals2 = makeWidget().data();  // 调用Widget：:data的右值重载版本
                                   // vals2采用移动构造完成初始化
```

这个结果固然让人欢欣鼓舞，但是我们不要让这个皆大欢喜的结果喧宾夺主，淡化了我们这个条款的真正主题。这个主题是：无论何时，只要你在派生类中声明了一个函数，并且该函数意在改写基类中的一个虚函数，请确保你给该函数加上 `override` 声明。

## 要点速记

- 为意在改写的函数添加 `override` 声明。

- 成员函数引用饰词使得对于左值和右值对象（&#42;`this`）的处理能够区分开来。
