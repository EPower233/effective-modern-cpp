# 条款 13　优先选用 const_iterator，而非 iterator

`const_iterator` 是 STL 中相当于指涉到 `const` 的指针的等价物。它们指涉到不可被修改的值。只要有可能就应该使用 `const` 的标准实践表明，任何时候只要你需要一个迭代器而其指涉到的内容没有修改必要，你就应该使用 `const_iterator`。

这一点对于 C++98 和 C++11 都成立，但在 C++98 中，`const_iterator` 得到的支持不够全面。建立它们不容易，而建立好了以后使用它们的方式也受限。比如，假设你想在 `std::vector`&lt;`int`&gt; 中搜索第一次出现的 1983（这一年，“C++”取代了“带类的 C”成为了该种程序设计语言的名字），然后在此位置插入值 1998（这一年，首个 ISO C++ 标准被接受）。如果 `vector` 中并无 1983，那么插入位置将是其末尾处。在 C++98 中使用 `iterator` 来实现，很容易：

```cpp
std::vector<int> values;

…

std::vector<int>::iterator it =
  std::find(values.begin(),values.end(), 1983);
values.insert(it, 1998);
```

但在这里使用 `iterator` 并非正确选择，因为代码中并无任何地方修改了 `iterator` 指涉到的内容。修订这段代码以使用 `const_iterator` 本应是举手之劳，可是在 C++98 中，要费很大工夫。下面是一种在概念上貌似站得住脚的途径，但其实并不正确：

```cpp
typedef std::vector<int>::iterator IterT;             // ...-些typedef
typedef std::vector<int>::const_iterator ConstIterT;

std::vector<int> values;

…

ConstIterT ci =
  std::find(static_cast<ConstIterT>(values.begin()),  // 强制型别转换
            static_cast<ConstIterT>(values.end()),    // 强制型别转换
            1983);

values.insert(static_cast<IterT>(ci), 1998);          // 可能无法通过编译，理由见下
```

这些 `typedef` 语句当然并非必要，但是它们使得代码中的强制型别转换更加容易书写（如果你奇怪我为什么会用 `typedef` 语句来做展示，而不采纳[条款 9](./item-09.md) 中使用别名声明的建议，那是因为这段示例是 C++98 代码，而别名声明是 C++11 中的新特性）。

在 `std::find` 的调用语句中之所以要加强制型别转换，是因为 `values` 是 C++98 中的非 `const` 容器，而并没有什么简单的办法能从一个非 `const` 容器得到其对应的 `const` 容器。这些强制型别转换严格来说并非必须，因为还有一些别的办法能取得对应的 `const` 容器（例如，你可以将 `values` 绑定到一个引用到 `const` 的变量，再在代码中 `values` 的位置使用该变量），但是无论是采用这种办法还是那种办法，从一个非 `const` 容器得到其对应的 `const` 容器总是要费些周章才能办到。

而一旦得到了 `const_iterator`，往往事态会变得更糟。因为在 C++98 中，插入（或删除）的位置只能以 `iterator` 指定，而不接受 `const_iterator`。这就是为什么在上面的代码中，我对（那个我费了九牛二虎之力从 `std::find` 中取得的）`const_iterator` 实施了强制转型，让它变回一个 `iterator`，就是因为如果向 `insert` 传入一个 `const_iterator`，编译无法通过。

实话实说，这段演示代码还真可能使编译无法通过，因为从 `const_iterator` 到 `iterator` 并不存在可移植的型别转换，连 `static_cast` 也不行。即使用大招 `reinterpret_cast` 也无法完成任务（这并不是一个 C++98 的限制，在 C++11 中也一样。`const_iterator` 就是没法完成到 `iterator` 的型别转换，不管这种型别转换看起来是多么理所当然）。要生成 `const_iterator` 同样内容的 `iterator`，是存在一些可移植的方法的，但是这些方法并不显明，也不总是可用，在本书中不值得加以讨论。总之，希望现在我已经把观点表达清楚了：`const_iterator` 在 C++98 中是如此不好用，所以也很少有人愿意招惹这个麻烦。所以到头来，程序员遵循的原则不是只要有可能就使用 `const`，而是只在好用时才使用。而在 C++98 中，`const_iterator` 恰恰不好用。

C++11 中，这些现象彻底改观了。获取和使用 `const_iterator` 都变得容易了。容器的成员函数 `cbegin` 和 `cend` 都返回 `const_iterator` 型别，甚至对于非 `const` 容器也是如此，并且 STL 成员函数若要取用指示位置的迭代器（例如，作插入或删除之用），它们也要求使用 `const_iterator` 型别。要把原始的、使用 `iterator` 型别的 C++98 代码修订成使用 `const_iterator` 型别的 C++11 版本真是太简单了：

