# C++ 的 .h 与 .cpp，以及 .、-> 与 ::：五个符号，三套规则

> 本文基于 C++23，使用 Apple clang 21.0.0（`clang-2100.0.123.102`）在 macOS arm64 上实际编译运行。文中的命令和输出都来自真实终端。
> 系列：C++ 常见辨析。目标不是背语法，而是搞清楚「名字」和「实体」、「地址」和「对象」、「作用域」和「对象成员」分别在回答什么问题。

## 目录

- [先给结论](#先给结论)
- [生活比喻 菜单与厨房 地址与门牌](#生活比喻-菜单与厨房-地址与门牌)
- [第一部分 .h 与 .cpp](#第一部分-h-与-cpp)
- [第二部分 . 与 ->](#第二部分--与--)
- [第三部分 :: 作用域解析](#第三部分--作用域解析)
- [三套规则的共同点](#三套规则的共同点)
- [检查清单](#检查清单)
- [结语](#结语)
- [参考资料](#参考资料)

## 先给结论

四句话：

1. **`.h` 和 `.cpp` 不是两种语言，是同一个翻译单元的两种角色。** `.h` 放声明/接口，`.cpp` 放定义/实现；`#include` 是文本复制，链接器才负责把定义接起来。
2. **`.` 和 `->` 不是风格差异。** `.` 访问对象或引用；`->` 访问指针，或者调用重载的 `operator->`。对裸指针，`p->m` 等价于 `(*p).m`。
3. **`::` 不是成员访问，是作用域解析。** 它回答「这个名字属于哪个命名空间/类/枚举」，左边不是对象，编译期就解析完。
4. **这些混淆的共同根，是把「名字」当成了「实体」，把「地址」当成了「对象」，把「作用域」当成了「对象成员」。**

| 符号/后缀 | 回答的问题 | 对应的东西 |
|-----------|------------|------------|
| `.h` | 这里有什么？ | 声明、接口、类型 |
| `.cpp` | 这里怎么做？ | 定义、实现、函数体 |
| `.` | 对象本身在哪？ | 对象、引用 |
| `->` | 对象地址在哪？ | 指针、代理对象 |
| `::` | 这个名字属于哪个作用域？ | 命名空间、类、枚举、全局 |

记住这张表，后面的细节都是它的展开。

## 生活比喻 菜单与厨房 地址与门牌

### `.h` 是菜单，`.cpp` 是厨房

一家餐厅：

- **菜单**告诉你「有这道菜、叫什么、多少钱、辣不辣」——但不告诉你厨房怎么切菜；
- **厨房**真正把菜做出来；
- 菜单可以复印给每个顾客，但厨房只有一个（或者每个分店一个）；
- 服务员按菜单上菜；菜单上写了但厨房没做，就是 **undefined reference**；两个厨房都做同一道菜，就是 **duplicate symbol**。

C++ 的 `.h`/`.cpp` 就是这套分工：

- `.h` 是菜单：函数声明、类定义、类型别名、常量、模板；
- `.cpp` 是厨房：函数体、全局变量定义、私有实现；
- `#include` 是把菜单复印进当前翻译单元；
- 链接器是按菜单把菜端上来的人。

### `.` 是推门，`->` 是先找地址再推门

- `.`：你手里就是店本身，直接推门进去；
- `->`：你手里是店的门牌号（地址），先按地址找到店，再推门；
- 智能指针的 `operator->`：你手里是「代理」，它替你按地址找到真正的店；
- 引用：不是地址，是店的**别名**，所以仍然用 `.`。

```cpp
Widget w;          // 店本身
Widget* p = &w;    // 门牌号
Widget& r = w;     // 店的别名
std::unique_ptr<Widget> up; // 代理
```

`w.id`、`r.id`、`p->id`、`up->id` 都是合法的；`p.id`、`r->id`、`up.id` 不是。后面会一个个拆开。

### `::` 是姓 + 名

`::` 不回答「哪个对象」，它回答「这个名字属于哪个作用域」：

- `std::cout`：`std` 这个命名空间里的 `cout`；
- `Point::count`：`Point` 这个类里的 `count`；
- `Color::Red`：`Color` 这个枚举里的 `Red`；
- `::value`：全局作用域里的 `value`。

它像「姓 + 名」：先确定家族（作用域），再找名字。整个过程在编译期完成，不需要一个具体对象。

## 第一部分 `.h` 与 `.cpp`

### 一个最小的三文件项目

`point.h`：

```cpp
#pragma once

#include <string>

class Point {
public:
    Point(int x, int y);
    int x() const;
    int y() const;
    std::string to_string() const;

private:
    int x_;
    int y_;
};
```

`point.cpp`：

```cpp
#include "point.h"

#include <string>

Point::Point(int x, int y) : x_(x), y_(y) {}

int Point::x() const { return x_; }
int Point::y() const { return y_; }

std::string Point::to_string() const {
    return "(" + std::to_string(x_) + ", " + std::to_string(y_) + ")";
}
```

`main.cpp`：

```cpp
#include "point.h"

#include <iostream>

int main() {
    Point p(3, 4);
    std::cout << p.to_string() << '\n';
}
```

编译、链接、运行：

```bash
$ clang++ -std=c++23 -Wall -Wextra -Wpedantic -c point.cpp -o point.o
$ clang++ -std=c++23 -Wall -Wextra -Wpedantic -c main.cpp -o main.o
$ clang++ point.o main.o -o point_demo
$ ./point_demo
(3, 4)
```

这里发生了三件事：

1. 预处理器把 `#include "point.h"` 展开，`point.cpp` 和 `main.cpp` 各自得到一份 `Point` 的声明；
2. 编译器把两个 `.cpp` 分别编译成 `point.o` 和 `main.o`，每个 `.o` 是一个**翻译单元**的产物；
3. 链接器把 `main.o` 里对 `Point::Point`、`Point::to_string` 的引用，接到 `point.o` 里的定义上。

`.h` 和 `.cpp` 的扩展名不是标准规定的。你可以用 `.hpp`、`.cc`、`.cxx`，编译器不关心；但构建系统、IDE、团队约定关心。**真正决定角色的是「声明还是定义」，不是后缀。**

### `#include` 到底做了什么

`#include` 不是「导入模块」，也不是「链接库」。它更接近**文本复制**：预处理器把被包含文件的内容原样抄进当前文件。

验证一下：

```bash
$ clang++ -std=c++23 -E -P main.cpp | grep -n -A4 'class Point' | head
14528:class Point {
14529-public:
14530-    Point(int x, int y);
14531-    int x() const;
14532-    int y() const;
```

`main.cpp` 里只写了一行 `#include "point.h"`，预处理后 `class Point` 出现在第 14528 行——它已经被展开进翻译单元了。

这也解释了两件事：

- 头文件里的内容会在**每个包含它的 `.cpp`** 里出现一次；
- 如果头文件里写了函数定义，那么每个包含它的翻译单元都会生成一份定义，链接时就会冲突。

### 头文件保护：`#pragma once` 和 include guard

如果同一个头文件在同一个翻译单元里被包含两次，而里面又有类定义，就会重定义：

`no_guard.h`：

```cpp
struct NoGuard {
    int value;
};
```

`double_include.cpp`：

```cpp
#include "no_guard.h"
#include "no_guard.h"

int main() {
    NoGuard x{1};
    return x.value;
}
```

编译：

```bash
$ clang++ -std=c++23 -fsyntax-only double_include.cpp
In file included from double_include.cpp:2:
./no_guard.h:1:8: error: redefinition of 'NoGuard'
    1 | struct NoGuard {
      |        ^
double_include.cpp:1:10: note: './no_guard.h' included multiple times, additional include site here
double_include.cpp:2:10: note: './no_guard.h' included multiple times, additional include site here
```

修复有两种：

```cpp
// 方式一：标准写法，所有编译器都支持
#ifndef MY_PROJECT_NO_GUARD_H
#define MY_PROJECT_NO_GUARD_H

struct NoGuard {
    int value;
};

#endif
```

```cpp
// 方式二：非标准，但主流编译器都支持
#pragma once

struct NoGuard {
    int value;
};
```

加上 `#pragma once` 后，同一个翻译单元里重复包含会被忽略，编译通过。

**关键区别**：头文件保护只解决「同一个翻译单元里重复包含」；它**不解决**「多个翻译单元各自包含一次」造成的 ODR 问题。后面会看到，`bad_header.h` 明明有 `#pragma once`，链接时仍然 duplicate symbol。

### 声明和定义

C++ 把「告诉编译器有这个东西」和「真正给它分配存储/代码」分开了：

| 实体 | 声明 | 定义 |
|------|------|------|
| 函数 | `int add(int, int);` | `int add(int a, int b) { return a + b; }` |
| 变量 | `extern int counter;` | `int counter = 0;` |
| 类 | `class Point;`（前置声明） | `class Point { ... };` |
| 成员函数 | 类内 `int x() const;` | 类外 `int Point::x() const { ... }` |
| 模板 | `template<class T> T max(T, T);` | 通常需要让定义对使用点可见 |

一个翻译单元可以「看到声明但看不到定义」，编译能过，链接时才需要定义。这就是为什么：

- 声明放在 `.h`，定义放在 `.cpp`；
- 只改 `.cpp` 的实现，包含该 `.h` 的其他 `.cpp` 不一定要重新编译（但需要重新链接）；
- 改 `.h` 的声明，所有包含它的 `.cpp` 都要重新编译。

从目标文件里能看到这件事：

```bash
$ nm -C --defined-only point.o | grep 'Point::' | sed 's/^[0-9a-f]* //' | sort -u
T Point::Point(int, int)
T Point::to_string() const
T Point::x() const
T Point::y() const

$ nm -C main.o | grep 'Point::'
                 U Point::Point(int, int)
                 U Point::to_string() const
```

- `T`：这个符号在本目标文件里**有定义**（text/code）；
- `U`：这个符号**未定义**，需要链接器去别处找。

链接器把 `main.o` 的 `U` 接到 `point.o` 的 `T` 上，程序才成立。

### ODR 现场：为什么 `#pragma once` 救不了你

写一个在头文件里直接定义函数的版本：

`bad_header.h`：

```cpp
#pragma once

int square(int x) {
    return x * x;
}
```

`bad_a.cpp` 和 `bad_b.cpp` 都包含它：

```cpp
#include "bad_header.h"

int a() {
    return square(3);
}
```

```cpp
#include "bad_header.h"

int b() {
    return square(4);
}
```

再加一个 `main`：

```cpp
int a();
int b();

int main() {
    return a() + b();
}
```

编译并链接：

```bash
$ clang++ -std=c++23 -Wall -Wextra -Wpedantic bad_a.cpp bad_b.cpp odr_main.cpp -o bad_demo
duplicate symbol 'square(int)' in:
    .../bad_a-ab2a71.o
    .../bad_b-52f3f6.o
ld: 1 duplicate symbols
clang++: error: linker command failed with exit code 1
```

注意：`bad_header.h` 有 `#pragma once`，但错误仍然发生。因为 `bad_a.cpp` 和 `bad_b.cpp` 是**两个不同的翻译单元**，各自包含了一次 `bad_header.h`，各自生成了一份 `square` 的定义。链接器看到两份强定义，不知道用哪个。

这属于 **ODR（One Definition Rule，单一定义规则）** 的违反：

- 普通函数、全局变量在整个程序里只能有一份定义；
- 类定义、模板、inline 函数可以出现在多个翻译单元里，但必须完全一致。

两种修法：

**修法一：声明放头文件，定义放 `.cpp`。**

```cpp
// square.h
#pragma once
int square(int x);

// square.cpp
#include "square.h"
int square(int x) { return x * x; }
```

**修法二：在头文件里加 `inline`。**

```cpp
// good_header.h
#pragma once

inline int square(int x) {
    return x * x;
}
```

`inline` 在这里不是「强制内联」，而是告诉链接器：**这个函数允许在多个翻译单元里有相同的定义，链接时合并成一份。** C++17 起，变量也可以 `inline`：

```cpp
// config.h
#pragma once
inline constexpr int kMaxRetries = 3;
```

验证修法二：

```bash
$ clang++ -std=c++23 -Wall -Wextra -Wpedantic good_a.cpp good_b.cpp odr_main.cpp -o good_demo
$ ./good_demo; echo $?
25
```

`3² + 4² = 25`，链接成功。

### 什么放 `.h`，什么放 `.cpp`

| 放 `.h` | 放 `.cpp` |
|---------|-----------|
| 类声明、函数声明、类型别名 | 普通函数体、成员函数体 |
| `inline` 函数、`constexpr` 函数 | 全局变量定义 |
| 模板定义（通常） | 私有辅助函数、内部实现 |
| 常量、枚举、概念 | 重量级实现依赖（数据库、网络、第三方库） |
| 前置声明（能用时） | 只在本文件使用的 `static` 函数 |

几个原则：

- **头文件要自包含**：一个 `.h` 被单独 include 时应该能编译，不要依赖调用方先 include 了别的头；
- **include what you use**：用到 `std::string` 就 include `<string>`，不要指望别的头替你带；
- **能前置声明就前置声明**：只需要指针/引用时，`class Foo;` 比 `#include "foo.h"` 更轻；
- **头文件不要 `using namespace std;`**：会污染所有包含它的翻译单元；
- **不要把 `.cpp` 当 `.h` include**：会造成重复定义、奇怪的编译依赖和 ODR 问题；
- **模板定义通常要放在头文件**：因为编译器在使用点需要看到完整定义才能实例化；如果坚持放 `.cpp`，需要显式实例化，且只能支持你预先列出的类型。

### Pimpl：减少头文件依赖

如果头文件里塞满私有成员和第三方类型，任何实现改动都会触发大量重编译。Pimpl 把实现藏到 `.cpp`：

```cpp
// widget.h
#pragma once
#include <memory>

class Widget {
public:
    Widget();
    ~Widget();
    void draw() const;

private:
    struct Impl;
    std::unique_ptr<Impl> impl_;
};
```

```cpp
// widget.cpp
#include "widget.h"

#include <iostream>

// 真实项目里，这个类型通常来自一个重头文件；这里为了演示放在 cpp 里。
struct HeavyRenderer {
    void draw() const { std::cout << "render\n"; }
};

struct Widget::Impl {
    HeavyRenderer renderer;
};

Widget::Widget() : impl_(std::make_unique<Impl>()) {}
Widget::~Widget() = default;
void Widget::draw() const { impl_->renderer.draw(); }
```

这个最小版本（外加一个调用 `w.draw()` 的 `main`）编译运行输出 `render`。头文件只依赖 `<memory>`，不依赖 `HeavyRenderer`；改实现不会让所有包含 `widget.h` 的文件重编译。代价是多一次间接访问、一个堆分配和析构函数的 out-of-line 定义。

### 编译与链接全景

```mermaid
flowchart LR
  H["point.h<br/>声明 / 接口"] -->|"#include（文本复制）"| M["main.cpp"]
  H -->|"#include（文本复制）"| P["point.cpp"]
  M -->|"预处理 + 编译"| MO["main.o<br/>U Point::..."]
  P -->|"预处理 + 编译"| PO["point.o<br/>T Point::..."]
  MO --> L["链接器"]
  PO --> L
  L --> E["point_demo"]

  classDef default fill:#16213e,stroke:#e94560,color:#fff;
  style H fill:#1a1a2e,stroke:#e94560,color:#fff
  style M fill:#0f3460,stroke:#e94560,color:#fff
  style P fill:#0f3460,stroke:#e94560,color:#fff
  style L fill:#533483,stroke:#e94560,color:#fff
  style E fill:#1a1a2e,stroke:#e94560,color:#fff
```

- `#include` 发生在预处理阶段，是文本层面的；
- 编译以 `.cpp` 为单位，头文件不单独编译；
- 链接以 `.o` 为单位，符号表里的 `T`/`U` 在这里对上；
- 头文件改了对编译影响大，`.cpp` 改了对链接影响大。

### `.h`/`.cpp` 的常见误区

| 误区 | 后果 | 正确做法 |
|------|------|----------|
| 在头文件里定义普通函数 | 多个 TU 包含后 duplicate symbol | 移到 `.cpp`，或加 `inline` |
| 在头文件里定义全局变量 | duplicate symbol | `extern` 声明 + `.cpp` 定义，或 `inline` 变量 |
| 忘了头文件保护 | 同一 TU 重复包含时 redefinition | `#pragma once` 或 include guard |
| 把 `.cpp` include 进另一个 `.cpp` | 重复定义、依赖混乱 | 只 include 头文件 |
| 头文件里 `using namespace std;` | 污染所有包含者 | 用限定名或局部 using |
| 模板定义放在 `.cpp` | 使用点看不到定义，链接错误 | 放头文件，或显式实例化 |
| 头文件包含过重 | 改一行实现导致全量重编译 | 前置声明、Pimpl、减少 include |

## 第二部分 `.` 与 `->`

### 对象、指针、引用

先看一个能跑的完整例子：

```cpp
#include <iostream>
#include <memory>
#include <optional>

struct Widget {
    int id;

    void show() const {
        std::cout << "Widget(" << id << ")\n";
    }
};

int main() {
    Widget w{7};
    Widget* p = &w;
    Widget& r = w;

    w.show();       // 对象：.
    p->show();      // 指针：->
    (*p).show();    // 先解引用，再 .
    r.show();       // 引用：.

    std::unique_ptr<Widget> up = std::make_unique<Widget>(Widget{9});
    up->show();     // 智能指针：重载了 ->

    std::optional<Widget> opt = Widget{11};
    opt->show();    // optional 也重载了 ->
}
```

运行：

```bash
$ clang++ -std=c++23 -Wall -Wextra -Wpedantic access.cpp -o access_demo
$ ./access_demo
Widget(7)
Widget(7)
Widget(7)
Widget(7)
Widget(9)
Widget(11)
```

| 写法 | 适用对象 | 等价写法 | 说明 |
|------|----------|----------|------|
| `w.show()` | 对象 | — | 直接成员访问 |
| `r.show()` | 引用 | — | 引用是别名，仍按对象访问 |
| `p->show()` | 裸指针 | `(*p).show()` | `->` 解引用 + 成员访问 |
| `(*p).show()` | 裸指针 | — | 先解引用得到对象，再用 `.` |
| `up->show()` | 智能指针/代理 | `up.operator->()->show()` | 调用重载的 `operator->` |
| `opt->show()` | `std::optional` | `opt.operator->()->show()` | optional 也有 `operator->` |

最关键的一条：**对裸指针，`p->m` 就是 `(*p).m` 的语法糖。** 它不是另一种成员查找规则，只是少写一对括号和一颗星。

### `operator->` 的真相

对类类型，`a->m` 不是简单的 `(*a).m`，而是：

```text
a->m  ≡  (a.operator->())->m
```

如果 `operator->()` 返回的还是类类型，就继续调用它的 `operator->`，直到拿到一个裸指针。这个递归链让「代理对象」可以伪装成指针。

手写一个 `Box<T>`：

```cpp
#include <iostream>
#include <utility>

struct Widget {
    int id;

    void show() const {
        std::cout << "Widget(" << id << ")\n";
    }
};

template <typename T>
class Box {
public:
    explicit Box(T value) : value_(std::move(value)) {}

    T& operator*() { return value_; }
    const T& operator*() const { return value_; }

    T* operator->() { return &value_; }
    const T* operator->() const { return &value_; }

private:
    T value_;
};

int main() {
    Box<Widget> box{Widget{42}};
    (*box).show();   // 调用 operator*，再用 .
    box->show();     // 调用 operator->，再用 ->
}
```

运行：

```bash
$ clang++ -std=c++23 -Wall -Wextra -Wpedantic box.cpp -o box_demo
$ ./box_demo
Widget(42)
Widget(42)
```

`std::unique_ptr`、`std::shared_ptr`、`std::optional`、STL 迭代器，都是这个机制的使用者。它们不是指针，但通过 `operator->` 提供了「像指针一样访问成员」的语法。

**为什么 `operator.` 不能重载？**

因为 `.` 是成员访问的根语法。如果 `operator.` 可以重载，那么 `obj.member` 的含义就要依赖重载决议，名字查找、访问控制、ABI 都会变得不可控；而且没有一种通用方式能返回「成员本身」让后续访问继续。C++ 标准直接禁止重载 `.`、`::`、`?:`、`sizeof` 等运算符。`operator->` 已经是代理类型够用的出口。

### `this` 是指针

在非静态成员函数里，`this` 是指向当前对象的指针：

```cpp
#include <iostream>

struct Counter {
    int value = 0;

    void bump() {
        this->value++;    // 对
        (*this).value++;  // 对，等价写法
    }
};

int main() {
    Counter c;
    c.bump();
    std::cout << c.value << '\n';
}
```

运行：

```bash
$ clang++ -std=c++23 -Wall -Wextra -Wpedantic this_demo.cpp -o this_demo
$ ./this_demo
2
```

`this.value` 是错的，因为 `this` 不是对象，是指针。

### 常见错误现场

把 `.` 和 `->` 用反，编译器通常会直接告诉你：

```cpp
// wrong_dot.cpp
struct Widget { int id; };

int main() {
    Widget w{1};
    return w->id;
}
```

```text
wrong_dot.cpp:7:13: error: member reference type 'Widget' is not a pointer; did you mean to use '.'?
    7 |     return w->id;
      |            ~^~
      |             .
```

```cpp
// wrong_arrow.cpp
struct Widget { int id; };

int main() {
    Widget w{1};
    Widget* p = &w;
    return p.id;
}
```

```text
wrong_arrow.cpp:8:13: error: member reference type 'Widget *' is a pointer; did you mean to use '->'?
    8 |     return p.id;
      |            ~^
      |             ->
```

引用也不行：

```cpp
Widget& r = w;
return r->id;
```

```text
wrong_ref_arrow.cpp:8:13: error: member reference type 'Widget' is not a pointer; did you mean to use '.'?
```

`this` 也一样：

```cpp
struct Widget {
    int id;
    void set_id(int value) {
        this.id = value;
    }
};
```

```text
wrong_this.cpp:5:13: error: member reference type 'Widget *' is a pointer; did you mean to use '->'?
    5 |         this.id = value;
      |         ~~~~^
      |             ->
```

这些错误信息其实已经把规则说清楚了：**先看类型是不是指针，再决定用哪个符号。**

### 一个容易忽略的细节：空指针

`p->m` 对裸指针等价于 `(*p).m`，所以：

```cpp
Widget* p = nullptr;
p->id = 1; // 未定义行为
```

`->` 不会帮你检查空指针，它只是解引用。智能指针的 `operator->` 通常也不检查（`unique_ptr` 为空时是 UB）；需要判空就自己判。

### 选择 `.` 还是 `->` 的决策树

```mermaid
flowchart TD
  Q["表达式 x 的类型是什么？"] --> O{"对象或引用？"}
  O -->|是| DOT["x.m 用 ."]
  O -->|否| P{"裸指针？"}
  P -->|是| ARROW["x->m 等价于 (*x).m"]
  P -->|否| S{"类类型且有 operator->？"}
  S -->|是| ARROW2["x->m 调用 operator->"]
  S -->|否| CHECK["检查类型；reference_wrapper 用 .get()"]

  classDef default fill:#16213e,stroke:#e94560,color:#fff;
  style Q fill:#1a1a2e,stroke:#e94560,color:#fff
  style DOT fill:#0f3460,stroke:#e94560,color:#fff
  style ARROW fill:#533483,stroke:#e94560,color:#fff
  style ARROW2 fill:#533483,stroke:#e94560,color:#fff
  style CHECK fill:#1a1a2e,stroke:#e94560,color:#fff
```

补充几个边角：

- `std::reference_wrapper<T>` 没有 `operator->`，用 `ref.get().m`；
- `std::optional<T>` 有 `operator->`，但访问前要判断 `has_value()`；
- 迭代器通常重载了 `->`，所以 `it->m` 能访问容器元素；
- 自定义 `operator->` 必须最终返回指针（或继续返回带 `operator->` 的对象），否则链走不下去。

## 第三部分 `::` 作用域解析

### `::` 不是成员访问

`::` 是 scope resolution operator。它和 `.`/`->` 最根本的区别：

| 符号 | 左边是什么 | 右边是什么 | 典型例子 | 需要对象吗 |
|------|------------|------------|----------|------------|
| `.` | 对象/引用 | 成员 | `p.x` | 是 |
| `->` | 指针/代理 | 成员 | `p->x` | 是（通过指针） |
| `::` | 命名空间/类/枚举/全局 | 名字 | `std::cout`、`Point::count` | 否 |

`::` 在编译期完成名字查找；`.` 和 `->` 必须有一个对象/指针作为左边，在运行期访问。`std::cout`、`Point::count`、`Color::Red` 都不需要一个对象。

### 一个能跑的 `::` 例子

```cpp
#include <iostream>

namespace math {
int value = 10;
int add(int a, int b) { return a + b; }
}  // namespace math

struct Point {
    int x;
    static int count;

    explicit Point(int x_) : x(x_) { ++count; }
    static int next_id() { return count + 1; }
};

int Point::count = 0;

struct Outer {
    struct Inner {
        int value;
    };
};

enum class Color { Red, Green };

int value = 7;

int main() {
    std::cout << math::add(1, 2) << '\n';   // 命名空间
    std::cout << math::value << '\n';       // 命名空间

    Point p{3};
    std::cout << Point::count << '\n';      // 静态成员
    std::cout << Point::next_id() << '\n';  // 静态成员函数
    std::cout << p.x << '\n';               // 对象成员：.

    Outer::Inner inner{5};                  // 嵌套类型
    std::cout << inner.value << '\n';       // 对象成员：.

    Color c = Color::Green;                 // enum class
    std::cout << static_cast<int>(c) << '\n';

    std::cout << ::value << '\n';           // 全局作用域
}
```

运行：

```bash
$ clang++ -std=c++23 -Wall -Wextra -Wpedantic scope.cpp -o scope_demo
$ ./scope_demo
3
10
1
2
3
5
1
7
```

逐行看：

- `math::add`、`math::value`：名字属于 `math` 命名空间；
- `Point::count`、`Point::next_id`：静态成员，不需要 `Point` 对象；
- `p.x`、`inner.value`：真正通过对象访问成员，仍然用 `.`；
- `Outer::Inner`：嵌套类型，`::` 限定的是类型名；
- `Color::Green`：`enum class` 的枚举值必须限定；
- `::value`：从全局作用域找 `value`，绕过同名的 `math::value`。

### `::` 的几种用法

| 用法 | 例子 | 说明 |
|------|------|------|
| 命名空间限定 | `std::cout`、`math::add` | 最常见的用法 |
| 类静态成员 | `Point::count`、`Point::next_id()` | 不需要对象 |
| 嵌套类型 | `Outer::Inner` | 类型名也可以被限定 |
| 枚举值 | `Color::Red` | `enum class` 必须限定 |
| 全局作用域 | `::value` | 绕过同名局部/命名空间名字 |
| 基类成员 | `Base::f()`、`d.Base::f()` | 显式调用基类实现 |
| 构造函数/析构函数定义 | `Point::Point`、`Point::~Point` | 类外定义成员函数 |
| 别名 | `using Inner = Outer::Inner;` | 把长限定名变短 |

### 基类限定

`::` 也常用来指定「调用哪一个基类版本」：

```cpp
#include <iostream>

struct Base {
    void f() const { std::cout << "Base::f\n"; }
};

struct Derived : Base {
    void f() const {
        Base::f();
        std::cout << "Derived::f\n";
    }
};

int main() {
    Derived d;
    d.f();
    d.Base::f();
}
```

运行：

```bash
$ clang++ -std=c++23 -Wall -Wextra -Wpedantic base_scope.cpp -o base_scope_demo
$ ./base_scope_demo
Base::f
Derived::f
Base::f
```

- `d.f()` 调用 `Derived::f`，里面用 `Base::f()` 显式调用基类版本；
- `d.Base::f()` 从对象出发，但用 `::` 指定「按 Base 这个作用域找 f」；
- 如果 `f` 是虚函数，`d.f()` 会动态派发；`d.Base::f()` 会绕过虚函数表，直接调用 `Base::f`。这是少数需要「明确不要多态」的场景。

### `::` 不能直接访问非静态成员

`Point::x` 可以「命名」一个非静态成员，但不能把它当值用：

```cpp
struct Point {
    int x;
};

int main() {
    return Point::x; // 错误：非静态成员需要一个对象
}
```

编译器会说：

```text
wrong_nonstatic_scope.cpp:6:19: error: invalid use of non-static data member 'x'
    6 |     return Point::x;
      |            ~~~~~~~^
```

正确访问非静态成员需要对象：

```cpp
Point p{3};
p.x; // 3
```

如果你确实想「保存成员的位置」，可以用 pointer-to-member：

```cpp
#include <iostream>

struct Point {
    int x;
};

int main() {
    int Point::*pm = &Point::x; // 指向成员的指针
    Point p{3};
    std::cout << p.*pm << '\n';
}
```

运行：

```bash
$ clang++ -std=c++23 -Wall -Wextra -Wpedantic pointer_to_member.cpp -o pm_demo
$ ./pm_demo
3
```

`&Point::x` 得到的是 `int Point::*`，不是普通指针；访问时要配 `.*`（对象）或 `->*`（指针）。这是 `::` 和 `.*`/`->*` 的另一个坑，本文不展开。

### `::` 的常见错误

| 写法 | 编译器错误 | 正确写法 |
|------|------------|----------|
| `std.cout` | `unexpected namespace name 'std': expected expression` | `std::cout` |
| `Point.count`（静态成员） | `'Point' does not refer to a value` | `Point::count` |
| `p::x`（p 是对象） | `'p' is not a class, namespace, or enumeration` | `p.x` |
| `Point::x`（非静态成员） | `invalid use of non-static data member 'x'` | `p.x` 或 `p.*pm` |

几个补充：

- 静态成员也可以写 `p.count`（通过对象访问），但 `Point::count` 更清楚地表达「这个成员属于类」，推荐 `::`；
- `::std::cout` 也合法：开头的 `::` 表示从全局作用域开始找；通常没必要，但在名字被遮蔽时有用；
- `operator::` 不能重载。`::` 不是运行期操作，没有「自定义作用域解析」这回事；
- `using namespace std;` 是把名字拉进当前作用域，`std::cout` 是显式限定；后者更啰嗦，但不会污染和歧义。

## 三套规则的共同点

| 符号 | 你真正要问的问题 | 常见错误 |
|------|------------------|----------|
| `.h` | 这里是声明还是定义？ | 在头文件里写函数体，多个 TU 重复定义 |
| `.cpp` | 这个定义属于哪个翻译单元？ | 把模板定义藏进 `.cpp`，使用点看不到 |
| `.` | 我手里是对象还是引用？ | 对指针用 `.`，对对象用 `->` |
| `->` | 我手里是地址还是代理？ | 对引用用 `->`，对空指针解引用 |
| `::` | 这个名字属于哪个作用域？ | 对对象用 `::`，对非静态成员直接 `Point::x` |

C++ 的设计哲学是：**把接口和实现分开，把值和地址分开，把名字和作用域分开。** 这三组符号只是把这种区分暴露在语法里。你觉得它们「像」，是因为你只看了符号；你觉得它们「不一样」，是因为你开始看类型、实体和作用域。

## 检查清单

### `.h` / `.cpp`

- [ ] 头文件有 `#pragma once` 或 include guard
- [ ] 头文件里没有普通函数/全局变量的定义
- [ ] 需要多 TU 共享的定义加了 `inline` 或移到了 `.cpp`
- [ ] 模板定义对使用点可见
- [ ] 头文件自包含，include what you use
- [ ] 没有 `using namespace` 污染
- [ ] 能用前置声明就不 include 重头文件
- [ ] 没有 include `.cpp`

### `.` / `->`

- [ ] 对象和引用用 `.`
- [ ] 裸指针用 `->`，或者显式写 `(*p).`
- [ ] 智能指针/迭代器/optional 用 `->`
- [ ] `this` 用 `->`
- [ ] `std::reference_wrapper` 用 `.get()`
- [ ] 解引用前确认指针非空
- [ ] 自定义 `operator->` 最终返回指针或可继续链式访问的对象

### `::`

- [ ] 命名空间、类、枚举用 `::`
- [ ] 静态成员用 `Class::member`
- [ ] 非静态成员通过对象 `.`/`->`，不要直接 `Class::member`
- [ ] 基类实现用 `Base::f()`；需要多态时不要加限定
- [ ] 全局名字用 `::name` 时，确认没有被更近的同名遮蔽
- [ ] 不写 `std.cout`、`p::x`、`Point.count`

## 结语

`.h`/`.cpp`、`.`/`->`、`::` 看起来是五个符号，背后其实是三套规则：

- **文件层面**：声明和定义分开，接口和实现分开；
- **表达式层面**：对象和地址分开，值和引用分开；
- **名字层面**：作用域和对象成员分开，编译期解析和运行期访问分开。

C++ 把这些区分摆到台面上，所以你写错时编译器会直接问：「你是不是想用另一个符号？」这不是刁难，而是在提醒你：**先搞清楚你手里到底是什么，再决定怎么访问它。**

## 参考资料

- [cppreference: Translation units](https://en.cppreference.com/w/cpp/language/translation_phases)
- [cppreference: Definitions and ODR](https://en.cppreference.com/w/cpp/language/definition)
- [cppreference: inline specifier](https://en.cppreference.com/w/cpp/language/inline)
- [cppreference: Member access operators](https://en.cppreference.com/w/cpp/language/operator_member_access)
- [cppreference: operator overloading](https://en.cppreference.com/w/cpp/language/operators)
- [cppreference: this pointer](https://en.cppreference.com/w/cpp/language/this)
- [cppreference: Reference declaration](https://en.cppreference.com/w/cpp/language/reference)
- [cppreference: Pimpl idiom](https://en.cppreference.com/w/cpp/language/pimpl)
- [cppreference: Modules (C++20)](https://en.cppreference.com/w/cpp/language/modules)
- [cppreference: Qualified lookup](https://en.cppreference.com/w/cpp/language/qualified_lookup)
- [cppreference: static members](https://en.cppreference.com/w/cpp/language/static)
- [cppreference: Enumerations](https://en.cppreference.com/w/cpp/language/enum)
- [cppreference: Pointer declaration](https://en.cppreference.com/w/cpp/language/pointer)
