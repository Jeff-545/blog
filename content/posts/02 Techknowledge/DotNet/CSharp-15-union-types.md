---
title: C# 15 联合类型（Union Types）详解
date: 2026-12-02
draft: false
categories:
  - DotNet
tags:
  - DotNet
  - CSharp15
  - UnionTypes
  - 模式匹配
description: 通过配置值、库存预留、泛型查询结果和 JSON 示例，掌握 C# 15 联合类型的声明、隐式转换、模式匹配、穷尽性检查及默认值处理。
---

库存预留接口可以有三种业务结果：预留成功、商品不存在、库存不足。如果返回一个 `bool`，调用方还得从其他字段判断失败原因。如果返回 `object`，调用方很难仅凭方法签名知道有哪些结果。

C# 15 的 **联合类型（Union Type）** 可以把这些结果直接写进类型定义。一个联合值在有内容时持有一个分支值，每个分支可以携带自己的数据。调用方通过模式匹配取得数据，编译器也能检查 `switch` 表达式是否覆盖了已声明的分支。

## 运行环境

使用 .NET 11 SDK 创建控制台项目。目标框架 `net11.0` 默认使用 C# 15，无需设置 `LangVersion` 为 `preview`。以下四段完整示例可以分别替换项目中的 `Program.cs`，然后运行 `dotnet run`。 [C# 15 新增功能](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15)

```bash
dotnet new console -n UnionDemo -f net11.0
cd UnionDemo
```

## 定义联合类型

假设一项配置可以是整数、开关或文本。可以在 `SettingValue.cs` 中用一行代码定义联合类型。

```csharp
public union SettingValue(int, bool, string);
```

