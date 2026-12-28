# 条款 26　避免依万能引用型别进行重载

假定你需要撰写一个函数，取用一个名字作为形参，然后记录下当前日期和时间，再把该名字添加到一个全局数据结构中。可能你一开始拿出来的函数长得有点像下面这样：

```cpp
std::multiset<std::string> names;  // 全局数据结构

void logAndAdd(const std::string& name)
{
  auto now =                       // 取得当前时间
    std::chrono::system_clock::now();

  log(now, "logAndAdd");           // 制备日志条目

  names.emplace(name);             // 将名字添加到全局数据结构中，
                                   // 关于emplace的更多信息参见条款42
}
```

这段代码无可厚非，只是效率方面未能尽如人意。考虑以下三种可能的调用语句：

```cpp
std::string petName("Darla");

logAndAdd(petName);                    // 传递左值std：:string

logAndAdd(std::string("Persephone"));  // 传递右值std：:string

logAndAdd("Patty Dog");                // 传递字符串字面量
```

在第一个调用语句中，logAndAdd 的形参 `name` 绑定到了变量 `petName`。在 `logAndAdd` 内部，`name` 最终被传递给了 `names`.`emplace`。由于 `name` 是个左值，它是被复制人 `names` 的。没有任何办法避免这个复制操作，因为传递给 `logAndAdd` 的是个左值（`petName`).

在第二个调用语句中，形参 `name` 绑定到了一个右值（从“Persephone”显式构造的 `std::string` 型别的临时对象）。`name` 自身是个左值，所以它是被复制入 `names` 的。但我们能够认识到，原则上该值是可以被移动入 `names` 的。所以在这个调用中，我们付出了一次复制的成本，但我们可以用一次移动来达成同样的目标。

在第三个调用语句中，形参 `name` 还是绑定到了一个右值，但这次这个 `std::string` 型别的临时对象是从“Patty Dog”隐式构造的。和第二个调用语句的情况一样，`name` 是被复制入 `names` 的，但在本语句中，传递给 `logAndAdd` 的实参是个字符串字面量。如果该字符串字面量被直接传递给 `emplace`，那就完全没有必要构造一个 `std::string` 型别的临时对象。`emplace` 完全可以利用这个字符串字面量在 `std::multiset` 内部直接构造出一个 `std::string` 对象。在这第三个调用中，我们付出了复制一个 `std::string` 对象的成本，但实际上我们连一次移动的成本都没有必要付出，更别说复制了。

我们可以解决第二个和第三个调用语句的效率低下问题，只需重写 `logAndAdd`，让它接受一个万能引用（参见[条款 24](./item-24.md)），并且根据[条款 25](./item-25.md)，对该引用实施 `std::forward` 给到 `emplace`。重写结果不言自明：

```cpp
template<typename T>
void logAndAdd(T&& name)
{
  auto now = std::chrono::system_clock::now();
  log(now, "logAndAdd");
  names.emplace(std::forward<T>(name));
}

std::string petName("Darla");  // -一如此前

logAndAdd(petName);            // 一如此前，将左值复制人multiset
logAndAdd(std::string("Persephone")); // 对右值实施移动而非复制
logAndAdd("Patty Dog");  // 在multiset中直接构造-个
                         // std::string对象，而非复制--个
                         // std::string型别的临时对象
```

非常完美，效率达到极致了！

如果故事讲到这里就结束了，那我们就可以就此罢手荣誉收工了。但我并没有告诉过你，该函数的客户并不总能直接访问到 `logAndAdd` 所要求的名字。有些客户只能访问到一个索引，`logAndAdd` 需要根据该索引来查询一张表才能找到对应的名字。为了支持这样的客户，logAndAdd 提供了重载版本：

```cpp
std::string nameFromIdx(int idx);  // 返回索引对应的名字

void logAndAdd(int idx)            // 新的重载的数
{
  auto now = std::chrono::system_clock::now();
  log(now, "logAndAdd");
  names.emplace(nameFromIdx(idx));
}
```

调用时的重载决议符合期望：

```cpp
std::string petName("Darla");          // 一如此前

logAndAdd(petName);                    // --如此前，这三个调用语句
logAndAdd(std::string("Persephone"));  // 都调用了形参型别
logAndAdd("Patty Dog");                // 为T&&的重载版本

logAndAdd(22);                         // 本句调用了形参型别为int的重载版本
```

实际上，说重载决议符合期望，只是在期望不能过高的前提之下。假设某个客户使用了 `short` 型别的变量来持有这个索引值，并将该变量传递给了 `logAndAdd`:

