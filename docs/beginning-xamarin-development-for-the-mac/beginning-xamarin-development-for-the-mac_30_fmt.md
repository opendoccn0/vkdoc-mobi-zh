# 创建项目

我首先创建一个名为`HelloTV`的新tvOS项目。为此，我使用了Visual Studio新建项目对话框的tvOS选项卡中的新单视图应用（图9-2）。

![A453659_1_En_9_Fig2_HTML.jpg](img/A453659_1_En_9_Fig2_HTML.jpg)

图9-2. 创建tvOS项目

随后，Visual Studio会显示另一个屏幕，您可以在其中配置您的tvOS应用。基本上，您所执行的操作与为iOS和watchOS应用所做的非常相似。即，指定应用名称、组织标识符、团队和目标。在这里，我按图9-3所示配置了`HelloTV`应用，然后进入下一步，确认我的项目位置。

项目创建完成后，您很快会发现`HelloTV`应用的结构与iOS项目的组织方式相似。`HelloTV`应用的入口点在`Program`类（`Main.cs`文件）的静态`Main`方法中实现。此方法的默认实现使用`AppDelegate`类在运行时启动和管理tvOS应用的生命周期。`AppDelegate`派生自`UIApplicationDelegate`，与所有iOS应用中使用的完全相同。因此，处理tvOS应用相关事件的方式与在iOS应用中相同。基于此原因，具体的示例将省略。

![A453659_1_En_9_Fig3_HTML.jpg](img/A453659_1_En_9_Fig3_HTML.jpg)

图9-3. 项目配置