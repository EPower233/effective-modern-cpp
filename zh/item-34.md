# 条款 34　优先选用 lambda 式，而非 std::bind

`std::bind` 是 C++98 中 `std::bind1st` 和 `std::bind2nd` 的后继特性，但是，作为一种非标准特性而言，`std::bind` 在 2005 年就已经是标准库的组成部分了。正是在那时，标准委员会接受了名称 TR1 的文档，里面就包含了 `std::bind` 的规格（在 TR1 中，`bind` 位于不同的名字空间，所以是 `std::tr1::bind` 而非 `std::bind`，还有一些接口细节与现在有所不同）。这样的历史意味着，有些开发者已经有了十多年 `std::bind` 的开发经验。如果你是他们中的一员，那你可能不太情愿放弃这么一个运作良好的工具。这可以理解，但是对于这个特定的情况，改变是有收益的，因为在 C++11 中，相对于 `std::bind`，`lambda` 几乎总会是更好的选择。到了 C++14，`lambda` 不仅是优势变强，简直已成为不二之选。

该条款假设你熟悉 `std::bind`。如果你还不熟悉，那么在继续阅读之前，还是需要建立一个基本认识。这种认识在任何情况下都是值得的，因为你并不会知道，在哪个时刻，就会在你需要阅读或维护的代码中遭遇 `std::bind`。

和[条款 32](./item-32.md) 一样，我称 `std::bind` 返回的函数对象为绑定对象。

之所以说优先选用 `lambda` 式，而非 `std::bind`，最主要原因是 `lambda` 式具备更高的可读性。举个例子，假设我们有个函数用来设置声音警报：

```cpp
// 表示时刻的型别typedef（语法参见条款9）
using Time = std::chrono::steady_clock::time_point;    // 关于“enumclass”，参见条款10

enum class Sound { Beep, Siren, Whistle };             // 表示时长的型别typedef

using Duration = std::chrono::steady_clock::duration;  // 在时刻t，发出声音s，持续时长d

void setAlarm(Time t, Sound s, Duration d);
```

进一步假设，在程序的某处我们想要设置在一小时之后发出警报并持续 30 秒。警报的具体声音，却尚未决定。这么一来，我们可以撰写一个 `lambda` 式，修改 `setAlarm` 的接口，这个新的接口只需指定声音即可：

```cpp
// setSoundL（“L”表示“lambda”）是个函数对象，
// 它接受指定一个声音，
// 该声音将在设定后1小时发出，并持续30秒
auto setSoundL =
  [](Sound s)  // 使std：：chrono组件不加限定饰词即可用
  {
    using namespace std::chrono;
    setAlarm(steady_clock::now() + hours(1),  // 警报发出时刻为1小时后
             s,
             seconds(30));                    // 持续30秒
  };
```

我将 `lambda` 式里对 `setAlarm` 的调用突显了出来，这是个观感无奇的函数调用，就算没有什么 `lambda` 经验的读者都能看得出来，传递给 `lambda` 的形参会作为实参传递给 `setAlarm`.

我们可以利用 C++14 所提供的秒（s）、毫秒（ms）时和小时（h）等标准后缀来简化上述代码，这一点建立在 C++11 中用户定义字面量这项能力的支持之上。这些后缀在 `std::literals` 名字空间里实现，所以上面的代码可以重写如下：

```cpp
auto setSoundL =
  [](Sound s)
  {
    using namespace std::chrono;
    using namespace std::literals;      // 汇入C++14实现的后缀

    setAlarm(steady_clock::now() + 1h,  // C++14,
             s,                         // 但和.上-段代码
             30s);                      // 意义相同
  };
```

下面的代码就是我们撰写对应的 `std::bind` 调用语句的首次尝试。这段代码里面包含一个错误，我们过会儿来修复它，修正后的代码会复杂很多。但是，即使是这个简化的版本可以让我们看到一些重要议题：

```cpp
using namespace std::chrono;        // 同前
using namespace std::literals;

using namespace std::placeholders;  // 本句是因为需要使用“1”
auto setSoundB =                       // “B”表示“bind"
  std::bind(setAlarm,
            steady_clock::now() + 1h,  // 错误！详见下文
            _1,
            30s);
```

