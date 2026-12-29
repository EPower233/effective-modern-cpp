# 条款 21　优先选用 std::make_unique 和 std::make_shared，而非直接使用 new

让我们以把 `std::make_unique` 和 `std::make_shared` 放到同一起跑线作为本条款的开篇。`std::make_shared` 是 C++11 的一部分，但很可惜 `std::make_unique` 不是。它是在 C++14 中才加入标准库的。如果你在使用 C++11，不必担心，写出一个基础版本的 `std::make_unique` 易如反掌。请看这段代码：

```cpp
template<typename T, typename... Ts>
std::unique_ptr<T> make_unique(Ts&&... params)
{
  return std::unique_ptr<T>(new T(std::forward<Ts>(params)...));
}
```

如你所见，`make_unique` 仅仅是将其形参向待创建对象的构造函数作了一次完美转发，从一个 `new` 运算符产生的裸指针出发，构造了一个 `std::unique_ptr`，尔后返回了如此创建的这个 `std::unique_ptr`。这个形式的函数不支持数组和自定义析构器（参见[条款 18](./item-18.md)），但它证明了只需通过一点点的努力就可以根据需要创建一个 `make_unique`。注 3

注 3:为使用最低成本创建一个全功能的 `make_unique`，可查阅创建它的标准化文档，然后复制找到的实现代码即可。目标文档编号是 N3656，作者 Stephan T.Lavavej，日期是 2013 年 4 月 18 日。

要记住的是，不要把你的版本放入 `std` 名字空间，因为当升级到 C++14 标准库实现时，你不会想让它和供应商提供的版本产生冲突。

`std::make_unique` 和 `std::make_shared` 是三个 `make` 系列函数中的两个。`make` 系列函数会把一个任意实参集合完美转发给动态分配内存的对象的构造函数，并返回一个指涉到该对象的智能指针。`make` 系列函数的第三个是 `std::allocate_shared`。它的行为和 `std::make_shared` 一样，只不过它的第一个实参是个用以动态分配内存的分配器对象。

即使对是否使用 `make` 系列函数来创建一个智能指针做最平凡的对比，也能揭示优先选用 `make` 系列函数的第一个原因。考虑如下代码：

```cpp
auto upw1(std::make_unique<Widget>());     // 使用make系列函数

std::unique_ptr<Widget> upw2(new Widget);  // 不使用make系列函数

auto spw1(std::make_shared<Widget>());     // 使用make系列函数

std::shared_ptr<Widget> spw2(new Widget);  // 不使用make 系列函数
```

我已经本质区别高亮标注了：使用了 `new` 的版本将被创建对象的型别重复写了两遍，但是 `make` 系列函数则没有。重复撰写型别，就违背了软件工程的一个重要原则：代码余应该避免。源代码中的重复会增加编译遍数，导致臃肿的目标代码，并且通常会产生更难上手的代码存根（code `base`）。它通常会演化成不一致的代码，而代码存根中的不一致性经常会导致代码缺陷。再说，输入两次要比输入一次更费工夫，谁不想减轻自己的打字负担呢？

优先使用 `make` 系列函数的第二个原因与异常安全有关。假设我们有一个函数依据某种优先级来处理一个 `Widget` 对象：

```cpp
void processWidget(std::shared_ptr<Widget> spw, int priority);
```

对 `std::shared_ptr` 进行按值传递看起来颇为可疑，但是[条款 41](./item-41.md) 解释了如果 `processWidget` 始终会构造 `std::shared_ptr` 的副本（例如，保存在一个数据结构里，该数据结构用来跟踪已经经过处理的 widget 对象），这可能是个合理的设计选择。

现在假设有一个函数用来计算相对优先级：

```cpp
int computePriority();
```

我们在 `processWidget` 的调用中用到该函数，并且在这次调用中，`processWidget` 使用了 `new` 运算符而非 `std::make_shared`：

```cpp
processWidget(std::shared_ptr<Widget>(new Widget),  // 潜在的
              computePriority());                   // 资源泄漏
```

