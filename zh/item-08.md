# 条款 8　优先选用 nullptr，而非 0 或 NULL

开门见山摆事实吧：字面常量 o 的型别是 `int`，而非指针。当 C++ 在只能使用指针的语境中发现了一个 0，它也会把它勉强解释为空指针，但说到底这是一个不得已而为之的行为。C++ 的基本观点还是 0 的型别是 `int`，而非指针。

从实际效果来说，以上结论对于 `NULL` 也成立。虽然说 `NULL` 在技术细节上有一些不清不楚的成分，因为标准允许各个实现给予 `NULL` 非 `int` 的整型型别（如 `long`）。固然这样的实现不多，但其实也不重要，这里的关键并不在于 `NULL` 的精确型别，而在于 0 和 `NULL` 都不具备指针型别。

C++98 中，这样的基本观点可能在指针型别和整型之间进行重载时可能会发生意外。如果向这样的重载函数传递 o 和 `NULL`，是从来不会调用到要求指针型别的重载版本的。

```cpp
void f(int);  // f的三个重载版本
void f(bool);
void f(void*);

f(0);         // 调用的是f（int），而不是f（void*）

f(NULL);      // 可能通不过编译，但一-般会调用f(int)。从来不会调用f(void*)
```

f(`NULL`）的不确定性是 `NULL` 的型别在实现中的余地的一种反映。打个比方，假设 `NULL` 的定义为 oL（即 `long` 型别中的 o），那么这个调用就有多义性了。因为从 `long` 到 `int`、从 `long` 到 `bool`，还有从 oL 到 `void`&#42;的型别转换是被视为同样好的。这个调用有意思的地方在于源代码想要表达的本来意思（“我在调用 f 时传入了 `NULL` 一一空指针”）和它的真实含义（我在调用 f 时传入了某种整型一并不是空指针）之间的矛盾。这种违反直觉的行为导致了对于 C++98 的程序员来说，指导原则是不要在指针型别和整型之间做重载。当然这个原则在 C++11 中仍然成立，因为尽管有本条款的建议，有些程序员还是会继续使用 o 和 `NULL`，尽管 `nullptr` 是更好的选择。

`nullptr` 的优点在于，它不具备整型型别。实话实说，它也不具备指针型别，但你可以把它想成一种任意型别的指针。`nullptr` 的实际型别是 `std::nullptr_t`，并且，在一个漂亮的循环定义下，`std::nullptr_t` 的定义被指定为 `nullptr` 的型别。型别 `std::nullptr_t` 可以隐式转换到所有的裸指针型别，这就是为何 `nullptr` 可以扮演所有型别指针的原因。

调用重载函数 f 时传入 `nullptr` 会调用 `void`&#42;那个重载版本（带指针形参的重载版本），因为 `nullptr` 无法视作任何一种整型：

```cpp
f(nullptr);  // 调用的是f（void*）这个重载版本
```

因此，使用 `nullptr` 而非 o 和 `NULL` 就避免了重载决议中的意外，但这不是它仅有的优点。它还可以提升代码的清晰性，尤其在涉及 `auto` 变量时。举个例子，假设你在代码仓库里发现了这段代码：

```cpp
auto result = findRecord( /* 实参 */ );

if (result == 0) {
  ...
}
```

如果你刚好并不知道（或不容易得出）`findRecord` 的返回值型别的话，那么 `result` 是指针型别还是整数型别就不清楚了。毕竟 0（作为 `findRecord` 的检测值）两者都有可能。但如果你看到的是下面这段代码：

```cpp
auto result = findRecord( /* 实参 */ );

if (result == nullptr) {
  ...
}
```

这回没有多义性了：`result` 必然具备指针型别。

`nullptr` 在有模板的前提下表现最亮眼。假设你有一些函数，它们仅在适当的互斥量被锁定的前提下才能被调用，而每个函数的形参都是不同型别的指针：

```cpp
int    f1(std::shared_ptr<Widget> spw);  // 仅当适当信息量被锁定
double f2(std::unique_ptr<Widget> upw);  // 才调用这几个函数
bool   f3(Widget* pw);
```

调用这些函数并传入空指针的代码是这样的：

```cpp
std::mutex f1m, f2m, f3m;  // f1、f2和f3对应的信息量

using MuxGuard =           // C++11中的typedef;参见条款9
  std::lock_guard<std::mutex>;
…

{
  MuxGuard g(f1m);         // 为f1锁定互斥量
  auto result = f1(0);     // 向f1传入0作为空指针
                           // 解锁互斥量
}

…

{
  MuxGuard g(f2m);         // 为f2锁定互斥量
  auto result = f2(NULL);  // 向f2传入NULL作为空指针
}                          // 解锁互斥量

…

{
  MuxGuard g(f3m);            // 为f3锁定互斥量
  auto result = f3(nullptr);  // 向f3传入 nullptr作为空指针
                              // 解锁互斥量
}
```

在前两个调用中未能使用 `nullptr` 略有遗憾，但这代码还是能够运作的，也算是能交代了。反过来说，调用代码中的重复三部曲（锁定互斥量、调用函数、解锁信号）却是遗憾更大的。简直不忍卒视。这种源代码中的余正是模板这一语言特性设计出来所要避免的，所以我们把这个三部曲给模板化：

```cpp
template<typename FuncType,
         typename MuxType,
         typename PtrType>
auto lockAndCall(FuncType func,
                 MuxType& mutex,
                 PtrType ptr) -> decltype(func(ptr))
{
  MuxGuard g(mutex);
  return func(ptr);
}
```

如果这个函数的返回值（`auto`-〉`decltype`(`func`(`ptr`)）让你开始挠头，那么请放过你的头，并翻回[条款 3](./item-03.md)，它解释了这里的写法是什么意思。在那里你还能看到，在 C++14 中，返回值可以简化成为一个 `decltype`(`auto`):

```cpp
template<typename FuncType,
         typename MuxType,
         typename PtrType>
decltype(auto) lockAndCall(FuncType func,       // C++14
                           MuxType& mutex,
                           PtrType ptr)
{
  MuxGuard g(mutex);
  return func(ptr);
}
```

给定 `lockAndCall` 模板（两个版本任一），则调用者可能会写出下面的代码：

```cpp
auto result1 = lockAndCall(f1, f1m, 0);        // 错误！

…

auto result2 = lockAndCall(f2, f2m, NULL);     // 错误！

…
auto result3 = lockAndCall(f3, f3m, nullptr);  // 没问题
```

虽然想怎么写都可以，但是正如注释所表明的那样，三种情况中的两种是通不过编译的。第一个调用的问题在于，当 o 被传给 `lockAndCall` 时，模板型别推导启动。而 o 的型别当然永远是 `int`，所以在这次对 `lockAndCall` 调用时的具现里，形参 `ptr` 的型别就被定为 `int`。不幸的是，这意味着在 `lockAndCall` 内部的 `func` 在调用时传入的是一个 `int`，但这和 `f1` 期望的 `std::shared_ptr`&lt;`Widget`&gt; 并不兼容。传入 `lockAndCall` 的 0 本意是想代表一个空指针，结果实际传入时却是把它理解成一个 `int`。企图将 `int` 传入 `f1` 来充数 `std::shared_ptr`&lt;`Widget`&gt; 会导致型别错误。使用 o 来调用 `lockAndCall` 之所以会失败，是因为 `int` 被传给了一个要求 `std::shared_ptr`&lt;`Widget`&gt; 的函数。

对于采用 `NULL` 的调用，分析过程八九不离十。形参 `ptr` 的型别被推导为某种整型，然后在 `ptr` 这个具备 `int` 或相似于 `int` 的型别的实参被传递给 `f2` 时，型别错误就发生了，因为 `f2` 要求一个 `std::unique_ptr`&lt;`Widget`&gt;。

相比之下，采用 `nullptr` 的调用则毫无问题。当 `nullptr` 传给 `lockAndCall` 时，`ptr` 的型别被推导为 `std::nullptr_t`。当 `ptr` 被传递给 `f3` 时，从 `std::nullptr_t` 到 `Widget`&#42;存在隐式型别转换，因为 `std::nullptr_t` 可以隐式转换到所有指针型别。

模板型别推导会将和 `NULL` 推导成“错误”型别（即它们的真实型别，而非退而求其次的表示空指针这个意义），这个事实构成了应该在表示空指针时使用 `nullptr` 而非 0 或 `NULL` 的压倒性理由。而使用 `nullptr` 的话，模板就不会带来特殊的麻烦。加上另一个事实：`nullptr` 不会造成 o 和 `NULL` 稍不留意就会遭遇的重载决议问题，这么一来整个结论就板上钉钉了：当你想要表示空指针时，使用 `nullptr`，而非 0 或 `NULL`。

## 要点速记

- 相对于 0 或 `NULL`，优先选用 `nullptr`。

- 避免在整型和指针型别之间重载。