我也想和在 `lambda` 式里一样地把 `setAlarm` 的调用在这里突显出来，可惜这里没有调用可供我标出突显。在读这段代码时，只需了解，在调用 `setSoundB` 时，会使用在调用 `std::bind` 时指定的时刻和时长来唤起 `setAlarm`。固然对于初学者而言，占位符“`_1`"简直好比天书，但即使是行家也需要脑补出从占位符中数字到它在 `std::bind` 形参列表位置的映射关系，才能理解在调用 `setSoundB` 时传入的第一个实参，会作为第二个实参传递给 `setAlarm`。该实参的型别在 `std::bind` 的调用过程中未加识别，所以你还需要去咨询 `setAlarm` 的声明方能决定应该传递何种型别的实参给到 `setSoundB`。

但是，正如我前面提到的，这段代码不甚正确。在 `lambda` 式中，表达式“steady&#95;clock::now（）+1h”是 `setAlarm` 的实参之一，这一点清清楚楚。该表达式会在 `setAlarm` 被调用的时刻评估求值。这样做合情合理：我们就是想要在 `setAlarm` 被调用的时刻之后的一个小时启动警报。但在 `std::bind` 的调用中，“steady&#95;clock::`now()`+1h”作为实参被传递给了 `std::bind`，而非 `setAlarm`。意味着表达式评估求值的时刻是在调用 `std::bind` 的时刻，并且求得的时间结果值会被存储在结果绑定对象中。最终导致的结果是，警报被设定的启动时刻是在调用 `std::bind` 的时刻之后的一个小时，而非调用 `setAlarm` 的时刻之后的一个小时！

欲解决这个问题，就要求知会 `std::bind` 以延迟表达式的评估求值到调用 `setAlarm` 的时刻，而实现这一点的途径，就是在原来的 `std::bind` 里嵌套第二层 `std::bind` 的调用：

```cpp
auto setSoundB =
  std::bind(setAlarm,
            std::bind(std::plus<>(), steady_clock::now(), 1h),
            _1,
            30s);
```

如果你是从 C++98 的年代开始了解 `std::plus` 模板的，你有可能会感到一丝惊，因为代码中出现了在一对尖括号之间没有指定型别的写法，即，代码中有一处“`std::plus`&lt;&gt;”，而非“`std::plus`&lt;type&gt;”。在 C++14 中，标准运算符模板的模板型别实参大多数情况下可以省略不写，所以此处也就没有必要提供了。而 C++11 中则没有这样的特性，所以在 C++11 中，欲使用 `std::bind` 撰写与 `lambda` 式等价的代码，就只能像下面这样：

```cpp
using namespace std::chrono;  // 同前
using namespace std::placeholders;

auto setSoundB =
  std::bind(setAlarm,
            std::bind(std::plus<steady_clock::time_point>(),
                      steady_clock::now(),
                      hours(1)),
            _1,
            seconds(30));
```

如果到了这个份上，你还是看不出 `lambda` 式的实现版本更有吸引力的话，那你真的要去检查视力了。

一旦对 `setAlarm` 实施了重载，新的问题就会马上浮现。假如有个重载版本会接受第四个形参，用以指定警报的音量：

```cpp
enum class Volume { Normal, Loud, LoudPlusPlus };

void setAlarm(Time t, Sound s, Duration d, Volume v);
```

之前那个 `lambda` 式会一如既往地运作如仪，因为重载决议会选择那个三形参版本的 `setAlarm`:

```cpp
auto setSoundL =                        // 同前
  [](Sound s)
  {
    using namespace std::chrono;

    setAlarm(steady_clock::now() + 1h,  // 没问题，调用的是
             s,                         // 三形参版本的
             30s);                      // setAlarm
  };
```

不过，对 `std::bind` 的调用，现在可就无法通过编译了：

```cpp
auto setSoundB =                               // 错误！应该选择哪个
  std::bind(setAlarm,                          // setAlarm 呢？
            std::bind(std::plus<>(),
                      steady_clock::now(),
                      1h),
            _1,
            30s);
```

问题在于，编译器无法确定应该将哪个 `setAlarm` 版本传递给 `std::bind`。它拿到的所有信息就只有一个函数名，而仅函数名本身是多义的。

为使得 `std::bind` 的调用能够通过编译，`setAlarm` 必须强制转型到适当的函数指针型别：

