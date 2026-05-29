# 十六、定制 Android Studio

Android Studio 所基于的 IntelliJ IDEA 已经发展了很多年。这种演变的一部分是随着每个软件版本而激增的许多定制特性。这些众多的可定制特性，加上数百个第三方插件，使得 IntelliJ，以及现在的 Android Studio，成为市场上最可定制、最灵活的 IDE 之一。事实上，几乎所有你能想到的在 IDE 中定制的东西都很有可能在 Android Studio 中定制。Android Studio 中的可定制功能如此之多，以至于我们无法一一涵盖。在本书中，我们已经讨论了 Android Studio 的一些最重要的可定制功能，包括工具按钮和默认布局（第二章），以及实时模板、代码生成和代码样式（第三章）。

本章展示了那些我们认为对 Android 开发者最有用的可定制特性的平衡。为了利用 Android Studio 中的可定制功能，您应该熟悉设置键盘快捷命令（`Ctrl+Alt+S` | `Cmd+逗号`）。此操作也可从主菜单的“文件”“➤设置”中找到（如果您使用的是 Mac，请选择“文件”“➤偏好设置”）。键盘快捷键和菜单操作都会激活“设置”对话框。

在设置对话框中，你可以找到 Android Studio 中大多数可定制的特性，我们将在本章中向你展示如何导航它的许多标签和子面板。当我们讨论设置对话框的功能时，请参考图 16-1。左窗格包含可定制功能的列表。该列表分为两部分：项目设置和 IDE 设置。您对前者中的项目所做的任何更改可能会应用于您当前的项目或所有项目，而您对后者所做的任何更改将应用于现在和将来的所有项目。“设置”对话框的左上角还包含一个过滤栏。当您在过滤栏中键入文本时，下面的列表将只显示与文本匹配的条目。

![A978-1-4302-6602-0_16_Fig1_HTML.jpg](img/A978-1-4302-6602-0_16_Fig1_HTML.jpg)

图 16-1。The Settings dialog box showing Java ➤ Code Generation

## 代码风格

尽管第三章提到了代码风格，我们还是会在这里更详细地讨论这个重要的话题。通过按 `Ctrl+Alt+S` | `Cmd+逗号` 激活设置对话框。在左窗格中切换打开代码样式目录，并选择 Java。然后在右窗格中选择代码生成选项卡。

如果您按照第三章中的步骤操作，您应该在字段和静态字段文本区域看到小写的 `m` 和 `s`。如果您没有看到这些字母，请现在将它们键入各自的字段中。假设您遵循 Android 中的命名约定，即命名您的类成员时以 `m`（代表成员—例如，`mCurrencies`）或 `s`（代表静态成员—例如，`sName`）为前缀，这些前缀允许 Android Studio 在您自动生成 getters、setters、constructors 和其他代码时生成有意义的方法名。我们强烈建议您遵循这个命名约定；因此，这个特殊的设置是您可以设置的最重要的设置之一。

选择位于代码生成页签左侧的排列页签，如图 16-3 所示。“排列”选项卡的作用是对源文件中的代码元素进行排序。Java 软件开发人员希望成员声明首先出现，然后是构造函数，然后是方法，最后是内部类，依此类推。“排列”选项卡允许您设置代码元素的顺序。作为一名软件开发人员，你应该维护一个整洁有序的代码库。然而，您不需要关心以正确的顺序插入代码元素，因为 Android Studio 会自动为您重新排列它们。若要应用排列设置，请键入 `Ctrl+Alt+L` | `Cmd+Alt+L`，并确保选中“重新排列条目”复选框。然后点击运行，如图 16-2 所示。生成的源文件元素将根据您在“排列”标签中选择的顺序重新排列。您也可以通过从主菜单中选择代码➤重排代码来执行相同的功能。

![A978-1-4302-6602-0_16_Fig3_HTML.jpg](img/A978-1-4302-6602-0_16_Fig3_HTML.jpg)

图 16-3。Reformat Code dialog box with Rearrange Entries selected

