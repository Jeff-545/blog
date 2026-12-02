---
title: C# 类型体系详解
date: 2026-12-02
draft: false
categories:
  - DotNet
tags:
  - DotNet
  - CSharp
  - 类型系统
  - 泛型
description: 通过可运行的 C# 示例，讲解 object、class、record、struct、delegate、union 等常见类型，以及值与引用、可空性、类型转换、泛型和型变。
---

把一个变量赋给另一个变量，再通过第二个变量修改数据，第一个变量看到的值会变吗？为什么 `int?` 和 `string?` 都带问号，一个却有 `HasValue`，另一个没有？为什么 `object` 里装着整数 42 时，能拆箱成 `int`，却无法直接拆箱成 `long`？

这些问题都和类型有关。读 C# 代码时，可以先看三个地方：变量声明了什么类型，变量里保存的是值还是引用，当前操作需要哪种转换。下面的七段示例可分别放入启用了可空引用类型的 .NET 11 控制台项目的 `Program.cs`，用 `dotnet run` 运行。

```bash
dotnet new console -n TypeSystemDemo -f net11.0
cd TypeSystemDemo
```

## 类型如何约束代码

C# 是静态类型语言。编译器根据表达式的**编译时类型**判断可以访问哪些成员、适用哪些重载，以及能否赋值给目标变量。引用指向的对象还有一个**运行时类型**，它决定虚方法具体执行哪个实现，也可通过模式匹配或 `GetType()` 检查。空引用没有可读取的运行时对象。

```csharp
Notice notice = new EmailNotice();

Console.WriteLine(notice.Send());
Console.WriteLine(notice.GetType().Name);

if (notice is EmailNotice email)
{
    Console.WriteLine(email.Address);
}

public class Notice
{
    public virtual string Send() => "发送通知";
}

public sealed class EmailNotice : Notice
{
    public string Address => "ops@example.com";
    public override string Send() => "发送邮件";
}
```

```text
发送邮件
EmailNotice
ops@example.com
```

