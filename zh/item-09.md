# 条款 9　优先选用别名声明，而非 typedef

我可以肯定你会觉得 STL 容器好用，而我也希望[条款 18](./item-18.md) 能让你觉得 `std::unique_ptr` 好用，但我猜想不会有人觉得一遍遍地写“`std::unique_ptr`&lt;`std::unordered_map`&lt;`std::string`,`std::string`&gt;&gt;”这样的型别是有意思的事情。想想这么做会增加腕管综合症的风险就够要命了。

避免此类医学灾难倒也不难。用个 `typedef` 就行：

```cpp
typedef std::unique_ptr<std::unordered_map<std::string, std::string>> UPtrMapSS;
```

但 `typedef` 的 C++98 特征也太浓了。它在 C++11 中可以运作，这没问题，但 C++11 中还提供了别名声明（alias declaration）：

```cpp
using UPtrMapSS = std::unique_ptr<std::unordered_map<std::string, std::string>>;
```

既然 `typedef` 和别名声明完成的是一模一样的工作，那就有理由考虑是否有坚实的技术理由来说明应该优先选用其中一个，而非另一个。

技术理由是有的，但在说明这个理由之前，我想先指出一点：很多人发现别名声明在处理涉及函数指针的型别时，比较容易理解：

```cpp
// FP的型别是一个指涉到函数的指针，该函数形参包括
// 一个int和一个conststd::string&，没有返回值
typedef void (*FP)(int, const std::string&);  // 使用typedef
                                              // 和以上这句意义相同

using FP = void (*)(int, const std::string&);  // 使用别名声明
```

当然，这两种形式都不那么好理解，而且花大把时间和函数指针定义同义词的人毕竟有限。所以，以上情况很难构成要别名声明而不要 `typedef` 的压倒性理由。

但压倒性理由还是存在的，这就是模板。再说详细点，就是别名声明可以模板化（这种情况下它们被称为别名模板，alias `template`），`typedef` 就不行。它给予了 C++11 程序员一种直截了当的表达机制，用以表达 C++98 程序员不得不用嵌套在模板化的 `struct` 里的 `typedef` 才能硬搞出来的东西。比如，想要定义一个同义词，表达一个链表，它使用了一个自定义分配器 `MyAlloc`。在使用别名声明的前提下，这是小菜一碟：

```cpp
template <typename T>                          // MyAllocList<T>
using MyAllocList = std::list<T, MyAlloc<T>>;  // 是 std::list<T，MyAlloc<T>>
                                               // 的同义词
MyAllocList<Widget> lw;                        // 客户代码
```

如果使用 `typedef` 的话，你几乎肯定要从头自己动手了：

```cpp
template <typename T>  // MyAllocList<T>::type 是
struct MyAllocList {   // std::list<T，MyAlloc<T>>的同义词
  typedef std::list<T, MyAlloc<T>> type;
};

MyAllocList<Widget>::type lw;  // 客户代码
```

但还有更坏情况。如果你想在模板内使用 `typedef` 来创建一个链表，它容纳的对象型别由模板形参指定的话，那你就要给 `typedef` 的名字加一个 `typename` 前缀：

```cpp
template <typename T>
class Widget {  // Widget<T> 含一个
private:        // MyAllocList<T> 型别的数据成员
  typename MyAllocList<T>::type list;
  ...
};
```

这里，`MyAllocList<T>::type` 代表一个依赖于模板型别形参（T）的型别，所以 `MyAllocList`&lt;T&gt;::type 称为带依赖型别，而 C++ 中众多讨喜的规则之一就是带依赖型别必须前面加个 `typename`。

如果 `MyAllocList` 是使用别名模板来定义的，那么要写 `typename` 的要求就消失了（一起消失的还有那个`::type`后缀）。

```cpp
template <typename T>
using MyAllocList = std::list<T, MyAlloc<T>>;  // 同前

template <typename T>
class Widget {
private:
  MyAllocList<T> list;  // 不再有“typename”和“::type”
  ...
};
```

对你来说，`MyAllocList`&lt;T&gt;（即别名模板的运用）可能和 `MyAllocList`&lt;T&gt;::type（即嵌套 `typedef` 的运用）看上去同样程度地依赖模板形参 T，但你不是编译器。当编译器处理到 `Widget` 模板并遇见了 `MyAllocList`&lt;T&gt;（即别名模板的运用）时，它们知道 `MyAllocList`&lt;T&gt; 是一个型别的名字，因为 `MyAllocList` 是个别名模板：它必然命名了一个型别。综上，`MyAllocList`&lt;T&gt; 是个非依赖性型别，所以 `typename` 饰词既不要求也不允许。

但当编译器遇见 `Widget` 模板中的 `MyAllocList`&lt;T&gt;::type（即嵌套 `typedef` 的运用）时，就是另一回事。它们不可能确定 `MyAllocList`&lt;T&gt;::type 命名了一个型别，因为可能在 `MyAllocList` 的某个特化中，`MyAllocList`&lt;T&gt;::type 表示并非型别而是其他的什么东西。这听起来有点儿不可思议，但是不能怪编译器想得太多。人们真的可能写出这样的代码：

