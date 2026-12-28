# 条款 37　使 std::thread 型别对象在所有路径皆不可联结

每个 `std::thread` 型别对象皆处于两种状态之一：可联结或不可联结。可联结的 `std::thread` 对应底层以异步方式已运行或可运行的线程。`std::thread` 型别对象对应的底层线程若处于阻塞或等待调度，则它可联结。`std::thread` 型别对象对应的底层线程如已运行至结束，则亦认为其可联结。

不可联结的 `std::thread` 的意思如你所想：`std::thread` 不处于以上可联结的状态。不可联结的 `std::thread` 型别对象包括：

默认构造的 `std::thread`。此类 `std::thread` 没有可以执行的函数，因此也没有对应的底层执行线程。

已移动的 `std::thread`。移动操作的结果是，一个 `std::thread` 所对应的底层执行线程（若有）被对应到另外一个 `std::thread`。

已联结的 `std::thread`。联结后，`std::thread` 型别对象不再对应至已结束运行的底层执行线程。

已分享的 `std::thread`。分离操作会把 `std::thread` 型别对象和它对应的底层执行线程之间的连接断开。

`std::thread` 的可联结性之所以重要的原因之一是：如果可联结的线程对象的析构函数被调用，则程序的执行就终止了。举个例子，假设我们有一个函数 `doWork`，它接受一个筛选器函数 `filter` 和一个最大值 `maxVal` 作为形参。`doWork` 会校验它做计算的条件全部成立，尔后会针对筛选器选出的 0 到 maxVal 之间的值实施计算。如果筛选是费时的，而条件检验也是费时的，那么并发地做这两件事就是合理的。

我们会优先选用使用基于任务的设计（参见[条款 35](./item-35.md)），但是让我们假定会去设置实施筛选的那个线程的优先级。[条款 35](./item-35.md) 解释过，这要求使用线程的低级句柄，从而只能通过 `std::thread` 的 API 来访问。基于任务的 API（如期值等）没有提供这个功能。因此，我们唯有采用基于线程一途，基于任务在此不可行。

我们可能会撰写出这样的代码：

```cpp
constexpr auto tenMillion = 10000000;         // 关于 constexpr
                                              // 参见条款15

bool doWork(std::function<bool(int)> filter,  // 返回值代表
            int maxVal = tenMillion)          // 计算是否执行了
                                              // 关于std::function
                                              // 参见条款2
{

  std::vector<int> goodVals;                  // 筛出的值

  std::thread t([&filter, maxVal, &goodVals]  // 遍历 goodVals
                {
                  for (auto i = 0; i <= maxVal; ++i)
                   { if (filter(i)) goodVals.push_back(i); }
                });

  auto nh = t.native_handle();                // 使用t的低值句柄设定t的优先级
  …
  if (conditionsAreSatisfied()) {
    t.join();                                 // 让t结束执行
    performComputation(goodVals);
    return true;                              // 计算已实施
  }

  return false;                               // 计算未实施
}
```

在我解释这个代码为何有毛病之前，先说明 `tenMillion` 的初始值在 C++14 中可以更具可读性，这利用了 C++14 能把单引号作为数字分隔符的能力：

```cpp
constexpr auto tenMillion = 10'000'000;        // C++14
```

我还想提一下在线程 t 开始执行之后才去设置它的优先级，这有点像老话说的，烈马已经脱缰跑走后才关上马的门。更好设计是以暂停状态启动线程 t（因而可以在它执行计算之前调整其优先级），但我不想在这里展示那部分代码来分散你的注意力。如果你感觉没看到这段代码更会分散注意力的话，请翻到[条款 39](./item-39.md)，因为那里展示了如何启动处于暂停状态的线程。

回到 `doWork`，如果 conditionsAreSatisfied（）返回 `true`，则一切都好；但如果它返回 `false` 或者抛出了异常，那么在 doWork 的末尾调用 `std::thread` 型别对象 t 的析构函数时，它会是处于可联结状态，从而导致程序执行终止。

你可能想知道，`std::thread` 的析构函数为何会这样运作。那是因为，另外两种明显的选项可以说会更糟糕。它们是：

隐式 `join`。在这种情况下，`std::thread` 的析构函数会等待底层异步执行线程完成。这听上去合理，但却可能导致难以追踪的性能异常。例如，如果 conditionsAreSatisfied（）早已返回 `false` 了，doWork 却还在等待所有值上遍历筛选，这是违反直觉的。

隐式 `detach`。在这种情况下，`std::thread` 的析构函数会分离 `std::thread` 型别对象与底层执行线程之间的连接。而该底层执行线程会继续执行。这听起来和 `join` 途径相比在合理性方面并不逊色，但它导致的调试问题会更加要命。例如，在 `doWork` 内 `goodVals` 是个通过引用捕获的局部变量，它也会在 `lambda` 式内被修改（通过对 `push_back` 的调用）。然后，假如 `lambda` 式以异步方式运行时，conditionsAreSatisfied（）返回了 `false`。那种情况下，doWork 会直接返回，它的局部变量（包括 `goodVals`）会被销毁，doWork 的栈帧会被弹出，可是线程却仍然在 doWork 的调用方继续运行着。

