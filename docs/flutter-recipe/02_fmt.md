# 二、了解工具

没有各种工具的帮助，构建 Flutter 应用是不可能成功的。在开发过程中，我们可能需要使用 `Dart SDK`、`Flutter SDK` 和 `IDEs` 中的工具。善用这些工具可以提高你的生产力。本章涵盖了 `Dart SDK`、`Flutter SDK`、`Android Studio` 和 `VS Code` 工具的使用。

## 2.1 使用 Dart 天文台

### 问题

你想知道一个正在运行的 Flutter app 的内部情况。

### 解决办法

使用 `Dart SDK` 提供的 Dart 天文台。

### 讨论

`Dart Observatory` 是 `Dart SDK` 提供的工具，用于分析和调试 Dart 应用。由于 Flutter 应用也是 Dart 应用，所以 `Observatory` 也可以用于 Flutter 应用。`Observatory` 是调试、跟踪和分析 Flutter 应用的重要工具。天文台允许你

*   查看应用的 CPU 配置文件。
*   查看应用的内存分配配置文件。
*   交互式调试应用。
*   查看应用堆的快照。
*   查看应用生成的日志。

当使用 `flutter run` 启动 Flutter app 时，`Observatory` 也会启动并等待连接。您可以指定 `Observatory` 监听的端口，或者让它默认监听一个随机端口。您可以在命令输出中看到访问天文台的 URL。在浏览器中导航到网址，就可以看到天文台的 UI。

### 注意

为了获得最佳效果，建议在使用天文台时使用谷歌浏览器。其他浏览器可能无法正常工作。

观察站用户界面的顶部显示 Dart 虚拟机信息；见图 2-1 。点击**刷新**按钮更新信息。

![img/479501_1_En_2_Fig1_HTML.jpg](img/479501_1_En_2_Fig1_HTML.jpg)

图 2-1 灾难援助反应队天文台的虚拟机信息

底部显示了分离株列表；参见图 2-2 。每个 Flutter 应用的入口点文件都有一个初始隔离。对于每个隔离，饼图显示虚拟机活动的明细。在饼图的右侧，有一个链接列表指向其他天文台功能的不同屏幕。

![img/479501_1_En_2_Fig2_HTML.jpg](img/479501_1_En_2_Fig2_HTML.jpg)

图 2-2 在 Dart 天文台隔离信息

