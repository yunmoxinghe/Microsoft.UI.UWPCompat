# Microsoft.UI.UWPCompat

一个为 UWP 应用程序提供 WinUI 3 API 兼容层的库。

## 项目简介

此项目旨在帮助开发者**同时开发 UWP 和 WinUI 3 应用**，通过在 UWP 中提供 WinUI 3 的 API 兼容层，让开发者可以使用 **WinUI 语法**编写代码，同时支持两个平台。

### 核心理念

- 📝 **统一语法**：使用 WinUI 3 的现代 API 语法
- 🔄 **双平台支持**：一套代码，同时运行在 UWP 和 WinUI 3


## 目标框架

- .NET 10.0
- Windows 10.0.26100.0
- 最低支持版本：Windows 10.0.17763.0

## 特性

- ✅ 启用可空引用类型
- ✅ AOT 兼容
- ✅ 禁用运行时封送

## 安装

```bash
dotnet add package Microsoft.UI.UWPCompat
```

## 使用场景

### 场景 1：在 UWP 项目中使用 WinUI 语法

```csharp
// 在 UWP 项目中，使用 WinUI 3 的命名空间和 API
using Microsoft.UI.Xaml.Controls;

// 这些 API 会被兼容层转换为 UWP 的对应实现
var button = new Button { Content = "Click me" };
```

### 场景 2：跨平台开发

```csharp
// 同一份代码，既可以在 UWP 中运行，也可以在 WinUI 3 中运行
#if WINDOWS_UWP
    // UWP 中通过兼容层使用 WinUI 语法
    using Microsoft.UI.Xaml;
#else
    // WinUI 3 中直接使用原生 API
    using Microsoft.UI.Xaml;
#endif
```

## 工作原理

此库在 UWP 中提供了 `Microsoft.UI` 命名空间下的类型定义，这些类型会映射到 UWP 的原生 `Windows.UI` API，使得开发者可以：

1. 在 UWP 项目中引用此库
2. 使用 WinUI 3 的 API 语法编写代码
3. 编译时自动转换为 UWP 的对应实现
4. 代码可以无缝迁移到 WinUI 3

## 贡献

欢迎提交 Issue 和 Pull Request。

## 许可证

[在此添加许可证信息]
