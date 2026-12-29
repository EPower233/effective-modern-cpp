# 条款 19　使用 std::shared_ptr 管理具备共享所有权的资源

使用带有垃圾回收的语言的程序员会指出并嘲笑 C++ 程序员为避免资源泄漏所作出的努力。“多么原始啊！”他们讥笑道，“你们难道没有读过上世纪 60 年代的 Lisp 语言备忘录吗？应当由机器来管理资源的生存期，而非人类。”C++ 开发者回敬了他们一个白眼，答道：“你说的那个备忘录成文的时代，难道不是唯一的所谓资源即为内存，并且资源回收的时序完全不确定吗？我们更喜欢析构函数所带来的通用性和可预测性，谢谢好意。”然而我们的振振有词有一部分是在夸口。垃圾回收的确很方便，而手动进行生存期管理也的确类似使用石刀和熊皮来构建一个记忆内存电路。我们为什么不能鱼与熊掌兼得，拥有一个自动运作的系统（类似垃圾回收），但也能够应用到所有资源并且具备可预测时序（类似析构函数）呢？

`std::shared_ptr` 是 C++11 用来将这两个世界连通的方法。通过 `std::shared_ptr` 这种智能指针访问的对象采用共享所有权来管理其生存期。没有哪个特定的 `std::shared_ptr` 拥有该对象。取而代之的是，所有指涉到它的 `std::shared_ptr` 共同协作，确保在不再需要该对象的时刻将其析构。当最后一个指涉到某对象的 `std::shared_ptr` 不再指涉到它时（例如，由于该 `std::shared_ptr` 被析构，或使其指涉到另一个不同的对象），该 `std::shared_ptr` 会析构其指涉到的对象。正如垃圾回收一样，用户无须操心如何管理被指涉到对象的生存期，但又如析构函数一样，该对象的析构函数的时序是确定的。

`std::shared_ptr` 可以通过访问某资源的引用计数来确定是否自己是最后一个指涉到该资源的。引用计数是个与资源关联的值，用来记录跟踪指涉到该资源的 `std::shared_ptr` 数量。`std::shared_ptr` 的构造函数会使该计数递增（通常如此，参见下文），而其析构函数会使该计数递减，而复制赋值运算符同时执行两种操作（如果 sp1 和 `sp2` 是指涉到不同对象的 `std::shared_ptr`，则赋值运算“`sp1`=`sp2`”将修改 `sp1`,使其指涉到 `sp2` 所指涉到的对象。该赋值的净效应是：最初 `sp1` 所指涉到的对象的引用计数递减，同时 `sp2` 所指涉到的对象的引用计数递增）。如果某个 `std::shared_ptr` 发现，在实施过一次递减后引用计数变成了零，即不再有 `std::shared_ptr` 指涉到该资源，则 `std::shared_ptr` 会析构之。

引用计数的存在会带来一些性能影响：

- <strong>`std::shared_ptr` 的尺寸是裸指针的两倍。</strong>因为它们内部既包含一个指涉到该资源的裸指针，也包含一个指涉到该资源的引用计数的裸指针<sup>注 2</sup>。

- <strong>引用计数的内存必须动态分配。</strong>从概念上来说，引用计数与被指涉到的对象相关联，然而被指涉到的对象对此却一无所知。因此它们没有存储引用计数的位置【令人愉快的是，这么一来任何型别的对象（甚至内建型别）都可以由 `std::shared_ptr` 托管&#93;。[条款 21](./item-21.md) 会解释，`std::shared_ptr` 若是由 `std::make_shared` 创建，可以避免动态分配的成本。然而仍有一些场景下，不可以使用 `std::make_shared`。但无论是不是使用 `std::make_shared`，引用计数都会作为动态分配的数据来存储。

  > **校记**　中文纸本第 121 页在本段三次写作 `std::make_ptr`。依据英文版及[条款 21](./item-21.md) 的同一用例，订正为 `std::make_shared`。