正如注释所指出的那样，这段代码可能会因为使用了 `new` 运算符而导致内存泄漏。这是怎么回事呢？发起调用的代码和接受调用的函数都在使用 `std::shared_ptr`，而 `std::shared_ptr` 原本就是设计来避免资源泄漏的。当最后一个 `std::shared_ptr` 指涉到的对象消失时，它们会自动析构所指涉到的对象。人们在各处都使用了 `std::shared_ptr`，代码在什么地方会发生资源泄漏呢？

答案与编译器从源代码到目标代码的翻译有关。在运行期，传递给函数的实参必须在函数调用被发起之前完成评估求值。因此，在 `processWidget` 的调用过程中，下列事件必须在 `processWidget` 开始执行前发生：

表达式“`new` `Widget`”必须先完成评估求值，即，一个 `Widget` 对象必须先在堆上创建。

由 `new` 产生的裸指针的托管对象 `std::shared_ptr`&lt;`Widget`&gt; 的构造函数必须执行。

`computePriority` 必须运行。

编译器不必按上述顺序来生成代码。“`new` `Widget`”必须在 `std::shared_ptr` 的构造函数得到调用前执行完毕，因为 `new` 表达式的结果将用作构造函数的实参之一。但是 `computePriority` 却可以在上述两个调用<sup>译注 1</sup>之前、之后，甚至，在极端情况下，会在上述两个调用之间执行。也就是说，编译器可能会放出这样的代码，以按如下时序执行操作：

1．实施“`new` `Widget`”。

执行 `computePriority`。

3. 运行 `std::shared_ptr` 构造函数。

如果生成了这样的代码，并且在运行期 `computePriority` 产生了异常，那么由第一步动态分配的 widget 会被泄漏，因为它将永远不会被存储到在第三步才接管的 `std::shared_ptr` 中去。

使用 `std::make_shared` 可以避免该问题。调用代码如下：

```cpp
processWidget(std::make_shared<Widget>(),  // 不会发生潜在的资源泄漏风险
              computePriority());
```

译注 1：一个是 `new` 表达式的评估求值；另一个是 `std::shared_ptr` 的构造函数调用。

在运行期，`std::make_shared` 和 `computePriority` 中肯定有一个会首先被调用。如果是 `std::make_shared` 首先被调用，指涉到动态分配的 `Widget` 的裸指针会在 `computePriority` 被调用前被安全存储在返回的 `std::shared_ptr` 对象中。如果随后 `computePriority` 产生了异常，那么 `std::shared_ptr` 的析构函数也能够知道它所拥有的 `Widget` 已被析构。如果 `computePriority` 先被调用并产生了异常，`std::make_shared` 将不会被调用，因此也无须为动态分配的 `Widget` 担心。

如果我们把 `std::shared_ptr` 和 `std::make_shared` 分别替换成 `std::unique_ptr` 和 `std::make_unique`，则推理过程完全相同。欲编写异常安全的代码，则使用 `std::make_unique` 来代替 `new` 表达式和使用 `std::make_shared` 来代替 `new` 表达式道理是一样的。

`std::make_shared` 的另一个特色（与直接使用 `new` 表达式相比），是性能的提升。使用 `std::make_shared` 会让编译器有机会利用更简洁的数据结构产生更小更快的代码。考虑如下直接使用 `new` 的代码：

```cpp
std::shared_ptr<Widget> spw(new Widget);
```

很显然这段代码会引发一次内存分配，但实际上会引发两次。[条款 19](./item-19.md) 解释过，每个 `std::shared_ptr` 会指涉到一个控制块，除了其他东西之外，这个控制块包含了与所指涉到的对象相关联的引用计数。控制块的内存是 `std::shared_ptr` 的构造函数进行分配的。因此，直接使用 `new` 表达式的话，除了要为 `Widget` 进行一次内存分配，还要为与其相关联的控制块再进行一次内存分配。

如果使用 `std::make_shared` 来替代 `new` 表达式的话，

```cpp
auto spw = std::make_shared<Widget>();
```

一次内存分配足矣。那是因为，`std::make_shared` 会分配单块（single chunk）内存既保存 `Widget` 对象又保存与其相关联的控制块。这种优化减小了程序的静态尺寸，因为代码只包含一次内存分配调用，同时还增加了可执行代码的运行速度，因为内存是一次性分配出来的。犹有进者，使用 `std::make_shared` 还能避免控制块中的一些簿记信息的必要性，这样也潜在地减少了程序的内存痕迹总量。