`union` 是声明关键字，`SettingValue` 是类型名。圆括号列出允许的分支类型（case types），这里是 `int`、`bool` 和 `string`。每个有内容的 `SettingValue` 实例只保存其中一种类型的值，例如 `30`、`true` 或 `"automatic"`。 [C# 联合类型声明](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union#union-declarations)

## 创建联合值并读取分支

下面的完整示例将声明放在 `Program.cs` 末尾，方便整段复制运行。若已将声明放入 `SettingValue.cs`，复制时省略末尾的重复声明。

```csharp
SettingValue[] settings = [30, true, "automatic", default];

foreach (SettingValue setting in settings)
{
    Console.WriteLine(Describe(setting));
}

if (settings[0] is int seconds)
{
    Console.WriteLine($"读取整数：{seconds}");
}

static string Describe(SettingValue setting) => setting switch
{
    int number => $"整数：{number}",
    bool enabled => $"开关：{enabled}",
    string text => $"文本：{text}",
    null => "未设置",
};

public union SettingValue(int, bool, string);
```

```text
整数：30
开关：True
文本：automatic
未设置
读取整数：30
```

从分支类型到联合类型存在隐式联合转换。因此，`SettingValue timeout = 30;` 会调用对应的构造函数。反过来，可以用 `timeout is int seconds` 读取整数分支。把一个不适用的值（如 `DateTime.Today`）赋给 `SettingValue` 会产生编译错误。如果源值同时适用多个分支，而且编译器无法选出更合适的分支，转换也会报错。 [C# 联合类型参考](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union)

`switch` 中的 `int number` 对联合内部的值进行类型检查并提取数据。带类型的属性模式，如 `OutOfStock { Available: 0 }`，可以继续检查分支值的属性。省略类型的属性模式，如 `{ Value: null }`，访问的是联合实例自己的属性。 [联合类型的模式匹配](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union#union-pattern-matching)

## 用联合类型表达库存预留结果

每种结果需要的数据不同。成功时要返回预留编号和数量，商品不存在时只需要商品编码，库存不足时还需要剩余库存。为三种结果分别定义 `record`，然后用 `union` 把它们组合成方法的返回类型。

```csharp
Console.WriteLine(Describe(Reserve("A100", 2)));
Console.WriteLine(Describe(Reserve("A100", 8)));
Console.WriteLine(Describe(Reserve("B200", 1)));

static ReservationResult Reserve(string sku, int quantity)
{
    ArgumentOutOfRangeException.ThrowIfNegativeOrZero(quantity);

    if (sku != "A100")
    {
        return new ProductNotFound(sku);
    }

    const int available = 5;
    if (quantity > available)
    {
        return new OutOfStock(sku, available);
    }

    return new Reserved("R-001", quantity);
}

static string Describe(ReservationResult result) => result switch
{
    Reserved reserved => $"预留成功：{reserved.Id}，数量 {reserved.Quantity}",
    ProductNotFound missing => $"商品不存在：{missing.Sku}",
    OutOfStock stock => $"库存不足：{stock.Sku}，可用 {stock.Available} 件",
    null => throw new InvalidOperationException("库存预留结果未初始化。"),
};

public sealed record Reserved(string Id, int Quantity);
public sealed record ProductNotFound(string Sku);
public sealed record OutOfStock(string Sku, int Available);
public union ReservationResult(Reserved, ProductNotFound, OutOfStock);
```

```text
预留成功：R-001，数量 2
库存不足：A100，可用 5 件
商品不存在：B200
```

示例用固定库存演示方法的返回契约。业务上可预期的结果由不同分支表达，调用方传入零或负数则仍由参数异常报告。

### 新增分支时，编译器如何提醒调用方

假设后续增加“商品停售”结果。可以加一个 `Discontinued(string Sku)` 记录类型，并把它加到 `ReservationResult` 的分支列表。即使还没改动 `Reserve` 的方法体，原来的 `Describe` 也会收到 `CS8509`，因为 `switch` 表达式漏掉了新分支。将警告视为错误的项目可在构建阶段拦住这类遗漏。 [联合类型的穷尽性检查](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union#union-exhaustiveness)

如果原来用了 `_ => "其他结果"`，新增的类型会被这个分支接住，编译器便不会提醒。遇到 `when` 守卫也要留意覆盖范围。例如，`OutOfStock stock when stock.Available == 0` 只处理完全无库存的情况，还要覆盖有库存但数量不足的情况。

## 处理 default 和 null

`union` 关键字声明的类型由编译器生成为结构体。即使所有分支都声明为非空，`default(ReservationResult)` 的内部 `Value` 仍是 `null`。结构体字段、数组元素在尚未赋值时，也可能处于这个状态。

直接对结构体联合写 `result is null`，检查的是内部有没有非空值。对于可空联合 `ReservationResult?`，外层没有值或内部 `Value` 为 `null` 都能匹配 `null`。当分支都声明为非空时，省略 `null` 分支可能不产生编译警告，但实际收到默认值时，`switch` 表达式仍可能抛出 `SwitchExpressionException`。上面的配置示例把它当成“未设置”，库存示例则将它视为初始化错误。 [联合类型的默认值与可空性](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union#nullability)

## 用泛型联合复用成功与失败模型

如果多种查询都需要表达“成功返回数据”或“失败返回原因”，可以把数据类型做成泛型参数。给成功和失败分别定义包装类型，即便业务数据也是字符串，调用方依然可以清楚区分返回的是查询结果还是错误说明。

```csharp
LookupResult<string> found = new Found<string>("上海仓库");
LookupResult<string> missing = new LookupError("WAREHOUSE_NOT_FOUND", "仓库不存在");
LookupResult<int> available = new Found<int>(12);

Console.WriteLine(Describe(found));
Console.WriteLine(Describe(missing));
Console.WriteLine(Describe(available));

static string Describe<T>(LookupResult<T> result) => result switch
{
    Found<T> found => $"查询成功：{found.Data}",
    LookupError error => $"查询失败：{error.Code}，{error.Message}",
    null => "查询结果未初始化",
};

public sealed record Found<T>(T Data);
public sealed record LookupError(string Code, string Message);
public union LookupResult<T>(Found<T>, LookupError);
```

```text
查询成功：上海仓库
查询失败：WAREHOUSE_NOT_FOUND，仓库不存在
查询成功：12
```

泛型联合还可以声明类型约束、属性和方法。上例将业务数据存在 `Found<T>.Data` 中，`Found<T>` 本身是联合的成功分支。若业务允许 `Data` 为空，可以用 `LookupResult<string?>` 表达，成功携带空数据和联合自身未初始化仍是两种情形。 [Microsoft Learn 联合类型教程](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/tutorials/unions)

## 使用 System.Text.Json 序列化

.NET 11 的 `System.Text.Json` 可以序列化联合类型。下面的两个分支分别是 JSON 数字和字符串，默认选项可以通过 JSON 标记类型区分它们。

```csharp
using System.Text.Json;

ImportCell count = 42;
ImportCell label = "pending";

foreach (ImportCell cell in new[] { count, label })
{
    string json = JsonSerializer.Serialize(cell);
    ImportCell restored = JsonSerializer.Deserialize<ImportCell>(json);

    Console.WriteLine(json);
    Console.WriteLine(restored switch
    {
        int number => $"读取整数：{number}",
        string text => $"读取文本：{text}",
        null => "读取到空值",
    });
}

public union ImportCell(int, string);
```

```text
42
读取整数：42
"pending"
读取文本：pending
```

默认输出直接使用分支值的 JSON 形式，只有 `42` 或 `"pending"`，没有附加分支类型字段。库存示例的三个分支都会写成 JSON 对象，仅凭对象标记无法选出对应类型。此时可评估按属性名区分的结构分类器、自定义分类器或带显式类型标记的传输模型。修改对外 API 的返回类型时，需要把序列化与反序列化一起验证。 [System.Text.Json 的联合类型支持](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/union-types)

## 实现成本与适用场景

编译器为 `union` 声明生成结构体、分支构造函数和 `Value` 属性，内部用 `object?` 保存内容。因此，存入 `int`、`bool` 或自定义值类型时会装箱。在批量处理、频繁解析等性能敏感路径中，可以先测量分配开销，再决定是否手写带 `[Union]` 标记的类型。自定义联合可以使用强类型字段存储值，并提供 `TryGetValue` 和 `HasValue` 供编译器在对应模式中使用。要避免装箱，还需留意直接读取 `object?` 类型的 `Value` 属性时的实现。 [自定义联合类型](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union#custom-union-types)

| 需要表达的内容 | 合适的建模方式 |
| --- | --- |
| 若干固定状态，各状态只需要一个名字 | `enum`，例如订单的待处理、已完成、已关闭 |
| 若干明确分支，每个分支携带不同的数据 | `union`，例如库存预留结果或配置值 |
| 多个类型共享基类成员，并在各自类型中实现行为 | 类层次结构。分支需要限定在声明程序集时，可以考虑 C# 15 的闭合层次结构（closed hierarchy） |
| 任意对象都允许进入，类型由调用方自行验证 | `object`，例如通用诊断记录中的附加数据 |

在设计方法签名时，可以先问两个问题：调用方需要区分哪些结果？每种结果需要哪些数据？当答案能列成一组明确的分支时，联合类型可以把这份约定直接放进代码里。