- <strong>引用计数的递增和递减必须是原子操作</strong>，因为在不同的线程中可能存在并发的读写器。例如，在某个线程中指涉到某资源的某个 `std::shared_ptr` 可能正在执行其析构函数（因此其所指资源的引用计数会递减），而在另一个线程中，一个指涉到同一对象的 `std::shared_ptr` 有可能同时正在被复制（因此该引用计数又会递增）。原子操作一般都比非原子操作慢，所以即使引用计数通常只有一个字长，也应当假设读写它们成本比较高昂的。

注 2：这种实现方式并非标准所要求，然而我所熟悉的每一个标准库实现都采用了这种方式。

我前面说到，`std::shared_ptr` 的构造函数仅仅“通常”会增加其所指涉到的对象的引用计数时，是否激起了你的好奇心？创建一个指涉到某对象的 `std::shared_ptr` 总是会产生额外一个指涉到该对象的 `std::shared_ptr`，那么我们为什么不总是递增引用计数呢？

移动构造函数，这就是原因所在。从一个已有 `std::shared_ptr` 移动构造一个新的 `std::shared_ptr` 会将源 `std::shared_ptr` 置空，这意味着一旦新的 `std::shared_ptr` 产生后，原有的 `std::shared_ptr` 将不再指涉到其资源，结果是不需要进行任何引用计数操作。因此，移动 `std::shared_ptr` 比复制它们要快：复制要求递增引用计数，而移动则不需要。这一点对于构造和赋值操作同样成立，所以，移动构造函数比复制构造函数快，移动赋值比复制赋值快。

与 `std::unique_ptr` 类似（参见[条款 18](./item-18.md)），`std::shared_ptr` 也使用 `delete` 运算符作为其默认资源析构机制，但它同样支持自定义析构器。然而这种支持的设计却与 `std::unique_ptr` 有所不同。对于 `std::unique_ptr` 而言，析构器的型别是智能指针型别的一部分。但对于 `std::shared_ptr` 而言，却并非如此：

```cpp
auto loggingDel = [](Widget *pw)  // 自定义析构器
                  {               // （同条款18）
                    makeLogEntry(pw);
                    delete pw;
                  };

std::unique_ptr<                  // 析构器型别是
  Widget, decltype(loggingDel)    // 智能指针型别的一部分
  > upw(new Widget, loggingDel);

std::shared_ptr<Widget>           // 析构器型别不是
  spw(new Widget, loggingDel);    // 智能指针型别的--部分
```

`std::shared_ptr` 的设计更具弹性。考虑两个 `std::shared_ptr`&lt;`Widget`&gt;，各有一个不同型别的自定义析构器（例如，由于该自定义析构器是通过 `lambda` 表达式指定的）：

```cpp
auto customDeleter1 = [](Widget *pw) { … };    // 自定义析构器
auto customDeleter2 = [](Widget *pw) { … };    // 各有不同型别

std::shared_ptr<Widget> pw1(new Widget, customDeleter1);
std::shared_ptr<Widget> pw2(new Widget, customDeleter2);
```

由于 `pw1` 和 `pw2` 具有同一型别，因此它们可以被放置在元素型别为该对象型别的容器中：

```cpp
std::vector<std::shared_ptr<Widget>> vpw{ pw1, pw2 };
```

它们也可以互相赋值，并且都可以被传递至要求 `std::shared_ptr`&lt;`Widget`&gt; 型别形参的函数。然而对于具有不同自定义析构器型别的 `std::unique_ptr` 来说，以上这些均无法实现，因为自定义析构器的型别会影响 `std::unique_ptr` 的型别。

与 `std::unique_ptr` 的另一点不同，是自定义析构器不会改变 `std::shared_ptr` 的尺寸。无论析构器是怎样的型别，`std::shared_ptr` 对象的尺寸都相当于裸指针的两倍。这是个很棒的消息，但也可能会令你隐隐不安。自定义析构器有可能是函数对象，而函数对象可以包含任意数量的数据，这意味着它们的尺寸可能是任意大小。`std::shared_ptr` 如何能够在不使用更多内存的前提下，指涉到任意尺寸的析构器？

