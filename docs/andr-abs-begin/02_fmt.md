# 二、Android Studio 简介

在这一章中，我们将介绍 Android Studio，它是为 Android 应用编写软件的主要工具。虽然有一系列其他软件可供您依赖，但 Android Studio 集成开发环境(IDE)将是实现您想法的核心。你可以把它想象成你用来编写进一步软件的软件。

如果您过去做过任何类型的软件开发，您可能会发现一些熟悉的概念。如果是这种情况，请随意跳到本章后面的章节，直接进入为您选择的平台安装 Android Studio 的机制。你当然可以继续阅读，看看这个话题是否有新的或有趣的东西。

现在让我们深入研究作为 Android 应用开发人员，您将使用的最重要的工具集——Android Studio！

## 了解集成开发环境(IDE)的含义

在我们开始之前，让我们为那些没有遇到过 IDE 这个术语或者对编程完全陌生的人定义一下 IDE 的含义。术语集成开发环境几乎是不言自明的，但也不尽然。如果我们把它拆开，“开发环境”只是指开发人员进行开发的环境(从软件的角度来说)。这就好比说微软 Word 或谷歌文档是作者的“写作环境”——他们写作的地方。

术语“集成”也很简单，但是了解什么是集成是全面理解 IDE 的关键。把我们的写作类比延伸得更远一点，作为一名软件开发人员，你也要写作，但是在你的情况下，它将是人类可读的 Java 和其他几种语言的编程代码。为此，每个 IDE 都包括(集成)一个代码编辑器，您可以在其中编写实际的原始代码。目前为止，一切顺利。

正如 Microsoft Word 为作者提供了一些额外的捆绑工具，如拼写检查和在线词典定义查找，IDE 也引入了其他工具，并以集成的方式将它们提供给软件开发人员。除了代码编辑器之外，通常还有语言参考工具，以便您可以查找软件库是如何工作的，构建工具来获取您编写的代码并将其编译成软件的工作片段，调试工具来帮助您识别和理解问题和错误，以及许多其他工具，如性能分析器、代码格式化器、语法高亮器、实时检查工具、网络监视器等等。

IDE 的关键是所有这些工具都集成在一起，或多或少能很好地协同工作，而不需要开发人员在工具之间手动传递东西。在 ide 出现之前，这是开发人员不太光彩的生活。有了像 Android Studio 这样的 IDE 来处理平凡、复杂和重复的操作，您就可以自由地专注于编写应用的创造性问题解决方面，而不必担心底层管道。

## Android Studio 的历史和起源

当 Google 首次发布 Android 开发工具时，它瞄准了当时最流行的开源开发环境之一 Eclipse。它发布了一套插入 Eclipse 的工具，称为 Android Developer Tools，简称 ADT。这个组合——Eclipse 和 ADT——让许多 Android 开发者满意了很多年。十年过去了，虽然 Eclipse 仍然是一个非常受欢迎的 IDE，但一系列其他 IDE 的地位已经上升或下降，谷歌如果不热衷于走在这些变化的前沿，那就什么都不是。

2013 年，谷歌宣布它正在与 JetBrains 合作，JetBrains 是一家开发了名为 IntelliJ IDEA 的现代 IDE 的公司，主要专注于为那些构建基于 Java 的应用的人提供一流的开发体验，新的合作产品将基于 IntelliJ IDEA，名为 Android Studio，并作为完全免费的 Android 开发 IDE 发布。Android Studio 版本于 2014 年晚些时候发布。在随后的几年中，谷歌宣布 Android Studio 将成为开发 Android 应用的首选 IDE，并将停止关注和投资其他工具。这并没有阻止 Eclipse 爱好者继续使用 Eclipse、ADT 和一系列其他工具——我们将在本章末尾触及这些替代工具。

## 为您的平台下载 Android Studio 安装程序

现在，您已经有了足够的背景知识来理解 Android Studio 的重要性，以及它将在您未来的 Android 应用开发中扮演的角色。是时候拿到 Android Studio，开始编码了！

