# 四、探索你的第一个项目

在第三章中，我向你介绍了在 AVD 上编写和运行你的第一个 Android 应用所需要的一切，目标是让你很快沉浸在 Android Studio、仿真器和你的第一部分编码中。我们很快就有结果了！但是当我们快速浏览的时候，你几乎肯定会有一大堆没有答案的问题冒出来。在这一章中，我们将开始深入许多主题，从你的新 Android 项目的结构和特性开始。这应该开始回答这些问题，并建立你的知识。

## 查看整个 Android 项目结构

为了熟悉 Android 项目各个部分的结构和目的，从 30000 英尺(或者 10000 米，对于公制单位来说)的视角开始会有所帮助。从上一章来看你的项目的整个布局，结果是惊人的大。虽然您只编辑了一个文件，但是 new project 向导已经为您创建了许多其他文件，并且在创建项目时，还会复制或添加其他文件，如 Java 库、Android SDK 等等。

要查看这个完整视图，请使用 Android Studio 窗口的左侧窗格，即所谓的项目浏览器视图，来展开 `app` 文件夹；然后是它下面的文件夹比如 `manifests`、`java` 等等；以及从顶层向下的所有其他文件夹。您将最终得到一个类似于图 4-1 的整个项目的视图(注意，为了节省空间，我并排显示了长项目浏览器的连续视图)。

![img/499629_1_En_4_Fig1_HTML.jpg](img/499629_1_En_4_Fig1_HTML.jpg)

图 4-1

项目浏览器中项目的逻辑 Android 视图

您看到的默认视图称为 Android 视图，旨在简化项目所有组成部分的显示方式。这种简化的目标是让您专注于您(开发人员)编写或编辑的部分，而将其他大部分支持文件排除在外。

从这个完整的项目 Android 视图中，您可以看到项目被分解成五个主要的文件组，它们代表了项目的不同部分。

### 使用清单

在项目浏览器的 Android 视图中显示的第一组文件是您的清单文件。对于像 `MyFirstApp` 这样的新项目，您只需要关注一个清单文件，即名为 `AndroidManifest.xml` 的文件。

这是您的 Android Manifest 文件，它的作用就像是您的 Android 应用的主控制文件。在 Android Manifest 文件中，您能够控制您的应用的许多主要参数和行为，包括声明您的应用需要什么权限才能运行，它可以与什么服务交互，组成应用的活动，以及应用需要和支持的 Android SDK 级别。

我们将在本章后面更深入地讨论这些核心概念，包括定义 Android 意义上的活动和服务。现在，让我们看看您的 `AndroidManifest.xml` 文件的内容，您可以在清单 4-1 中看到。

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="org.beginningandroid.myfirstapp">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">

        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

Listing 4-1 The contents of your new `AndroidManifest.xml` file

正如您可能从文件名中猜到的那样，内容是 XML 格式的。对于第一次接触 XML 的人来说，第八章提供了 Android 开发中 XML 的完整介绍。一旦熟悉了 XML 的基础知识，就可以跳过这个主题，回到这一点。

Android 使用 XML 文档的根元素 `<manifest>`，然后引入两个关键属性：名称空间声明和包声明。就名称空间而言，Android 惯例是只在属性级别使用它们，而不是在元素中使用它们。包名 `org.beginningandroid.myfirstapp` 对你来说应该很熟悉，因为这是我们在第三章的项目设置向导中提供的包名。除了提供这种必要的映射来确保应用的完全限定包名的唯一性之外，这种技术还允许我们在将来需要引用应用本身时使用简写。

您可以在清单中看到这一点，第一个 `<activity>` 元素以 `<activity android:name=".MainActivity">` 的形式被引入。这里，前导点是在 `<manifest>` 包属性中引用的完整包名的简写。实际上，这意味着内部引用的名称要短得多，所以在这个例子中，用 `.MainActivity` 代替 `org.beginningandroid.myfirstapp.MainActivity`。我知道我更喜欢打哪一个。

清单文件还包括其他关键功能。例如，`android:icon` 和 `android:roundIcon` 属性引用了两个资源文件，这两个文件在 Android 设备的启动器屏幕和小部件屏幕上为您的应用提供了方形和圆形图标版本。`android:label` 属性保存了你的应用的名字。

另一个重要的条目是前面提到的 `<activity android:name=".MainActivity">`。这个条目，包括子元素 `<intent-filter>`，向 Android 指示当应用启动并且键意图 `android.intent.action.MAIN` 被触发时，它应该响应哪个活动。我们将在这一章中很快详细介绍这些概念，但是现在你可以认为这是一种 Android 方式来标记你的应用启动时第一次向用户显示的内容。