这并无可能，`std::shared_ptr` 不得不使用更多内存。然而，该部分内存却不属于 `std::shared_ptr` 对象的一部分。它位于堆上，又或是 `std::shared_ptr` 的创建者利用了 `std::shared_ptr` 对自定义内存分配器的支持的话，则它会在托管给该分配器的内存位置。在前文中，我曾提到一个 `std::shared_ptr` 对象包含了指涉到一个它所指涉到的对象的引用计数的指针。这一点没错，但是可能会有一点令人误解，因为该引用计数是控制块这样一个更大的数据结构的一部分。每一个由 `std::shared_ptr` 管理的对象都有一个控制块。除了包含引用计数之外，该控制块还包含自定义析构器的一个复制，如果该自定义析构器被指定的话。如果指定了一个自定义内存分配器，控制块也会包含一份它的复制。控制块还有可能包含其他附加数据，包括如[条款 21](./item-21.md) 提到的一个被称为弱计数的次级引用计数，但我们在本条款中将忽略此类数据。我们可以想象与 `std::shared_ptr`&lt;T&gt; 对象相关的内存，如图所示。

<div id="fig-zh-item-19-shared-ptr" class="book-figure">

![shared_ptr 的对象指针与控制块](/figures/effective-modern-cpp/zh/shared-ptr.svg)

</div>

一个对象的控制块由创建首个指涉到该对象的 `std::shared_ptr` 的函数来确定。至少，应该是这样运作。毕竟，正在创建指涉到某对象的 `std::shared_ptr` 的函数是无从得知是否有其他的 `std::shared_ptr` 已经指涉到该对象的，因此，控制块的创建遵循了以下规则：

`std::make_shared`（参见[条款 21](./item-21.md)）总是创建一个控制块。`std::make_shared` 会生产出一个用以指涉到的新对象，因此在调用 `std::make_shared` 的时刻，显然不会有针对该对象的控制块存在。

从具备专属所有权的指针（即 `std::unique_ptr` 或 `std::auto_ptr` 指针）出发构造一个 `std::shared_ptr` 时，会创建一个控制块。专属所有权指针不使用控制块，因此不应该存在所指涉到的对象来说不应存在控制块（作为构造过程的一部分，`std::shared_ptr` 被指定了其所指涉到的对象的所有权，因此那个专属所有权的智能指针会被置空）。

当 `std::shared_ptr` 构造函数使用裸指针作为实参来调用时，它会创建一个控制块。如果想从一个已经拥有控制块的对象出发来创建一个 `std::shared_ptr`，你大概会传递一个 `std::shared_ptr` 或 `std::weak_ptr`（参见[条款 20](./item-20.md)）而非裸指针作为构造函数的实参。如果给 `std::shared_ptr` 的构造函数传递 `std::shared_ptr` 或 `std::weak_ptr` 作为实参，则不会创建新的控制块，因为它们可以依赖传入的智能指针以指涉到任意所需的控制块。

这些规则会导致一个后果：从同一个裸指针出发来构造不止一个 `std::shared_ptr` 的话，简直如同免费搭乘了粒子加速器向未定义行为直奔而去。因为这么一来，被指涉到的对象将会有多重的控制块。多重的控制块意味着多重的引用计数，而多重的引用计数意味着该对象将被析构多次（每个引用计数会导致一次析构）。这意味着，如下所示的代码会是行不通的、行不通的、行不通的（重要的话说三遍）：

```cpp
auto pw = new Widget;                          // pw是个裸指针

…

std::shared_ptr<Widget> spw1(pw, loggingDel);  // 为 *pw创建--个控制块
…

std::shared_ptr<Widget> spw2(pw, loggingDel);  // 为*pw 创建了
                                               // 第二个控制块！
```