```cpp
short nameIdx;       // 赋值给nameIdx
…

logAndAdd(nameIdx);  // 错误！
```

上述代码最后一行的注释并不能很好地说明问题，所以请容我解释这里到底发生了什么情况。

`logAndAdd` 有两个重载版本。形参型别为 T&& 的版本可以将 T 推导为 `short`，从而产生一个精确匹配。而形参型别为 `int` 的版本却只能在型别提升以后才能匹配到 `short` 型别的实参。按照普适的重载决议规则，精确匹配优先于提升后才能匹配。所以，形参型别为万能引用的版本才是被调用到的版本。

调用执行后，形参 `name` 被绑定到传入的 `short` 型别的变量上。然后，`name` 被 `std::forward` 传递给 `names`（一个 `std::multiset`&lt;`std::string`&gt; 型别的对象）的 `emplace` 成员函数，再然后，又被例行公事地被转发给 `std::string` 的构造函数。而 `std::string` 的构造函数中并没有形参为 `short` 的版本，所以，由 `logAndAdd` 的调用触发了 multiset::`emplace` 的调用，后者又触发了 `std::string` 的构造函数的调用，到了这一步失败了。这一切的原因归根结底在于，对于 `short` 型别的实参来说，万能引用产生了比 `int` 更好的匹配。

形参为万能引用的函数，是 C++ 中最贪婪的。它们会在具现过程中，和几乎任何实参型别都会产生精确匹配（[条款 30](./item-30.md) 描述了几种不属于该情况的实参）。这就是为何把重载和万能引用这两者结合起来几乎总是主意：一旦万能引用成为重载候选，它就会吸引走大批的实参型别，远比撰写重载代码的程序员期望的要多。

填上这个坑的一个简单办法，是撰写一个带完美转发的构造函数。对 `logAndAdd` 这个示例作了一点点修改，就暴露了问题。我们先不去撰写一个自由函数来同时取用 `std::string` 或一个用以查表返回 `std::string` 的索引 l，而是先考虑一个 `Person` 类，它的构造函数有相同的功能：

```cpp
class Person {
public:
  template<typename T>
  explicit Person(T&& n)         // 完美转发构造函数；
  : name(std::forward<T>(n)) {}  // 初始化了数据成员

  explicit Person(int idx)       // 形参为int的构造函数
  : name(nameFromIdx(idx)) {}

private:
  std::string name;
};
```

在 `logAndAdd` 的情景中，传入一个非 `int` 型别的整型（例如 `std::size_t`、`short`、`long` 等)都会导致调用形参为万能引用的构造函数重载版本，从而引发编译失败。但是上例中的情景则要糟糕得多，因为在 `Person` 中还有比我们肉眼所见更多的重载版本。[条款 17](./item-17.md) 解释了，在适当条件下，C++ 会同时生成复制和移动构造函数，并且这一点在即使类中包含着一个模板化的构造函数，且它可以具现出复制和移动构造函数的签名来的前提下也依然成立。假如 `Person` 中真的如此生成了复制和移动构造函数，那么它实际上是长成这样的：

```cpp
class Person {
public:
  template<typename T>       // 完美转发构造函数
  explicit Person(T&& n)
  : name(std::forward<T>(n)) {}
  explicit Person(int idx);  // 形参为int的构造函数
  Person(const Person& rhs); // 复制构造函数（由编译器生成）
  Person(Person&& rhs);  // 移动构造函数（由编译器生成）
  …

};
```

只有花费了大量时间与编译器和写编译器的人打交道，才能形成对于程序行为的直觉，并忘记普通人的思维方式：

```cpp
Person p("Nancy");

auto cloneOfP(p);  // 从p出发创建新的Person型别对象；
                   // 上述代码无法通过编译！
```

在这里我们尝试从一个 `Person` 出发创建另一个 `Person`，看起来再明显不过会是调用复制构造的情况（p 是个左值，这就足以打消一切会将“复制”通过移动来完成的想法）。但这段代码竟没有调用复制构造函数，而是调用了完美转发构造函数。该函数是在尝试从一个 `Person` 型别的对象（p）出发来初始化另一个 `Person` 型别的对象的 `std::string` 型别的数据成员。而 `std::string` 型别却并不具备接受 `Person` 型别形参的构造函数，你的编译器只能悲愤地举手投降，也许会丢出一堆长且无法理解错误信息作为惩罚和发泄。