### 与 Java 共舞

Android 项目浏览器视图的第二和第三个主要区域是 Java 源文件。这些是文本文件，其中编写了 Java 代码，使您的应用具有生命力，并执行您希望应用具有的动作、特性和行为。

您将看到两个高级文件夹，一个用于 `Java`，一个用于 `Java (generated)`。事实上，在这个阶段，这两个区域中的所有文件都已经为您生成了，但是一般来说，当您开发应用时，您将更改 `Java` 树中的文件，添加新文件，等等，并让 Android Studio 及其集成工具自动处理 `Java (generated)` 文件。

现在有一个文件需要特别注意，那就是在 `Java` ➤ `org.beginningandroid.myfirstapp` 文件夹下的 `MainActivity` 文件。磁盘上的文件其实叫 `MainActivity.java`，项目浏览器中的 Android 视图是隐藏文件扩展名的。这个 `MainActivity` 文件是应用启动时运行的代码，它基于前面提到的 Android Manifest 文件中的配置。

我们将在这一章的后面以及本书以后的许多章节中深入探讨活动的含义。

### 利用资源变得足智多谋

新项目中文件的第四个主要区域是资源文件，位于 `res` 文件夹及其子文件夹中。在不同类别的资源中，有相当多的项目为您生成。

#### 可抽的

Drawables 是 Android 将在屏幕上绘制或渲染的东西，作为应用的一部分。这意味着既有正常的图像，如艺术作品、图表和其他静态图像，也有在运行时根据指令生成的图像。

第一种 drawables 表示在您可能熟悉的典型图像文件中，如 GIF、JPEG 和 PNG 文件。Android 有放大和缩小图像的机制，以适应各种密度的屏幕/显示器，还可以让你存储同一张图像的不同分辨率版本，以避免缩放。在第十四章中，我们将深入研究图像、照片和艺术品的创作以及 Android 应用的技术。

Android 支持的第二种可绘制图像是它在运行时根据 XML 文件中提供的规范创建的矢量图像。您可以在您的新项目中看到两个提供矢量图形指令的 XML 文件示例—`ic_launcher_background.xml` 和 `ic_launcher_foreground.xml`。

#### 布局

在第 9 和 10 章中，我们将详细探讨应用的布局和 UI 设计，涵盖一系列选项和风格。当您在第三章创建新项目时，您会记得为您的项目选择了“空活动”选项。Android Studio 使用这个选项来设置默认布局，它出现在 layout 子文件夹下的文件`activity_main.xml`中。

同样，这是一个 XML 文件，Android 在定义活动的初始布局和行为特征时大量使用了 XML。如果您将一个活动想象成 Android 应用中的一个屏幕或窗口，然后由用户使用，那么 XML 布局就提供了如何创建和呈现界面的描述。当您的`MainActivity` Java 代码想要在屏幕上绘制活动时，会使用这个`activity_main.xml`布局。这个过程在 Android 世界中被称为“膨胀”，适用于布局整个活动界面的过程，以及它的任何子集，如创建一个菜单或在另一个布局中动态添加一个布局。随着应用的增长，该文件夹中活动布局 XML 文件的数量也会增加。

### 贴图

你可以把`mipmap`文件夹看作是`drawable`文件夹的一个特例。如果 drawables 是用于任何目的的图像或艺术品，则 mipmap 条目专门用于您的应用和 Android 设备的启动器屏幕的图标文件。`ic_launcher`文件夹保存了图标的方形版本，`ic_launcher_round`保存了相同图标的圆形版本。每个文件的多个实例以不同的分辨率(显示密度)存储，Android 将根据设备的显示特征以及应用或设备可能使用的任何显式配置覆盖，自动确定使用哪个密度版本。

我们将在后面的章节中更多地讨论显示密度及其含义。

### 在价值中寻找价值

在`values`文件夹中，您会发现专门用于保存字符串、尺寸、样式和其他参考信息的文件。这种方法体现了几乎所有编程语言和环境中都有的简单抽象技术。与其在应用代码和配置文件中添加可能经常在许多地方重复的硬编码值，不如使用抽象来引用代码以外的某个值的单个定义，这样会使代码更干净，更不容易出错。这在许多方面都有帮助，例如为许多不同的屏幕尺寸和分辨率创建和使用价值资源提供了一个管理良好的机制。

