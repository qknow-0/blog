# C++

现代 C++ 笔记，基于 C++23。基础语法部分把类型、控制流、指针引用和 STL 讲清楚；面向对象部分从类和对象出发，讲怎么设计类型：封装、接口、继承、多态和运算符重载；核心机制部分解释每个特性背后的设计取舍：资源归谁管、对象什么时候销毁、代码在编译期还是运行期决定。

## 基础语法

- [C++ 基础语法：变量、类型与初始化，先把数据放进正确的盒子](basics-types.md) — 2026-10-27
- [C++ 基础语法：条件、循环与函数，把执行路径写清楚](basics-control-flow.md) — 2026-10-27
- [C++ 基础语法：指针与引用，地址、别名和空指针](basics-pointers-references.md) — 2026-10-27
- [C++ 基础语法：vector、string、map 与标准库入门](basics-stl.md) — 2026-10-27

## 面向对象

- [C++ 面向对象系列](oop/index.md) — 2026-11-16（6 篇）
  - [（一）类与对象：把状态和行为装进同一个盒子](oop/01-basics-classes.md) — 2026-10-27
  - [（二）封装与接口：把“能做什么”和“怎么做”分开](oop/02-encapsulation.md) — 2026-11-16
  - [（三）继承的边界：is-a 不是万能钥匙](oop/03-inheritance.md) — 2026-11-16
  - [（四）虚函数：一张 vtable 背后的点菜流程](oop/04-virtual-functions.md) — 2026-10-27
  - [（五）拷贝控制：Rule of 0/3/5 与被省掉的拷贝](oop/05-copy-control.md) — 2026-11-16
  - [（六）运算符重载：让自定义类型说人话](oop/06-operator-overloading.md) — 2026-11-16

## 核心机制

- [C++ RAII：让析构函数替你收拾房间](raii.md) — 2026-10-27
- [C++ 移动语义：std::move 到底搬走了什么](move-semantics.md) — 2026-10-27
- [C++ 智能指针：unique_ptr、shared_ptr、weak_ptr 的所有权账本](smart-pointers.md) — 2026-10-27
- [C++ 异常安全：栈展开时谁来收拾残局](exception-safety.md) — 2026-11-16
- [C++ 编译与链接：菜单、厨房和分店](compile-and-link.md) — 2026-10-27
- [C++ 模板与 Concepts：给模具贴上规格说明](templates-concepts.md) — 2026-10-27
- [C++ Lambda 表达式：闭包捕获的不只是变量](lambda-expressions.md) — 2026-11-16
- [C++ STL 迭代器失效：书架扩容时，书签为什么会作废](stl-iterators.md) — 2026-10-27
- [C++ 并发：共享白板、原子操作与内存序](concurrency.md) — 2026-10-27

## 系统编程

- [C++ Unix Domain Socket：把本机 IPC 做成一条文件路径](unix-domain-socket.md) — 2026-11-02

## 常见辨析

- [C++ 的 .h 与 .cpp，以及 .、-> 与 ::：五个符号，三套规则](header-vs-cpp-and-dot-vs-arrow.md) — 2026-12-02

## 建议阅读顺序

如果刚入门，先读「基础语法」：类型、控制流、指针与引用、STL。然后进入「面向对象」：按顺序读类与对象、封装与接口、继承的边界、虚函数、拷贝控制、运算符重载，把类型设计和对象语义连成一条线。有基础之后，再用「核心机制」深入 RAII 和移动语义，看智能指针如何把所有权写进类型；接着读异常安全，知道失败时栈展开如何清理资源；理解编译/链接之后，再看模板、lambda、STL 和并发这些建立在上述基础上的机制；有了并发和 RAII 的基础，再读 Unix Domain Socket，理解进程间如何把 fd、权限和消息边界交给内核管理。如果对 `.h`/`.cpp`、`.`/`->` 或 `::` 还有混淆，补读「常见辨析」。

```mermaid
flowchart LR
    Z["基础语法<br/>类型 / 控制流 / 指针引用 / STL"] --> A["RAII<br/>资源生命周期"]
    Z --> OOP["面向对象<br/>类 / 封装 / 继承<br/>虚函数 / 拷贝控制<br/>运算符重载"]
    OOP --> F["虚函数<br/>运行期分发"]
    A --> B["移动语义<br/>所有权转移"]
    B --> CC["拷贝控制<br/>Rule of 0/3/5 / 拷贝消除"]
    CC --> C["智能指针<br/>所有权表达"]
    A --> EX["异常安全<br/>栈展开 / noexcept"]
    B --> EX
    A --> D["编译与链接<br/>翻译单元 / ODR"]
    D --> E["模板与 Concepts<br/>编译期生成代码"]
    D --> L["Lambda 表达式<br/>闭包与捕获"]
    D --> F["虚函数<br/>运行期分发"]
    E --> G["STL 迭代器<br/>容器与失效规则"]
    F --> G
    L --> G
    C --> H["并发<br/>共享状态与同步"]
    G --> H
    EX --> H
    H --> I["Unix Domain Socket<br/>本机 IPC"]
```