对 `std::make_shared` 的性能分析同样适用 `std::allocate_shared`，因此 `std::make_shared` 的性能优势也适用后者。

相对于直接使用 `new` 表达式，优先选用 `make` 系列函数，相关的论据都是十分强有力的。可是，尽管在软件工程、异常安全性以及效率方面皆有优势，本条款仍然主张的是优先选用 `make` 系列函数，而非排他性地使用之。原因在于，还是有一些情景之下，不能或者不应使用 `make` 系列函数。

例如，所有的 `make` 系列函数都不允许使用自定义析构器（参见[条款 18](./item-18.md) 和[条款 19](./item-19.md)），但是 `std::unique_ptr` 和 `std::shared_ptr` 却都有着允许使用自定义析构器的构造函数。给定 `Widget` 对象的一个自定义析构器：

```cpp
auto widgetDeleter = [](Widget* pw) { … };
```

欲创建一个使用该自定义析构器的智能指针，直接使用 `new` 表达式即可：

```cpp
std::unique_ptr<Widget, decltype(widgetDeleter)>
  upw(new Widget, widgetDeleter);
std::shared_ptr<Widget> spw(new Widget, widgetDeleter);
```

使用 `make` 系列函数，就无法做到相同的事情。

`make` 系列函数的第二个限制源于其实现的一个语法细节。[条款 7](./item-07.md) 解释过，在创建对象时，如果其型别利用是否使用 `std::initializer_list` 型别的形参来重载构造函数，则如果在创建对象语句中使用大括号，会优先匹配形参型别为 `std::initializer_list` 的构造函数。反之，如果在创建对象语句中使用圆括号，则会非匹配形参型别为非 `std::initializer_list` 的构造函数。`make` 系列函数会向对象的构造函数完美转发其形参，但当它们到底是在使用圆括号的时候这样做，还是在使用大括号时这样做呢？对于某些型别而言，这个问题的答案会根据使用括号种类的不同而有很大不同。例如，在下述调用中：

```cpp
auto upv = std::make_unique<std::vector<int>>(10, 20);

auto spv = std::make_shared<std::vector<int>>(10, 20);
```

作为运算结果的智能指针，到底指涉到的是个包含 10 个元素、每个元素值为 20 的 `std::vector` 呢，还是个包含 2 个元素、元素值分别是 10 和 20 的 `std::vector` 呢？还是结果未定呢？

好消息是，并非结果未定：两个调用都会创建出一个包含 10 个元素、每个元素值都是 20 的 `std::vector`。这说明，在 `make` 系列函数里，对形参进行完美转发的代码使用的是圆括号而非大括号。坏消息是，假如需要使用大括号初始化物来创建指涉到对象的指针，就必须直接使用 `new` 表达式了。使用 `make` 系列函数需要能够完美转发大括号初始化物的能力，但正如[条款 30](./item-30.md) 中提及的那样，不能够完美转发大括号初始化物。但是，[条款 30](./item-30.md) 也给出了一个变通方案：使用 `auto` 型别推导，从大括号初始化物出发，创建一个 `std::initializer_list` 对象（参见[条款 2](./item-02.md)），然后将 `auto` 创建的对象传递给 `make` 系列函数：

```cpp
// 创建std::initializer_list型别的对象
auto initList = { 10, 20 };  // 利用std：：initializer_list型别的构造函数创建std：:vector

auto spv = std::make_shared<std::vector<int>>(initList);
```

对于 `std::unique_ptr` 而言，其 `make` 系列函数仅在这两种场景下（自定义析构器和大括号初始化物）会产生问题。而对于 `std::shared_ptr` 和其 `make` 系列函数而言，还有其他两种场景。虽说都是边缘情况，但是有些程序员就是在边缘处求生存，你也许正是其中一员。