下载 Android Studio 安装包的首选位置是 Android 官方网页本身。你可以在首页 [`www.android.com/`](http://www.android.com/) 开始，或者在 [`https://developer.android.com/studio`](https://developer.android.com/studio) 直接进入开发者下载页面。

我应该注意的是，当在印刷(或电子)书籍中调用网站 URL 时，一般的警告是适用的。URL 可以而且确实会随着时间而改变。如果你在文章发表后的某个时候读到这篇文章，那么 [`https://developer.android.com/studio`](https://developer.android.com/studio) 的直接链接可能已经改变——但是 [`www.android.com/`](http://www.android.com/) 的主页将会一直存在，并帮助你导航到谷歌未来可能将下载页面移动到的任何地方。

对于 Linux 操作系统用户来说，至少还有另一种选择，即使用快照打包方法，我们稍后将对此进行讨论。

### 使用 Android Studio 版本

到达下载网站后，你会立即看到一个“下载 Android Studio”选项，如图 2-1 所示。仔细看按钮下面的文字。在我的例子中，它显示为“4.0 for Linux 64 位(865 MB)”。

![img/499629_1_En_2_Fig1_HTML.jpg](img/499629_1_En_2_Fig1_HTML.jpg)

图 2-1

developer.android.com/studio 下载页面，显示 Android Studio 4.0

“4.0”指的是 Android Studio 的版本，这就打开了版本、Android、Android Studio 和 Android 软件开发工具包(SDK)的话题。作为一名开发人员，你需要知道的最重要的一点是，Android 版本——在人们的设备上运行的软件——与 Android Studio 的版本没有直接联系，这意味着当你使用 Android Studio 开发应用时，你有多种方法来控制你的应用将支持哪些 Android 版本(以及哪些设备)。

### 了解 Android Studio 和 Android SDK 如何协同工作

Android 操作系统版本提供了一系列功能，开发人员可以通过将 Android SDK 集成到他们的代码中来访问这些功能。谷歌定期发布 Android SDK 版本，有些情况下一年发布几次。您安装的 Android Studio 可以安装和使用许多不同版本的 Android SDK——事实上您几乎肯定会这样做。然后，在创建应用时，您将能够指定如何选择 SDK 版本以及支持 SDK 特性的 Android 版本。我们将在第三章中详细介绍这一过程，所以不要在这一点上对版本“舞蹈”感到不知所措。

## 为 Android Studio 做准备

Android Studio 是 Android 开发的领先 IDE，其原因在本章前面已经介绍过。它几乎拥有新手和有经验的 Android 开发者开发各种应用所需的一切。差不多！作为一名新的 Android 应用开发者，你需要考虑一些其他的因素来完善你的开发者工作环境。

总的来说，值得庆幸的是，这些考虑因素数量很少，很容易掌握。实质上，它们如下:

1.  我将在 Android 开发中使用什么台式机或笔记本电脑硬件？

2.  我将在台式机/笔记本电脑上运行什么操作系统？

3.  在使用 Android Studio 之前，我的系统需要什么先决条件？

4.  在开发过程中，我将使用哪些 Android 手机(如果有的话)？

让我们从推荐的最低入门要求的角度来依次看看这些，这样你就可以在本章的后面快速安装 Android Studio 了。

### 为 Android 开发选择台式机或笔记本电脑硬件

首先，好消息。几乎你现有的任何一台电脑都将是你 Android 开发之旅的一个很好的起点。几乎所有过去十年的电脑都有基本的计算“咕噜声”来支持 Android Studio，并允许您在构建第一个应用时学习核心概念。事实上，一些开发人员从来不愿意放弃他们的“日常驱动”机器，因为他们的需求并不那么繁重。

然而，可能会有那么一天，你会想一想你对 Android 应用开发有多认真，以及你能从更好的设备中获得什么好处。或者，您现在可能正在市场上购买一台新计算机，并希望提前计划计算资源，以使应用开发更快、更高效，等等。我们将在第六章探索更强大的开发硬件、附件和完整的开发环境的所有方面。如果你正在考虑如何给你的电脑增压或者为 Android 开发购买新设备，你可以随意跳到前面阅读第六章。但对于那些只想确保他们被现有设备覆盖的人来说，如果你根据谷歌推荐的 Android Studio 最低配置进行确认，这里有一些关键的考虑因素:

1.  CPU:这里的好消息是，过去几年的几乎所有 CPU 对于开始 Android 开发都绰绰有余。

### 硬件要求

2.  **内存**：谷歌推荐最少 4 GB 的内存，并建议 8 GB 是首选的基本级别。大部分内存将用于虚拟设备仿真，其余用于 Android Studio 本身。您可以使用比最小值更少的值勉强度日，但是在测试您的应用时，性能会受到影响。

3.  **存储**：虽然推荐的最低存储容量是 2 GB，而谷歌的偏好是 4 GB，但事实是存储容量越大越好。2 GB 将为您提供一个基本的 Android Studio 安装、一个虚拟设备，以及大量尝试删除不需要的项目以释放空间的常规清理工作。4 GB 好一点。如果可以的话，清理一下，确保你有 5-10gb 的空间，让自己的生活更轻松。

4.  **屏幕**：谷歌推荐屏幕分辨率至少 1280 `×` 800。然而，没有说明的是，这是对 Android Studio 本身的建议，您将在这里编写代码和测试您的应用。当您考虑到您的开发环境与用户手机上的屏幕有很大的不同时，屏幕分辨率是一个需要考虑的问题。现在，请注意谷歌的指南，但我们将在第 6 和其他章节中重新讨论屏幕的话题。

### 为您的计算机选择操作系统

谷歌使 Android Studio 可用于所有流行的操作系统，包括 Linux、macOS、Windows 和它自己的 Chrome OS（本质上是 Linux 的一个重新皮肤化的版本）。除非你想买一台新电脑，否则无论你现在的电脑是什么操作系统都是不错的选择。在第六章中，我们将进一步探究理想开发者设置的细节，包括操作系统的选择。

#### 继续下载安装程序

既然您已经熟悉了 Android Studio 版本的细微差别以及您的硬件和操作系统选择，现在您可以继续下载并安装 Android Studio。正如本章前面提到的，从 [`https://developer.android.com/studio`](https://developer.android.com/studio) 页面，你的操作系统应该被自动检测到，并且该平台的下载按钮应该是突出的。在前面的例子中，当从 Linux 机器上访问站点时，您看到了这一点。在我的 MacBook 上，我看到一个“下载 Android Studio”的选项出现在前面和中间，下面有“4.0 for Mac”的文字。

如果你从不同的机器上下载，而不是从你计划用于 Android 开发的机器上下载，确保你为你打算使用的机器选择了正确的 Android Studio 版本。如果目标机器有不同的操作系统，向下滚动页面到标题“Android Studio 下载”，在那里你会看到 Android Studio 支持的每个操作系统的选项。

**Windows Alternatives**

Android 开发者网站上的安装选项列表包括两种 Windows 版本。第一个是可执行安装程序，文件名格式为“Android-studio-ide-193.6514223-windows . exe”（“Android-studio-ide”后面的数字串是内部版本号和发布号，会随时间变化）。第二个是 zip 文件，文件名格式为“Android-studio-ide-193.6514223-windows . zip”，我建议您使用常规可执行安装程序的第一个选项。这将为您解决各种问题，包括您通常在 Windows 下使用的帐户的目录位置和 Windows 权限，以及共享计算机上的任何其他帐户。

单击相关选项，下载适用于您的操作系统的 Android Studio 版本，并记下您的浏览器将下载内容放置在何处。在 macOS、Linux 和 Windows 上，这通常是用户的“下载”目录，但是如果您选择将它放在其他地方，它可能会有所不同。

随着 Android Studio 4.0 的发布，总下载量在大小上接近 1 GB，因此可能需要几分钟才能完成下载。

#### 在 Windows 上安装 Android Studio

假设您遵循使用 Windows 可执行安装程序的建议路径，您可以通过双击可执行文件从下载位置启动安装程序。在撰写本文时，这意味着文件 `android-studio-ide-193.6514223-windows.exe`。所有最新版本的 Windows 都将提示您允许通过用户访问控制（UAC）机制继续安装，以确保您明确同意完成安装所需的提升权限。

安装完成后，您应该会看到 Android Studio 的一个新的开始菜单项。

#### 在 macOS 上安装 Android Studio

与 macOS 上的大多数应用安装一样，安装 Android Studio 非常简单。在 Mac 上打开 Finder，浏览到您下载 Android Studio 安装程序的目录。您应该看到一个 dmg 文件，其名称类似于“Android-Studio-ide-193.6514223-MAC . dmg”——这是 Android Studio 4.0 安装程序的 DMG 文件。双击这个磁盘镜像文件，你的 Mac 将首先验证下载，这真的意味着它将检查 Google 准备磁盘镜像所使用的代码签名证书和/或公证。一旦验证完成，您应该会看到如图 2-2 所示的典型 DMG 安装窗口。

![img/499629_1_En_2_Fig2_HTML.jpg](img/499629_1_En_2_Fig2_HTML.jpg)

图 2-2

适用于 macOS 的 Android Studio DMG 安装窗口

将 Android Studio 应用图标拖到 Applications 文件夹，这将触发您的 Mac 复制任何 Mac 应用的安装包。一旦完成，Android Studio 就可以从应用菜单和文件夹中使用了。

#### 在 Linux 上安装 Android Studio

你下载的 Linux 的 Android Studio 安装程序是一个 gzip 压缩的 tarball，文件名如 `android-studio-ide-193.6514223.tar.gz`。就 Android Studio 而言，将该文件解压缩到您选择的目录中就构成了安装。决定你想把 Android Studio 安装在哪里：例如，你可能想把它放在你的用户账户的主目录下或者其他目录下，比如 `/opt`。当您打开压缩的 tarball 时，您会看到它在您指定的位置创建了一个名为“android-studio”的目录，所有的文件和子目录都位于该目录下。这意味着您没有必要创建一个名称相似的父目录。例如，我不需要创建一个 `/home/grant/android-studio` 目录，因为解包 tarball 也会创建叶级——我真的不想要一个 `/home/grant/android-studio/android-studio` 路径，因为那是不必要的多余。您为 Android Studio 选择的目录将被许多 Android Studio 内部文档称为“安装主目录”。

打开你喜欢的 shell，比如 bash 或者 zsh，将目录更改为你想要放置 Android Studio 的父目录下。确保您对目标位置拥有写权限。注意您下载压缩的 tarball 文件的位置——在我的例子中，这是 `/home/grant/Downloads` 目录，我也可以将其称为 `~/Downloads`。如下运行 `tar` 命令，该命令指示它解压缩、解压缩并验证最终的文件扩展集:

```java
tar -xvzf ~/Downloads/android-studio-ide-193.6514223.tar.gz
```

几个屏幕的状态应该滚动过去，最终您应该返回到您的 shell 提示符。运行 `ls` 或打开您最喜欢的文件管理器，您应该会看到现在创建的 `android-studio` 目录。在该目录中，您将找到一个名为 `Install-Linux-tar.txt` 的文件，您可以阅读该文件以获得一些关于进一步调整安装以及如何实际运行 Android Studio 二进制文件的基本说明。我来给你破悬念！您将在 `android-studio` 目录下看到一个 `bin` 目录，其中有一个名为 `studio.sh` 的 shell 脚本。执行这个 shell 脚本来启动 Android Studio。我们将在本书的后面回到 `Install-Linux-tar.txt` 文件中提到的其他一些配置选项。

**Snap To It!**

除了典型的 Linux 安装选项，还有其他选择，其中一个选择遵循了近年来 Linux 上应用打包版本的趋势，即完全自包含，将所有依赖项和库捆绑到一个包中。这种方法的典型代表是 Canonical（Ubuntu fame）和 Flatpak 推广的 Snap bundling，后者源于 XDG 的 freedesktop.org 作品。

对于支持 Snap 包的 Linux 发行版（理论上是所有发行版），您可以让您的包管理器安装 Snap for Android Studio。例如，在 Ubuntu 20.04 下，你可以简单地运行

```java
sudo snap install android-studio
```

对 Snap 方法有一点要注意:从官方网站 [`https://developer.android.com`](https://developer.android.com) 下载将提供最新的 Android Studio 补丁版本，依赖 Snap 方法意味着依赖 Snap 包的维护者和打包者来保持它的最新。从理论上讲，这种维护是完全可能的，有些人认为这很容易，或者比依赖于正常安装软件的维护和修复更容易。但是，您从在线软件包存储库中检索的快照软件包可能不是最新的。

## 安装后继续安装 Android Studio

当 Android Studio 安装在您的电脑上时，您需要执行一些一次性设置操作来开始使用。幸运的是，Android Studio 本身会指导您完成这些设置步骤。如果你在安装之后还没有启动 Android Studio，你应该现在就启动。您应该会看到如图 2-3 所示的闪屏。

![img/499629_1_En_2_Fig3_HTML.jpg](img/499629_1_En_2_Fig3_HTML.jpg)

图 2-3 启动 Android Studio 时显示的闪屏

一旦 Android Studio 第一次加载，闪屏将消失，您应该会看到设置向导的开始，这可能会闪过，然后会提示您从您机器上的任何 Android Studio 早期版本导入设置，如图 2-4 所示。

![img/499629_1_En_2_Fig4_HTML.jpg](img/499629_1_En_2_Fig4_HTML.jpg)

图 2-4 首次运行 Android Studio 时显示的导入设置选项

出于本章的目的，我们将假设没有要导入的旧设置。您可以选择“不导入设置”选项，然后单击“确定”按钮。然后，设置过程会提示您一个关于共享使用数据的问题，例如使用的功能和访问的库，如图 2-5 所示。

![img/499629_1_En_2_Fig5_HTML.jpg](img/499629_1_En_2_Fig5_HTML.jpg)

图 2-5 Android Studio 安装期间的数据共享提示

如果你想与谷歌分享你的使用统计数据，这完全取决于你。它不会影响 Android Studio 的功能或行为，尽管它有助于在未来版本中修复错误和改进。

在您做出使用统计选择后，您将看到 Android Studio 设置向导的登录页面，如图 2-6 所示。

![img/499629_1_En_2_Fig6_HTML.jpg](img/499629_1_En_2_Fig6_HTML.jpg)

图 2-6 Android Studio 安装向导主页

在这一点上你没有太多的选择。您可以单击“下一步”按钮继续安装向导，也可以单击“取消”按钮在以后返回。

假设你喜欢冒险——我觉得这是一个安全的赌注，因为你已经买了这本书——单击下一步开始安装向导的最后部分。您可以选择标准或定制安装类型，如图 2-7 所示。

![img/499629_1_En_2_Fig7_HTML.jpg](img/499629_1_En_2_Fig7_HTML.jpg)

图 2-7 Android Studio 安装向导中的安装类型选择页面

自定义安装选项将允许您做一些事情，如更改安装位置，选择要下载的 Android SDK 版本，以及类似的选择。我们将在第五章中更详细地讨论这些项目。现在，您可以选择标准安装类型，然后单击 `Next` 按钮。

你的下一个选择基本上是装饰性的，你可以选择让用户界面使用“亮”或“暗”的主题，如图 2-8 所示。

![img/499629_1_En_2_Fig8_HTML.jpg](img/499629_1_En_2_Fig8_HTML.jpg)

图 2-8 Android Studio 中选择用户界面主题的选项

对于那些使用有机发光二极管显示器的人来说，亮暗主题之间的用电差异微乎其微。对于其他人来说，这只是一种化妆品偏好。出于本书的目的，我将使用浅色主题，因为这将为本书的任何印刷版本节省墨水。一旦您决定了自己的偏好，请单击“下一步”按钮继续。

倒数第二个设置向导屏幕将会出现，这是图 2-9 所示的验证设置视图。

![img/499629_1_En_2_Fig9_HTML.jpg](img/499629_1_En_2_Fig9_HTML.jpg)

图 2-9 Android Studio 设置向导中的验证设置屏幕

您可能习惯于简单地跳过这些确认屏幕，但是我鼓励您滚动浏览显示的摘要。不是因为有任何隐藏的“陷阱”,而是为了确保您意识到在安装过程中还会下载多少。如果您选择前面描述的标准安装类型，Android Studio 将继续为您的平台下载最新的 Android SDK 版本和最新的虚拟设备仿真器。这些可以很容易地总计另外 `500 MB-1gb` 的下载，这你至少应该知道。如果您已经尝试了自定义安装类型选项，在这个阶段，您可能会下载相当多的 SDK 版本和模拟器引擎，这可能会很快增长到数千兆字节的额外下载。一旦你对你所做的选择感到满意，点击下一步按钮，Android Studio 将自动开始所有剩下的自动化和下载步骤。在某些情况下，如果您的硬件支持直接仿真，您将会看到如图 2-10 所示的附加屏幕。

![img/499629_1_En_2_Fig10_HTML.jpg](img/499629_1_En_2_Fig10_HTML.jpg)

图 2-10 Android Studio 的咨询屏幕通知您加速的仿真性能

使用您的硬件仿真加速功能没有坏处，所以接受这个选项，您最终会看到下载组件进度屏幕，如图 2-11 所示。

![img/499629_1_En_2_Fig11_HTML.jpg](img/499629_1_En_2_Fig11_HTML.jpg)

图 2-11 下载组件进度屏幕的初始视图

根据计算机和互联网连接的速度，组件下载和配置过程至少需要几分钟。如果您看到细节在某些地方停滞不前，请不要惊慌，因为这通常表示 Android Studio 安装向导正在下载大型组件，如 Android SDK 包。最终，您应该会看到详细信息停止滚动，一条神奇的线显示在窗口的底部，如图 2-12 所示。

![img/499629_1_En_2_Fig12_HTML.jpg](img/499629_1_En_2_Fig12_HTML.jpg)

图 2-12 Android Studio 安装向导中已完成的组件下载视图

您希望在过程结束时看到的神奇的文本行是“Android SDK 是最新的。”这意味着下载和配置步骤已经完成，Android Studio 已经准备就绪。你可以点击 `Finish` 按钮，你会看到 Android Studio 本身的启动屏幕，如图 2-13 所示。

![img/499629_1_En_2_Fig13_HTML.jpg](img/499629_1_En_2_Fig13_HTML.jpg)

图 2-13 欢迎使用 Android Studio 屏幕

我们将在接下来的章节中回到这里介绍的选项。现在，您可以放心了，因为您已经成功安装了 Android Studio 以及我们将在接下来的章节中使用的 SDK 和模拟器组件。

## 使用 Android Studio 的替代产品

如果说软件世界——尤其是软件开发——提供了什么，那就是选择！无论是网络浏览器、电子邮件包，还是你对游戏的偏好，都有很多选择。为 Android 开发应用没有什么不同，尽管 Android Studio 中有一个很强的默认。尽管如此，还有其他选择，即使你不打算使用其中的任何一个，知道替代 ide 和其他工具的存在也是有用的，因为你会在网上、会议上和其他讨论 Android 开发的论坛上看到它们。

这里有一个简短但不详尽的列表，列出了您在初露头角的 Android 应用开发生涯中可能会遇到的备选方案。

### 黯然失色

正如本章前面提到的，`Eclipse` 是谷歌支持 Android 开发的第一个 IDE。大约在 2007 年安卓出现之初，谷歌需要提供引人注目的开发者产品，以使其新收购的智能手机操作系统吸引开发者。当时，它选择开源 `Eclipse` IDE 作为官方认可的开发环境。这一选择被普遍接受，并被认为是一个巨大的乘数和推动者，让数百万安卓开发人员免费获得工具，使他们能够开发一波又一波的安卓应用。

直到 2014 年 Android Studio 1.0 发布之前，`Eclipse` 一直备受瞩目。即使在那次发布之后，`Eclipse` 仍然享受着谷歌的全力支持，直到 2016 年 Android Studio 2.2 的发布。谷歌当时宣布，它将不再支持 `Eclipse` 作为一流的开发环境，也不会保证 Android 开发工具在未来不会出现错误。

这听起来好像 `Eclipse` 不再是构建 Android 应用的可行环境。没有比这更偏离事实的了。现实是，Google 不再为想要使用 `Eclipse` 的开发人员提供修饰、便利或直接支持。然而，两个主要的主题确保了 `Eclipse` 仍然是寻求使用它的开发人员的一个选择。

# 开发工具选择

首先，`Eclipse` 在处理 `Android` 应用的基础上积累了十多年的微调、集成和专业知识。最终，构建 `Android` 应用的工作归结为处理文本 `Java` 代码、`XML` 数据和相关工件。正如我们将在本书的第二部分中看到的，这些方面不会因为您选择了不同的 `IDE` 来帮助您而改变。

第二，随着时间的推移，`Eclipse` 是最受欢迎的 `IDE` 之一，它具有超越 `Android` 的优势，这意味着它通常是处理构建超越单一目标平台的应用的开发环境中的首选 `IDE`。

这并不是说选择 `Eclipse` 作为您的 `IDE` 会像 `Android Studio` 一样流畅或高效。一旦你超越了本书的范围，你会发现许多当代的在线信息来源会假设你使用的是 `Android Studio` 而不是 `Eclipse`。但是你们中的一些人——尤其是有经验的开发人员——将会看到 `Eclipse` 已经吸引人的地方。如果您正在开始您的开发之旅，并且还没有足够的 `Eclipse` 经验，那么我强烈建议您使用 `Android Studio` 作为您的 `IDE`。

### IntelliJ IDEA

在这一章的开始，我解释了 `Android Studio` 的起源，并概述了它基于 `IntelliJ` 理念的基础。所以你可能会想，如果这是 `Android Studio` 所基于的，为什么我会选择 `IntelliJ IDEA`，这有什么区别，我为什么要关心呢？

很棒的问题！本质上，作为一个新的开发人员，没有压倒性的理由考虑选择 `IntelliJ IDEA` 作为您的 `IDE` 选择。然而，经验丰富的开发人员，或者那些为更多平台而不仅仅是 `Android` 开发基于 `Java` 的应用的开发人员，通常会发现在一个 `IDE` 上实现标准化是提高效率的重要驱动因素。还有一些 `IntelliJ` 背后的公司 `JetBrains` 只在完整的商业包中提供的功能，例如与 `Spring Framework for Java` 无缝协作的能力。如果您属于这些类别，我们非常欢迎您将 `IntelliJ IDEA` 作为首选 `IDE`。

要了解更多关于如何使用 `IntelliJ IDEA` 专门进行 `Android` 开发的信息，请查看 `JetBrains`（拥有并构建 `IntelliJ IDEA` 的公司）关于这一主题的网页，网址为 [`www.jetbrains.com/help/idea/android.html`](http://www.jetbrains.com/help/idea/android.html) 和 [`www.jetbrains.com/help/idea/getting-started-with-android-development.html`](http://www.jetbrains.com/help/idea/getting-started-with-android-development.html)。

### 针对多种操作系统和移动平台的工具

在第一章中，你看到了智能手机市场份额的分解，`Android` 占据了绝大多数份额。不要让这蒙蔽了你的双眼，让你看不到存在替代品的现实，比如苹果的 `iPhone`，还有工具可以帮助开发者瞄准这两个平台，甚至一些你可能没有听说过的其他平台。一些关键的多平台 `IDE` 和开发环境包括 `Xamarin`、`PhoneGap`、`Flutter` 和 `Apache Cordova` 等产品。

跨平台工具本身就应该有一本书，事实上，上面提到的这些工具不止有一本专门针对它们的书，还有数不清的在线内容。如果你对他们所提供的感兴趣，我强烈建议你从他们各自在互联网上的产品主页开始，然后从那里扩大你的搜索范围。

### 传统的平台无关开发工具

为了总结这一章和开发者工具的主题，我应该带你回到这一章的最开始。`IDE` 的出现是为了帮助开发人员处理所有用于创建现代应用的工具。这包括代码编辑器、调试器、编译器等等。但是 `IDE` 并不适合所有人。

一些读者可能是经验丰富的开发人员，他们非常乐于组装自己的工具来帮助创建 `Android` 应用。有很多开发人员喜欢选择自己的编辑器，比如 `Vim`、`Emacs` 或 `Sublime Text`，编译和构建管道工具，如 `Ant`、`Jenkins` 和 `Hudson`，以及其他用于性能管理、调试等的工具。

如果你想走这条路，谷歌在本章开始提到的 `Android Studio` 下载页面提供了一套 `Android` 命令行开发工具。这些工具包括 `sdkmanager`，负责下载和管理多个 `Android SDK` 包；`adb`，它是 `Android` 开发者桥工具，用于将你的应用从你的开发者机器移动到你的虚拟和真实设备；以及更多。

虽然这本书不是针对那些想走这条路的开发人员，但至少你知道这是一个可行的选择。现在，我们假设你对使用 `Android Studio` 很满意，我们将在下一章直接深入开发你的第一个 `Android` 应用，从下一页开始！