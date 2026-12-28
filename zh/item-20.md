# 条款 20　对于类似 std::shared_ptr 但有可能空悬的指针使用 std::weak_ptr

如果某种智能指针能够像 `std::shared_ptr` 一样方便（参见[条款 19](./item-19.md)），但又无须参与管理所指涉到的对象的共享所有权的话，虽然矛盾，却挺方便。换言之，这种指针像 `std::shared_ptr` 那样运作，但又不影响其指涉对象的引用计数。这么一来，这种指针就需要处理一个对 `std::shared_ptr` 而言不是问题的问题：其所指涉到的对象有可能已被析构。既然称为真正的智能指针，就应该能够通过跟踪指针何时空悬，亦即判断其所指涉到的对象已不复存在，来处理这个问题。这些正好描述了 `std::weak_ptr` 这种智能指针。

你可能会对 `std::weak_ptr` 有何用武之地感觉疑惑，而在看过 `std::weak_ptr` 的 API 后可能会更加疑惑。它看上去半点也不智能。`std::weak_ptr` 不能提领，也不能检查是否为空。这是因为 `std::weak_ptr` 并不是一种独立的智能指针，而是 `std::shared_ptr` 的一种扩充。

这种关系在指针生成的时刻就已存在。`std::weak_ptr` 一般者是通过 `std::shared_ptr` 来创建的。当使用 `std::shared_ptr` 完成初始化 `std::weak_ptr` 的时刻，两者就指涉到了相同位置，但 `std::weak_ptr` 并不影响所指涉到的对象的引用计数：

```cpp
auto spw =                     // spw构造成完成后，
  std::make_shared<Widget>();  // 指涉到Widget的引I用计数置为1
                               // （有关std::make_shared的信息
                               // 参见条款21）
std::weak_ptr<Widget> wpw(spw);  // wpw和 spw指涉到同---个Widget。
                                 // 引用计数保持为1
…

spw = nullptr;                   // 引1用计数变为0，
                                 // Widget对象被析构。
                                 // wpw空悬
```

`std::weak_ptr` 的空悬，也被称作失效（`expired`）。可以直接测试：

```cpp
if (wpw.expired()) …  // 若wpw不再指涉到任何对象
```

但通常你想要的效果是：校验一个 `std::weak_ptr` 是否已经失效，如果尚未失效（即，并非空悬），就访问它所指涉到的对象。这个想起来容易，做起来难。由于 `std::weak_ptr` 缺乏提领操作，撰写不出这样的代码。即便这样的代码能够撰写出来，将检验和提领分离也会带来竞险：在 `expired` 的调用和提领操作之间，另一个线程可能重新赋值或析构最后一个指涉到该对象的 `std::shared_ptr`，而这会导致该对象被析构。在此情况下，提领会引发未定义行为。

你需要的是一个原子操作来完成 `std::weak_ptr` 是否失效的校验，以及在未失效的条件下提供对所指涉到的对象的访问。这个操作可以通过由 `std::weak_ptr` 创建 `std::shared_ptr` 来实现。该操作有两种形式，选择哪一种取决于由 `std::weak_ptr` 来创建 `std::shared_ptr` 时若该 `std::weak_ptr` 失效，期望得到什么结果。一种形式是 `std::weak_ptr::lock`，它返回一个 `std::shared_ptr`。如果 `std::weak_ptr` 已经失效，则 `std::shared_ptr` 为空：

```cpp
std::shared_ptr<Widget> spw1 = wpw.lock();      // 若 wpw 失效，则 spw1 为空

auto spw2 = wpw.lock();                         // 同上，但使用 auto
```

另一种形式是用 `std::weak_ptr` 作为实参来构造 `std::shared_ptr`。这样，如果 `std::weak_ptr` 失效的话，抛出异常：

```cpp
std::shared_ptr<Widget> spw3(wpw);  // 若wpw失效、
                                    // 抛出std：:bad_weak_ptr型别的异常
```

但你可能依然会对于 `std::weak_ptr` 有何用武之地感觉困惑。考虑一个工厂函数，该函数基于唯一 ID 来创建一些指涉到只读对象的智能指针。根据[条款 18](./item-18.md) 中针对工厂函数返回型别的建议，它返回一个 `std::unique_ptr`:

```cpp
std::unique_ptr<const Widget> loadWidget(WidgetID id);
```

如果 loadWidget 是成本高昂（例如，因为其执行了文件或数据库的 I/O 操作），并且 ID 会被频繁地重复使用的话，一个合理优化是撰写一个能够完成 loadWidget 的工作，但又能缓存结果的函数。然而用缓存所有用过的 `Widget` 造成缓存拥塞，可能本身就会引起性能问题，因此另一个合理的优化就是在缓存的 `Widget` 不再有用时将其删除。

对于这个带缓存的工厂函数而言，返回 `std::unique_ptr` 型别并不十分合适。调用者当然应该获取指涉到缓存对象的智能指针，调用者也当然应该决定这些对象的生存期，然而缓存管理器也需要一个指涉到这些对象的指针。缓存管理器的指针需要能够校验它们何时会空悬，因为工厂函数的用户用完由该工厂函数返回的对象后，该对象就将被析构，此时相应的缓存条目将会空悬。因此，应该缓存 `std::weak_ptr`，一种可以检测空悬的指针。这也意味着，该工厂函数的返回值应为 `std::shared_ptr`，因为只有当对象的生存期托管给 `std::shared_ptr` 时，`std::weak_ptr` 才能检测空悬。

