# 条款 16　保证 const 成员函数的线程安全性

在数学领域中，使用一个类来表示多项式会非常方便。而在这个类中，若有一个函数能够计算多项式的根，即那些使得多项式求值结果为零的值，将会很有用。这样一个函数并不会造成多项式的值的改动，因此将它声明为 `const` 成员函数也很自然。

```cpp
class Polynomial {
public:
  using RootsType =       // 持有值的数据结构
    std::vector<double>;  // 这些值使得多项式求值结果为零
                          // （using关键字参见条款9)
  …

  RootsType roots() const;

  …

};
```

计算多项式的根也许代价高昂，所以我们不愿意执行这个计算，除非不得不做。即使不得不做，也当然不愿意做不止一次。这么一来，在不得不计算多项式的根时，我们就把这些根缓存起来，并以返回缓存值的手法来实现 `roots`。以下是一种基本的做法：

```cpp
class Polynomial {
public:
  using RootsType = std::vector<double>;

  RootsType roots() const
  {
    if (!rootsAreValid) {               // 如果缓存无效

      …
      rootsAreValid = true;             // 则计算根，并将其存人rootVals
    }

    return rootVals;
  }

private:
  mutable bool rootsAreValid{ false };  // 关于初始化的信息
  mutable RootsType rootVals{};         // 参见条款7
};
```

从概念上说，`roots` 不会改变它操作的 `Polynomial` 对象，然而作为缓存活动的组成部分，它可能需要修改 `rootVals` 和 `rootsAreValid` 的值。这是 `mutable` 的经典用例，也是它为何被加到数据成员声明中。

设想现在有两个线程同时在同一个 `Polynomial` 对象上调用 `roots`:

```cpp
Polynomial p;
...

/*----- 线程 1 -----*/          /*------- 线程 2 -------*/

auto rootsOfP = p.roots();      auto valsGivingZero = p.roots();
```

这段用户代码完全合理。`roots` 是一个 `const` 成员函数，这意味着它代表的是一个读操作。多个线程在没有同步的条件下执行读操作是安全的，至少会被认为是安全的。在本例中，却并不安全。因为在 `roots` 内部，这些线程中的一个或两个可能企图更改数据成员 `rootsAreValid` 和 `rootVals`，这就意味着这段代码可能有不同的多个线程在没有同步的情况下读写同一块内存，而这就是数据竞险（`data` race）。这段代码存在未定义行为。

问题就在于，`roots` 被声明成了 `const` 函数，但却并非线程安全的。在 C++11 中，`const` 声明的语义保持了和 C++98 一样的正确性（获取多项式的根并不会导致该多项式变更其值），因此，应该修正的是其线程安全性的缺失。

欲完成这个目标，最简单的办法也是最常见的：引入一个 `mutex`（意为互斥量，mutual exclusion 的简写）：

```cpp
class Polynomial {
public:
  using RootsType = std::vector<double>;

  RootsType roots() const
  {
    std::lock_guard<std::mutex> g(m);          // 加上互斥量

    if (!rootsAreValid) {                      // 若缓存无效则计算/存储 roots

      ...

      rootsAreValid = true;
    }

    return rootVals;
  }                                   // 解除互斥量

private:
  mutable std::mutex m;
  mutable bool rootsAreValid{ false };
  mutable RootsType rootVals{};
};
```

之所以要把 `std::mutex m` 声明为 `mutable`，是因为加锁与解锁都不是 `const` 成员函数所为，如果没有这么一个声明饰词，在 `roots`（这么个 `const` 成员函数）内，m 就会被当作是个 `const` 对象来处理了。

值得关注的是，由于 `std::mutex` 是个只移型别（`move`-only type）（即只能移动但不能复制的型别),将 m 加入 `Polynomial` 的副作用就是 `Polynomial` 失去了可复制性。不过，它仍然可移动。

就一些特定情况而言，引入互斥量是杀鸡用牛刀之举。例如，如果要计算一个成员函数被调用的次数，使用 `std::atomic` 型别的计数器（可以确保其他线程可以以不加分割的方式观察到其操作发生，参见[条款 40](./item-40.md)）将会是一种成本较低的途径（是否真的成本较低，则取决于硬件以及互斥量在你使用标准库中的实现）。以下代码演示了如何使用 `std::atomic` 型别的对象来计算调用次数：

```cpp
class Point {                                 // 表示2D点
public:
  …

  double distanceFromOrigin() const noexcept  // noexcept的信息参见条款14
  {

    ++callCount;                              // 带原子性的自增操作

    return std::sqrt((x * x) + (y * y));
  }

private:
  mutable std::atomic<unsigned> callCount{ 0 };
  double x, y;
};
```

