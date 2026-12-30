# 条款 11　优先选用删除函数，而非 private 未定义函数

如果你写了代码给其他程序员用，并且你想阻止他们调用某个特定函数的话，那你只需不要声明该函数即可。函数未经声明，不可调用。易如反掌。但是有时 C++ 会替你声明函数，而如果你要阻止客户调用这些函数，可就没有那么易如反掌了。

这种情况仅发生在“特种成员函数”身上，即 C++ 会在需要时自动生成的成员函数。[条款 17](./item-17.md) 会讨论这些函数的细节，但是目前，我们只需考虑复制构造函数和复制赋值运算符。本章的主要篇幅都在讨论 C++98 中一些常用实践，但是它们已经被 C++11 中的更佳实践所取代。而在 C++98 中，如果你想要压制一个成员函数的使用，那多半会是复制构造函数、复制赋值运算符或它们两者。

C++98 中为了阻止这些函数被使用，采取的做法是声明其为 `private`，并且不去定义它们。举例来说，在接近 C++ 标准库中输入输出流库继承谱系基类部位的，是类模板 `basic_ios`，所有的输入流和输出流都继承自该类（可能是间接继承）。对输入流和输出流进行复制是不可取的。因为这种操作究竟要落实成什么样的行为，是不清楚的。例如，一个 `istream` 对象表示的是一个输入值流，其中可能有一部分已被读取，而有一部分未来有要读取的可能。如果要对 `istream` 对象进行复制，那是不是需要复制所有已经读取过的值以及所有未来要读的值呢？对于这一类问题，最好的处理方式就是定义它们不存在。而这正是禁止复制流这件事要做的。

为了让输入流和输出流类成为不可复制的，在 C++98 中的 `basic_ios` 是像下面这样规定的（连注释也是标准的一部分）：

```cpp
template <class charT, class traits = char_traits<charT> >
class basic_ios : public ios_base {
public:
  …

private:
  basic_ios(const basic_ios&);             // not defined
  basic_ios& operator=(const basic_ios&);  // not defined
};  // ；译注1
```

通过将这些函数声明为 `private`，就阻止了客户去调用它们。而故意不去定义它们，就意味着如果一段代码仍然可以访问它们（如成员函数，或类的友元）并使用了它们，链接阶段就会由于缺少函数定义而告失败。

在 C++11 中，有更好的途径来达成效果上相同的结果：使用“=`delete`”将复制构造函数和复制赋值运算符标识为删除函数（deleted `function`）。以下是 C++11 中关于 `basic_ios` 规定的同一片段：

```cpp
template <class charT, class traits = char_traits<charT> >
class basic_ios : public ios_base {
public:
  basic_ios(const basic_ios&)            = delete;
  basic_ios& operator=(const basic_ios&) = delete;
  …
};
```

译注 1：标准文本，注释不在正文译出。“not defined”意为“未定义”。

删除函数和将函数声明为 `private` 看起来只是风格不同的选择，可是还有更多值得思考的微妙之处。删除函数无法通过任何方法使用，所以即使成员和友元函数中的代码也会因试图复制 `basic_ios` 型别对象而无法工作。这对于 C++98 的行为是一种改进，因为在 C++98 中，后面这种不当使用直到链接阶段才能诊断出来。

习惯上，删除函数会被声明为 `public`，而非 `private`。这样做是有理由的。当客户代码尝试使用某个成员函数时，C++ 会先校验可访问性，后校验删除状态。这么一来，当客户代码试图调用某个 `private` 删除函数时，有些编译器只会抱怨该函数为 `private`，尽管函数的可访问性并不影响其是否可用。在修订遗留代码，把 `private` 未定义函数替换成删除函数时，尤其应该把这一点记牢，因为把新函数声明成 `public`,会得到较好的错误信息。

删除函数的一个重要优点在于，任何函数都能成为删除函数，但只有成员函数能声明成 `private`。举例来说，假定我们有一个非成员函数，取用一个整数，并返回其是否是个幸运数：

```cpp
bool isLucky(int number);
```

C++ 的 C 渊源决定了把可以凑合看作是数值的型别，都可以隐式转型到 `int`，但有些调用尽管可以编译，但语义上却了无意义：

```cpp
if (isLucky('a'))
…  // ‘a’是个幸运数吗？

    if (isLucky(true)) …  // “true”又如何？

    if (isLucky(3.5)) …  // 是不是应该先截断为3再检查是否为幸运数？
```

如果幸运数真的必须是整数，我们会想要阻止上面这样的调用通过编译。

而有一个办法就是为我们想要滤掉的型别创建删除重载版本：