创建裸指针 `pw`，使其指涉到一个动态分配对象，这本身就是不好的。因为它与本章背后的一个总体建议“更多地使用智能指针而非裸指针”背道而驰（如果你已经忘记该建议被提出的动因，参见[条款 17](./item-17.md) 的相关内容）。不过此处先把这一点搁在一边，创建 `pw` 的这行代码固然没有很好的编程格调，但它至少尚未引发未定义的程序行为。

然后，spw1 的构造函数调用时传入了一个裸指针，因此它为所指涉到的对象创建一个控制块（并同时创建一个引用计数）。在这种情况下，就是&#42;`pw`（即被 `pw` 指涉到的对象）。如果仅就其自身而言，还没有出现问题，但是随着 `spw2` 的构造函数在调用时传入了同一个裸指针，它也为&#42;`pw` 创建了一个控制块（同时创建了又一个引用计数）。这么一来，&#42;`pw` 就有了两个引用计数，而每个引用计数最终都会变为零，从而导致&#42;`pw` 被析构两次。第二次析构将会引发未定义行为。

从这段 `std::shared_ptr` 的用法代码片段，我们至少可以习得两个教训。首先，尽可能避免将裸指针传递给一个 `std::shared_ptr` 的构造函数。常用的替代手法，是使用 `std::make_shared`（参见[条款 21](./item-21.md)）。然而在上述例子中，由于采用了自定义析构器，这么一来就无法使用 `std::make_shared` 了。其次，如果必须将一个裸指针传递给 `std::shared_ptr` 的构造函数，就直接传递 `new` 运算符的结果，而非传递一个裸指针变量。如果上例中第一部分的代码这样被改写：

```cpp
std::shared_ptr<Widget> spw1(new Widget,  // 直接传递new表达式
                             loggingDel);
```

这将大大降低试图由相同的裸指针创建第二个 `std::shared_ptr` 的可能。取而代之的是，代码撰写者在创建 `spw2` 时会自然地使用 `spw1` 作为初始化实参（亦即，会调用 `std::shared_ptr` 的复制构造函数），这将不会产生任何诸如此类的问题：

```cpp
std::shared_ptr<Widget> spw2(spw1);  // spw2使用的是和spw1同一个控制块
```

使用裸指针变量作为 `std::shared_ptr` 构造函数实参时，会有一种令人吃惊的方式导致涉及 `this` 指针的多重控制块。假设我们的程序使用 `std::shared_ptr` 来托管 `Widget` 对象，并且有个数据结构用来追踪被处理的 `Widget`:

```cpp
std::vector<std::shared_ptr<Widget>> processedWidgets;
```

又假设 `Widget` 有个成员函数用来做这种处理：

```cpp
class Widget {
public:
  …
  void process();
  …
};
```

对 `Widget::process` 而言，有一种看似合理的方法来完成跟踪操作：

```cpp
void Widget::process()
{
  …                                    // 处理对象本身
  processedWidgets.emplace_back(this);  // 将处理完的Widget加入链表
}                                       // 这种做法大错特错！
```

关于错误部分的注释说明了一切，或至少说明了大部分（错误的部分在于 `this` 指针的传递，而不是 `emplace_back` 的使用。如果不熟悉 `emplace_back`，参见[条款 42](./item-42.md)）。该代码能够通过编译，然而它把一个裸指针（`this`）传入了一个 `std::shared_ptr` 容器。由此构造的 `std::shared_ptr` 将为其所指涉到的 `Widget` 型别的对象（&#42;`this`）创建一个新的控制块。乍听之下，这似乎没有什么危害，直到你意识到，如果在已经指涉到该 widget 型别的对象的成员函数外部再套一层 `std::shared_ptr` 的话，未定义行为就将取得彻头彻尾的胜利。