与 `std::mutex` 一样，`std::atomic` 也是只移型别。因此，`Point` 中 callCount 的存在会使得 `Point` 也变成只移型别。

由于对 `std::atomic` 型别的变量的操作与加上与解除互斥量相比，开销往往比较小，你也许应该尝试比惯常程度更重度地依靠 `std::atomic` 型别的对象，例如，如果某类需要缓存计算开销较大的 `int` 型别的变量，则应该尝试使用一对 `std::atomic` 型别的变量来取代互斥量。

```cpp
class Widget {
public:
  …

  int magicValue() const
  {
    if (cacheValid) return cachedValue;
    else {
      auto val1 = expensiveComputation1();
      auto val2 = expensiveComputation2();
      cachedValue = val1 + val2;  // 第一部分
      cacheValid = true;          // 第二部分
      return cachedValue;
    }
  }

private:
  mutable std::atomic<bool> cacheValid{ false };
  mutable std::atomic<int> cachedValue;
};
```

这样做可行，但有时会做一些不必要的工作。考虑以下情况：

一个线程调用 `Widget`::magicValue 时，观察到 `cacheValid` 值为 `false`，于是执行了两个大开销的计算，并将其和赋值给了 cachedValue。

与此同时，另一个线程也在调用 `Widget`::magicValue，也观察到 `cacheValid` 值为 `false`，于是也执行了第一个线程刚刚完成的两次同样的大开销运算（此处“另一个线程”实际上有可能是另外若干个其他线程）。

这种行为与缓存的目标南辕北辙。颠倒对 `cacheValid` 和 cachedValue 的赋值顺序可以消除该问题，但结果却更坏了：

```cpp
class Widget {
public:
  int magicValue() const
  {
    if (cacheValid) return cachedValue;
    else {
      auto val1 = expensiveComputation1();
      auto val2 = expensiveComputation2();
      cacheValid = true;                 // 第一部分
      return cachedValue = val1 + val2;  // 第二部分
    }
  }

  …

};
```

假设 `cacheValid` 的值为 `false`，接着：

一个线程调用 `Widget`::magicValue 并执行到了 `cacheValid` 值被置为 `true` 的时刻。

在这一时刻，另一个线程也在调用 `Widget`::magicValue 并检视 `cacheValid` 的值。观察到其值为 `true` 后，该线程就把 `cacheValid` 的值给返回了，即使此时第一个线程还没有执行对 `cacheValid` 的赋值。因此，返回值是不正确的。

这里我们学到的教益是：对于单个要求同步的变量或内存区域，使用 `std::atomic` 就足够了。但是如果有两个或更多个变量或内存区域需要作为一整个单位进行操作时，就要动用互斥量了。对于 `Widget`::magicValue 而言，代码应该是这样的：

```cpp
class Widget {
public:
  ...

  int magicValue() const
  {
    std::lock_guard<std::mutex> guard(m);      // 给 m 加上互斥量

    if (cacheValid) return cachedValue;
    else {
      auto val1 = expensiveComputation1();
      auto val2 = expensiveComputation2();
      cachedValue = val1 + val2;
      cacheValid = true;
      return cachedValue;
    }
  }                                           // 为 m 解除互斥量
  ...

private:
  mutable std::mutex m;
  mutable int cachedValue;                    // 不再具备原子性
  mutable bool cacheValid{ false };           // 不再具备原子性
};
```

目前，本条款的陈述都基于这样的假设，即多个线程会同时调用同一对象的同一个 `const` 成员函数。如果你撰写的成员函数并不符合这种情况，也就是说，可以保证在同一对象上不会有多于一个线程来调用它，那么该函数的线程安全性也就可有可无了。例如，如果类本身就是为独占性的、单线程的用途而设计，则其成员函数是否具备线程安全性就不甚要紧。在这样的情况下，那些互斥量和 `std::atomic` 型别的对象所带来的开销都可以避免，同时还可以消除那些包含了它们的类变成只移类这样的副作用。不过，这些线程无关的场合正在变得越来越罕见，并且会变得更加罕见。可以肯定地说，`const` 成员函数都会运行在并发执行的条件下，所以你应该保证 `const` 成员函数具备线程安全性。

## 要点速记

- 保证 `const` 成员函数的线程安全性，除非可以确信它们不会用在并发语境中。

- 运用 `std::atomic` 型别的变量会比运用互斥量提供更好的性能，但前者仅适用对单个变量或内存区域的操作。