例如，有些神经不太正常的人可能会写出这样的代码：

```cpp
class Wine {
  …
};

template <>                // 在T取值为wine型别时
class MyAllocList<Wine> {  // MyAllocList 的特化
private:
  enum class WineType  // “enumclass”的相关信息参见条款10
  {
    White,
    Red,
    Rose
  };

  WineType type;  // 在这个类中，type是个数据成员
  …
};
```

如你所见，`MyAllocList<Wine>::type` 表示的并不是一个型别。如果 `Widget` 模板采用 `Wine` 型别进行具现，则其中的 `MyAllocList`&lt;T&gt;::type 就表示一个数据成员而非型别。这就是说，`Widget` 模板中的 `MyAllocList`&lt;T&gt;::type 究竟是否表示一个型别的的确确依赖于 T 是什么，这也正是为何编译器坚持让你通过在前面加一个 `typename` 来断定这个意思。

如果你做过哪怕一点点模板元编程（`template` metaprogramming，TMP），那么你肯定有过从模板型别形参出发来创建其修正型别的需要。举例来说，给定某型别 T，你可能会需要去除 T 的所有 `const` 和引用饰词。例如，你可能需要将 `const` `std::string`&变换成 `std::string`。又或者你可能想给一个型别加上 `const` 或将其变换成左值引用形式。例如，将 `Widget` 变换成 `const` `Widget` 或 `Widget`&（如果你从来没有做过 TMP,那可不太妙，因为如果你真的想成为一名高效的 C++ 程序员，你至少需要熟悉一下 C++ 这个方面的基础知识。你可以在[条款 23](./item-23.md) 和[条款 27](./item-27.md) 中看到 TMP 实战案例，包括刚才说的这几种型别变换）。

C++11 以型别特征（type trait）的形式给了程序员以执行此类变换的工具。型别特征是在头文件&lt;type&#95;traits&gt; 给出的一整套模板。该头文件中有几十个型别特征，它们并非都是执行型别变换功能的用途，但其中派此用途的部分则提供了可预测的接口。对给定待变换型别 T，其结果型别为 `std::transformation`&lt;T&gt;::type，例如：

```cpp
std::remove_const<T>::type  // 由constT生成T

    std::remove_reference<T>::type  // 由T&或T&&生成T

        std::add_lvalue_reference<T>::type  // 由T生成T&
```

以上注释只是给出这些变换的结论，所以不要太抠字眼。当你真的要把它们用于实际项目代码中时，肯定会查阅准确规格说明。

我的本意不是想要做一篇型别特征的概览介绍，而是想请你注意，这些变换的应用都以`::type`结尾。如果你想将它们应用于模板内的型别形参（在实际代码中你几乎总要这样来运用），那就还是要每次都在前面加上 `typename`。这两个词法减速带存在的原因是，C++11 中的型别特征是用嵌套在模板化的 `struct` 里的 `typedef` 实现的。你没有看错，它们的对于型别同义词的实现手法是我前面劝你说不要用的，因为它不如别名模板。

C++11 之所以要这么做，有其历史原因，不过我这里不打算展开（那是一篇枯燥的长篇大论），反正由于标准委员会对于别名模板的好处后知后觉，所以他们到了 C++14 中才为 C++11 中的所有型别变换都加上了对应的别名模板。这些别名有一个公共形式：每个 C++11 中的变换 `std::transformation`&lt;T&gt;::type，都有一个 C++14 中名为 `std::transformation_t` 的对应别名模板。下面的例子能够清楚说明我想表达的意思：

```cpp
std::remove_const<T>::type  // C++11 中将 const T 变为 T
    std::remove_const_t<T>  // C++14中的等价物

            std::remove_reference<T>::type  // C++11 中将 T& 或 T&& 变为 T
            std::remove_reference_t<T>      // C++14中的等价物

                    std::add_lvalue_reference<T>::type  // C++11 中将 T 变为 T&
                    std::add_lvalue_reference_t<T>      // C++14中的等价物
```

C++11 的基础设施在 C++14 中仍然可用，但我不知道为什么你还会用它们。即使你还没用上 C++14，自行写出这些别名声明也是连小孩子都会的功夫。要用的只涉及 C++11 的语言特性，而且连小孩子也会照葫芦画瓢对吧？如果你有 C++14 标准的电子版，那就更简单，只需要复制粘贴就可以了。我在这里把你扶上马送一程吧：

```cpp
template <class T>
using remove_const_t = typename remove_const<T>::type;

template <class T>
using remove_reference_t = typename remove_reference<T>::type;
template <class T>
using add_lvalue_reference_t = typename add_lvalue_reference<T>::type;
```

看到了吧？没法更简单了。

## 要点速记

- `typedef` 不支持模板化，但别名声明支持。

- 别名模板可以让人免写`::type`后缀，并且在模板内，对于内嵌 `typedef` 的引用经常要求加上 `typename` 前缀。