`std::shared_ptr` 的 API 为类似这种情况提供了一种基础设施，它可能有着一个 C++ 标准库中最古怪的名字：`std::enable_shared_from_this`。当你希望一个托管到 `std::shared_ptr` 的类能够安全地由 `this` 指针创建一个 `std::shared_ptr` 时，它将为你继承而来的基类提供一个模板。在我们的例子中，`Widget` 将继承自 `std::enable_shared_from_this`，如下所示：

```cpp
class Widget: public std::enable_shared_from_this<Widget> {
public:
  …
  void process();
  …
};
```

正如我前面所言，`std::enable_shared_from_this` 是一个基类模板，其型别形参总是其派生类的类名，因此 `Widget` 继承自 `std::enable_shared_from_this`&lt;`Widget`&gt;。如果一个派生类的基类是用该派生类作为模板形参具现的型别，这样的概念令你感觉头疼的话，就不要再去想它就好了。该代码完全合法，其背后的设计模式也已得到普遍认可，还有一个标准的名字。尽管这个模式的名字听起来几乎和 `std::enable_shared_from_this` 一样古怪，叫作奇妙递归模板模式（The Curiously Recurring Template Pattern，CRTP）。欲了解更多相关知识，请打开搜索引擎吧，因为这里我们得把话题拉回到 `std::enable_shared_from_this` 了.

`std::enable_shared_from_this` 定义了一个成员函数，它会创建一个 `std::shared_ptr` 指涉到当前对象，但同时不会重复创建控制块。这个成员函数的名字是 `shared_from_this`，每当你需要个和 `this` 指针指涉到相同对象的 `std::shared_ptr` 时，都可以在成员函数中使用它。`Widget`::`process` 的一个安全实现如下：

```cpp
void Widget::process()  // 同前，处理对象本身
{
  …

  // 将指涉到当前对象的std::shared_ptr加入processedwidgets
  processedWidgets.emplace_back(shared_from_this());
}
```

从内部实现的角度看，`shared_from_this` 查询当前对象的控制块，并创建一个指涉到该控制块的新 `std::shared_ptr`。这样的设计依赖于当前对象已有一个与其关联的控制块。为了实现这一点，就必须有一个已经存在的指涉到当前对象的 `std::shared_ptr`（例如，某个在成员函数外部并调用了 `shared_from_this` 的函数）。如果这样的 `std::shared_ptr` 不存在（即当前对象尚没有与之相关联的控制块），该行为未定义，尽管通常的结果是 `shared_from_this` 抛出异常。

为了避免用户在 `std::shared_ptr` 指涉到该对象前就调用了引发 `shared_from_this` 的成员函数，继承自 `std::enable_shared_from_this` 的类通常会将其构造函数声明为 `private` 访问层级，并且只允许用户通过调用返回 `std::shared_ptr` 的工厂函数来创建对象。例如，`Widget` 看起来可能会长成这样：

```cpp
class Widget: public std::enable_shared_from_this<Widget> {
public:            // 将实参完美转发给private构造函数的工厂函数
  template<typename... Ts>
  static std::shared_ptr<Widget> create(Ts&&... params);

  …
  void process();  // 同前
  …

private:           // 构造函数
  …
};
```

绕了这么大一个圈子以后，你也许只能模糊地回想起，我们关于控制块的讨论是由理解与 `std::shared_ptr` 相关的成本所引发的。现在，既然我们已经了解如何避免创建过多的控制块，就让我们回归最初的话题吧。

一个控制块的尺寸通常只有几个字长，尽管自定义析构器和内存分配器可能会使其变得更大。通常的控制块的实现比你预期的要更加复杂。它使用了继承，甚至会用到虚函数（用以确保所指涉到的对象被适当地析构）。这就意味着，使用 `std::shared_ptr` 也会带来控制块用到的虚函数带来的成本。