```cpp
std::vector<int> values;                           // 同前

…

auto it =                                          // 使用cbegin
  std::find(values.cbegin(),values.cend(), 1983);  // 以及cend

values.insert(it, 1998);
```

这就是使用 `const_iterator` 的代码版本，非常方便好用！

只有一种情景下，C++11 对于 `const_iterator` 的支持显得不够充分，那就是你想撰写最通用化的库代码的时候。这些代码会考虑到，某些容器，或类似容器的数据结构会以非成员函数的方式提供 `begin` 和 `end`（还有 `cbegin`、`cend` 和 `rbegin` 等），而不是以成员函数方式。这就是内建数组的情况，也是某些仅以自由函数形式提供接口的第三方库的情况。所以，最通用化的代码会使用非成员函数，而不会假定其成员函数版本的存在性。

举例来说，刚才我们写的这段代码可以写成下面 `findAndInsert` 模板的通用形式：

```cpp
template<typename C, typename V>
void findAndInsert(C& container,          // 在容器中查找targetVal
                   const V& targetVal,    // 第--次出现的位置，
                   const V& insertVal)    // 然后在彼处插人insertVal
{
  using std::cbegin;
  using std::cend;

  auto it = std::find(cbegin(container),  // 非成员函数版本的cbegin
                      cend(container),    // 非成员函数版本的cend
                      targetVal);

  container.insert(it, insertVal);
}
```

以上代码在 C++14 中可以完全正常运行，但可惜的是，在 C++11 中却不行。由于在标准化过程中的短视，C++11 仅添加了非成员函数版本的 `begin` 和 `end`，而没有添加 `cbegin`、`cend`、`rbegin`、`rend`、`crbegin` 和 `crend`。C++14 纠正了这种短视。

如果你使用的是 C++11，而且你想撰写最通用化的代码，但你使用的库中却都没有提供非成员函数版本的 `cbegin` 系列这些缺失的模板，则你可以很容易地写出你自己的实现。举例来说，下面就是非成员函数版本的 `cbegin` 的一个实现：

```cpp
template <class C>
auto cbegin(const C& container)->decltype(std::begin(container))
{
  return std::begin(container);  // 请仔细看下文的解释
}
```

当你看到非成员函数版本的 `cbegin` 并没有调用成员函数版本的 `cbegin` 时，是不是吃了一惊？我其实刚看到时也吓一跳。但顺着逻辑推导一下。这个 `cbegin` 模板接受一个形参 C，实参型别可以是任何表示类似容器的数据结构，并通过其引用到 `const` 型别的形参 container 来访问该实参。如果 C 对应一个传统容器型别（例如，`std::vector`&lt;`int`&gt;），则 container 就是该容器型别的引用到 `const` 的版本（例如，`const` `std::vector`&lt;`int`&gt;&）。调用（C++11 提供的）非成员函数版本的 `begin` 函数并传入一个 `const` 容器会产生一个 `const_iterator`，而模板返回的正是这个迭代器。这样实现的好处是它对于那些只提供了 `begin` 成员函数（C++11 的非成员函数版本的 `begin` 调用的就是它）而未提供 `cbegin` 成员函数的容器也适用。这么一来，你就可以把这个非成员函数版本的 `cbegin` 用在那些仅直接支持 `begin` 的容器上了。

该模板在 C 是一个内建数组时也适用。在这种情况下，container 成为了一个 `const` 数组的引用。C++11 的非成员函数版本的 `begin` 为数组提供了一个特化版本，它返回一个指涉到数组首元素的指针。由于 `const` 数组的元素都是 `const` 的，所以若给非成员函数版本的 `begin` 传入一个 `const` 数组，则其返回的指针是个指涉到 `const` 的指针。而指涉到 `const` 的指针，实际上，就是数组意义下的 `const_iterator`（欲知模板如何为内建数组做特化，可以查阅[条款 1](./item-01.md) 中有关模板型别推导中有关形参型别是数组引用的情况讨论部分）。

让我们回归初心。本章的要点是鼓励你只要在能使用 `const_iterator` 的场合下就去使用它。而它的源动力（只要有可能，就应该使用 `const`）是在 C++11 前就有的。但是在 C++98 中，迭代器实在不好用。在 C++11 中，它变得好用起来，而 C++14 则是把 C++11 中残留的一些任务死角清理并完成了。

## 要点速记

- ·优先选用 `const_iterator`，而非 `iterator`。

- 在最通用的代码中，优先选用非成员函数版本的 `begin`、`end` 和 `rbegin` 等，而非其成员函数版本。
