# 一、Android 模式入门

在本章中，我们将介绍处理软件和 Android 模式，它们背后的社区项目，以及我们如何开始使用该模式为 Android 设备创建应用。

## 加工项目是什么？

Processing project 是一个社区项目，致力于分享知识、促进教育和促进基于代码的艺术和设计的多样性。处理软件是这一举措的核心部分，现在由处理基金会( [`https://processingfoundation.org/`](https://processingfoundation.org/) )指导。该处理软件由麻省理工学院媒体实验室的 Casey Reas 和 Ben Fry 于 2001 年创建，作为计算艺术和设计的教学和制作工具，并从那时起一直在不断发展。可在 [`https://processing.org/`](https://processing.org/) 下载，其源代码在自由软件许可(GPL 和 LGPL)下发布。从现在开始，我在谈加工软件的时候，就简单的指加工。

处理包括两个互补的部分:语言和开发环境。它们共同组成了一个“软件草图”，旨在允许用代码快速表达视觉想法，同时还提供足够的空间让这些想法发展成为成熟的项目。处理已经被用来在生成艺术、数据可视化和交互式装置中创建许多美丽和鼓舞人心的作品，其中一些被包括在处理网站( [`https://processing.org/exhibition/`](https://processing.org/exhibition/) )上的策划列表中。

### Processing 语言

Processing 语言包括一组用于处理屏幕绘图、数据输入/输出和用户交互的功能。处理项目( [`https://processing.org/people/`](https://processing.org/people/) )背后的一个小型志愿者团队精心构建了这组功能，技术上称为应用接口或 API，通过简单一致的命名约定、明确的行为和明确定义的范围来简化图形和交互式应用的开发。虽然最初是在 Java 中实现的，但处理 API 目前可以在许多编程语言中使用，包括 Python、JavaScript 和 r。然而，正是这个 API 的 Java 实现，以及对 Java 语言的一些简化，定义了 Processing 语言。尽管有这种区别，但在整本书中，我将互换使用术语 Processing 语言和 API，因为在 Android 的上下文中，我们本质上将使用处理 API 的 Java 实现。

在 2001 年以来的积极发展中，Processing 语言现在不仅包含函数之间的大约 300 项，还包含类和常量( [`https://processing.org/reference/`](https://processing.org/reference/) )。这种语言的一个定义性特征是，它提供了用很少的代码创建一个能够显示交互式图形的程序的可能性。正如我所提到的，它还包含了许多关于 Java 语言的简化，目的是让不熟悉计算机代码的人更容易学习。下面的程序举例说明了 Processing 语言的这些特性:

```java
color bg = 150;

void setup() {
  size(200, 200);
}

void draw() {
  background(bg);
  ellipse(mouseX, mouseY, 100, 100);
}
```

这个程序的输出是一个 200×200 像素的窗口，其中包含一个跟随鼠标移动的白色圆圈；该窗口的背景是灰色的。函数`setup()`和`draw()`几乎出现在任何加工程序中，并驱动其“绘图循环”程序的所有初始化都应该在`setup()`中进行，在程序启动时只执行一次。然后，包含所有绘图指令的`draw()`函数每秒被连续调用几次(默认情况下，60 次),这样程序的图形输出就可以随时间而变化。

但是，如果您熟悉 Java，您可能已经注意到这段代码不是有效的 Java 程序。例如，没有封装所有代码的主类的显式定义，也没有 Java 中初始化处理显示和用户输入的“窗口工具包”所需的附加指令。这个程序需要在处理开发环境中运行，处理开发环境对处理代码应用“预处理”步骤，以便将其转换成有效的 Java 程序。然而，这种转换发生在幕后，处理用户根本不需要担心。

### 处理开发环境

处理开发环境(PDE)是一个应用，它为我们提供了一个简化的代码编辑器来编写、调试和运行处理程序，称为草图(图 1-1 )。PDE 还整合了一个整洁的用户界面，以处理用它创建的所有草图，并添加库和其他扩展 PDE 核心功能的外部组件，如 p5.js、Python 或 Android 模式。

![A432415_1_En_1_Fig1_HTML.jpg](img/A432415_1_En_1_Fig1_HTML.jpg)

图 1-1。

The Processing development environment showing a running sketch in Java mode

PDE 和 Processing 语言的简单易用是这本“代码速写本”的关键要素对于许多想开始从事代码工作的人来说，一个绊脚石是现代开发环境的复杂性，比如 Eclipse 或 IntelliJ，就冗长的安装和压倒性的用户界面而言。相比之下，PDE 通过提供简单的安装过程和最小化的界面来解决这些问题，而加工草图的简单结构使用户能够快速获得视觉反馈。Processing 的目标是支持类似于用笔和纸画草图的迭代开发过程，在这个过程中，人们可以从一个简单的想法开始，并通过连续的草图来完善它。

Note

处理 API 可以在 PDE 之外使用；例如，在更高级的集成开发环境(IDE)中，如 Eclipse、NetBeans 或 IntelliJ。当使用这些 ide 编写程序时，Processing 的所有绘图、数据和交互 API 都是可用的；然而，Processing 语言对于 Java 的简化将会丢失。

我们可以从主网站( [`https://processing.org/download`](https://processing.org/download) )下载最新版本的处理。正如上一段所指出的，安装相当简单，只需要打开。zip(在 Windows 和 Mac 上)或。包含 PDE 和所有其他核心文件的 tgz(在 Linux 上)包。然后，我们应该能够从`Home`或`Applications`文件夹中的任何位置运行 PDE，而不需要任何额外的步骤。

PDE 在 sketchbook 文件夹中组织用户草图。每个草图都存储在 sketchbook 内的子文件夹中，而 sketchbook 又包含一个或多个带有。pde 扩展。默认情况下，处理会在用户帐户中的`Documents`文件夹内创建 sketchbook 文件夹(例如，Mac 上的`/Users/andres/Documents/Processing`)，但是可以通过在首选项窗口中选择所需的 sketchbook 文件夹来更改该位置，该窗口位于 Mac 上的处理菜单下以及 Windows 和 Linux 上的文件菜单下(图 1-2 )。请注意顶部的素描本位置。

![A432415_1_En_1_Fig2_HTML.jpg](img/A432415_1_En_1_Fig2_HTML.jpg)

图 1-2。

The Preferences window on Mac

## 延伸加工

正如我在开始提到的，处理项目不仅是 PDE 或语言，而且，非常重要的是，围绕软件的使用和共享、教学和包容性的目标建立的社区。由于 Processing 的开放性和模块化架构，许多人对“核心”软件做出了改进和扩展。这些贡献属于以下四类之一:

*   库:模块(包含一个或多个构建在 jar 包中的 Java 代码文件，以及附加的文档和示例文件),使得在草图中访问新的功能成为可能。例如，用于计算机视觉的 OpenCV 库(仅适用于 PC/Mac)，或用于 Android 传感器的 Ketai(在第 7 和 8 章节中介绍)。

*   编程模式:可选的代码编辑器和相关的 PDE 定制，允许在 PDE 中使用完全不同的语言。例如安卓模式。我们将在本章的下一节看到如何安装 Android 模式。

*   工具:只能从处理中运行的应用，提供特定的功能来帮助编写代码、调试和测试草图。例如拾色器(在第二章中讨论)。

*   示例:可以用作学习材质或参考的贡献代码草图包。如丹尼尔·希夫曼( [`http://learningprocessing.com/`](http://learningprocessing.com/) )的《学习处理》一书中的草图。

通过贡献的库、模式、工具和示例进行处理的扩展，使其能够扩展到不属于原始软件的应用领域，如移动应用、计算机视觉和物理计算，同时保持核心功能的简单性和对新程序员的可访问性。

### 投稿经理

默认情况下，处理包括一种默认模式，Java，在这种模式下，我们可以使用 Processing 语言的 Java 实现在 Windows、Mac 和 Linux 计算机上编写和运行草图。Processing 还捆绑了几个“核心”库，其中一些是 OpenGL（用于绘制硬件加速的 2D 和 3D 场景）、pdf（将图形导出为 pdf 文件）和 data（允许处理 CSV 和 JSON 等格式的数据文件）。

为了安装额外的贡献，我们可以使用贡献管理器（CM），它使得这个过程无缝。CM 的截图如图 1-3 所示。CM 有五个选项卡，前四个用于每种贡献类型——库、模式、工具和示例——第五个用于更新。作者在中央存储库中注册的所有贡献都可以通过 CM 访问，并且在有新版本可用时也可以通过 CM 更新。

![A432415_1_En_1_Fig3_HTML.jpg](img/A432415_1_En_1_Fig3_HTML.jpg)

图 1-3。The Contribution Manager in Processing, showing the Modes tab

Note

作者没有注册的贡献，因此不能通过 CM 使用，仍然可以手动安装。我们需要下载包含库、模式、工具或示例的包，通常是 zip 格式，并将其解压缩到 `sketchbook` 文件夹中。库、模式、工具和示例都有单独的子文件夹。更多信息见 [`https://processing.org/reference/libraries/`](https://processing.org/reference/libraries/)。

## Android 处理

与处理软件本身一样，Android 的处理也有几个方面。首先，它是一个始于 2009 年的社区工作，旨在支持使用 Processing 开发 Android 应用，并将该项目的一些概念转化为移动应用的上下文：迭代草图、简单性和可访问性。

从软件的角度来看，Processing for Android 由 `processing-android` 库和自定义 `PDE` 编程模式本身组成。该库是包含处理 API 的所有功能的包，但针对 Android 平台进行了重新实现。`Android mode` 提供了 `PDE` 的定制版本，允许我们编写处理代码，并在 Android 设备或仿真器上运行。`Android mode` 包括 `processing-android` 库，我们需要它来运行我们的处理代码而不出错。然而，这些区别在这一点上并不重要，因为处理将让我们安装和使用 Android 模式，而不必担心 `processing-android` 库。对于那些打算在更高级的应用中使用 Android 处理的人来说，这个库将变得更加重要。

Note

`processing-android` 库可以从像 `android Studio` 这样的 IDE 中导入，允许使用常规 Android 应用中的所有处理功能。附录 a 中介绍了这种高级用法。

### 安装 Android 模式

一旦我们在计算机上安装了 Processing，我们应该能够通过运行 Processing 应用打开 `PDE`，然后我们可以通过 CM 安装最新版本的 `Android mode`。该模式还需要 Android 软件开发工具包（SDK）才能工作。Android SDK 是 Google 为开发和调试 Android 应用而提供的一组库、工具、文档和其他支持文件。因此，要安装 Android 模式和 SDK（如果需要的话），请遵循以下步骤：

1.  通过点击 `PDE` 右上角下拉菜单中出现的“Add Mode...”选项来打开 CM（图 1-4）。

    ![A432415_1_En_1_Fig4_HTML.jpg](img/A432415_1_En_1_Fig4_HTML.jpg)

    图 1-4。Opening the Contribution Manager to add a new mode

2.  在模式选项卡中选择 `Android mode` 条目，然后单击安装按钮。

3.  安装完成后，关闭 CM，使用图 1-4 中相同的下拉菜单切换到 `Android mode`。

4.  如果在计算机上检测到有效的 SDK，Processing 会询问我们是使用它还是下载一个新的（图 1-5）。因为 SDK 非常大（可达数 GB），使用已安装的那个以节省磁盘空间可能是个好主意。但是，如果该 SDK 也被另一个开发工具（如 `Android Studio`）使用，它可能会在 Processing 之外被更新，这可能导致与模式不兼容。

    ![A432415_1_En_1_Fig5_HTML.jpg](img/A432415_1_En_1_Fig5_HTML.jpg)

    图 1-5。Choosing between using an existing SDK or downloading a new one automatically (top), and between locating an SDK manually or downloading one automatically (bottom)

5.  如果没有检测到有效的 Android SDK，处理将要求手动定位 SDK 或自动下载 SDK（图 1-5）。

Note

`Android mode` 4.0 版本需要安卓 8.0 版本（奥利奥），对应 API 级（[`https://source.android.com/source/build-numbers`](https://source.android.com/source/build-numbers)）。该模式的自动 SDK 下载将从谷歌服务器检索这个版本。

`Android mode` 的预发布版本以及旧的、不受支持的版本不再可以通过 CM 获得，而是存放在 GitHub 发布页面（[`https://github.com/processing/processing-android/releases`](https://github.com/processing/processing-android/releases)）上，可以通过下载相应的文件并将其解压缩到 Processing 的 `sketchbook` 中的 `Modes` 文件夹中来手动安装。

### Android 模式的界面

`Android mode` 下的编辑器和 Java 模式下的编辑器非常相似。工具栏包含播放和停止按钮，用于启动草图和停止草图的执行（在设备上或模拟器中）。编辑器中的代码自动完成功能也是可用的。但是，`Android mode` 的 4.0 版本没有提供集成的调试器。主菜单还包含许多 Android 特有的选项（图 1-6）。“文件”菜单中有选项可以将当前草图导出为一个可上传到谷歌 Play 商店的包，或者导出为一个可以用 `Android Studio` 打开的项目。“草图”菜单包含在设备上或模拟器中运行草图的独立选项，以及包含多个选项的独立 Android 菜单，其中包括草图的目标输出类型（常规应用、壁纸、watch face 或 VR 应用）以及当前连接到计算机的 Android 设备列表。所有这些选项将在后续章节中介绍。

![A432415_1_En_1_Fig6_HTML.jpg](img/A432415_1_En_1_Fig6_HTML.jpg)

图 1-6。Android-specific options in the interface of Android mode

### 在设备上运行草图

一旦我们用 `PDE` 编写了一些草图代码，我们就可以在 Android 手机、平板电脑或手表上运行它。我们需要首先确保为我们的设备打开“USB 调试”。这样做的过程因设备和设备上安装的 Android 操作系统版本而异。在大多数情况下，此设置位于“系统设置”下的“开发人员选项”中。在 Android 4.2 和更高版本中，默认情况下开发者选项是隐藏的，但是我们可以按照以下说明来启用它们：

1.  打开设置应用。
2.  滚动到底部，选择“关于手机”。
3.  滚动到底部并轻按“构件号”七次。
4.  返回上一个屏幕，在底部找到开发者选项。

打开 USB 调试后（我们只需要做一次），我们必须通过 USB 端口将设备连接到计算机。然后，处理将尝试识别它，并将其添加到 Android 菜单中的可用设备列表中。

Note

`Android mode` 4.0 版本只支持运行安卓 4.2（果冻豆，API 级）或更新版本的设备。

## 运行草图

让我们使用清单 1-1 中的代码作为我们对 Android sketch 的第一次处理！理解其中的每一行代码并不重要，因为我们将在接下来的章节中详细介绍处理 API。这段代码只是在接受触摸按压的那一半屏幕上画了一个黑色方块。

```java
void setup() {
  fill(0);  
}

void draw() {
  background(204);
  if (mousePressed) {
    if (mouseX < width/2) rect(0, 0, width/2, height);
    else rect(width/2, 0, width/2, height);
  }
}
```

**Listing 1-1.** Our First Processing for Android Sketch

可以将多个设备同时连接到计算机，但在“设备”菜单中只能选择一个作为“活动”设备，我们的草图将在这里安装和运行。图 1-7 显示了我们已经加载到 `PDE` 中的第一个草图，以及运行它所选择的设备。

![A432415_1_En_1_Fig7_HTML.jpg](img/A432415_1_En_1_Fig7_HTML.jpg)

**图 1-7.** Selecting the device to run the sketch on

在我们选择了活动设备后，我们可以点击运行按钮或选择草图菜单下的“在设备上运行”。我们应该看到一些消息向下滚动到 `PDE` 的控制台，同时处理编译草图，将其打包为调试应用，并将其安装到设备上。一个重要的细节是，第一次运行草图时，计算机需要连接到互联网。Processing 使用一个名为 `Gradle` 的工具从草图的源代码中构建应用。Android mode 自带“Gradle wrapper”，所以我们不需要手动安装 `Gradle`，但是 wrapper 会在第一次调用时自动下载 `Gradle` 工具的其余部分。我们可以在第一次运行草图后离线。如果一切顺利，草图应该启动并显示在设备的屏幕上，如图 1-8 所示。

![A432415_1_En_1_Fig8_HTML.jpg](img/A432415_1_En_1_Fig8_HTML.jpg)

**图 1-8.** Running a sketch on a connected phone

**Note**

如果我们运行的是 Windows，就需要安装一个专门的 USB 驱动来连接设备( [`https://developer.android.com/studio/run/oem-usb.html`](https://developer.android.com/studio/run/oem-usb.html) )。如果我们在处理过程中自动下载了 Android `SDK`，那么 Nexus 设备的最新谷歌 USB 驱动程序将会在`sketchbook`文件夹内的`android\sdk`子文件夹下；如`C:\Users\andres\Documents\Processing\android\sdk\extras\google\usb_driver`。

如果我们运行的是 Linux，我们可能需要安装一些额外的包( [`https://developer.android.com/studio/run/device.html`](https://developer.android.com/studio/run/device.html) )。此外，确保 USB 连接没有配置为“仅充电”。

### 在模拟器中运行草图

如果我们没有运行草图的设备，我们可以使用模拟器。仿真器是一种创建物理设备的软件副本的程序。这个复制品被称为 Android 虚拟设备(`AVD`)，尽管它通常比真实设备慢，但它可以用于在我们目前没有的硬件上测试草图。

我们第一次在仿真器中运行草图时，处理将下载包含在我们的计算机上创建 `AVD` 所需的所有信息的系统映像(图 1-9 )。但是，它最初会询问我们是要使用“`ARM`”还是“`x86`”映像。之所以会这样，是因为安卓设备用的是 `ARM` CPUs，而台式电脑用的是 `x86` 处理器。使用带有 `ARM` 映像的 `AVD` 时，仿真器会将 `ARM` 指令逐个转换为 `x86` 指令，速度较慢。但是如果我们使用 `x86` 映像，我们计算机中的 CPU 将能够更直接、更快速地模拟 `AVD` 的 CPU。使用 `x86` 映像的一个缺点是，我们必须在 Mac 或 Windows 上安装名为 `HAXM` 的附加软件。由于下载的 `HAXM` 和 `SDK` 一起处理，它会为我们安装它，以防我们决定使用 `x86` 映像。

![A432415_1_En_1_Fig9_HTML.jpg](img/A432415_1_En_1_Fig9_HTML.jpg)

**图 1-9.** System image download dialog in Android mode

我们还必须记住，`HAXM` 只与 Intel 处理器兼容，所以如果我们的计算机有 AMD CPU，模拟器就不能处理 `x86` 映像。Linux 有自己的 `AVD` 加速系统，不需要 `HAXM`，所以我们可以在配有 AMD CPU 的 Linux 电脑上使用 `x86` 镜像。不过我们需要执行一些额外的配置步骤，这里描述了: [`https://developer.android.com/studio/run/emulator-acceleration.html#vm-linux`](https://developer.android.com/studio/run/emulator-acceleration.html#vm-linux) 。

下载完成后，可能需要几分钟，这取决于互联网连接(仿真器的系统映像大小约为 900 MB)，处理将启动仿真器，然后在其中启动草图。一旦我们的清单 1-1 在模拟器中运行，它应该如图 1-10 所示。

![A432415_1_En_1_Fig10_HTML.jpg](img/A432415_1_En_1_Fig10_HTML.jpg)

**图 1-10.** Running our sketch in the emulator

## 摘要

在第一章中，我们已经了解了什么是处理项目和软件，以及我们如何通过 Android 编程模式使用处理来创建应用。正如我们所看到的，处理软件的一些主要特征是它的最小界面和代码项目的简单结构，它被称为草图。这些特性让我们可以非常快速地在设备或仿真器上开始编写和测试自己的草图。