在您当前的项目中，您可以看到应用名称出现在`strings.xml`文件中。与其将我们的`"MyFirstApp"`作为字符串嵌入到项目中任何需要的地方，不如在`strings.xml`文件中引用这个条目。如果我们需要改变这个值，我们可以在一个地方完成，并且知道所有的引用都会自动正确地更新。虽然我们自己不会这样做，但这在诸如将应用国际化和本地化为其他语言等方面有具体的好处。

## 用 Gradle 文件构建一切

到目前为止，组成你的第一个 Android 应用的各种类型的独立文件的数量正在增长，达到两位数。将所有这些文件放在一起创建一个最终的、可工作的 Android 应用是构建系统的工作，Android Studio 默认依赖于一个名为 Gradle 的构建工具集。

`Gradle Scripts`文件夹向您展示了各种脚本，这些脚本完成了从组成组件构建完整应用的工作。现在最值得注意的两个文件是同名的`build.gradle`文件。您会注意到第一个标记为项目的——在本例中是`Project: MyFirstApp`。第二个标注为`Module: app`。

“为什么是两个`build.gradle`档？”你可能会问。最长的答案是，事实上你可以有两个以上的。你现在看到的是所有 Android 项目都有的项目级`build.gradle`文件。然后你会看到为项目定义的每个模块增加了一个`build.gradle`文件，允许每个模块处理任何特定于模块的构建活动和参数。因为您的项目只定义了一个`"app"`模块，所以您只看到了另外一个`build.gradle`文件，总共有两个。随着我们阅读本书的进展，我们将使用将多个模块合并到一个给定项目中的例子，因此您将在相关项目中看到额外的`build.gradle`文件。

现在，项目级的 build.gradle 文件是最令人感兴趣的，您可以在清单 4-2 中查看它的内容。

```java
apply plugin: 'com.android.application'

android {
    compileSdkVersion 29
    buildToolsVersion "30.0.0"

    defaultConfig {
        applicationId "org.beginningandroid.myfirstapp"
        minSdkVersion 16
        targetSdkVersion 29
        versionCode 1
        versionName "1.0"

        testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }

}

dependencies {
    implementation fileTree(dir: "libs", include: ["*.jar"])
    implementation 'androidx.appcompat:appcompat:1.1.0'
    implementation 'androidx.constraintlayout:constraintlayout:1.1.3'
    testImplementation 'junit:junit:4.12'
    androidTestImplementation 'androidx.test.ext:junit:1.1.1'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.2.0'

}

Listing 4-2The project-level build.gradle file
```

您有各种配置设置来控制如何构建您的应用，这些设置属于几个关键领域。这些是 SDK 版本控制和应用版本控制，目标应用构建的类型，以及作为项目基础所需的依赖项、插件和库的包含。

### 了解 SDK 版本参数

您将观察到几个提到 SDK 版本的参数，包括`compileSdkVersion`、`minSdkVersion`和`targetSdkVersion`。这些服务有不同但互补的目的:

1.  `compileSdkVersion`:指示 Android Studio 在实际编译和构建应用时使用哪个版本的 SDK——从您可能已经安装的许多版本中选择。通常你会选择最新版本的 Android SDK。

2.  `minSdkVersion`:设置应用中使用本机 API 特性的阈值，并暗示确定支持应用的 Android 和 Android SDK 的最早版本。这反过来会设置可能使用您的应用的最老的设备。在可能的情况下，新 API 级别中引入的特性将由支持库或 Android Jetpack(稍后讨论)处理。

3.  `targetSdkVersion`:控制应用将尝试使用的最新 API 特性，即使`compileSdkVersion`是比这个版本更高的版本。这意味着您可以从较新的 SDK 提供的编译时效率中受益，但是在您明确提升`targetSdkVersion`之前，不会被迫对您的应用的行为进行重大更改。

### 了解应用版本

在发布 Android 应用时，就像几乎所有其他软件一样，版本化的概念用于表示修复 bug、添加新功能、改进现有行为等的后续版本。

Android 使用两个参数，您可以在 build.gradle 文件中找到。最重要的是`versionCode`参数，传统上它是跟踪应用给定构建/发布版本号的参数。`versionCode`参数是一个整数，当你释放新的值时，它只会增加。

Note

在内部，从 SDK 版本 28 开始，Android 也提供了更新的`versionCodeMajor`参数。这是一个`long`值，而不是一个`integer`，所以可以容纳更高的值。这目前只能通过在 Android Manifest XML 文件中加入`versionCodeMajor="n"`符号来成功设置。Gradle 构建文件目前不支持此参数。

