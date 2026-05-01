# Visual Studio 2017 到 2015 项目迁移指南

## 项目信息
- **项目名称**: KeppyMIDIConverter
- **当前版本**: Visual Studio 2017 (.NET Framework 4.8)
- **目标版本**: Visual Studio 2015 (.NET Framework 4.5.2)

## 迁移步骤概述

### 第一阶段：项目文件修改
1. 修改 .sln 文件格式版本
2. 修改 .csproj 项目文件
3. 调整 .NET Framework 版本
4. 更新 NuGet 包兼容性

### 第二阶段：代码兼容性调整
1. C# 语言特性检查
2. API 兼容性验证
3. 移除 VS2017 特有功能

### 第三阶段：测试和验证
1. 编译测试
2. 功能测试
3. 性能验证

---

## 详细迁移步骤

### 1. 修改解决方案文件 (.sln)

**修改前 (VS2017):**
```
Microsoft Visual Studio Solution File, Format Version 12.00
# Visual Studio 15
VisualStudioVersion = 15.0.27130.2036
```

**修改后 (VS2015):**
```
Microsoft Visual Studio Solution File, Format Version 12.00
# Visual Studio 14
VisualStudioVersion = 14.0.25420.1
```

### 2. 修改项目文件 (.csproj)

#### 2.1 修改 ToolsVersion
**修改前:**
```xml
<Project ToolsVersion="15.0" ...>
```

**修改后:**
```xml
<Project ToolsVersion="14.0" ...>
```

#### 2.2 修改 .NET Framework 版本
**修改前:**
```xml
<TargetFrameworkVersion>v4.8</TargetFrameworkVersion>
```

**修改后:**
```xml
<TargetFrameworkVersion>v4.5.2</TargetFrameworkVersion>
```

### 3. 修改 App.config

**修改前:**
```xml
<supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.8"/>
```

**修改后:**
```xml
<supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5.2"/>
```

### 4. NuGet 包兼容性调整

需要确保所有 NuGet 包与 .NET Framework 4.5.2 兼容。

#### 4.1 需要保留的包:
- WindowsAPICodePack 1.1.2 ✓
- System.Runtime.InteropServices.RuntimeInformation 4.3.0 ✓
- 其他 System.* 包 (4.3.0) ✓

#### 4.2 可能需要调整的包:
- Resource.Embedder 2.1.1 - 需要验证 VS2015 兼容性
- System.Net.Http 4.3.0 - 建议降级到 4.0.0 以避免安全问题
- System.Text.RegularExpressions - 建议使用稳定版本

### 5. C# 语言特性兼容性

#### 5.1 VS2015 支持的 C# 版本: C# 6.0

**可用的 C# 6.0 特性:**
- ✓ 自动属性初始化器
- ✓ 表达式-bodied 函数
- ✓ null-conditional 运算符 (?.)
- ✓ 字符串插值 ($)
- ✓ nameof 表达式
- ✓ 异常过滤器
- ✓ using static
- ✓ 字典初始化器