```cpp
using SetAlarm3ParamType = void(*)(Time t, Sound s, Duration d);

auto setSoundB =                                        // 总算
  std::bind(static_cast<SetAlarm3ParamType>(setAlarm),  // OK了
            std::bind(std::plus<>(),
                      steady_clock::now(),
                      1h),
            _1,
            30s);
```

但这么做，又带出来了 `lambda` 式和 `std::bind` 的另一个不同之处。在 `setSoundL` 的函数调用运算符中（即，`lambda` 式所对应的闭包类的函数调用运算符中）调用 `setAlarm` 采用的是常规的函数唤起方式，这么一来，编译器就可以用惯常的手法将其内联：

```cpp
setSoundL(Sound::Siren);  // 在这里，setAlarm的函数体大可以被内联
```

可是，`std::bind` 的调用传递了一个指涉到 `setAlarm` 的函数指针，而那就意味着在 `setSoundB` 的函数调用运算符中（即，绑定对象的函数调用运算符中），`setAlarm` 的调用是通过函数指针发生的。由于编译器不太会内联掉通过函数指针发起的函数调用，那也就意味着通过 `setSoundB` 调用 `setAlarm` 而被完全内联的几率，比起通过 `setSoundL` 调用 `setAlarm` 要低：

```cpp
setSoundB(Sound::Siren);  // 在这里，setAlarm的函数体被内联的可能性不大
```

综上所述，使用 `lambda` 式就有可能会生成比使用 `std::bind` 运行得更快的代码。

在 `setAlarm` 一例中，仅仅涉及了一个函数的调用而已。只要你想做的事情比这更复杂，使用 `lambda` 式的好处更会急剧扩大。例如，考虑下面这个 C++14 中的 `lambda` 式，它返回的是其实参是否在极小值（`lowVal`）和极大值（`highVal`）之间，而 `lowVal` 和 `highVal` 都是局部变量：

```cpp
auto betweenL =
  [lowVal, highVal]
  (const auto& val)                                     // C++14
  { return lowVal <= val && val <= highVal; };
```

`std::bind` 也可以表达同样的意义，不过，要让它正常运作，必须用很晦涩的方式来构造代码：

```cpp
using namespace std::placeholders;  // 同前

auto betweenB =
  std::bind(std::logical_and<>(),   // C++14
              std::bind(std::less_equal<>(), lowVal, _1),
              std::bind(std::less_equal<>(), _1, highVal));
```

如果是 C++11，还必须要指定待比较之物的型别，所以 `std::bind` 的调用会长成这样：

```cpp
auto betweenB =  // C++11版本
  std::bind(std::logical_and<bool>(),
              std::bind(std::less_equal<int>(), lowVal, _1),
              std::bind(std::less_equal<int>(), _1, highVal));
```

当然了，如果使用的是 C++11，就不能在 `lambda` 式中使用 `auto` 型别的形参，所以也必须固化到一个型别才行：

```cpp
auto betweenL =  // C++11版本
  [lowVal, highVal]
  (int val)
  { return lowVal <= val && val <= highVal; };
```

不管是用 C++11 还是 C++14，我希望大家都能认同，`lambda` 式的版本不仅更加短小，还更易于理解和维护。

在前面，我曾提到，对于 `std::bind` 了无经验的程序员会感觉占位符（例如，`_1`，`_2` 等）看起来像天书一样。不过，可不仅仅只有占位符的行为如此佶屈整牙。假设我们有一个函数用来制作 `Widget` 型别对象的压缩副本，

```cpp
enum class CompLevel { Low, Normal, High };  // 压缩等级

Widget compress(const Widget& w,             // 制作w的
                CompLevel lev);              // 压缩副本
```

然后我们想要创建一个函数对象，这样就可以指定特定的 widget 型别对象 w 的压缩级别了。运用 `std::bind`，可以创建出这么一个对象：

```cpp
Widget w;

using namespace std::placeholders;

auto compressRateB = std::bind(compress, w, _1);
```