```cpp
bool isLucky(int number);  // 原始版本

bool isLucky(char) = delete;  // 拒绝char型别

bool isLucky(bool) = delete;  // 拒绝bool型别

bool isLucky(double) = delete;  // 拒绝double和float型别
```

在形参为 `double` 的重载版本后面的注释说，这个声明会同时拒绝 `double` 和 float 型别，这可能会让你感觉意外。但这样说的话你就不会意外：如果你能想起，当 `float` 型别面临转型到 `int` 还是 `double` 型别的选择时，C++ 会优先转型到 `double` 型别。这么一来，对于 `isLucky` 的调用如果传入一个 `float`，则会调用 `double` 型别形参的重载版本，而不是 `int` 的那个。好吧，只能说它会尝试调用 `double` 型别形参的重载版本。但由于这个重载版本已经是个删除版本，所以编译就被阻止了。

尽管删除函数不可被使用，但它们还是程序的一部分。因此，它们在重载决议时还是会纳入考量。也正因此，如果删除函数按如上定义，对 `isLucky` 不可取的调用都会被拒绝编译：

```cpp
if (isLucky('a'))
…                         // 错误！调用了删除函数
    if (isLucky(true)) …  // 错误！

    if (isLucky(3.5f)) …  // 错误！
```

还有个妙处是删除函数能做到而 `private` 成员函数做不到的，那就是阻止那些不应该进行的模板具现。举例来说，假设你需要一个和内建指针协作的模板（这里暂时不去理会第 4 章中有关优先选用智能指针，而非裸指针的建议）：

```cpp
template <typename T>
void processPointer(T* ptr);
```

而指针世界中有两个异类。一个是 `void`&#42;指针，因为无法对其执行提领、自增、自减等操作。还有一个是 `char`&#42;指针，因为它们基本上表示的是 C 风格的字符串，而不是指涉到单个字符的指针。而特殊情况往往需要特殊处理，在 `processPointer` 模板中，我们假定这样的特殊处理手法就是在采用这两个型别时拒绝调用。即，不可以使用 `void`&#42;和 `char`&#42;来调用 `processPointer`。

这个原则很好贯彻，只需删除这些具现：

```cpp
template <>
void processPointer<void>(void*) = delete;

template <>
void processPointer<char>(char*) = delete;
```

那么，如果使用 `void`&#42;和 `char`&#42;来调用 `processPointer` 是非法的，那么很可能使用 `const` `void`&#42;和 `const` `char`&#42;来调用 `processPointer` 也是非法的，所以基本上这些具现也该删除：

```cpp
template <>
void processPointer<const void>(const void*) = delete;
template <>
void processPointer<const char>(const char*) = delete;
```

如果你想来个斩草除根，那你还要删除 `const` `volatile` `void`&#42;和 `const` `volatile` `char`&#42;这些重载版本，还有那些指涉到其他标准字符型别的指针的重载版本，这些标准字符型别包括：`std::wchar_t`、`std::char16_t` 和 `std::char32_t`。

很有意思的是，如果是类内部的函数模板，并且你想通过 `private` 声明来禁用某些具现（C++98 中的老生常谈），这是做不到的，因为你不可能给予成员函数模板的某个特化以不同于主模板的访问层级。如果 `processPointer` 是在 `Widget` 内部的一个成员函数模板，而你想禁止使用 `void`&#42;指针来调用之，下面就是 C++98 的做法，尽管这是通不过编译的：

```cpp
class Widget {
public:
  …
  template <typename T>
  void processPointer(T* ptr) {
    …
  }

private:
  template <>  // 错误！
  void processPointer<void>(void*);
};
```

问题在于，模板特化是必须在名字空间作用域而非类作用域内撰写的。这个毛病在删除函数身上压根就不会表现出来，因为一来它们根本不需要不同的访问层级，二来也因为成员函数模板可以在类外（即名字空间作用域）被删除：

```cpp
class Widget {
public:
  …
  template<typename T>
  void processPointer(T* ptr)
  { … }
  …

};

template<>                                          // 仍然具备public访问层级
void Widget::processPointer<void>(void*) = delete;  // 但被删除了
```

事实上，C++98 中把函数声明为 `private` 并且不去定义，这样的实践想要的就是 C++11 中的删除函数实际达成的效果。前者作为后者的一种模拟动作，当然不如本尊来得好用。比如，前者无法应用于类外部的函数，也不总是能够应用于类内部的函数。就算它能用，也可能直到链接阶段才发挥作用。所以，请始终使用删除函数。

## 要点速记

- 优先选用删除函数，而非 `private` 未定义函数。

- 任何函数都可以删除，包括非成员函数和模板具现。