#### 5.2 VS2017 引入的特性 (不可用):
- ✗ 模式匹配 (C# 7.0)
- ✗ 元组 (C# 7.0)
- ✗ 局部函数 (C# 7.0)
- ✗ ref 返回和局部变量 (C# 7.0)
- ✗ 默认字面量 (C# 7.1)
- ✗ 异步 Main (C# 7.1)

### 6. 需要检查的代码点

#### 6.1 已优化的代码 (需要保持):
- Languages.cs 使用 null-conditional 运算符 (?.) - ✓ 兼容 C# 6.0
- string 小写命名 - ✓ 兼容
- 异步方法 - 需要验证不使用 C# 7.0+ 特性

#### 6.2 潜在问题区域:
- 检查是否有模式匹配代码
- 检查是否有元组使用
- 检查是否有局部函数定义

### 7. 编译和构建设置

#### 7.1 VS2015 项目配置:
```xml
<PropertyGroup Condition="'$(Configuration)|$(Platform)' == 'Release|x86'">
  <DebugSymbols>true</DebugSymbols>
  <OutputPath>bin\x86\</OutputPath>
  <DefineConstants>KMC32</DefineConstants>
  <Optimize>true</Optimize>
  <DebugType>full</DebugType>
  <PlatformTarget>x86</PlatformTarget>
  <ErrorReport>prompt</ErrorReport>
  <CodeAnalysisRuleSet>MinimumRecommendedRules.ruleset</CodeAnalysisRuleSet>
  <Prefer32Bit>true</Prefer32Bit>
  <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
</PropertyGroup>
```

#### 7.2 后构建事件 (保持不变):
```xml
<PostBuildEvent>
  if $(PlatformName) == x86 call "$(DevEnvDir)..\tools\vsdevcmd.bat"
  if $(PlatformName) == x86 editbin /LARGEADDRESSAWARE "$(TargetPath)"
</PostBuildEvent>
```

**注意**: 需要确保 VS2015 安装了 editbin 工具 (随 Visual C++ 安装)

### 8. 程序集重定向

App.config 中的程序集重定向需要保持:
```xml
<dependentAssembly>
  <assemblyIdentity name="System.Collections.Immutable" 
                    publicKeyToken="b03f5f7f11d50a3a" 
                    culture="neutral"/>
  <bindingRedirect oldVersion="0.0.0.0-1.2.2.0" newVersion="1.2.2.0"/>
</dependentAssembly>
```

### 9. 清单文件 (app.manifest)

检查 app.manifest 文件，确保不包含 VS2017 特有的设置。

### 10. Fody/Costura 配置

如果使用 Costura.Fody 进行程序集嵌入，需要验证:
- FodyWeavers.xml 配置
- VS2015 的 MSBuild 扩展支持

---

## 迁移后的验证清单

### 编译验证
- [ ] 在 VS2015 中打开解决方案
- [ ] 清理解决方案
- [ ] 重新生成解决方案 (Release|x86)
- [ ] 重新生成解决方案 (Release|x64)
- [ ] 检查是否有编译错误
- [ ] 检查是否有编译警告

### 功能验证
- [ ] 启动应用程序
- [ ] 验证界面显示为简体中文
- [ ] 测试 MIDI 文件导入
- [ ] 测试音源加载
- [ ] 测试音频转换功能
- [ ] 测试预览播放
- [ ] 验证所有对话框和窗口

### 性能验证
- [ ] 启动时间对比
- [ ] 内存使用对比
- [ ] CPU 使用率对比
- [ ] 大型 MIDI 文件处理测试

---

## 常见问题和解决方案

### 问题 1: "The project file is not compatible"
**解决方案**: 
- 确保修改了 ToolsVersion 为 14.0
- 确保 VisualStudioVersion 设置为 14.0.25420.1

### 问题 2: "The referenced component could not be found"
**解决方案**:
- 重新安装 NuGet 包
- 检查 .NET Framework 4.5.2 是否安装
- 清理并重新生成

### 问题 3: "C# 7.0 feature is not available"
**解决方案**:
- 检查代码中的 C# 7.0+ 特性
- 使用 C# 6.0 兼容的语法重写

### 问题 4: "editbin 命令失败"
**解决方案**:
- 安装 Visual C++ 组件
- 或者移除后构建事件中的 editbin 命令

### 问题 5: NuGet 包还原失败
**解决方案**:
```powershell
# 在包管理器控制台执行
Update-Package -reinstall
# 或
nuget restore KeppyMIDIConverter.sln
```

---

## 性能优化建议

### 1. 针对 VS2015 的优化
- 启用"优选 32 位"选项
- 使用完整调试信息 (PDB)
- 优化代码生成设置

### 2. .NET Framework 4.5.2 优化
- 使用异步 I/O 操作
- 优化垃圾回收 (已在 App.config 中启用)
- 使用并行 LINQ (PLINQ)

### 3. 内存管理
- 保持 `gcAllowVeryLargeObjects` 启用
- 使用对象池减少 GC 压力
- 及时释放未托管资源

---

## 回滚方案

如果迁移后遇到问题，可以:

1. 使用 Git 恢复到迁移前的版本:
```bash
git checkout <commit-before-migration>
```

2. 保留两个版本的解决方案文件:
- KeppyMIDIConverter-VS2015.sln
- KeppyMIDIConverter-VS2017.sln

3. 使用条件编译:
```csharp
#if VS2015
// VS2015 特定代码
#else
// VS2017 特定代码
#endif
```

---

## 迁移完成后的后续步骤

1. **更新文档**: 更新 README.md 和开发文档
2. **版本控制**: 创建新的分支标记 (如 vs2015-compatible)
3. **持续集成**: 更新 CI/CD 配置以支持 VS2015
4. **团队沟通**: 通知团队成员关于版本变更

---

## 技术支持和资源

### 官方文档
- [Visual Studio 2015 兼容性](https://docs.microsoft.com/en-us/visualstudio/productinfo/vs2015-compatibility)
- [.NET Framework 4.5.2 迁移指南](https://docs.microsoft.com/en-us/dotnet/framework/migration-guide/)
- [C# 6.0 新特性](https://docs.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-6)

### 社区资源
- Stack Overflow: [visual-studio-2015] 标签
- MSDN Forums: Visual Studio 2015 论坛

---

**迁移日期**: 2026-04-25
**迁移负责人**: [待填写]
**测试状态**: [待测试]