在 doWork 调用方此后的语句中，在某个时刻，会调用其他函数，而至少会有一个函数可能会使用一部分或者全部 `doWork` 栈帧占用过的内存，不妨把这个函数称为 f。当 f 运行时，`doWork` 发起的 `lambda` 式依然在异步执行。该 `lambda` 式在原先的栈上对 `goodVals` 调用 `push_back`，不过那已是在 f 的栈帧中了。这样的调用会修改过去属于 `goodVals` 的内存，而那意味着从 f 的视角看，栈帧上的内存内容会莫名其妙地改变！想想看，你调试那样的问题时，会有多么酸爽。

标准委员会意识到，销毁一个可联结的线程实在太过可怕，所以实际上已经封印了这件事（通过规定可联结的线程的析构函数导致程序终止）。

这么一来，黑锅就甩给了你，如果你使用了 `std::thread` 型别对象，就得确保从它定义的作用域出去的任何路径，使它成为不可联结状态。但是覆盖所有路径是复杂的，这包括正常走完作用域，还有经由 `return`、`continue`、`break`、`goto` 或异常跳出作用域。路径何其多。

任何时候，只要想在每条出向路径上都执行某动作，最常用的方法就是在局部对象的析构函数中执行该动作。这样的对象称为 RAII 对象，它们来自 RAII 类（RAII 本身代表“Resource Acquisition Is Initialization”，资源获取即初始化，即使该技术的关键其实在于析构而非初始化）。RAII 类在标准库中很常见，例如 STL 容器（各个容器的析构函数都会析构容器内容并释放其内存）、标准智能指针（[条款 18](./item-18.md)、[条款 19](./item-19.md) 和[条款 20](./item-20.md) 解释过，`std::unique_ptr` 的析构函数会对它指涉的对象调用删除器，而 `std::shared_ptr` 和 `std::weak_ptr` 的析构函数会对引用计数实施自减）、`std::fstream` 型别对象（其析构函数会关闭对应的文件），还有很多。然而，没有和 `std::thread` 型别对象对应的标准 RAII 类，可能是因为标准委员会把 `join` 或 `detach` 用作默认选项的途径都堵死了，这么一来也就不知道真有这样的类的话该如何运作。

幸运的是，自己写一个不难。例如，下面这个类就允许调用者指定 `ThreadRAII` 型别对象（它是个 `std::thread` 对应的 RAII 对象）销毁时是调用 `join` 还是 `detach`:

```cpp
class ThreadRAII {
public:
  enum class DtorAction { join, detach };      // 关于枚举类，参见条款 10

  ThreadRAII(std::thread&& t, DtorAction a)    // 在析构函数中
  : action(a), t(std::move(t)) {}              // 在 t 上采取行动 a

  ~ThreadRAII()
  {                                            // 可联结性测试见下
    if(t.joinable()) {

      if(action == DtorAction::join) {
        t.join();
      } else {
        t.detach();
      }

    }
  }

  std::thread& get() { return t; }             // 见下

private:
  DtorAction action;
  std::thread t;
};
```

我希望这段代码基本上不言自明，但指出以下几点可能会有帮助：

构造函数只接受右值型别的 `std::thread`，因为我们想要把传入的 `std::thread` 型别对象移入 `ThreadRAII` 对象（提醒一下，`std::thread` 型别对象是不可复制的）。

构造函数的形参顺序的设计对于调用者而言是符合直觉的（指定 `std::thread` 作为第一个形参、而销毁行动作为第二个参数，比相反顺序更直观），但是，成员初始化列表的设计要求它匹配成员变量声明的顺序，而后者是把 `std::thread` 的顺序放到靠后的。在本类中，顺序不会导致不同，但作为一般讨论，一个成员变量的初始化有可能会依赖另一个成员变量，又因为 `std::thread` 型别对象初始化之后可能会马上用来运行函数，所以把它们声明在类的最后是个好习惯。这保证了当 `std::thread` 型别对象在构造之时，所有在它之前的成员变量都已经完成了初始化，因而 `std::thread` 成员变量对应的底层异步执行线程可以安全地访问它们了。

> **校记**　中文纸本第 240 页在本段开头重复了[条款 36](./item-36.md) 中关于线程局部变量、推迟执行和超时等待的三项说明。此处依英文版删去重复文字。