![A978-1-4302-6602-0_16_Fig2_HTML.jpg](img/A978-1-4302-6602-0_16_Fig2_HTML.jpg)

图 16-2。The Settings dialog box showing Java ➤ Arrangement

选择包装和支撑标签，如图 16-4 所示。此选项卡的目的是允许您设置代码包装的方式和时间。关于包装 Java 代码，没有一成不变的规则。我们更喜欢在代码块的第一个语句的末尾看到左花括号，而其他人更喜欢垂直对齐的左花括号和右花括号的对称性。如果你是喜欢对齐花括号的人，你可以在图 16-4 中突出显示的括号放置部分改变这个设置（以及许多其他设置），只需将设置从行尾改为下一行。当您更改设置时，请注意右边子面板上的示例代码是如何变化的，以反映这些设置。

![A978-1-4302-6602-0_16_Fig4_HTML.jpg](img/A978-1-4302-6602-0_16_Fig4_HTML.jpg)

图 16-4。The Settings dialog box showing Java ➤ Wrapping and Braces

花点时间探索代码样式➤ Java 窗格的其他选项卡，并根据您自己的偏好定制代码样式。您不仅可以对 Java 应用代码样式更改，还可以对 HTML、Groovy 和 XML 的代码样式应用类似的更改。XML 设置对 Android 布局特别有用。对代码样式设置感到满意后，可以通过单击位于代码样式窗格顶部的管理按钮来保存它们。在出现的名为代码风格模式的对话框中，如图 16-5 所示，点击另存为按钮，给你的代码风格起一个名字，如 `android1`。如果将代码样式更改应用于默认方案，这些设置将成为所有项目的默认设置。如果您将代码样式的更改应用到项目方案中，那么只有当前项目会受到影响。如你所见，Android Studio 在配置代码风格时给了你很大的灵活性。

![A978-1-4302-6602-0_16_Fig5_HTML.jpg](img/A978-1-4302-6602-0_16_Fig5_HTML.jpg)

图 16-5。The Code Style Schemes dialog box enables you to save your code styles

## 外观、颜色和字体