这里，当我们把 w 传递给 `std::bind` 时，然后加以存储，以供未来让 compress 调用时使用。它存储的位置是在对象 `compressRateB` 内，但它以哪一种方式存储的：按值，还是按引用呢？这两者是泾渭分明的，因为如果 w 在对 `std::bind` 的调用动作与对 `compressRateB` 调用动作之间被修改了，如果采用按引用方式存储，那么存储起来的 w 的值也会随之修改，而如果采用按值存储，则存储起来的 w 值不会改变。

答案揭晓，w 是按值存储的。注 1 可是，了解答案的唯一途径，就是牢记 `std::bind` 的工作原理。在 `std::bind` 调用中，答案是无迹可循的。对比之下，采用 `lambda` 式的途径，w 无论是按值或按引用捕获，在代码中都是显明的：

```cpp
auto compressRateL =  // w是按值捕获
  [w](CompLevel lev)  // lev是按值传递
  { return compress(w, lev); };
```

同样显明的还有形参的传递方式。在这里，形参 lev 清清楚楚地是按值传递的。因此：

```cpp
compressRateL(CompLevel::High);  // 实参是按值传递
```

但在 `std::bind` 返回的结果对象里，形参的传递方式又是什么呢？

```cpp
compressRateB(CompLevel::High);  // 实参是采用什么方式传递的？
```

注 1：`std::bind` 总是复制其实参，但调用方却可以通过对某实参实施 `std::ref` 的手法达成按引用存储之的效果。下述语句：

```cpp
auto compressRateB = std::bind(compress, std::ref(w), _1);
```

结果就是 `compressRateB` 的行为如同持有的是个指涉到 w 的引用，而非其副本。

还是那句话，欲知答案，唯一的途径是牢记 `std::bind` 的工作原理（答案是绑定对象的所有实参都是按引用传递的，因为此种对象的函数调用运算符利用了完美转发）。

总而言之，比起 `lambda` 式，使用 `std::bind` 的代码可读性更差、表达力更低，运行效率也可能更糟。在 C++14 中，根本没有使用 `std::bind` 的适当用例。而在 C++11 中，`std::bind` 仅在两个受限的场合还算有着使用的理由：

移动捕获。C++11 的 `lambda` 式没有提供移动捕获特性，但可以通过结合 `std::bind` 和 lambda 式来模拟移动捕获。欲知详情，参见[条款 32](./item-32.md)，同一条款还解释了 C++14 提供了初始化捕获的语言特性，从而消除了如此进行模拟的必要性。

多态函数对象。因为绑定对象的函数调用运算符利用了完美转发，它就可以接受任何型别的实参（除了在[条款 30](./item-30.md) 讲过的那些完美转发的限制情况）。这个特点在你想要绑定的对象具有一个函数调用运算符模板时，是有利用价值的。例如，给定一个类：

```cpp
class PolyWidget {
public:
    template<typename T>
    void operator()(const T& param);
    …
};
```

`std::bind` 可以采用如下方式绑定 PolyWidget 型别的对象：

```cpp
PolyWidget pw;

auto boundPW = std::bind(pw, _1);
```

这么一来，`boundPW` 就可以通过任意型别的实参加以调用：

```cpp
boundPW(1930);       // 传递int给PolyWidget::operator()

boundPW(nullptr);    // 传递 nullptr 给 Polywidget::operator()

boundPW("Rosebud");  // 传递字符串字面量给Polywidget::operator()
```

在 C++11 中的 `lambda` 式，是无法达成上面的效果的。但是在 C++14 中，使用带有 `auto` 型别形参的 `lambda` 式就可以轻而易举地达成同样的效果：

```cpp
auto boundPW = [pw](const auto& param)         // C++14
               { pw(param); };
```

这些都是边缘用例，而即使这些边缘用例也会转瞬即逝，因为支持 C++14 的 lambda 式的编译器已经日渐普及。

当 2005 年 `bind` 被非正式地加入 C++ 时，比起它在 1998 年的前身已经有了长足的进步。而 C++11 中加入的 `lambda` 式则使得 `std::bind` 相形见出。到了 C++14 的阶段，`std::bind` 已经彻底失去了用武之地。

## 要点速记

- `lambda` 式比起使用 `std::bind` 而言，可读性更好、表达力更强，可能运行效率也更高。

- 仅在 C++11 中，`std::bind` 在实现移动捕获，或是绑定到具备模板化的函数调用运算符的对象的场合中，可能尚有余热可以发挥。