这些观察屏幕的细节超出了本食谱的范围；参考官方文档( [`https://dart-lang.github.io/observatory/`](https://dart-lang.github.io/observatory/) )进行说明。

## 2.2 使用热重装和热重启

### 问题

当开发 Flutter 应用时，在您进行了一些代码更改后，您希望快速看到结果。

### 解决办法

使用 `Flutter SDK` 提供的热重装和热重启。

### 讨论

在构建移动应用时，能够有效地查看代码更改的效果至关重要，尤其是在构建 UI 时。这使我们能够快速看到实际的 UI 并迭代地更新代码。在更新应用时，保持应用的当前状态也非常重要。否则，手动将应用重置到之前的状态并继续测试会非常痛苦。假设您正在开发的组件只有注册用户可以访问，为了实际测试该组件，如果在应用更新之间没有保留状态，您可能需要在每次进行代码更改时登录。

`Flutter SDK` 提供的热重载是一个杀手级特性，可以显著提高开发人员的工作效率。使用热重新加载，应用更新之间的状态是反常的，因此您可以立即看到 UI 更新，并从您进行更改的最后一个执行点继续开发和测试。

根据 Flutter 应用的启动方式，有不同的方式来触发热重装。只有调试模式下的 Flutter 应用可以热重装:

*   当 app 被命令 `flutter run` 启动时，在终端窗口输入 `r` 触发热重装。
*   当 `Android Studio` 启动应用时，保存文件会自动触发热重装。也可以点击**Flutter 热重装**按钮手动触发。
*   当应用由 `VS Code` 启动时，保存文件会自动触发热重装。也可以用键盘快捷键 `Control-F5` 运行命令 **Flutter: Hot Reload** 来手动触发。

如果应用热重新加载成功，您可以在控制台中看到热重新加载的详细信息。图 2-3 显示了在 `Android Studio` 中保存文件触发热重装时的控制台输出。

![img/479501_1_En_2_Fig3_HTML.jpg](img/479501_1_En_2_Fig3_HTML.jpg)

图 2-3 热重装输出

热重新加载非常有用，您可能希望它对您所做的所有代码更改都可用。不幸的是，仍有一些情况下热重装可能不起作用:

*   您的代码更改会引入编译错误。您需要修复这些编译错误，热重装才能继续。
*   热重新加载会保留应用状态，并尝试使用保留的状态来重新构建小部件树，以反映新的更改。如果您的代码更改修改了状态，那么对小部件的更改可能无法使用旧的保留状态。假设我们有一个小部件，用于显示用户的个人资料信息。在以前的版本中，用户的状态只包含用户名和名称。在新版本中，状态被更新以包括新属性 `email`，并且小部件被更新以显示新属性。热重新加载后，小部件仍然使用旧状态，看不到新属性。在这种情况下，需要热重启来获取状态变化。
*   对全局变量和静态字段的初始值设定项的更改只能在热重启后反映出来。
*   对应用的 `main()` 方法的更改可能只有在热重启后才会反映出来。
*   当枚举类型更改为常规类或常规类更改为枚举类型时，不支持热重新加载。
*   更改类型的泛型声明时，不支持热重新加载。

如果热重新加载不起作用，您仍然可以使用热重启，这将从头重新启动应用。您可以确保热重启将反映您所做的所有更改。根据 Flutter 应用的启动方式，触发热重启有不同的方式:

*   当 app 被 `flutter run` 启动后，在终端窗口输入 `R` 触发热重启。
*   `Android Studio` 启动 app 时，点击**Flutter 热重启**按钮触发热重启。
*   当 `VS Code` 启动 app 时，点击重启按钮，或者从命令面板运行命令**Flutter: Hot Restart**触发热重启。

## 2.3 升级 Flutter SDK

### 问题

您希望让 `Flutter SDK` 保持最新，以获得最新的特性、错误修复和性能改进。

### 解决办法

跟踪不同的 `Flutter SDK` 通道并升级 SDK。

### 讨论

有时，我们可能需要升级 `Flutter SDK` 以获得新功能、错误修复和性能改进。`Flutter SDK` 有不同的渠道获取更新。每个通道实际上是 `Flutter SDK` 的存储库中的一个 Git 分支。执行命令 `flutter channel` 显示所有可用通道；见图 2-4 。标有星形符号的频道是当前频道。在图 2-4 中，电流通道为 `stable`。

![img/479501_1_En_2_Fig4_HTML.jpg](img/479501_1_En_2_Fig4_HTML.jpg)

图 2-4 命令的输出 `flutter channel`

表 2-1 显示了 `Flutter SDK` 的四个通道。

表 2-1 Flutter SDK 通道

| 通道 | 描述 |
| --- | --- |
| `stable` | 稳定构建的渠道。这是产品开发的推荐渠道。 |
| `beta` | 上个月最佳构建频道。 |
| `dev` | 最新全面测试版本的通道。在此通道中运行的测试比 `master` 多。 |
| `master` | 积极开发最新变化的渠道。如果您想尝试最新的功能，这是要跟踪的频道。这个通道中的代码通常工作正常，但有时可能会意外中断。使用本频道风险自担。 |

我们可以使用命令 `flutter channel [<channel-name>]` 切换到不同的频道。例如，`flutter channel master` 切换到 `master` 频道。要获得当前通道的更新，运行命令 `flutter upgrade`。以下命令显示了切换通道的典型方式。

```dart
$ flutter channel master
$ flutter upgrade
```

## 2.4 在 Android Studio 中调试 Flutter 应用

### 问题

您正在使用 `Android Studio` 开发 Flutter 应用，并希望找出代码无法按您预期的方式运行的原因。

### 解决办法

使用 `Android Studio` 内置的 Flutter 调试支持。

### 讨论

调试是开发人员日常工作的重要组成部分。调试时，我们可以在运行时看到实际的代码执行路径，并检查变量值。如果您有使用其他编程语言的经验，您应该已经具备了基本的调试技能。

在 Android Studio 中，你可以点击编辑器中某一行的左边来添加断点。点击**调试**图标或者使用菜单**运行** ➤ **调试**在调试模式下启动 app 见图 2-5 。

![img/479501_1_En_2_Fig5_HTML.jpg](img/479501_1_En_2_Fig5_HTML.jpg)

图 2-5 单击调试图标开始调试

一旦代码执行遇到断点，执行就会暂停。您可以检查变量值，并使用调试工具栏中的按钮交互式地继续执行。在调试模式下，有不同的面板可以查看相关信息。

图 2-6 中的帧视图显示了当前执行的帧。

![img/479501_1_En_2_Fig6_HTML.jpg](img/479501_1_En_2_Fig6_HTML.jpg)

图 2-6 Android Studio 中的框架视图

图 2-7 中的变量视图显示变量和对象的值。在这个视图中，我们还可以添加表达式来监视值。

![img/479501_1_En_2_Fig7_HTML.jpg](img/479501_1_En_2_Fig7_HTML.jpg)

图 2-7 Android Studio 中的变量视图

图 2-8 中的控制台视图显示了显示在控制台上的信息。

![img/479501_1_En_2_Fig8_HTML.jpg](img/479501_1_En_2_Fig8_HTML.jpg)

图 2-8 Android Studio 中的控制台视图

## 2.5 在 Android Studio 中查看 Flutter 应用的概要

### 问题

你希望看到 Flutter 应用的轮廓，以便清楚地了解小部件是如何组织的。

### 解决办法

在 Android Studio 中使用 Flutter Outline 视图。

### 讨论

在 Android Studio 中，可以从菜单**视图** ➤ **工具窗口** ➤ **Flutter 轮廓**打开 Flutter 轮廓视图。此视图显示当前打开文件的树状层次结构；见图 2-9 。Flutter 轮廓视图与文件编辑器相链接。在 Flutter Outline 视图中选择一个元素会使编辑器滚动并突出显示这个元素的源代码。此链接是双向的；编辑器中的选择也会导致在 Flutter 轮廓视图中选择相应的元素。

![img/479501_1_En_2_Fig9_HTML.jpg](img/479501_1_En_2_Fig9_HTML.jpg)

图 2-9 Android Studio 中的 Flutter 轮廓视图

Flutter Outline 视图中的工具栏有不同的操作来管理小部件。例如，中心小部件按钮用一个`Center`小部件包装当前小部件。

## 2.6 调试 VS 代码中的 Flutter 应用

### 问题

您正在使用 VS 代码开发 Flutter 应用，并且想要找出为什么代码没有按照您预期的方式工作。

### 解决办法

使用 VS 代码中内置的 Flutter 调试支持。

### 讨论

在 VS 代码中，你可以点击编辑器中某一行的左边来添加断点。使用菜单**调试** ➤ **开始调试**在调试模式下启动应用。

图 2-10 显示了调试模式下的 VS 代码视图。此视图中有不同的面板:

*   变量–显示变量的值。
*   观察–管理观察表达式并查看其值。
*   调用堆栈–查看当前调用堆栈。
*   断点–添加断点的视图。
*   调试控制台–查看输出到控制台的消息。

顶部的操作栏包含的操作包括继续、单步执行、单步执行、单步执行、重新启动和停止。

![img/479501_1_En_2_Fig10_HTML.jpg](img/479501_1_En_2_Fig10_HTML.jpg)

图 2-10 在 VS 代码中调试

## 2.7 创建 Flutter 项目

### 问题

您想要创建不同类型的 Flutter 项目。

### 解决办法

使用带有不同参数的命令`flutter create`。

### 讨论

`flutter create`是 Flutter SDK 提供的创建 Flutter 项目的命令。在菜谱 1-10 中，我们使用这个命令来创建一个简单的 Flutter 应用。在配方 1-11 中，我们还看到了 Android 提供的向导来创建新的 Flutter 项目，它允许对已创建的项目进行定制。在引擎盖下，Android Studio 也使用了`flutter create`命令。该命令支持不同场景的不同参数。以下代码是`flutter create`的基本用法。输出目录将包含新项目的文件。

```dart
$ flutter create <output directory>
```

#### 项目类型

使用参数`-t`或`--template`指定要创建的项目类型。有四种类型的项目；见表 2-2 。

表 2-2 Flutter 项目类型

| 项目类型 | 描述 |
| --- | --- |
| `app` | Flutter 应用。这是默认类型。 |
| `package` | 一个包含模块化 Dart 代码的可共享的 Flutter 项目。 |
| `plugin` | 一个可共享的 Flutter 项目，包含 Android 和 iOS 平台特定的代码。 |

下面的命令显示了如何创建一个 Flutter 包和插件。

```dart
$ flutter create -t package my_package
$ flutter create -t plugin my_plugin
```

在创建插件的时候，我们也可以使用参数`-i`或者`--ios-language`来指定 iOS 代码的编程语言。Objective-C 的可能值为`objc`，Swift 的可能值为`swift`。默认值为`objc`。对于 Android 代码，我们可以用自变量`-a`或者`--android-language`来指定 Android 代码的编程语言。可能的值是 Java 的`java`和 Kotlin 的`kotlin`。默认值为`java`。以下命令显示了如何使用 Swift for iOS 和 Kotlin for Android 创建一个 Flutter 插件。

```dart
$ flutter create -t plugin -i swift -a kotlin my_plugin
```

#### 代码示例

当创建一个 Flutter 应用时，我们可以使用参数`-s`或`--sample`来指定样本代码作为新应用的文件`lib/main.dart`。给定一个样本 id，该命令尝试加载 URL 为 [`https://docs.flutter.dev/snippets/<sample_id>.dart`](https://docs.flutter.dev/snippets/%253csample_id%253e.dart) 的 dart 文件。

#### 项目配置

创建项目时有一些常规配置可用；参见表 2-3 。

表 2-3 Flutter 项目配置

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `--project-name` | 这个新的 Flutter 项目的名称。该名称必须是有效的 dart 包名称。 | 从输出目录名派生 |
| `--org` | 这个新的 Flutter 项目的组织名称。该值应该采用反向域表示法，例如，`com.example`。该值用作 Android 代码的 Java 包名和 iOS 包标识符中的前缀。 | `com.example` |
| `--description` | 这个新 Flutter 项目的描述。 | 新的 Flutter 项目 |

以下命令使用表 2-3 中的项目配置。

```dart
$ flutter create --org=com.mycompany --description="E-commerce app" my_ecommerce_app
```

#### 启用或禁用功能

有额外的标志来启用或禁用某些功能；见表 2-4 。一次只能指定每对中的一个参数。前缀为`--no`的参数名表示禁用一个特性，另一个表示启用一个特性。例如，`--overwrite`表示启用覆盖，`--no-overwrite`表示禁用覆盖。默认值“开”或“关”分别表示默认情况下该功能是启用还是禁用。例如，`--overwrite`和`--no-overwrite`对的默认值 Off 表示默认使用`--no-overwrite`。

表 2-4 `flutter create`的特点

# 2.8 运行 Flutter 应用

## 问题

你想运行 Flutter 应用。

## 解决办法

使用带有不同参数的命令`flutter run`。

## 讨论

`flutter run`是 Flutter SDK 提供的启动 Flutter apps 的命令。`flutter run`针对不同的使用场景有很多说法。

### 不同的构建风格

默认情况下，`flutter run`会构建应用的调试版本。调试版本适用于支持热重装的开发和测试。对于不同的场景，您可以使用其他的构建风格；见表 2-5 。

**表 2-5 构建 Flutter 运行的风味**

| 争论 | 描述 |
| --- | --- |
| `--debug` | 调试版本。这是默认的构建风格。 |
| `--profile` | 专门用于性能分析的版本。此选项目前不支持模拟器目标。 |
| `--release` | 准备发布到 app store 的发布版本。 |
| `--flavor` | 由特定于平台的构建设置定义的自定义应用风格。这需要在 Android Gradle 脚本和自定义 Xcode 方案中使用产品风格。 |

### 其他选项

参数`-t`或`--target`指定应用的主入口点文件。它必须是一个包含`main()`方法的 Dart 文件。默认值为`lib/main.dart`。下面的命令使用`lib/app.dart`作为入口点文件。

```dart
$ flutter run -t lib/app.dart
```

如果您的应用有不同的路线，请使用参数`--route`来指定运行应用时要加载的路线。

如果你想记录正在运行的 Flutter app 的进程 id，使用参数`--pid-file`指定文件来写进程 id。有了进程 id，您可以发送信号`SIGUSR1`来触发热重装，发送信号`SIGUSR2`来触发热重启。在下面的命令中，进程 id 被写入文件`~/app.pid`。

```dart
$ flutter run --pid-file ~/app.pid
```

现在我们可以使用`kill`向正在运行的 Flutter app 发送信号。

```dart
$ kill -SIGUSR1 $(<~/app.pid)
$ kill -SIGUSR2 $(<~/app.pid)
```

表 2-6 显示了`flutter run`支持的其他论点。

**表 2-6 `flutter run`的额外参数**

| 争论 | 描述 | 缺省值 |
| --- | --- | --- |
| `--hot` / `--not-hot` | 是否应启用热重装。 | 在 |
| `--build` / `--no-build` | 在运行应用之前，是否应该构建它。 | 在 |
| `--pub` / `--no-pub` | 是否先运行`flutter packages get`再运行。 | 在 |
| `--target-platform` | 为 Android 设备构建应用时，指定目标平台。可能的值有`default`、`android-arm`和`android-arm64`。 | `default` |
| `--observatory-port` | 指定观察站调试器连接的端口。 | `0`(随机自由港) |
| `--start-paused` | 让应用以暂停模式启动，并等待调试器连接。 | |
| `--trace-startup` | 开始追踪。 | |
| `--enable-software-rendering` | 使用 Skia 启用渲染。 | |
| `--skia-deterministic-rendering` | 与`--enable-software-rendering`一起使用时，提供 100%确定性 Skia 渲染。 | |
| `--trace-skia` | 启用 Skia 代码跟踪。 | |

图 2-11 显示运行命令`flutter run`的输出。从输出中，我们可以看到正在运行的 app 的天文台端口，这对于其他 Flutter SDK 命令与正在运行的 app 协同工作非常重要。我们可以通过按不同的键与控制台进行交互。例如，按“r”触发热重装。按下“h”后，`flutter run`会显示一条关于它可以接受的所有命令的帮助消息。

![img/479501_1_En_2_Fig11_HTML.jpg](img/479501_1_En_2_Fig11_HTML.jpg)

**图 2-11 Flutter 运行命令的输出**

# 2.9 构建 Flutter 应用二进制文件

## 问题

你想为 Android 和 iOS 平台构建应用二进制文件。

## 解决办法

使用命令`flutter build`。

## 讨论

为了将 Flutter 应用部署到设备上并发布到应用商店，我们需要为 Android 和 iOS 平台构建二进制文件。命令`flutter build`支持构建这些二进制文件。

### 为 Android 构建 APK 文件

命令`flutter build apk`为你的应用构建 APK 文件。表 2-7 显示了该命令支持的参数。

**表 2-7 Flutter 生成参数 apk**

| 争论 | 描述 |
| --- | --- |
| `--debug` | 构建调试版本。 |
| `--profile` | 构建一个专门用于性能分析的版本。 |
| `--release` | 构建发布版本，准备发布到 app store。 |
| `--flavor` | 构建由特定于平台的构建设置定义的自定义应用风格。这需要在 Android Gradle 脚本和自定义 Xcode 方案中使用产品风格。 |
| `--pub` / `--no-pub` | 构建 app 前是否运行`flutter packages get`。 |
| `--build-number` = | 一个整数，用于指定递增的内部版本号。对于每个版本，该值必须是唯一的。该值被用作“`versionCode`”。 |
| `--build-name` = | 格式为`x.y.z`的字符串版本号。该值被用作“`versionName`”。 |
| `--build-shared-library` | 编译成 a∫。所以归档吧。 |
| `--target-platform` | 目标平台。可能的值是`android-arm`和`android-arm64`。 |

建立 APK 文件时，`--release`是默认模式。下面的命令构建了一个发布版本，版本号为`5`，版本名为`0.1.0`。

```dart
$ flutter build apk --build-number=5 --build-name=0.1.0
```

### 为 iOS 构建

命令`flutter build ios`构建 iOS 应用捆绑包。该命令的参数`--debug`、`--profile`、`--release`、`--flavor`、`--pub`、`--no-pub`、`--build-number`和`--build-version`与`flutter build apk`相同。`--build-number`的值作为`CFBundleVersion`，而`--build-name`的值作为`CFBundleShortVersionString`。

它也有其他的论点；参见表 2-8 。

表 2-8

颤动构建 ios 的额外参数

| 参数 | 描述 |
| --- | --- |
| `--simulator` | 为 iOS 模拟器创建一个版本。 |
| `--no-simulator` | 为 iOS 设备构建一个版本。 |
| `--codesign` / `--no-codesign` | 是否对应用包进行签名。默认值为`--codesign`。 |

默认情况下，`flutter build ios`为设备构建 app，即使用`--no-simulator`。以下命令为模拟器构建了一个调试版本，但没有对应用包进行签名。

```dart
$ flutter build ios --debug --no-codesign --simulator
```

## 2.10 安装 Flutter 应用

### 问题

你想把 Flutter 应用安装到模拟器或者设备上。

### 解决办法

使用命令`flutter install`。

### 讨论

命令`flutter install`将当前的 Flutter 应用安装到仿真器或设备上。要安装该应用，您需要至少启动一个模拟器或连接一个设备。在安装应用之前，目标仿真器或设备应该有一个可用的二进制文件。首先使用`flutter build`构建二进制文件。

以下命令安装构建的二进制文件。

```dart
$ flutter install
```

## 2.11 管理包

### 问题

你想要管理 Flutter 应用的依赖关系。

### 解决办法

使用命令`flutter packages`。

### 讨论

使用包是管理项目依赖关系的捷径。Flutter 继承了相同的依赖性管理方式。你可能在其他编程平台上看到过类似的概念。为了让依赖关系管理工作，我们需要有一种方法来描述可共享的组件及其依赖关系。我们还需要一个工具来获取依赖关系。表 2-9 显示了不同平台的包管理工具。Flutter SDK 使用命令`flutter packages`来管理依赖关系，它使用了底层的 Dart `pub`工具。

表 2-9

包管理工具

| 平台 | 描述文件 | 工具 |
| --- | --- | --- |
| Node.js | `package.json` | 新公共管理故事 |
| 镖摆动 | `pubspec.yaml` | `pub` `flutter packages` |
| 爪哇 | `pom.xml` `build.gradle` | 专家格拉德尔 |
| 红宝石 | `Gemfile` | 大错 |

命令`flutter packages get`下载 Flutter 项目中的依赖包。命令`flutter packages upgrade`升级一个 Flutter 项目中的包。这两个命令简单地围绕 Dart 的底层`pub`工具。我们也可以使用`flutter packages pub`直接调用 Dart `pub`工具。命令`flutter packages`不能做太多，因为它提供的功能有限。您可以随时使用`flutter packages pub`将任务委派给 Dart `pub`工具。

### 注意

你应该使用`flutter packages get`和`flutter packages upgrade`来管理 Flutter 应用的依赖关系。不应使用 Dart pub 工具中的命令`pub get`和`pub upgrade`。如果您需要 Dart `pub`工具的更多功能，请使用`flutter packages pub`。

命令`flutter packages test`与`pub run test`相同，但与`flutter test`不同。由`flutter packages test`运行的测试托管在一个纯 Dart 环境中，所以像`dart:ui`这样的库是不可用的。这使得测试运行得更快。如果您正在构建不依赖于 Flutter SDK 中任何包的库，您应该使用这个命令来运行测试。

## 2.12 运行 Flutter 试验

### 问题

您已经为 Flutter 应用编写了测试，并且您想要确保这些测试通过。

### 解决办法

使用命令`flutter test`。

### 讨论

测试是可维护软件项目的重要组成部分。你应该对 Flutter 应用进行测试。命令`flutter test`运行 Flutter 应用的测试。运行该命令时，您可以提供一个以空格分隔的相对文件路径列表，以指定要运行的测试文件。如果没有提供文件，则包含`test`目录中文件名以`_test.dart`结尾的所有文件。下面的命令运行测试文件`test/mytest.dart`。

```dart
$ flutter test test/mytest.dart
```

#### 筛选要运行的测试

参数`--name`指定正则表达式来匹配要运行的测试的名称。一个测试文件可以包含多个测试。如果只需要做简单的子串匹配，就用`--plain-name`代替。以下命令显示了`--name`和`--plain-name`的用法。

```dart
$ flutter test --name="smoke\d+"
$ flutter test --plain-name=smoke
```

您可以使用`--name`和`--plain-name`指定多个匹配条件。要运行的测试需要匹配所有给定的条件。以下命令同时使用了`--name`和`--plain-name`。

```dart
$ flutter test --name="smoke.*" --plain-name=test
```

#### 测试覆盖率

如果你想知道你的测试的覆盖范围，使用参数`--coverage`。测试结束后，`flutter test`生成测试覆盖信息并保存到文件`coverage/lcov.info`中。可以使用参数`--coverage-path`指定覆盖信息的输出路径。如果你有基本的覆盖率数据，你可以把它放入路径`coverage/lcov.base.info`并传递参数`--merge-coverage`到`flutter test`，然后 Flutter SDK 会使用 lcov 合并这两个覆盖率文件。

要查看覆盖率报告，您需要安装 lcov。在 macOS 上，可以使用自制软件安装 lcov。

```dart
$ brew install lcov
```

命令`genhtml`从 lcov 覆盖信息文件生成 HTML 文件。以下命令生成 HTML 覆盖率报告。打开生成的文件`index.html`查看报告。

```dart
$ genhtml coverage/lcov.info --output-directory coverage_report
```

#### 调试测试

如果你想调试一个测试文件，你可以使用参数`--start-paused`。这种模式下只允许一个测试文件。执行会暂停，直到连接了调试器。以下命令调试文件`test/simple.dart`。

```dart
$ flutter test --start-paused test/simple.dart
```

#### 其他选项

还有其他有用的论据；参见表 2-10 。

表 2-10

`flutter test`的额外参数

| 参数 | 描述 | 缺省值 |
| --- | --- | --- |
| `--j`，`--concurrency` | 要运行的并发测试的数量。 | `6` |
| `--pub` / `--no-pub` | 是否在运行测试之前运行`flutter packages get`。 | 在 |

## 2.13 分析代码

### 问题

您的 Flutter 代码编译成功，并且在测试中看起来不错。但是，您想知道在您的代码中是否有任何潜在的错误或不良的代码实践。

### 解决办法

使用命令 `flutter analyze`。

### 讨论

即使您的代码成功编译并通过了所有测试，代码仍有可能存在潜在的错误或不好的味道。例如，声明了一个局部变量，但从未使用过。尽可能保持代码的整洁是一个好习惯。Dart 提供了分析器来分析源代码以发现潜在的错误。

命令 `flutter analyze` 接受目录列表来扫描 Dart 文件。如果没有提供路径，`flutter analyze` 只分析当前工作目录。以下命令分析目录 `~/my_app/lib`。

```dart
$ flutter analyze ~/my_app/lib
```

分析结果可以用参数 `--write` 写入文件。默认情况下，结果会写入控制台。您还可以传递参数 `--watch` 让分析器观察文件系统的变化，并连续运行分析。

表 2-11 显示了 `flutter analyze` 的额外参数。

**表 2-11 `flutter analyze` 的额外参数**

| 参数 | 描述 | 默认值 |
| :--- | :--- | :--- |
| `--current-package` / `--no-current-package` | 是否分析当前项目。如果 `--no-current-package` 被启用并且没有指定目录，那么将不进行任何分析。 | 是 |
| `--pub` / `--no-pub` | 运行分析前是否运行 `flutter packages get`。 | 是 |
| `--preamble` / `--no-preamble` | 是否显示正在分析的当前文件。 | 是 |
| `--congratulate` / `--no-congratulate` | 是否在没有错误、警告、提示或 lints 的情况下显示输出。 | 是 |
| `--watch` | 持续监视文件系统的变化，并运行分析作为响应。 | |

命令 `flutter analyze` 将代码分析委托给 Dart `dartanalyzer` 工具。我们可以使用项目根目录中的文件 `analysis_options.yaml` 来定制分析行为。

图 2-12 显示了在代码中发现一个问题的 `flutter analyze` 的输出。

![img/479501_1_En_2_Fig12_HTML.jpg](img/479501_1_En_2_Fig12_HTML.jpg)

**图 2-12 Flutter 分析命令的输出**

## 2.14 管理仿真器

### 问题

您希望管理 Flutter SDK 使用的不同模拟器。

### 解决办法

使用命令 `flutter emulators`。

### 讨论

在为 Flutter SDK 设置 Android 和 iOS 平台时，我们还为 Android 和 iOS 创建了模拟器。对于 Android，我们可以使用 AVD 管理器来管理仿真器。对于 iOS，我们可以使用 Xcode 来管理模拟器。如果我们能以同样的方式管理 Android 模拟器和 iOS 模拟器，那将非常方便。命令 `flutter emulators` 是管理仿真器的工具。

运行 `flutter emulators` 显示所有可供 Flutter SDK 使用的仿真器；见图 2-13。

![img/479501_1_En_2_Fig13_HTML.jpg](img/479501_1_En_2_Fig13_HTML.jpg)

**图 2-13 指令 Flutter 模拟器的输出**

要启动模拟器，使用 `flutter emulators --launch <emulator_id>`。以下命令启动 `Nexus_6P_API_28` 模拟器。您只需要提供部分 ID 来找到要启动的模拟器。部分 ID 只能匹配一个仿真器。

```dart
$ flutter emulators --launch Nexus
```

我们还可以使用 `flutter emulators --create` 创建一个新的 Android 模拟器。下面的命令创建一个名为 `Pixel` 的新模拟器。此命令只能创建基于像素设备的模拟器。

```dart
$ flutter emulators --create --name Pixel
```

## 2.15 截图

### 问题

你想截图你正在运行的应用。

### 解决办法

使用命令 `flutter screenshot`。

### 讨论

Android 模拟器和 iOS 模拟器都提供了截图的原生功能。对于 iOS 模拟器，这可以使用菜单 **文件** ➤ **新屏幕截图** 来完成。对于 Android 模拟器，这可以通过点击浮动控制栏中的屏幕截图图标来完成。但是使用 UI 控件并不方便。默认情况下，模拟器拍摄的屏幕截图会保存到桌面。您必须配置模拟器以保存到所需的位置。

命令 `flutter screenshot` 比模拟器中的内置特性更容易使用。可以使用参数 `-o` 或 `--output` 指定保存截图的位置；请参见以下命令。

```dart
$ flutter screenshot -o ~/myapp/screenshots/home.png
```

`flutter screenshot` 可以拍摄不同类型的截图。参数 `--type` 接受表 2-12 中的值。

**表 2-12 截图的类型**

| 类型 | 描述 |
| :--- | :--- |
| `Device` | 使用设备的原生屏幕截图功能。该屏幕截图包括当前显示的整个屏幕。这是默认类型。 |
| `Rasterizer` | 使用光栅化器渲染的 Flutter 应用的屏幕截图。 |
| `skia` | 渲染成 Skia 图片的 Flutter app 截图。 |

对于 `rasterizer` 和 `skia` 类型，需要参数 `--observatory-port` 提供运行 app 的 Dart 天文台端口号。该端口显示在命令 `flutter run` 的输出中。

## 2.16 附加到正在运行的应用

### 问题

你的 Flutter 应用不是用 `flutter run` 启动的，但是你需要想和它互动。

### 解决办法

使用命令 `flutter attach`。

### 讨论

当使用 `flutter run` 启动 Flutter 应用时，我们可以使用控制台进行交互。但是，该应用也可以通过其他方式启动。例如，我们可以关闭设备上的应用，然后再打开它。在这种情况下，我们失去了对正在运行的应用的控制。`flutter attach` 提供了一种连接正在运行的应用的方式。

如果应用已经在运行，并且你知道它的观测站的端口，使用 `flutter attach --debug-port` 来连接它。以下命令附加到正在运行的应用。

```dart
$ flutter attach --debug-port 10010
```

如果没有提供观察端口，`flutter attach` 会开始监听和扫描新激活的应用。当检测到一个新的天文台时，这个命令会自动连接到应用。

```dart
$ flutter attach
```

在图 2-14 中，`flutter attach` 最初在等待一个新的 Flutter app 启动。一旦一个 Flutter 应用被启动，`flutter attach` 连接到它并显示与 `flutter run` 相同的控制台。

![img/479501_1_En_2_Fig14_HTML.jpg](img/479501_1_En_2_Fig14_HTML.jpg)

**图 2-14 Flutter 附着命令的输出**

## 2.17 跟踪正在运行的 Flutter 应用

### 问题

你想跟踪一个正在运行的应用的执行。

### 解决办法

使用命令 `flutter trace`。

### 讨论

要开始跟踪，我们需要知道正在运行的应用的观察站端口，并用参数 `--debug-port` 将这个端口提供给 `flutter trace`。默认情况下，跟踪运行 `10` 秒，并将结果 JSON 文件写入当前目录，文件名如 `trace_01.json`、`trace_02.json` 等等。在下面的命令中，观察端口是 `51240`。

```dart
$ flutter trace --debug-port=51240
```

使用参数 `-d` 或 `--duration` 指定跟踪运行的持续时间(秒)。以下命令运行跟踪 5 秒钟。

```dart
$ flutter trace --debug-port=51240 -d 5
```

如果您喜欢手动控制跟踪进度，您可以先使用`flutter trace --start`开始跟踪，然后在稍后使用`flutter trace --stop`停止跟踪。值得注意的是，调用`flutter trace --stop`时，跟踪需要等待`--duration`中指定的时间后才会停止。在下面的命令中，在第二个`flutter trace --stop`之后，跟踪再等待 10 秒才停止，这是`--duration`的默认值。

```dart
$ flutter trace --start
$ flutter trace --stop
```

要立即停止跟踪，请使用以下命令。

```dart
$ flutter trace --stop -d 0
```

## 2.18 配置 Flutter SDK

### 问题

你想配置不同设置的 Flutter SDK。

### 解决办法

使用命令`flutter config`。

### 讨论

命令`flutter config`允许配置一些 Flutter SDK 设置。表 2-13 显示了`flutter config`的参数。

**表 2-13 `flutter config`的参数**

| 参数 | 描述 | 默认值 |
| :--- | :--- | :--- |
| `--analytics` / `--no-analytics` | 是否报告匿名工具使用统计和崩溃报告。 | 在 |
| `--clear-ios-signing-cert` | 清除已存储的用于为 iOS 设备部署的应用签名的开发证书。 | |
| `--gradle-dir` | 设置 Gradle 安装目录。 | |
| `--android-sdk` | 设置 Android SDK 目录。 | |
| `--android-studio-dir` | 设置 Android Studio 安装目录。 | |

要删除设置，只需将其配置为空字符串。以下命令禁用分析报告。

```dart
$ flutter config --no-analytics
```

## 2.19 显示应用日志

### 问题

您希望看到运行在模拟器或设备上的 Flutter 应用生成的日志。

### 解决办法

使用命令`flutter logs`。

### 讨论

即使我们可以调试 Flutter 应用的代码来找出某些问题的原因，日志对于错误诊断仍然非常有价值。在 Flutter 应用中生成日志最简单的方法是调用`print()`方法。命令`flutter logs`监视设备上生成的日志，并打印到控制台。

```dart
$ flutter logs
```

如果您想在读取日志之前清除日志历史，请使用参数`-c`或`--clear`。

```dart
$ flutter logs -c
```

图 2-15 显示了`flutter logs`的输出。

![img/479501_1_En_2_Fig15_HTML.jpg](img/479501_1_En_2_Fig15_HTML.jpg)

**图 2-15 Flutter 日志命令的输出**

## 2.20 格式化源代码

### 问题

您希望确保应用的源代码遵循相同的代码风格。

### 解决办法

使用命令`flutter format`。

### 讨论

让你的应用拥有相同的代码风格是一个很好的实践，特别是对于开发团队。一致的代码风格也有利于代码评审。命令`flutter format`可以格式化源代码文件，以匹配 Dart 的默认代码样式。

要运行`flutter format`，您需要提供一个用空格分隔的路径列表。以下命令格式化当前目录。

```dart
$ flutter format .
```

`flutter format`简单地将格式化任务委托给 Dart `dartfmt`工具。代码样式在 Dart 官方指南（[`https://dart.dev/guides/language/effective-dart/style`](https://dart.dev/guides/language/effective-dart/style)）中有描述。表 2-14 显示了`flutter format`的额外参数。

**表 2-14 Flutter 格式的额外参数**

| 参数 | 描述 |
| :--- | :--- |
| `-n`，`--dry-run` | 只显示哪些文件将被修改，而不实际修改它们。 |
| `--set-exit-if-changed` | 如果该命令改变了格式，返回退出代码`1`。 |
| `-m`，`--machine` | 将输出格式设置为 JSON。 |

## 2.21 列出连接的设备

### 问题

您希望看到所有可以被 Flutter SDK 使用的连接设备。

### 解决办法

使用命令`flutter devices`。

### 讨论

Flutter SDK 要求在运行某些命令之前至少准备好一个仿真器或设备。Flutter SDK 使用术语“设备”来指代 Android 模拟器、iOS 模拟器和真实设备。命令`flutter devices`列出了 Flutter SDK 可以使用的所有设备。图 2-16 显示了`flutter devices`的输出。

![img/479501_1_En_2_Fig16_HTML.jpg](img/479501_1_En_2_Fig16_HTML.jpg)

**图 2-16 Flutter 装置的输出**

## 2.22 运行集成测试

### 问题

您已经使用 Flutter Driver 编写了集成测试，并且想要运行这些测试。

### 解决办法

使用命令`flutter drive`。

### 讨论

Flutter Driver 是 Flutter SDK 提供的运行集成测试的工具。当运行集成测试时，应用本身运行在模拟器或设备上，但是测试脚本运行在您的本地机器上。在测试期间，测试脚本连接到正在运行的应用，并向应用发送命令来模拟不同的用户操作。测试脚本可以执行像点击和滚动这样的动作。它还可以读取小部件属性并验证它们的正确性。

`flutter drive`是运行集成测试的命令。它可以自己启动应用或连接到现有的运行应用。当`flutter drive`启动 app 时，它可以取与`flutter run`相同的参数，包括`--debug`、`--profile`、`--flavor`、`--route`、`--target`、`--observatory-port`、`--pub`、`--no-pub`、`--trace-startup`。这些参数与`flutter run`中的含义相同。连接已有 app 时，需要用已有 app 的天文台 URL 指定参数`--use-existing-app`；请参见以下命令。

```dart
$ flutter drive --use-existing-app=http://localhost:50124
```

当启动测试脚本时，`flutter drive`根据应用的入口点文件使用一个约定来定位测试脚本文件。使用参数`--target`指定入口点文件，默认值为`lib/main.dart`。`flutter drive`试图在`test_driver`目录中找到同名但带有后缀`_test.dart`的测试脚本文件。例如，如果入口点文件是`lib/main.dart`，它试图找到测试脚本文件`test_driver/main_test.dart`。您可以使用参数`--driver`明确地指定测试脚本文件；请参见以下命令。

```dart
$ flutter drive --driver=test_driver/simple.dart
```

如果应用由`flutter drive`启动，那么应用将在测试脚本完成后停止，除非参数`--keep-app-running`被指定为保持运行。当连接到一个现有的应用时，应用在测试脚本完成后继续运行，除非参数`--no-keep-app-running`被指定来停止它。以下命令在测试后保持应用运行。

```dart
$ flutter drive --keep-app-running
```

## 2.23 启用 Flutter SDK 命令的 Bash 完成

### 问题

当键入 Flutter SDK 命令时，您希望为您的 shell 提供完成支持。

### 解决办法

使用命令`flutter bash-completion`设置完成。

### 讨论

有了 shell 完成支持，当您键入一些命令时，shell 会尝试完成它。`flutter bash-completion`打印设置脚本，以支持 bash 和 zsh 的完成。如果没有提供参数，安装脚本将被打印到控制台。如果提供了文件路径，安装脚本将被写入该文件。

在 macOS 上，我们可以先用自制软件安装`bash-completion`。

```
$ brew install bash-completion
```

如果您正在使用 bash，您需要修改文件`~/.bash_profile`来添加下面一行。

```
[ -f /usr/local/etc/bash_completion ] && . /usr/local/etc/bash_completion
```

然后可以运行`flutter bash-completion`将设置脚本保存到目录`/usr/local/etc/bash_completion.d`；请参见以下命令。

```
$ flutter bash-completion /usr/local/etc/bash_completion.d/flutter
```

最后，您应该运行`source ~/.bash_profile`或重启 shell 来实现完成。

如果您正在使用 zsh，您可以将设置脚本添加到文件`~/.zshrc`中。首先你需要在`~/.zshrc`的顶部添加下面一行。

```
autoload bashcompinit
bashcompinit
```

然后您需要运行下面的命令来将设置脚本添加到`~/.zshrc`。

```
$ flutter bash-completion >> ~/.zshrc
```

最后，您应该运行`source ~/.zshrc`或重启 shell 来实现完成。

## 2.24 清理 Flutter 应用的构建文件

### 问题

你想要清理 Flutter 应用的构建文件。

### 解决办法

使用命令`flutter clean`。

### 讨论

命令`flutter clean`删除`build`目录中的文件。`build`目录的磁盘空间可能很大，即使对于小应用也是如此。比如搭建好 Flutter sample app 后，`build`目录的大小大概是 200M。学习 Flutter 的时候，可能会创建很多小 app 进行测试。当你认为你已经使用完这些应用时，运行`flutter clean`是个好主意。你会发现你可以回收大量的磁盘空间。

## 2.25 管理 Flutter SDK 缓存

### 问题

你想要显式地管理 Flutter SDK 的缓存。

### 解决办法

使用命令`flutter precache`。

### 讨论

Flutter SDK 在`bin/cache`目录中保存了所需工件的缓存。该目录包含 Dart SDK、Flutter 引擎、材质字体和 Gradle wrapper 的二进制文件。如果该缓存不存在，则会自动填充。命令`flutter precache`显式更新缓存。除了`config`、`precache`、`bash-completion`和`upgrade`命令之外，大多数 Flutter 命令在执行前都会自动更新缓存，所以大多数时候你不需要显式运行这个命令。

`flutter precache`有参数`-a`或`--all-platforms`来指定是否应该下载所有平台的工件。默认情况下，只下载当前平台的工件。

```
$ flutter precache -a
```

## 2.26 摘要

这一章是关于你在开发 Flutter 应用时可能需要用到的工具。您可能不需要使用所有这些工具。在`ide`的帮助下，您可以执行`ide`中的大多数操作。这些工具的知识仍然很有价值，因为您可以使用这些工具做更多的事情。在下一章中，我们将看到关于 Dart 语言基本部分的配方。