你可能感觉莫名其妙，“这是怎么回事？怎么会调用的是完美转发构造函数而不是复制构造函数呢？这不是明明在用一个 `Person` 型别的对象初始化另一个 `Person` 型别的对象吗！”确实是在做这件事，但是编译器是宣誓效忠于 C++ 规则的，而在这里用到的规则关乎调用重载函数时的决议。

编译器的推理过程如下：cloneOfP 被非常量左值（p）初始化，那意味着模板构造函数可以实例化来接受 `Person` 型别的非常量左值形参。如此实例化后，`Person` 的代码应该变换成下面这样：

```cpp
class Person {
public:
  explicit Person(Person& n)           // 从完美转发模板出发
  : name(std::forward<Person&>(n)) {}  // 实例化

  explicit Person(int idx);            // 如前
  Person(const Person& rhs);           // 复制构造函数（由编译器生成）
  …

};
```

在下述语句中，

```cpp
auto cloneOfP(p);
```

p 既可以传递给复制构造函数，也可以传递给实例化了的模板。但是，调用复制构造的话就要先对 p 添加 `const` 饰词才能匹配复制构造函数的形参型别，而调用实例化了的模板却不要求添加任何饰词。因而，模板生成的重载版本是更佳匹配，所以编译器的做法完全符合设计：它调用了符合更佳匹配原则的函数。这么一来，“复制”一个非常量的左值 `Person` 型别对象，会由完美转发构造函数而不是复制构造函数来完成。

如果我们稍微修改一下代码，使得所复制之物成为一个常量对象，反响就完全不同了：

```cpp
const Person cp("Nancy");  // 对象成为常量了

auto cloneOfP(cp);         // 这回调用的是复制构造函数了！
```

因为欲复制的对象是个常量，就形成了对复制构造函数形参的精确匹配。另一方面，那个模板化的构造函数可以经由实例化得到同样的签名，

```cpp
class Person {
public:
  explicit Person(const Person& n);  // 从模板出发实例化
                                     // 而得到的构造函数

  Person(const Person& rhs);         // 复制构造函数（由编译器生成）
  …
};
```

但这不要紧，因为 C++ 重载决议规则中有这么一条：若在函数调用时，一个模板实例化函数和一个非函数模板（亦即，“个“常规”函数）具备相等的匹配程度，则优先选用常规函数。根据这一条，在签名相同时，复制构造函数（它是个普通函数）就会压过实例化了的函数模板。

（如果你想知道，为什么明明实例化了的模板构造函数已经生成了和复制构造函数一模一样的签名，编译器还会生成复制构造函数，请参考[条款 17](./item-17.md)。）

完美转发构造函数与编译器生成的复制和移动操作之间的那些错综复杂的关系，再加上继承以后就变得更让人眉头紧锁。特别的，派生类的复制和移动操作的平凡实现会表现出让人大跌眼镜的行为。请看好：

```cpp
class SpecialPerson: public Person {
public:
  SpecialPerson(const SpecialPerson& rhs)  // 复制构造函数；
  : Person(rhs)                            // 调用的是
  { … }                                    // 基类的完美转发构造函数！

  SpecialPerson(SpecialPerson&& rhs)       // 移动构造函数；
  : Person(std::move(rhs))                 // 调用的是
  { … }                                    // 基类的完美转发构造函数！
};
```

注释说得很明白，派生类的复制和移动构造函数并未调用到基类的复制和移动构造函数，调用到的是基类的完美转发构造函数！要理解背后的原因，请注意，派生类函数把型别为 `SpecialPerson` 的实参传递给了基类，然后在 `Person` 类的构造函数中完成模板实例化和重载决议。最终，代码无法通过编译，因为 `std::string` 的构造函数中没有任何一个会接受 `SpecialPerson` 型别的形参。

我希望我现在已经说服了你去尽可能避免以把万能引用型别作为重载函数的形参选项。不过，如果使用万能引用进行重载是个糟糕的思路，而你又需要针对绝大多数的实参型别实施转发，只针对某些实参型别实施特殊处理，这时该怎么做呢？解决之道多种多样，由于实在方法太多了，所以我决定开辟一整个条款来讲述。这就是[条款 27](./item-27.md)，即下一条款。请继续读下去，就一定能获得你想要的答案。

## 要点速记

- 把万能引用作为重载候选型别，几乎总会让该重载版本在始料未及的情况下被调用到。

- 完美转发构造函数的问题尤其严重，因为对于非常量的左值型别而言，它们一般都会形成相对于复制构造函数的更佳匹配，并且它们还会劫持派生类中对基类的复制和移动构造函数的调用。