有些类会定义自身版本的 operator `new` 和 `operator` `delete`，这些函数的存在意味着全局版本的内存分配和释放函数不适用于这种对象。通常情况下，类自定义的这两种函数被设计成仅用来分配和释放该类精确尺寸的内存块。例如，`Widget` 类的 `operator` `new` 和 `operator` `delete` 被设计用以处理尺寸恰好是 `sizeof`(widget）的内存块。这样的例程，就不适于用作 `std::shared_ptr` 所支持的那种自定义分配器（通过 `std::allocate_shared`）和释放器（通过自定义析构器）了。因为 `std::allocate_shared` 所要求的内存数量并不等于动态分配对象的尺寸，而是该尺寸的基础上加上控制块的尺寸。因此，使用 `make` 系列函数去为带有自定义版本的 operate `new` 和 `operator` `delete` 的类创建对象，通常并不是个好主意。

使用 `std::make_shared` 之所以相对于直接使用 `new` 表达式存在尺寸和速度上的优势，源于前者使得 `std::shared_ptr` 的控制块和托管对象在同一内存块上分配。当对象的弓用计数变为零时，对象被析构（即，析构函数被调用）。然而，托管对象所占用的内存直到与其关联的控制块也被析构时才会被释放，因为同一动态分配的内存块同时包含了两者。

如前所述，控制块中除了引用计数本身还包含了其他一些信息。引用计数会跟踪有多少个 `std::shared_ptr` 指涉到该控制块，但控制块中还包含着第二个引用计数，它针对指涉到该控制块的 `std::weak_ptr` 进行计数。这第二个引用计数被称作弱计数。<sup>注 4</sup>

`std::weak_ptr` 通过检查控制块里的引用计数（而非弱计数）来校验自己是否失效（参见[条款 19](./item-19.md)）。假如引用计数为零（即，没有 `std::shared_ptr` 指涉到它指涉到的对象，从而该对象已经被析构），则 `std::weak_ptr` 就已失效，否则就未失效。

注 4： 实际上，弱计数的值并不始终等于指涉到控制块的 `std::weak_ptr` 的数量，因为库的实现者已经找到了某些方法向弱计数加入额外信息以促进更好的代码生成。但在本条款中，我们将忽略这一点，并假设弱计数的值始终等于指涉到控制块的 `std::weak_ptr` 的数量。

由于 `std::weak_ptr` 会指涉到某个控制块（即，弱计数大于零），该控制块肯定会持续存在。而由于控制块存在，包含它的内存肯定会持续存在。这么一来，通过对应于 `std::shared_ptr` 的 `make` 系列函数所分配的内存在最后一个 `std::shared_ptr` 和最后一个指涉到它的 `std::weak_ptr` 都被析构之前，无法得到释放。

假如对象型别的尺寸很可观，且最后一个 `std::shared_ptr` 被析构和最后一个 `std::weak_ptr` 析构之间的时间间隔不能忽略时，在对象的析构和内存的释放之间就会产生延迟。

```cpp
class ReallyBigType { ... };

auto pBigObj =                        // 通过 std::make_shared
  std::make_shared<ReallyBigType>();  // 创建颇大的对象
                                      // 创建指涉到大对象的多个std::shared_ptr和std::weak_ptr
                                      // 并使用这些智能指针来操作该对象
                                      // 最后一-个指涉到该对象的std::shared_ptr在此被析构，
                                      // 但指涉到该对象的若干std::weak_ptr仍然存在
                                      // 在此阶段，前述大对象所占用的内存仍处于分配未回收状态
                                      // 最后一个指涉到该对象的std::weak_ptr在此被析构，
                                      // 控制块和对象所占用的同---内存块在此得到释放

…

…

…

…
```

而若直接使用 `new` 表达式，则 `ReallyBigType` 对象的内存可以在最后一个指涉到它的 `std::shared_ptr` 析构时就被释放：

```cpp
class ReallyBigType { … };  // 同前

std::shared_ptr<ReallyBigType> pBigObj(new ReallyBigType);  // 通过new表达式创建颇大的对象
                                                            // 同前，创建指涉到大对象的
                                                            // 多个 std::shared_ptr 和 std::weak_ptr,
                                                            // 并使用这些智能指针来操作该对象
                                                            // 最后.-个指涉到该对象的std::shared_ptr 在此被析构，
                                                            // 但指涉到该对象的若干std::weak_ptr仍然存在，
                                                            // 前述大对象所占用的内存在此被回收
                                                            // 在此阶段，仅控制块所占用的内存仍处于分配未回收状态
                                                            // 最后.--个指涉到该对象的std::weak_ptr在此被析构，
                                                            // 控制块所占用的内存在此得到释放

…

…

…

…
```

一旦当你发现自己处在一个不能够或者不适合使用 `std::make_shared` 的境地，你就要确保避免之前见过异常安全问题。最好的办法是确保你直接使用 `new` 表达式的时候，立即将该表达式的结果传递给智能指针的构造函数，并且在这样一条语句里不要做其他任何事。只有这样，才能阻止编译器在 `new` 表达式的评估求值和调用智能指针的构造函数并接管 `new` 表达式产生的对象这个过程之间放出异常来。

作为例子，我们对之前考察过的、那条非异常安全的调用语句所涉及的 `processWidget` 函数进行一个小修订。这次，我们指定一个自定义析构器：

```cpp
void processWidget(std::shared_ptr<Widget> spw,  // 同前
                   int priority);

void cusDel(Widget *ptr);                        // 自定义析构器
```

下面就是那条非异常安全的调用语句，根据这次修订作了相应调整：

```cpp
processWidget(                                  // 同前
  std::shared_ptr<Widget>(new Widget, cusDel),  // 潜在的
  computePriority()                             // 资源泄漏！
);
```

回忆—下：假如 `computePriority` 的调用在“`new` `Widget`”之后，但在 `std::shared_ptr` 的构造函数之前，则若 `computePriority` 产生了异常，那么动态分配的 `Widget` 将会泄漏。

由于这次使用了自定义析构器，所以就无法使用 `std::make_shared`。因此，避免该问题的方法是把 `Widget` 的内存分配和 `std::shared_ptr` 的构造函数放到它们自己的一条单独语句中，然后再以作为结果的 `std::shared_ptr` 为实参去调用 `processWidget`。这就是该技巧的本质所在，尽管我们即将看到，通过少许修改就可以提升其性能：

```cpp
std::shared_ptr<Widget> spw(new Widget, cusDel);

processWidget(spw, computePriority());  // 正确，但并非最优化，见下
```

由于 `std::shared_ptr` 拥有传递给其构造函数的裸指针的所有权，所以即使在其构造函数产生异常时，也不会发生问题。在本例中，如果 `spw` 的构造函数产生异常（例如，由于为控制块分配动态内存失败），它仍能保证 `cusDel` 针对“`new` `Widget`”返回的结果指针完成调用。

这里存在一处小小的性能隐患：在非异常安全的调用语句中，传递给 `processWidget` 的是个右值：

```cpp
processWidget(
  std::shared_ptr<Widget>(new Widget, cusDel),  // 实参是个右值
  computePriority()
);
```

而在异常安全的调用语句中，传递的则是个左值：

```cpp
processWidget(spw, computePriority());  // 实参是个左值
```

由于 `processWidget` 的 `std::shared_ptr` 形参是按值传递的，从右值出发来构造之仅仅需要一次移动，而从左值出发去构造之则需要一次复制。对于 `std::shared_ptr` 而言，这个区别可能会相当可观，因为复制一个 `std::shared_ptr` 要求对其引用计数进行一次原子的递增操作，而移动一个 `std::shared_ptr` 则不要求对其引用计数进行任何操作。如果我们希望这段异常安全的代码达到非异常安全的代码同样的性能，就需要对 `spw` 上实施 `std::move`，把它转化成一个右值（参见[条款 23](./item-23.md)）：

```cpp
processWidget(std::move(spw),  // 既有效率，又异常安全
              computePriority());
```

这一点很有意思，也值得了解，但通常也无关紧要，因为你很少会有理由不使用 `make` 系列函数。而除非有充分的理由不去使用 `make` 系列函数，否则都应该使用它们。

## 要点速记

- 相比于直接使用 `new` 表达式，`make` 系列函数消除了重复代码、改进了异常安全性，并且对于 `std::make_shared` 和 `std::allocate_shared` 而言，生成的目标代码会尺寸更小、速度更快。

- 不适于使用 `make` 系列函数的场景包括需要定制删除器，以及期望直接传递大括号初始化物。

- 对于 `std::shared_ptr`，不建议使用 `make` 系列函数的额外场景包括：①自定义内存管理的类；②内存紧张的系统、非常大的对象、以及存在比指涉到相同对象的 `std::shared_ptr` 生存期更久的 `std::weak_ptr`。