Android 还提供了一种向用户显示某种有意义的人类可读版本的机制，来源于`versionName`字符串值。作为一名开发人员，如果您想尝试向用户传达诸如主要版本和次要版本之类的信息，这将对您有所帮助，这是软件开发的一个传统(尽管不是必需的)习惯。

### 包括向前和向后版本支持的库

现在要注意的 Gradle 构建文件的最后一个方面是依赖部分。我不会深入讨论现阶段声明的每个依赖项，因为我们将在后面的测试、手机/版本兼容性等章节中讨论它们的细节时，再回到每个依赖项。我将强调的一个常见方面是许多依赖项的名称空间。您会注意到主要组件的名称是`androidx`。名称`androidx`指的是 Android Jetpack，它是 Android 方式的最新更新和刷新，Android 允许您作为开发人员针对许多不同版本的 SDK，而无需事先了解它们——实际上，使您的应用免受后来的 SDK 版本中合并的一些更改的影响，同时还允许您构建具有当代 SDK 版本功能的应用，并让 Android 和 Jetpack 担心如何在不明确支持您的 SDK 版本的旧版本 Android 设备上运行时模仿这样的新行为。Jetpack 还有助于减少用 Java 编写软件的冗长，减少样板代码，并帮助您遵循 Android 开发人员社区随着时间的推移而学到的良好实践。

Jetpack 正在取代一种更老的方法，即 Android 支持库，但是在许多参考资料和讨论中，您仍然会看到支持库，并且在未来的一段时间内，这两种支持库将会并存。

## 解释关键的 Android 应用逻辑构建模块

现在，您对 Android Studio 中的项目结构和布局有了一些了解。但是在这一章的几个地方，我已经提到了 Android 应用的一些基本的逻辑构建块，比如活动和服务。现在是时候多了解一下这些构件是什么，以及它们是如何组合在一起使您的应用变得生动的。

### 活动

如果你使用过任何现有的 Android 应用，你会体验到它与大多数带有用户界面的软件有一些共同的主题。像其他有用户界面的软件一样，Android 使用了“屏幕”或“视图”的概念，用户可以在这里与你的程序进行交互。Android 调用这些活动，无论你想让你的用户阅读文本，观看视频，输入数据，打电话，玩游戏，或者你有什么，你的用户都会通过与你设计的一个或多个活动屏幕或布局进行交互来完成这些。

Activities 是 Android 中最容易开发、计算成本最低的部分之一，您应该在应用中慷慨地创建和使用它们。这不仅有助于你的用户从你的应用中获得良好的体验，而且 Android 操作系统在设计时就考虑到了活动的扩散，并在管理这些活动方面提供了很多帮助。

### 意图

Intents 是 Android 的内部消息传递系统，允许在应用之间以及与 Android 环境之间传递信息。通过这种方式，您的应用可以触发操作，并与 Android 和其他应用共享数据，它还可以监听正在发生的事件，并在适当的时候采取行动。

Android 操作系统已经有了非常广泛的应用可以与之交互的意图，作为开发者，你也可以定义和开发自己的意图供自己使用。

### 服务

服务是计算世界中的一个常见概念，虽然在 Android 中处理它们时有细微的差别，但许多常见概念仍然适用。服务是通常没有用户界面，而是在后台运行的应用。服务提供了多个应用通常需要的一系列特性、功能或行为。服务通常是长期存在的，在后台运行，根据需要帮助您的应用和其他程序。

### 内容供应器

您的应用可能想要使用许多您自己无法控制的数据类型和派生。许多其他应用都有类似的数据需求，因此 Android 附带了内容供应器的概念，这是一种抽象数据集和数据源的方式。这种抽象试图简化与各种数据源的交互，包括文件、数据库、流协议和其他访问数据的方式，为开发人员带来一些逻辑一致性。您不必为要使用的每组数据或每种数据类型学习不同的自定义数据处理方式，只需学习一次内容提供者方法，就可以在许多不同的内容提供者数据源中重复使用它。

您还可以构建和共享您自己的内容提供者，促进与其他应用的数据共享和交互。

## 摘要

现在，您已经了解了典型的 Android 开发项目是如何构建的，以及 Android 应用的一些主要构件是如何在逻辑上和构建应用的过程中组合在一起，从而创建一个完整的应用的。我们将继续在本章所描述的基础上进行构建，扩展我们对其中许多部分的探索，以便您了解越来越复杂的应用是如何构建的。