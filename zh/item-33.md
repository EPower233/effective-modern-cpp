# 条款 33　对 auto&& 型别的形参使用 decltype，以 std::forward 之

泛型 `lambda` 式（generic `lambda`）是 C++14 最振奋人心的特性之一-——-lambda 可以在形参规格中使用 `auto`。这个特性的实现十分直截了当：闭包类中的 `operator()`采用模板实现。例如，给定下述 `lambda` 式：

```cpp
auto f = [](auto x){ return func(normalize(x)); };
```

则闭包类的函数调用运算符如下所示：

```cpp
class SomeCompilerGeneratedClassName {
public:
  template<typename T>            // auto型别的返回值
  auto operator()(T x) const      // 参见条款3
  { return func(normalize(x)); }  // 闭包类的其他功能

  …
};
```

在本例中，`lambda` 式对 x 实施的唯一动作就是将其转发给 `normalize`。如果 `normalize` 区别对待左值和右值，则可说该 `lambda` 式撰写的是有问题的，因为，`lambda` 总会传递左值（形参 x）给 `normalize`，即使传递给 `lambda` 式的实参是个右值。

该 `lambda` 式的正确撰写方式是把 x 完美转发给 `normalize`，这就要求在代码中修改两处。首先， x 要改成万能引用（参见[条款 24](./item-24.md)）；其次，使用 `std::forward`（参见[条款 25](./item-25.md)）把 x 转发给 `normalize`。概念上不难理解，这两处的修改都是举手之劳：

```cpp
auto f = [](auto&& x)
         { return func(normalize(std::forward<???>(x))); };
```

遗憾的是，在概念和现实之间，横亘着一个问题，即，传递给 `std::forward` 的形参应该是何型别，也就是我在上面写着？？？的地方应该如何落实。

通常情况下，在使用完美转发时，你是在一个接受型别形参「的模板函数中，所以你写 `std::forward`&lt;T&gt; 就好。而在泛型 `lambda` 式中，却没有可用的型别形参 T。在 `lambda` 式生成的闭包内的模板化 `operator()`函数中的确有个 T，但是在 `lambda` 式中无法指涉之，所以有也没用。

[条款 28](./item-28.md) 解释过，如果把左值传递给万能引用的形参，则该形参的型别会成为左值引用；而如果把传递的是右值，则该形参会成为右值引用。那意味着在我们的 `lambda` 式中，我们可以通过探查 x 的型别，来判断传入的实参是左值还是右值。`decltype` 提供了实现这一点的一种途径（参见[条款 3](./item-03.md)）。如果传入的是个左值，`decltype`（x）将会产生左值引用型别；如果传入的是个右值，`decltype`(x)将会产生右值引用型别。

[条款 28](./item-28.md) 还解释了，使用 `std::forward` 时惯例是：用型别形参为左值引用表明想要返回左值，而用非引用型别时来表明想要返回的右值。再看我们的 `lambda` 式，如果 x 绑定了左值，`decltype`(x)将产生左值引用型别。这符合惯例。不过，如果 x 绑定的是个右值，`decltype`(x）将会产生右值引用惯例，而非符合惯例的非引用。

但是，再看下[条款 28](./item-28.md) 中 `std::forward` 的 C++14 实现：

```cpp
template<typename T>  // 在名字空间std中
T&& forward(remove_reference_t<T>& param)
{
  return static_cast<T&&>(param);
}
```

如果客户代码欲完美转发 `Widget` 型别的右值，按惯例它应该采用 `Widget` 型别（即非引用型别）来实例化 `std::forward`，然后 `std::forward` 模板会产生如下函数：

```cpp
Widget&& forward(Widget& param)  // T取值Widget时
                                 // std：:forward的实例化结果
{
  return static_cast<Widget&&>(param);
}
```

但是，如果用户代码想要完美转发 `Widget` 的同一右值，但是这次没有遵从惯例将 T 指定为非引用型别，而是将 T 指定为右值引用，这会导致什么结果？这就是需要思考的问题，T 指定为 widget&&将会发生什么事情。在 `std::forward` 完成初步的实例化并实施了 `std::remove_reference_t` 之后，但在引用折叠（再参见[条款 28](./item-28.md)）发生之前，`std::forward` 如下所示：

```cpp
Widget&& && forward(Widget& param)  // T取值Widget&&时
{
// std::forward的实例化结果
  return static_cast<Widget&& &&>(param);  // （在引用折叠发生之前）
}
```

然后，应用引用折叠规则，右值引用的右值引用结果是单个右值引用，实例化结果为：

```cpp
Widget&& forward(Widget& param)  // T取值Widget&&时
{
// std::forward的实例化结果
  return static_cast<Widget&&>(param);  // （在引用折叠发生之后）
}
```

如果你把这个实例化和在 T 为 widget 时调用的 `std::forward` 那个实例化两相比较，你会发现它们别无二致。那就意味着，实例化 `std::forward` 时，使用一个右值引用型别和使用一个非引用型别，会产生相同结果。

这个结果非常不错，因为如果传递给我们的 `lambda` 式的形参 x 是个右值，`decltype`（x）产生的是右值引用型别。我们之前已经知道了，传递左值给我们的 `lambda` 式时，`decltype`（x）会产生传递给 `std::forward` 的符合惯例的型别，而现在我们又知道对于右值而言，虽然说 `decltype`（x）产生的型别并不符合传递给 `std::forward` 的型别形参的惯例，但是产生的结果与符合惯例的型别殊途同归。所以，无论左值还是右值，把 `decltype`(x）传递给 `std::forward` 都能给出想要的结果。是故，我们的完美转发 `lambda` 式可以编写如下：

```cpp
auto f =
  [](auto&& param)
  {
    return
      func(normalize(std::forward<decltype(param)>(param)));
  };
```

在此基础上稍加改动，就可以得到可以接受多个形参的完美转发 `lambda` 式版本，因为 C++14 中的 `lambda` 能够接受可变长形参：

```cpp
auto f =
  [](auto&&... params)
  {
    return
    func(normalize(std::forward<decltype(params)>(params)...));
  };
```

## 要点速记

- 对 `auto`&& 型别的形参使用 `decltype`，以 `std::forward` 之。