这里是带缓存的 loadWidget 的一个快速而粗糙的实现版本：

```cpp
std::shared_ptr<const Widget> fastLoadWidget(WidgetID id)
{
  static std::unordered_map<WidgetID,
                            std::weak_ptr<const Widget>> cache;

  auto objPtr = cache[id].lock();  // objPtr 的型别是std::shared_ptr
                                   // 指涉到缓存的对象
                                   // （如果对象不在缓存中，则返回空指针）

  if (!objPtr) {                   // 如果对象不在缓存中，
    objPtr = loadWidget(id);       // 则加载之
    cache[id] = objPtr;            // 1并缓存之
  }
  return objPtr;
}
```

该实现运用了 C++11 中的散列表容器（`std::unordered_map`），尽管没有演示本应存在的 `WidgetID` 的散列值计算和相等性比较的函数。

fastLoadWidget 的实现忽略了一个事实，即由于相应的 `Widget` 不再使用（因此会被析构），缓存中的失效的 `std::weak_ptr` 可能会不断积累。这个实现可以被优化，不过与其花费时间在一个不会对 `std::weak_ptr` 提供额外洞见的议题上，我们不妨考虑第二种用例：观察者设计模式（Observer design pattern）。该模式的主要组件是主题（subject，可以改变状态的对象）和观察者（observer，对象状态发生改变后通知的对象）。在多数实现中，每个主题包含了一个数据成员，该成员持有指涉到其观察者的指针，这使得主题能够很容易地在其发生状态改变时发出通知。主题不会控制其观察者的生存期（即，不关心它们何时被析构），但需要确认的话当一个观察者被析构以后，主题不会去访问它。一种合理的设计就是让每个主题持有一个容器来放置指涉到其观察者的 `std::weak_ptr`，以便主题在使用某个指针之前，能够先确定它是否空悬。

关于 `std::weak_ptr` 的使用场合，再举最后一个例子，考虑一个包含 A、B、C 三个对象的数据结构，A 和 c 共享 B 的所有权，因此各持有一个指涉到 B 的 `std::shared_ptr`:

<div id="fig-zh-item-20-owners" class="book-figure">

![A 和 C 共享 B 的所有权](/figures/effective-modern-cpp/zh/owners.svg)

</div>

为了使用方便，假设有一个指针从 B 指回 A，那么该指针应该使用何种型别？

<div id="fig-zh-item-20-back-pointer" class="book-figure">

![从 B 到 A 的回指](/figures/effective-modern-cpp/zh/back-pointer.svg)

</div>

选择有三：

裸指针。在此情况下，若 A 被析构，而 C 仍然指涉到 B，B 将保存着指涉到 A 的空悬指针。B 却检测不出来，所以 B 有可能无意中去提领这个空悬指针，就会产生未定义行为。

`std::shared_ptr`。这种设计中，A 和 B 相互保存着指涉到对方的 `std::shared_ptr`，这种 `std::shared_ptr` 环路（A 指涉到 B 且 B 指涉到 A）阻止了 A 和 B 被析构。即使程序的其他数据结构已经不能再访问 A 和 B（例如，因为 C 不再指涉到 B），两者也会保待着彼此的引用计数为一。这样，实际上 A 和 B 已经发生了内存泄漏：因为程序已无法访问 A 和 B，但它们的资源也得不到回收。

`std::weak_ptr`。这避免了上述两个问题。假如 A 被析构，那么 B 的回指指针将会空悬，但是 B 能够检测到这一点。更进一步，尽管 A 和 B 将指涉到彼此，但是 B 持有的指针不会影响 A 的引用计数，因此当 `std::shared_ptr` 不再指涉到 A 时，不会阻止 A 被析构。

显而易见，使用 `std::weak_ptr` 是其中最好的选择。然而值得指出的是，使用 `std::weak_ptr` 来打破 `std::shared_ptr` 引起的可能环路不是特别常见的做法。在类似树这种严格继承谱系式的数据结构中，子结点通常只被其父节点拥有，当父节点被析构后，子结点也应被析构。因此，从父节点到子节点的链接可以用 `std::unique_ptr` 来表示，而由子节点到父节点的反向链接可以用裸指针安全实现，因为子节点的生存期不会比父节点的更长，所以不会出现子节点去提领父节点空悬指针的风险。

当然，并非所有的基于指针的数据结构都是严格的继承谱系，在非严格继承谱系的数据结构中，以及缓存和观察者的列表实现等情况下，`std::weak_ptr` 就非常适用了。

从效率的角度来看，`std::weak_ptr` 和 `std::shared_ptr` 从本质上来说是一致的。`std::weak_ptr` 的对象和 `std::shared_ptr` 的对象尺寸相同，它们和 `std::shared_ptr` 使用同样的控制块（参见[条款 19](./item-19.md)），其构造，析构，赋值操作都包含了对引用计数的原子操作。这种说法可能会令你惊讶，因为在本条款开头我曾提过，`std::weak_ptr` 不参与引用计数操作。其实我的说法与此有别，我说的是 `std::weak_ptr` 不干涉对象的共享所有权，因此不会影响所指涉到的对象的引用计数。实际上控制块里还有第二个引用计数，`std::weak_ptr` 操作的就是这第二个引用计数。更多细节请参考[条款 21](./item-21.md)。

## 要点速记

- ·使用 `std::weak_ptr` 来代替可能空悬的 `std::shared_ptr`。

- `std::weak_ptr` 可能的用武之地包括缓存，观察者列表，-以及避免 `std::shared_ptr` 指针环路。
