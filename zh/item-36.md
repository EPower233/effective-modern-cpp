# 条款 36　如果异步是必要的，则指定 std::launch::async

当调用 `std::async` 来执行一个函数（或可调用对象）时，你基本上都会想让函数以异步方式运行。但仅仅通过 `std::async` 来运行，你实际上要求的并非一定会达成异步运行的结果，你要求的仅仅是让该函数以符合 `std::async` 的启动策略来运行。标准策略有二，它们都是用限定作用域的枚举型别 `std::launch` 中的枚举量（关于限定作用域的枚举，参见[条款 10](./item-10.md)）来表示的。假设函数 f 要传递给 `std::async` 以执行，则：

- `std::launch::async` 启动策略意味着函数 f 必须以异步方式运行，亦即，在另一线程之上执行。

- `std::launch::deferred` 启动策略意味函数 f 只会在 `std::async` 所返回的期值的 `get` 或 `wait` 得到调用时才运行。<sup>注 2</sup> 亦即，执行会推迟至其中一个调用发生的时刻。

注 2：这种说法是对事实的简化。重点不在于那个调用了其 `get` 或 `wait` 的期值，而在于它指涉的共享状态（[条款 38](./item-38.md) 讨论了期值和共享状态之间的关系）。由于 `std::future` 型别对象支持移动操作，也可以用以构造 `std::shared_future` 型别对象，而 `std::shared_future` 型别对象又可以复制，指涉到 f 传递给的那个 `std::async` 的调用所返回的共享状态期值对象很可能和 `std::async` 返回的期值对象并非同一个。这样说起来太啰啸，所以通常不去说明这个事实，而只说在 `std::async` 返回的期值之上调用的 `get` 或 `wait`。

当调用 `get` 或 `wait` 时，f 会同步运行。即，调用方会阻塞至 f 运行结束为止。如果 `get` 或 `wait` 都没有得到调用，f 是不会运行的。

也许有点出人意料啦，`std::async` 的默认启动策略，也就是你如果不积极指定一个的话，它采用的并非以上两者中的一者。相反地，它采用的是对二者进行或运算的结果。下面两个调用有着完全相同的意义：

```cpp
auto fut1 = std::async(f);                     // 采用默认启动策略运行 f

auto fut2 = std::async(std::launch::async |    // 采用或者异步
                       std::launch::deferred,  // 或者推迟的方式
                       f);                     // 运行 f
```

这么一来，默认启动策略就允许 f 以异步或同步的方式运行皆可，正如[条款 35](./item-35.md) 所指出的那在，这种弹性使得 `std::async` 与标准库的线程管理组件能够承担得起线程的创建和销毁、避免超订，以及负载均衡的责任。这也是使用 `std::async` 来做并发程序设计如此方便的诸多因素中的一部分。

但以默认启动策略来使用 `std::async`，会触及一些意味深长的暗流。给定线程 t 执行一语句，

```cpp
auto fut = std::async(f);  // 采用默认启动策略运行f
```

则：

无法预知 f 是否会和 t 并发运行，因为 f 可能会被调度为推迟运行。

无法预知 f 是否运行在与调用 `fut` 的 `get` 或 `wait` 函数的线程不同的某线程之上。如果那个线程是 t，那就是说无法预知 f 是否会运行在与 t 不同的某线程之上。

连 f 是否会运行这件起码的事情都是无法预知的，这是因为无法保证在程序的每条路径上，`fut` 的 `get` 或 `wait` 都会得到调用。

默认启动策略在调度上的弹性常会在使用 `thread_local` 变量时导致不明不白的混淆，因为这意味着如果 f 读或写此线程级局部存储（thread-local storage，TLS）时，无法预知会取到的是哪个线程的局部存储：

```cpp
auto fut = std::async(f);  // f的TLS可能是和--个独立线程相关，
                           // 但是也可能是和调用fut的get或wait的线程相关
```

它也会影响那些基于 `wait` 的循环中以超时为条件者，因为对任务（参见[条款 35](./item-35.md)）调用 `wait_for` 或者 `wait_until` 会产生 `std::launch::deferred` 一值。这意味着以下循环虽然貌似会最终停止，但是，实际上，可能会永远运行下去：

```cpp
using namespace std::literals; // 关于 C++14 持续时长后缀，参见条款 34
void f()                           // f睡眠1秒后返回
{
  std::this_thread::sleep_for(1s);
}

auto fut = std::async(f);          // 以异步方式运行f（说说而已）

while (fut.wait_for(100ms) !=      // 循环至
       std::future_status::ready)  // f完成运行··
                                   // 但此事可能永远不会发生！
{
  …
}
```