许多程序员喜欢反转 IDE 的颜色主题，使背景为深色。有证据表明反转（深色背景）的颜色主题可以减少眼睛疲劳，但是需要一段时间来适应反转的主题，特别是如果你已经在白色背景上写了一段时间的代码。Android Studio 附带了三个预打包的主题：IntelliJ、Darcula 和 Windows。IntelliJ 是默认的浅色背景主题；Darcula 是暗背景主题；而 Windows 是复古的 Windows 主题。你也可以从 [`ideacolorthemes.org`](http://ideacolorthemes.org) 下载更多的主题。

通过调用 `Ctrl+Alt+S` | `Cmd+逗号` 打开设置对话框。在过滤器栏中键入 `appearance`，并在列表中选择外观的第一个实例。将主题字段更改为 Darcula。然后点击应用和确定，如图 16-6 所示。Android Studio 将请求重启自己，您应该允许。一旦 Android Studio 重启，你的 IDE 应该类似于图 16-7。

![A978-1-4302-6602-0_16_Fig7_HTML.jpg](img/A978-1-4302-6602-0_16_Fig7_HTML.jpg)

图 16-7。The Android Studio IDE with the Darcula theme applied

![A978-1-4302-6602-0_16_Fig6_HTML.jpg](img/A978-1-4302-6602-0_16_Fig6_HTML.jpg)

图 16-6。Settings dialog box with Appearance Theme set to Darcula

使用 Android Studio 自带的预打包主题是改变颜色主题最简单的方法，但是如果你倾向于进一步定制颜色和字体，你可以通过调整编辑器➤颜色和字体下的设置来实现，如图 16-8 所示。如果您想保存您的新配色方案，您可以通过单击另存为按钮并为您的配色方案命名来完成。

![A978-1-4302-6602-0_16_Fig8_HTML.jpg](img/A978-1-4302-6602-0_16_Fig8_HTML.jpg)

图 16-8。Settings ➤ Colors and Fonts ➤ Java

## 键盘映射

如果您对任何键盘快捷键不确定，您可以通过导航到“帮助➤默认键盘映射参考”来参考快速参考。该命令在位于 JetBrains 服务器上的浏览器中打开一个 PDF 文件。

如果您想修改默认的键映射，您可以通过激活设置对话框（`Ctrl+Alt+S` | `Cmd+逗号`）然后在过滤栏中键入键映射来完成。按键映射条目按菜单组织，如图 16-9 所示。在开始自定义键映射之前，单击子面板顶部的复制按钮，将默认的所有键映射设置复制到一个新的键映射模式中，现在您可以随意命名该模式。双击任何条目都可以让您修改或添加任何您喜欢的键盘或鼠标快捷键，只要这些新命令不与任何现有命令冲突。如果您经常使用某些没有快捷键的命令，请为它们创建一个键盘或鼠标快捷键。

![A978-1-4302-6602-0_16_Fig9_HTML.jpg](img/A978-1-4302-6602-0_16_Fig9_HTML.jpg)

图 16-9。From Settings ➤ Keymap, double-click entries to modify or create keyboard shortcuts

## 宏指令

当您考虑前面的“Keymap”一节中提供的现有命令时，您可能想知道是否有一种方法可以自定义命令本身，而不仅仅是激活该命令的键盘或鼠标快捷键。嗯，有——它叫做宏。宏让你有机会在 Android Studio 中记录任何事件或事件序列，并随意回放。

让我们创建一个发出 `Monkey` 命令的宏。通过单击 IDE 底部空白处的“终端工具”按钮，打开一个终端会话。导航到编辑➤宏➤开始宏记录。在终端会话中键入 `ADB shell monkey–v 2000`。沿着状态栏的右下角，您会看到一个绿色的消息框，上面写着“宏记录已开始”，如图 16-10 所示。单击左侧的红色停止按钮。在弹出的对话框中，输入 `monkey`，点击 OK，如图 16-11 所示。您现在可以通过导航到编辑➤宏➤猴子选择这个宏。您还可以按照上一节中的说明为该宏指定键盘或鼠标快捷键。

![A978-1-4302-6602-0_16_Fig11_HTML.jpg](img/A978-1-4302-6602-0_16_Fig11_HTML.jpg)

图 16-11。Enter monkey as the macro name

![A978-1-4302-6602-0_16_Fig10_HTML.jpg](img/A978-1-4302-6602-0_16_Fig10_HTML.jpg)

图 16-10。Macro recording status in the status bar

## 文件和代码模板

文件和代码模板对于创建经常使用的文件或代码块非常有用。每当您在 Android Studio 中创建新的活动时，都会使用一个文件模板来生成代码。在本节中，您将基于您在第九章中完成的代码创建您自己的名为 `CurrencyLayout` 的定制代码模板。

通过按 `Ctrl+Alt+S` | `Cmd+逗号` 激活设置对话框。在过滤栏中键入文件和代码模板。单击模板选项卡，然后单击文件和代码模板子面板顶部的绿色加号箭头。将清单 9-1 (在第九章的中)中的代码复制并粘贴到右边的子面板中，或者如果你正在阅读这本书的印刷版，将清单 9-1 中的代码键入到右边的子面板中，如图 16-12 所示。在 Name 字段中将模板命名为 `CurrencyLayout`，并在 Extension 字段中键入 `xml`。Description 字段描述了如何在文件和代码模板中使用变量，尽管在这个简单的例子中我们不会使用任何变量。单击应用，然后单击确定。在项目工具窗口中，右击 `res/layout` 目录，选择【新➤当前布局】，如图 16-13 所示。在出现的对话框中，将文件命名为 `activity_currency`，然后单击 OK。Android Studio 将为您生成一个名为 `activity_currency.xml` 的新 XML 布局文件，其中包含您在文件模板定义中使用的代码。`CurrencyLayout` 文件模板提供了一个很好的框架，从中我们可以创建全新的 XML 布局。您不局限于 XML 文件；您也可以轻松地为 Java 或 HTML 文件创建文件模板。

![A978-1-4302-6602-0_16_Fig13_HTML.jpg](img/A978-1-4302-6602-0_16_Fig13_HTML.jpg)

图 16-13。Right-click the res/layout directory and choose New ➤ CurrencyLayout

![A978-1-4302-6602-0_16_Fig12_HTML.jpg](img/A978-1-4302-6602-0_16_Fig12_HTML.jpg)

图 16-12。From Settings ➤ File and Code Templates, create the CurrencyLayout file template

## 菜单和工具栏

Android Studio 中很少有超出定制的内容。如果你不喜欢菜单和工具栏，你也可以修改它们。在本节中，您将向 Analyze 菜单添加 `Monkey` 命令。

通过按 `Ctrl+Alt+S` | `Cmd+逗号` 激活设置对话框。在筛选器栏中键入菜单和工具栏，并在列表中选择菜单和工具栏项目。从主菜单中，选择分析➤分析操作以切换打开目录。选择分析模块依赖，点击添加后按钮，如图 16-14 所示。在出现的对话框中，导航到所有操作➤主菜单➤编辑➤宏➤猴子。如图 16-15 所示，点击确定退出该对话框，再次点击确定保存更改。要查看并激活您刚才所做的更改，请打开终端会话并导航至分析➤猴子。

![A978-1-4302-6602-0_16_Fig15_HTML.jpg](img/A978-1-4302-6602-0_16_Fig15_HTML.jpg)

图 16-15。Select Monkey from the Macros options

![A978-1-4302-6602-0_16_Fig14_HTML.jpg](img/A978-1-4302-6602-0_16_Fig14_HTML.jpg)

图 16-14。From Settings ➤ Menus and Toolbars, create the Monkey action item in the Analyze menu

## 外挂程式

许多第三方插件可用于 Android Studio。在本节中，您将安装 Bitbucket 插件，它是 Android Studio 数百个插件中的一个。要查看插件的完整列表，请将浏览器指向:`plugins.jetbrains.com/?androidstudio`。

通过按 `Ctrl+Alt+S` | `Cmd+逗号` 激活设置对话框。在过滤栏中键入插件，然后在下面的列表中选择插件项目。点击插件子面板底部的浏览存储库按钮，如图 16-16 所示。在弹出的对话框顶部的搜索栏中输入 `bitbucket`，如图 16-17 所示。点击安装按钮，Android Studio 将安装 Bitbucket 插件。点击关闭按钮，Android Studio 将请求重启，您应该允许。如果您从版本控制菜单浏览 VCS ➤结帐，以及 VCS ➤导入到版本控制菜单，您会注意到一些与 Bitbucket 相关的新菜单项。Bitbucket 插件有助于 Git 存储库的远程管理。参见第七章对 Git 的全面讨论。

![A978-1-4302-6602-0_16_Fig17_HTML.jpg](img/A978-1-4302-6602-0_16_Fig17_HTML.jpg)

图 16-17。Search for the Bitbucket plug-in and install it

![A978-1-4302-6602-0_16_Fig16_HTML.jpg](img/A978-1-4302-6602-0_16_Fig16_HTML.jpg)

图 16-16。From Settings ➤ Plugins, select Browse Repositories

## 摘要

本章讲述了设置对话框。您还回顾了代码风格，这在第三章中有介绍。您学习了如何保存新的代码样式方案，如何更改 Android Studio 的外观，以及调整现有的主题并保存该主题。您还学习了如何修改键映射并保存您自己的键映射模式。您创建了一个宏，然后将该宏插入到菜单栏中。您还使用了文件和代码模板，修改了菜单和工具栏，并最终学会了管理插件。

别忘了我们已经讨论过定制工具按钮(第二章)、默认布局(第二章)和动态模板(第三章)。特别是，动态模板是 Android Studio 中最重要的定制特性之一。在 Android Studio 中，比我们在本书中介绍的更多的定制是可能的，并且许多定制特性有助于自我发现。重新访问“设置”对话框（`Ctrl+Alt+S` | `Cmd+逗号`），并探索其中可用的许多自定义功能。