`ThreadRAII` 提供了一个 `get` 函数，用以访问底层的 `std::thread` 型别对象。这和标准智能指针提供的 `get` 函数一样（后者用以访问底层裸指针）。提供 `get` 可以避免让 `ThreadRAII` 去重复 `std::thread` 的所有接口，也意味着 `ThreadRAII` 型别对象可以用于需要直接使用 `std::thread` 型别对象的语境。

`ThreadRAII` 的析构函数在调用 `std::thread` 型别对象 t 的成员函数之前会先实施校验，以确保 t 可联结。这是必要的，因为针对一个不可联结的线程调用 `join` 或 `detach` 会产生未定义行为。用户有可能会构建了一个 `std::thread` 型别对象，然后从它出发创建一个 `ThreadRAII` 型别对象，再使用 `get` 访问 t，接着针对 t 实施移动或是对 t 调用 `join` 或 `detach`，而这样的行为会使 t 变得不可联结。

如果你担心下面的代码会有竞险：

```cpp
if (t.joinable()) {

  if (action == DtorAction::join) {
    t.join();
  } else {
    t.detach();
  }
}
```

理由是，在 t.joinable（）的执行和 `join` 或 `detach` 的调用之间，另一个线程可能让 t 变得不可联结。你的直觉可圈可点，但你的担忧却是庸人自扰。一个 `std::thread` 型别对象只能通过调用成员函数以从可联结状态转换为不可联结状态，例如 `join`、`detach` 或移动操作。当 `ThreadRAII` 对象的析构函数被调用时，不应该有其他线程调用该对象的成员函数。如果同时发生多个调用，那的确会有竞险，但这竞险不是发生在析构函数内，而是发生在试图同时调用两个成员函数（一个是析构函数，一个是其他成员函数）的用户代码内。一般地，在一个对象之上同时调用多个成员函数，只有当所有这些函数都是 `const` 成员函数时才安全（参见[条款 16](./item-16.md)）。

在我们的 `doWork` 一例中运用 `ThreadRAII`，代码会长成这样：

```cpp
bool doWork(std::function<bool(int)> filter,  // 同前
            int maxVal = tenMillion)
{
  std::vector<int> goodVals;                  // 同前

  ThreadRAII t(                               // 使用RAII对象
    std::thread([&filter, maxVal, &goodVals]
                {
                  for (auto i = 0; i <= maxVal; ++i)
                    { if (filter(i)) goodVals.push_back(i); }
                }),
                ThreadRAII::DtorAction::join  // RAII action
  );

  auto nh = t.get().native_handle();
  …

  if (conditionsAreSatisfied()) {
    t.get().join();
    performComputation(goodVals);
    return true;
  }

  return false;
}
```

在该例中，我们选择在 `ThreadRAII` 析构函数中对异步执行线程调用 `join`。因为我们之前已经看到了，调用 `detach` 函数会导致噩梦般的调试。我们之前也看到过 `join` 会导致性能异常（实话实说，`join` 的调试也绝不令人愉悦），但在未定义行为（`detach` 导致的）、程序终止（使用裸 `std::thread` 产生的）和性能异常之间做出选择，性能异常也是权衡之下选取的弊端最小的一个。

哎呀，[条款 39](./item-39.md) 会展示，使用 `ThreadRAII` 在 `std::thread` 析构中实施 `join` 不是仅仅会导致性能异常那么简单，而是会导致程序失去响应。这种问题的“合适的”解决方案是和异步执行的 `lambda` 式通信，当我们已经不再需要它运行，它应该提前返回，但 C++11 中并不支持这种可中断线程。我们可以手动实现它，但这个话题超出了本书的范围。注 3

[条款 17](./item-17.md) 解释过，因为 `ThreadRAII` 声明了析构函数，所以不会有编译器生成的移动操作，但这里 `ThreadRAII` 对象没有理由实现为不可移动的。如果编译器会生成这些函数，这些函数的行为就是正确的，所以显式地请求创建它们是适当的：

```cpp
class ThreadRAII {
public:
  enum class DtorAction { join, detach };         // 同前

  ThreadRAII(std::thread&& t, DtorAction a)       // 同前
  : action(a), t(std::move(t)) {}

  ~ThreadRAII()
  {                                               // 同前
    …
  }

  ThreadRAII(ThreadRAII&&) = default;             // 支持
  ThreadRAII& operator=(ThreadRAII&&) = default;  // 移动操作

  std::thread& get() { return t; }                // 同前

private:                                          // 同前
  DtorAction action;
  std::thread t;
};
```

## 要点速记

- 使 `std::thread` 型别对象在所有路径皆不可联结。

- 在析构时调用 `join` 可能导致难以调试的性能异常。

- 在析构时调用 `detach` 可能导致难以调试的未定义行为。

- 在成员列表的最后声明 `std::thread` 型别对象。

注 3：在 Anthony Williams 著的《C++ Concurrency in Action》（Manning 出版，2012）9.2 节可以找到一个精彩的实现。
