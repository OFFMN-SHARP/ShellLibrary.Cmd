# ShellLibrary.Cmd
一个用于 .NET 的声明式交互式 Shell 框架。通过简单的配置和命令注册，快速为应用程序嵌入功能完整的命令行界面。

## 快速开始使用
引用此命名空间
```csharp
using ShellLibrary.Cmd;
```

自定义shell
```csharp
var setting = MainLibrary.BuildShell.ShellSetting;
        setting.ShellName = "TutorialShell";
        setting.ShellVerion = "0.1";
        setting.ShellDescription = "ShellLibrary.Cmd 教程示例";
        setting.ShellWelcomeTemplate = true;
        setting.ShellTypwriterstyle = true;
        setting.ShellT = MainLibrary.ShellSetting.ShellTemplate.Empty;
```