`notice` 的编译时类型是 `Notice`，所以可以调用 `Send()`，而 `Address` 需要先把对象识别为 `EmailNotice`。调用虚方法时，运行时发现该对象是 `EmailNotice`，于是执行它重写的版本。基类、派生类和接口之间的转换经常用到这一点。 [C# 类型体系](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/)

C# 的内置类型通常对应 .NET 类型。例如 `int` 是 `System.Int32` 的别名，`string` 是 `System.String` 的别名。C# 与其他 .NET 语言借助通用类型系统（CTS）共享类型定义和运行时语义。对于普通值类型，可以通过装箱把值交给接收 `object` 的 API。 [通用类型系统](https://learn.microsoft.com/en-us/dotnet/standard/base-types/common-type-system)

## 值类型和引用类型

| 类型类别 | 常见成员 | 普通赋值复制什么 |
| --- | --- | --- |
| 值类型 | `int`、`bool`、`decimal`、`enum`、`struct`、`record struct`、值元组、`Nullable<T>` | 复制值。结构体有引用类型字段时，字段里的引用也随值一起复制 |
| 引用类型 | `class`、`record class`、`string`、数组、委托。接口变量也通过引用访问实现对象 | 复制引用。两个变量可指向同一个对象 |
| 指针与函数指针 | `int*`、`delegate*<int, void>` | 属于 `unsafe` 代码涉及的类型，需按相应规则使用 |

```csharp
var firstPoint = new Point(2, 3);
var secondPoint = firstPoint;
secondPoint.X = 10;
Console.WriteLine($"坐标：{firstPoint.X}, {secondPoint.X}");

var firstCart = new Cart();
var secondCart = firstCart;
secondCart.Quantity = 10;
Console.WriteLine($"购物车：{firstCart.Quantity}, {secondCart.Quantity}");

var firstBatch = new Batch(new List<int> { 1 });
var secondBatch = firstBatch;
secondBatch.Items.Add(2);
Console.WriteLine($"批次条目数：{firstBatch.Items.Count}, {secondBatch.Items.Count}");

SetQuantity(firstCart);
Console.WriteLine($"方法调用后：{firstCart.Quantity}");

static void SetQuantity(Cart cart)
{
    cart.Quantity = 20;
    cart = new Cart { Quantity = 99 };
}

public record struct Point(int X, int Y);
public sealed class Cart
{
    public int Quantity { get; set; }
}

public readonly record struct Batch(List<int> Items);
```

```text
坐标：2, 10
购物车：10, 10
批次条目数：2, 2
方法调用后：20
```

- `Point` 赋值后有两份独立的字段值。
- 两个 `Cart` 变量持有指向同一对象的引用，因此都能看到数量修改。
- `Batch` 虽然是值类型，两份副本里的 `Items` 仍指向同一个列表。结构体的普通赋值是浅复制。
- 方法参数默认按值传递。对于 `Cart`，复制的是引用。方法可以通过该引用修改原对象，给局部参数 `cart` 重新赋值则只改变该参数。需要让方法重新设置调用方的变量时，可显式使用 `ref`。

值类型和引用类型描述的是**数据如何表示、赋值如何复制**。例如，类里的结构体字段可以随对象一起存储，数组里的结构体元素可以内联在数组中。不能仅凭“值类型”判断数据一定在栈上。 [C# 类型规范](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/types)

## var、object 和 dynamic

| 写法 | 编译器怎样处理 | 适用场景 |
| --- | --- | --- |
| `var count = 42` | 从初始化表达式推断变量类型是 `int`，之后仍按 `int` 检查 | 右侧已清楚表达类型的局部变量 |
| `object value = 42` | 变量的静态类型是 `object`，整数在这里装箱 | 接收不同类型的普通对象，再按约定检查 |
| `dynamic value = "C#"` | 涉及该表达式的成员绑定通常延迟到运行时 | COM 等确实需要动态绑定的边界 |

```csharp
var count = 42;
object stored = count;

if (stored is int number)
{
    Console.WriteLine(number + 1);
}

dynamic message = "C#";
int length = message.Length;
Console.WriteLine(length);
```

```text
43
2
```

如果把 `message` 的初始值换成整数，`message.Length` 仍能通过编译，运行时会因整数没有这个成员而报错。`object` 路径保留显式类型检查，适合像示例那样用 `is` 确认类型后再操作。 [C# dynamic 类型](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interop/using-type-dynamic)

## 隐式转换、显式转换与装箱

```csharp
int count = 42;
long widened = count;
int truncated = (int)12.9m;
object boxed = count;
long unboxedThenWidened = (int)boxed;

Console.WriteLine($"拓宽：{widened}");
Console.WriteLine($"截断：{truncated}");
Console.WriteLine($"拆箱后拓宽：{unboxedThenWidened}");

try
{
    _ = (long)boxed;
}
catch (InvalidCastException)
{
    Console.WriteLine("不能把装箱的 int 直接拆箱为 long");
}
```

```text
拓宽：42
截断：12
拆箱后拓宽：42
不能把装箱的 int 直接拆箱为 long
```

- **隐式数值转换**允许直接赋值，例如 `int` 到 `long`。某些隐式数值转换仍可能损失精度，例如 `long` 转 `double`。
- **显式数值转换**用强制转换语法表达，例如这里将 `12.9m` 转为 `int`，结果向零截断。对可能超出范围的整数转换，可用 `checked` 检查溢出。
- **引用转换**改变程序通过什么类型看待同一个对象。派生类可隐式转换为基类，向下转型没有把握时可先用 `is` 验证。
- **装箱与拆箱**在值和对象引用之间转换。将 `int` 赋给 `object` 会复制数值到装箱对象中。拆箱时需要匹配装箱的类型，然后才能进行下一步的数值转换。
- **解析**把文本解释为另一种值，例如从用户输入读取整数时用 `int.TryParse`。这是调用方法处理字符串。

例如，`List<int>` 可以通过强类型接口存取整数；把同样的整数加进 `List<object>` 则需要装箱。 [类型转换与装箱](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/conversions)

## 可空性与默认值

`int?` 是 `Nullable<int>` 的简写，有 `HasValue` 和 `Value`。`string?` 仍对应 `System.String`，问号用于表达允许空引用，编译器会根据赋值和分支判断来报告可能的空引用解引用。要让这些诊断生效，可在项目文件中设置 `<Nullable>enable</Nullable>`。 [可空引用类型](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/nullable-reference-types)

```csharp
int? stock = null;
string? warehouse = null;

Console.WriteLine($"库存已知：{stock.HasValue}");
Console.WriteLine($"仓库：{warehouse ?? "未指定"}");

stock = 0;
warehouse = "上海";

if (stock is int quantity)
{
    Console.WriteLine($"实际库存：{quantity}");
}

Console.WriteLine($"仓库名称长度：{warehouse?.Length ?? 0}");
string? defaultWarehouse = default;
Console.WriteLine($"默认值：{default(int)}, {default(bool)}, {defaultWarehouse is null}");
```

```text
库存已知：False
仓库：未指定
实际库存：0
仓库名称长度：2
默认值：0, False, True
```

“库存未知”和“库存为零”在业务上通常有不同含义，`int?` 可以直接表达这种差异。没有值时访问 `stock.Value` 会抛出 `InvalidOperationException`，可用模式匹配、`HasValue` 或 `??` 处理。

`default` 会产生某个类型的默认值。结构体的 `default` 将其各字段置为默认值，绕过显式的无参构造函数。局部变量仍须在读取前明确赋值。可空引用分析属于编译期检查，空值抑制运算符 `!` 只抑制相应警告，运行时不会自动加上空检查。 [C# 类型规范](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/types)

## 泛型、约束与型变

泛型用类型参数复用代码。`List<int>` 和 `List<string>` 都来自 `List<T>`，其元素和相关方法参数分别按各自类型检查。泛型约束告诉编译器，方法体可以依赖类型参数的哪些能力。

```csharp
var emails = new List<Email> { new("ops@example.com") };
IEnumerable<IMessage> readable = emails;
Action<IMessage> print = message => Console.WriteLine(message.Subject);
Action<Email> printEmail = print;

Console.WriteLine(FirstSubject(emails));

foreach (IMessage message in readable)
{
    Console.WriteLine(message.Subject);
}

printEmail(new Email("dev@example.com"));

static string FirstSubject<T>(IReadOnlyList<T> messages) where T : IMessage
    => messages.Count == 0 ? "没有消息" : messages[0].Subject;

public interface IMessage
{
    string Subject { get; }
}

public sealed record Email(string Address) : IMessage
{
    public string Subject => $"发给 {Address}";
}
```

```text
发给 ops@example.com
发给 ops@example.com
发给 dev@example.com
```

`where T : IMessage` 让方法可以访问 `Subject`，同时允许类或普通结构体实现该接口。其他常见约束有 `class`、`struct`、`notnull` 和 `new()`，分别表达对引用类型、非可空值类型、非空类型参数和公共无参构造函数的要求。违反 `notnull` 通常触发可空性警告。 [泛型类型参数约束](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)

**协变**允许把产生更具体类型的 `IEnumerable<Email>` 当作产生 `IMessage` 的序列。其类型参数声明为 `out T`。**逆变**允许把能接收任意 `IMessage` 的 `Action<IMessage>` 用在只传入 `Email` 的位置。其类型参数声明为 `in T`。

`List<Email>` 无法赋给 `List<IMessage>`，否则调用方就可能把另一种消息加进邮件列表。泛型型变适用于声明支持型变的接口和委托，也要求相应类型实参之间存在引用转换，因此 `IEnumerable<int>` 不能直接转成 `IEnumerable<object>`。 [泛型中的协变与逆变](https://learn.microsoft.com/en-us/dotnet/standard/generics/covariance-and-contravariance)

## 常用类型怎么选

```csharp
var line = new OrderLine("A100", 2);
var same = new OrderLine("A100", 2);
var updated = line with { Quantity = 3 };
(int ItemCount, OrderStatus Status) summary = (updated.Quantity, OrderStatus.Pending);

Func<OrderLine, int> quantityOf = item => item.Quantity;

Console.WriteLine($"值相等：{line == same}");
Console.WriteLine($"引用相同：{ReferenceEquals(line, same)}");
Console.WriteLine($"原数量：{quantityOf(line)}，新数量：{summary.ItemCount}");
Console.WriteLine($"状态：{summary.Status}");

public sealed record OrderLine(string Sku, int Quantity);
public enum OrderStatus { Pending, Completed, Cancelled }
```

```text
值相等：True
引用相同：False
原数量：2，新数量：3
状态：Pending
```

上例的 `record` 简写声明了引用类型，但编译器生成的相等性按成员值比较。`with` 生成副本后修改指定属性，副本中的引用成员仍是浅复制。值元组适合短距离传递多个结果，元素名有助于阅读，但不构成独立的运行时类型。 [Records](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record) · [值元组](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-tuples)

| 要表达什么 | 可以用什么 |
| --- | --- |
| 数量、金额、开关或文本 | `int`、`decimal`、`bool`、`string`。金额仍需明确币种和舍入规则 |
| 有独立身份、生命周期或复杂行为的实体 | `class`，例如购物车或订单 |
| 按内容比较的业务数据 | `record class`。需要小型值语义时，可考虑 `readonly record struct` |
| 固定的一组命名状态 | `enum`。外部输入仍需验证，因为枚举也可能持有未命名的底层整数值 |
| 多种实现共享的能力约定 | `interface`，例如 `IMessage` |
| 需要传递或保存的操作 | `delegate`，常见形式有 `Action<T>` 和 `Func<T, TResult>` |
| 一组固定长度的同类型元素 | 数组，例如 `int[]`。元素类型是值类型时，数组本身仍是引用类型 |
| 临时返回几个相关值 | 值元组，例如 `(int ItemCount, OrderStatus Status)` |
| 小范围内借用一段连续内存 | `Span<T>` 或 `ReadOnlySpan<T>`。它们是 `ref struct`，具有引用安全限制，例如不能装箱 |
| 多种互斥结果，且各结果携带不同数据 | C# 15 的 `union`，例如成功、库存不足和商品不存在 |

### 六种常见类型放在一起看

下面的示例把六种类型放到一个商品计价场景中。将代码放在目标框架为 `net11.0` 的项目里，可以看到 `object` 如何引用任意对象、`class` 如何表示有身份的实体、`record` 如何按数据比较、`struct` 如何保存小型值、`delegate` 如何表示可调用操作，以及 `union` 如何列出有限的输入形式。

```csharp
object value = new Product("咖啡", 32m);
if (value is Product product)
{
    Console.WriteLine($"商品：{product.Name}");
}

var customer = new Customer("C-001");
Console.WriteLine($"客户：{customer.Id}");

var firstPrice = new Product("咖啡", 32m);
var samePrice = new Product("咖啡", 32m);
Console.WriteLine($"商品数据相等：{firstPrice == samePrice}");

var point = new Point(3, 4);
var copiedPoint = point;
copiedPoint.X = 10;
Console.WriteLine($"结构体副本：{point.X}, {copiedPoint.X}");

DiscountPolicy discount = price => price * 0.9m;
Console.WriteLine($"折后价：{discount(firstPrice.Price):F2}");

ProductInput input = "咖啡";
string description = input switch
{
    int id => $"商品编号：{id}",
    string name => $"按名称查询：{name}",
    null => "没有查询条件",
};
Console.WriteLine(description);

public sealed class Customer(string id)
{
    public string Id { get; } = id;
}

public sealed record Product(string Name, decimal Price);

public struct Point(int x, int y)
{
    public int X = x;
    public int Y = y;
}

public delegate decimal DiscountPolicy(decimal price);

public union ProductInput(int, string);
```

```text
商品：咖啡
客户：C-001
商品数据相等：True
结构体副本：3, 10
折后价：28.80
按名称查询：咖啡
```

`object` 是大多数普通 .NET 类型都能转换到的基类类型。它扩大了变量可接收的范围，也意味着使用具体成员前要检查或转换实际类型。这里的对象是 `Product`，所以通过 `is` 模式匹配取回具体类型。受引用安全规则限制，`ref struct` 和指针不能装箱转换为 `object`。

`Customer` 用 `class` 表示有身份的客户实体，变量保存对象引用。`Product` 用 `record`（即 `record class`）表示数据模型，两个属性值相同的实例按内容比较。两者都是引用类型，但默认相等性语义不同。

`Point` 是 `struct`，赋值会复制字段值，所以修改 `copiedPoint` 不会改变 `point`。示例为了直观展示复制行为使用可变结构体；实际设计通常优先考虑小型、不可变的值类型，例如 `readonly record struct`。

`DiscountPolicy` 是委托类型，变量保存一个符合签名的可调用方法。这里用 lambda 创建折扣策略，再像调用方法一样传入价格。

`ProductInput` 是 C# 15 的联合类型，只能表示声明列出的 `int` 或 `string` 分支。模式匹配可以提取当前分支的值。联合声明生成的结构体也可能处于默认状态，因此示例包含 `null` 分支。

选类型时可以从调用方需要知道的信息出发。订单编号和数量虽然都可能存成整数，前者用于识别，后者用于计算。在类型、成员名和方法签名中表达这些区别，调用者就能从代码本身看懂更多约定。

延伸阅读：[C# 15 联合类型（Union Types）详解]({{< relref "CSharp-15-union-types.md" >}}) · [ref struct 类型](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/ref-struct)