如果 f 与调用 `std::async` 的线程是并发执行的（即选用了 `std::launch::async` 启动策略），这就没问题（假定 f 最终会完成执行）。但如果 f 被推迟执行，则 `fut`.`wait_for` 将总返回 `std::future_status::deferred`。而那永远也不会取值 `std::future_status::ready`，所以循环也就永远不会终止。

这一类缺陷在开发或单元测试中很容易被忽略，因为它只会在运行负载很重时才会现身。这样的负载是把计算机逼向超订或线程耗尽的条件，而那就是任务很可能会被推迟的时机了。毕竟，如果硬件层面没有面临超订或者线程耗尽的威胁，运行期系统并无理由不去调度任务以并发方式执行。

修正这个缺陷并不难：校验 `std::async` 返回的期值，确定任务是否被推迟，然后如果确实被推迟了，则避免进入基于超时的循环。不幸的是，没有直接的办法来询问期值任务是否被推迟了。作为替代手法，必须先调用一个基于超时的函数，例如 `wait_for`。在此情况下，你其实并不是要等待任何事情，而只是要查看返回值是否为 `std::future_status::deferred`，所以请搁置你的怀疑，径自调用一个超时为零的 `wait_for` 即可：

```cpp
auto fut = std::async(f);              // 同上

if (fut.wait_for(0s) ==                // 如果任务
    std::future_status::deferred)      // 被推迟了.··
                                       // ....则使用fut的wait或get以异步方式调用f
{
  …

} else {                               // 任务未被推迟
  while (fut.wait_for(100ms) !=        // 不可能死循环
         std::future_status::ready) {  // （前提假定f会结束）
                                       // 任务既未被推迟，也未就绪，
                                       // 则做并发工作，直至任务就绪

    …
  }

  …  // fut 就绪
}
```

将上述诸种因素纳入考量的总体结论是：以默认启动策略对任务使用 `std::async` 能正常工作需要满足以下所有条件：

任务不需要与调用 `get` 或 `wait` 的线程并发执行。

读/写哪个线程的 `thread_local` 变量并无影响。

或者可以给出保证在 `std::async` 返回的期值之上调用 `get` 或 `wait`，或者可以接受任务可能永不执行。

使用 `wait_for` 或 `wait_until` 的代码会将任务被推迟的可能性纳入考量。

只要其中一个条件不满足，你就很有可能想要确保任务以异步方式执行。实现这一点的手法，就是在调用时把 `std::launch::async` 作为第一个实参传递：

```cpp
auto fut = std::async(std::launch::async, f);  // 以异步方式启动f
```

其实，如果有个函数能像 `std::async` 那样运作，只是它会自动使用 `std::launch::async` 作为启动策略，那将是个趁手的工具，而且很不错的是撰写这个函数一点不难。这是 C++11 版本：

```cpp
template<typename F, typename... Ts>
inline
std::future<typename std::result_of<F(Ts...)>::type>
reallyAsync(F&& f, Ts&&... params)       // 返回异步所需的期值
{
  return std::async(std::launch::async,  // 调用 f(params...)
                    std::forward<F>(f),
                    std::forward<Ts>(params)...);
}
```

该函数接受一个可调用对象 f，以及零个或多个形参 params，并将后者完美转发（参见[条款 25](./item-25.md)）给 `std::async`，同时传递 `std::launch::async` 作为启动策略。就像 `std::async`，它会返回一个型别为 `std::future` 的对象作为使用 params 调用 f 的结果。决定该结果的型别很容易，`std::result_of` 这个型别特征就把结果给到你了（有关型别特征的一般材料，参见[条款 9](./item-09.md)）。

`reallyAsync` 的用法就像 `std::async`:

```cpp
auto fut = reallyAsync(f);  // 以异步方式运行f
                            // 如果std：:async会抛出异常
                            // reallyAsync也会抛出异常
```

在 C++14 中，对 `reallyAsync` 返回值进行推导型别的能力使函数声明得以简化：

```cpp
template<typename F, typename... Ts>
inline
auto                                           // C++14
reallyAsync(F&& f, Ts&&... params)
{
  return std::async(std::launch::async,
                    std::forward<F>(f),
                    std::forward<Ts>(params)...);
}
```

这一版本清清楚楚地显示，`reallyAsync` 所做的一切，就是以 `std::launch::async` 启动策略来调用了 `std::async`。

## 要点速记

- `std::async` 的默认启动策略既允许任务以异步方式执行，也允许任务以同步方式执行。

- 如此的弹性会导致使用 `thread_local` 变量时的不确定性，隐含着任务可能永远不会执行，还会影响运用了基于超时的 `wait` 调用的程序逻辑。

- 如果异步是必要的，则指定 `std::launch::async`。