读了这么多关于动态分配控制块、任意尺寸的析构器和内存分配器、虚函数功能以及原子引用计数操作的内容，你对于 `std::shared_ptr` 的热情也许在某种程度上会有所消减。这没关系。它们不一定对于所有的资源管理问题都是最好的解决方案。然而，对应于其提供的功能，`std::shared_ptr` 要求的成本非常合理。在典型情况下，在使用了默认析构器和默认内存分配器，并且 `std::shared_ptr` 是由 `std::make_shared` 创建的前提下，控制块的尺寸只有三个字长，并且分配操作实质上没有任何成本（这些成本被并入至所指涉到的对象的内存分配中去了。欲了解更多细节，参见[条款 21](./item-21.md)）。提领一个 `std::shared_ptr` 并不比提领一个裸指针花费更多。进行一项要求引用计数的操作（例如，复制构造函数或复制赋值，析构）需要一个或两个原子化操作，但这些操作通常会映射到单个机器指令。尽管与非原子化指令相比可能成本要高些，但仍是单指令。控制块中的虚函数机制通常只被每个托管给 `std::shared_ptr` 的对象使用一次：在该对象被析构的时刻。

付出了这样相当温和的成本以后，得到的却是动态分配资源的自动生存期管理。多数时候，使用 `std::shared_ptr` 来试图手动管理一个具有共享所有权的对象的生存期是十分可取的。如果你发现自己在怀疑是否承担得起使用 `std::shared_ptr` 的成本，那么请重新考虑一下你是否真的需要共享所有权。如果专属所有权能够胜任，或甚至只是可能能够胜任，`std::unique_ptr` 会是一个更好的选择。它的表现与裸指针的非常类似，并且从 `std::unique_ptr`“升级”到 `std::shared_ptr` 也很容易，因为 `std::shared_ptr` 可以由 `std::unique_ptr` 创建而来。

反之则并不成立。一旦你将资源的生存期托管给了 `std::shared_ptr`，就不能再更改主意了。即便引用计数为一，你也不能回收该资源的所有权，并让一个 `std::unique_ptr` 来管理它。资源和指涉到它的 `std::shared_ptr` 之间的规约是“至死方休”型的。不能离异，不能废止，不能免除。

另一些 `std::shared_ptr` 不能做的事情，就包括处理数组。和 `std::unique_ptr` 的另一个不同是，`std::shared_ptr` 的 API 仅被设计用来处理指涉到单个对象的指针。并没有所谓的 `std::shared_ptr`&lt;T&#91;&#93;&gt;。有时“聪明的” 程序员会误打误撞地发现可以使用 `std::shared_ptr`&lt;T&gt; 来指涉到一个数组，并通过指定一个自定义析构器来完成数组删除操作（即 `delete`&#91;&#93;）。这种做法能够通过编译，但却是个糟糕透顶的主意。一方面，`std::shared_ptr` 并未提供 `operator`&#91;&#93;，这么一来，要取得数组的下标，就要求基于指针算术的笨拙表达式。另一方面，`std::shared_ptr` 支持派生到基类的指针型别转换，这对单个对象而言是有意义的，但是当应用到数组时，它就会在型别系统上开天窗（也正因为如此，`std::unique_ptr`&lt;T&#91;&#93;&gt; 的 API 禁止此型别别转换）。更为重要的是，考虑到 C++11 提供了丰富多彩的内置数组选择（例如，`std::array`，`std::vector`,`std::string`），在这样的前提下还要声明一个智能指针指涉到一个非智能的数组，通常总是标志着设计的拙劣。

## 要点速记

- `std::shared_ptr` 提供方便的手段，实现了任意资源在共享所有权语义下进行生命周期管理的垃圾回收。

- ·与 `std::unique_ptr` 相比，`std::shared_ptr` 的尺寸通常是裸指针尺寸的两倍，它还会带来控制块的开销，并要求原子化的引用计数操作。

- 默认的资源析构通过 `delete` 运算符进行，但同时也支持定制删除器。删除器的型别对 `std::shared_ptr` 的型别没有影响。

- 避免使用裸指针型别的变量来创建 `std::shared_ptr` 指针。
