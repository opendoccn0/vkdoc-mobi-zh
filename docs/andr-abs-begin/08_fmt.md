# 八、Android 开发中的 XML 简介

本章将讨论两个主题。首先，我们将从初学者的角度来看一看 XML，对于那些从未接触过 XML，也没有深入研究过它的使用模式、特点、优势和问题的人来说。本章的第二部分将涵盖 Android 开发中的三个主要领域，在这三个领域中，您通常会接触到 XML 的读取、编写和编辑:

1.  我们已经介绍过的应用清单
2.  资源定义，特别是字符串等常量
3.  活动规划，这是一个很大的话题，但是可以一步步来

## XML 入门

可扩展标记语言，简称 XML，是标准通用标记语言 SGML 的一个老标准的子集。XML 的目标是以一种标准化的结构来传递数据和有关数据的信息——称为元数据——这种结构可以被查询和使用，而无需事先了解数据的含义或该结构存在什么规则。我知道这是一个相当抽象的定义。维基百科提供了另一种定义:

> *可扩展标记语言(XML)是一种标记语言，它定义了一组规则，用于以人类可读和机器可读的格式对文档进行编码。*
>
> ——[`https://en.wikipedia.org/wiki/XML`](https://en.wikipedia.org/wiki/XML)，2020 年 7 月

就定义而言，这也好不到哪里去。一个更实用的定义可能如下:

> *XML 是一种标记语言，它定义了如何交换数据，并描述了正在交换的数据，以便人类和机器都能理解这些数据及其结构和与其他数据的关系。*
>
> ——格兰特·艾伦 2020 年 7 月

仍然不完美，但正在接近。遗憾的是，这个评论可以应用于整个 XML，而不仅仅是我简单的描述。也许更好的理解 XML 的方法是深入研究它的结构和工作方式。

关于 XML 的一些要点。严格来说，XML 不是一种编程语言…用 XML 写的东西不“做”任何事情。XML 是一种标记语言，旨在向数据传达含义和结构，以便程序和编程语言可以用这些数据做事情。

当您创建 XML 时，您正在将文本放入一个文档中，该文档的某些方面受 XML 标准和规则的约束，这就是所谓的 XML 文档。无论 XML 文档变得多么复杂或费解，您总是可以后退一步，把它仅仅看作文本——在某些地方有特殊含义、有约定的结构和语法规则的文本，但它仍然是文本。

对于 XML 文档中需要什么样的预定义组件，XML 没有固定的定义。它使用基本的构造块定义了如何在文档中定义自己的组件的规则和语法。XML 及其规则的总体目标是允许一种独立于机器/程序的方式来描述和打包数据，并使描述和结构在 XML 文档本身或相关的 XML 模式中自我描述。

让我们看看关键的 XML 构建块。

### XML 版本和编码

在 XML 文档的开头应该有一个特殊的标记，表明它遵循哪个版本的 XML 标准，以及 XML 中的文本使用什么字符编码(ASCII、UTF-8 等)。默认情况下，在几乎所有的 Android 开发中，该声明将规定 XML 版本 1.0 和 UTF-8 编码。特殊标签采用以下形式，使用特殊的`<?xml`和`?>`开始和结束标记:

```java
<?xml version="1.0" encoding="utf-8"?>
```

这有助于任何读取和使用 XML 文档的程序理解如何解释文本和 XML 结构。

### XML 元素

元素是 XML 的基本构建块，是为数据提供含义和结构的“标签”，但它们本身不是数据。XML 元素是嵌套的，因此 XML 文档中最外面的第一个元素称为根元素，它可以包含(嵌套)一个或多个子元素。XML 文档中只有一个根元素。

元素标签包含在`<`(大于)和`>`(小于)符号中。对于我定义和使用的每个元素，我将需要一个开始标记和一个同名的匹配结束标记，并在结束标记中的元素名称前添加一个前导的`/`(反斜杠)。必须使用这种方法使我的 XML 语法正确——用 XML 的行话来说就是“格式良好”。例如，我可能决定创建一个 XML 文档，在一个模仿地址簿的数据结构中保存人们的联系信息，并决定我的根元素将被称为`<addressbook>`。

我的 XML 文档开始看起来像这样。

```java
<?xml version="1.0" encoding="utf-8"?>
<addressbook>
</addressbook>
```

这包括版本和编码特殊标记和`<addressbook>`根元素开始标记，用匹配的`</addressbook>`结束标记正确结束。目前为止，一切顺利。

我可以包含一个人的子元素和一个人的名和姓的子元素，如下所示:

```java
<?xml version="1.0" encoding="utf-8"?>
<addressbook>
  <person>
    <firstname>Jane</firstname>
    <lastname>Smith</lastname>
  </person>
</addressbook>
```

目前为止，一切顺利。请记住，我是决定元素名称的人，也是决定它们的用途的人。

**Note**

元素的结束标记不必总是单独在一个新行上。事实上，XML 的任何部分都不需要换行。但是这样做确实使您的 XML 更易于阅读。人们普遍接受的 XML 标准是，开始标记出现在新的一行，结束标记出现在开始元素标记出现的同一行的末尾，例如前面的`<firstname>`和`</firstname>`，当该标记没有子元素时，或者开始和结束元素标记单独出现在一行中，其中嵌套有任何子元素，例如前面的`<person>`和`</person>`标记。标签也缩进以表示它们是子元素，但是这也是为了方便读者的约定。

如果这是一个真正的通讯录，我会有不止一个人在里面。但是您可能会注意到，对于阅读这个 XML 的计算机(甚至人类)来说，很难区分哪个人是哪个人。如果我们这样做，任何试图跟踪哪个人的程序都会有问题:

```java
<?xml version="1.0" encoding="utf-8"?>
<addressbook>
  <person>
    <firstname>Jane</firstname>
    <lastname>Smith</lastname>
  </person>
  <person>
    <firstname>John</firstname>
    <lastname>Jones</lastname>
  </person>
</addressbook>
```

在 XML 中解决这个问题的一个方法是使用属性，它的作用就像元素的参数。

### XML 属性

任何 XML 元素都可以有零个或多个相关联的属性。属性不同于元素本身提供的数据，出现在元素名称的`< >`标记中，紧跟在标签名称之后。属性采用以下形式

```java
attribute_name="value in double quotes"
```

继续我们的地址簿示例，我们可以通过向`<person>`元素添加 `id` 属性来区分 XML 数据中的不同人，使用数值给每个人一个不同的 ID。结果将如下所示:

```java
<?xml version="1.0" encoding="utf-8"?>
<addressbook>
  <person id="1">
    <firstname>Jane</firstname>
    <lastname>Smith</lastname>
  </person>
  <person id="2">
    <firstname>John</firstname>
    <lastname>Jones</lastname>
  </person>
</addressbook>
```

请注意，尽管您和我可能认为这里给出的 ID 值是一个整数，甚至已经编写了程序将其视为整数，但是 XML 总是将属性放在双引号中，使它们看起来像是字符串。

如果一个元素有多个属性，它们只是用一个空格隔开。例如，我们可以使用 `dateadded` 属性跟踪将某人添加到地址簿的日期:

```java
<?xml version="1.0" encoding="utf-8"?>
<addressbook>
  <person id="1" dateadded="2020-01-01">
    <firstname>Jane</firstname>
    <lastname>Smith</lastname>
  </person>
  <person id="2" dateadded="2020-01-31">
    <firstname>John</firstname>
    <lastname>Jones</lastname>
  </person>
</addressbook>
```

### XML 值

XML 文档中封装的实际数据是包含在开始和结束元素标记中的值。在我们正在进行的地址簿示例中，我们的值类似于“Jane”代表一个`<firstname>`元素，而“Smith”代表一个`<lastname>`元素。用所有的 XML 语法和元素标记来表达这一点似乎有些多余(一般来说，冗长是对 XML 的一种常见批评)，但是作为一个阅读 XML 的人，它很好地进行了自我描述，并且还提供了关于结构、完整性等方面的保证。

说到完整性，元素本身不包含任何数据是完全可能的，正如本章前面我们的第一个地址簿 XML 文档所显示的那样。通过使用您已经看到的开始和结束标记方法，以及使用只让元素标记名出现一次并带有结尾`/`（反斜杠）的快速自结束标记方法，有一些选项允许您的元素存在并且不包含任何数据。让我们给我们的`<person>`结构添加一个`<middleinitial>`元素，显示两个选项，如下所示：

```java
<?xml version="1.0" encoding="utf-8"?>
<addressbook>
  <person id="1" dateadded="2020-01-01">
    <firstname>Jane</firstname>
    <middleinitial></middleinitial>
    <lastname>Smith</lastname>
  </person>
  <person id="2" dateadded="2020-01-31">
    <firstname>John</firstname>
    <middleinitial/>
    <lastname>Jones</lastname>
  </person>
</addressbook>
```

对于没有数据的元素，`<middleinitial></middleinitial>`和`<middleinitial/>`表单都有效。请注意，不能在自结束标记下嵌套任何子元素。

### XML 名称空间

XML 的巨大优势之一是它使使用数据的开发人员和系统更容易交换数据。一旦您习惯了以 XML 格式共享数据，就开始觉得这是您的第二天性。但是你可能会在这种简单的传输和分享中遇到问题。一个特别的问题是，由于您定义了自己的 XML 标记（甚至可能定义了自己的 XML 模式），您可能会发现其他人开发了自己的模式，并使用了与您的模式相冲突的元素名称。如果您和他们从不共享数据，这没什么大不了的，但是如果您成为一名共享 XML 格式数据的从业者，当您试图混合来自多个来源的数据时，您可能会遇到名称冲突。那你是做什么的？

XML 标准提供了一种由两部分组成的方法来帮助解决这种名称冲突。首先，您可以用标识字符串作为任何元素的前缀，标识字符串是一个标记，指明给定元素被认为是从哪个源派生的。因此，如果我们知道我们将来自我们的`<addressbook>`的数据与我们自己对`<person>`的定义和其他人的数据混合在一起，而这些人可能具有完全不同的结构和元素集，我们可以给我们的元素加上前缀来区分它们，例如：

```java
<?xml version="1.0" encoding="utf-8"?>
<my:addressbook>
  <my:person id="1" dateadded="2020-01-01">
    <my:firstname>Jane</my:firstname>
    <my:middleinitial></my:middleinitial>
    <my:lastname>Smith</my:lastname>
  </my:person>
  <my:person id="2" dateadded="2020-01-31">
    <my:firstname>John</my:firstname>
    <my:middleinitial/>
    <my:lastname>Jones</my:lastname>
  </my:person>
</my:addressbook>
```

这个前缀充当这些元素的名称空间，而另一个 XML 文档中带有 person 混淆版本的项目的名称空间会有不同的前缀，例如：

```java
<?xml version="1.0" encoding="utf-8"?>
<other:list_of_addresses>
  <other:person >
    <other:name>Judy</other:name>
    <other:surname>Walsh</other:surname>
  </other:person>
```

XML 标准要求我们提供一个 URI 作为名称空间的唯一区分符——基本上，这个属性保证是唯一的，并反映我们为文档定义的 XML 结构。这是在元素的开始标记中用`xmlns`属性指定的，通常您会在 XML 文档的根元素中看到这一点，如下所示：

```java
<?xml version="1.0" encoding="utf-8"?>
<my:addressbook xmlns:my="https://www.beginningandroid.org/XMLnamespaces/addressbook">
  <my:person id="1" dateadded="2020-01-01">
    <my:firstname>Jane</my:firstname>
    <my:middleinitial></my:middleinitial>
    <my:lastname>Smith</my:lastname>
  </my:person>
  <my:person id="2" dateadded="2020-01-31">
    <my:firstname>John</my:firstname>
    <my:middleinitial/>
    <my:lastname>Jones</my:lastname>
  </my:person>
</my:addressbook>
```

## XML 世界的其他部分

随着知识的增长，我们可能会对本章没有涉及的 XML 标准的其他部分感兴趣：

1.  CDATA：CDATA 值是特殊的 XML 值，它们被视为一字不差的数据，不会被处理或解析来发现其中是否有进一步嵌套的 XML 标记。这最初可能没有多大意义，但是您会发现它经常被用来传递其他形式的数据标记，或者像 HTML 这样的表示标记，作为 XML 文档中的数据——它防止 XML 解析器和希望执行 XML 标准的程序无意中出错，这些东西看起来可能是 XML，但实际上不是——当然它们也不遵循 XML 规则。

2.  XML Path 和 XQuery：XML Path 和 XQuery 提供了遍历 XML 文档的方法，通过导航标签的层次结构、评估属性等来查找数据。默认情况下，这些工具不用于 Android 应用的基本设计和构建，但是如果您构建的 Android 应用本身可以操作基于 XML 的数据，您当然可以使用它们。

3.  XSLT 和转换：XSLT 是 XML 样式表转换语言，这是一种编程语言，旨在查询和转换 XML 的结构和数据，创建派生数据作为输出。XSLT 转换的输出通常是另一个 XML 文档，尽管它也可以是不同格式的数据。

有成千上万的网站可以帮助您了解更多关于 XML 的知识，但是现在您已经了解了足够的基础知识，可以深入了解 Android 如何使用 XML，并开始为 Android 应用编写和编辑 XML 文件。

## 在 Android 应用中使用 XML

正如本章开头提到的，Android 在三个主要领域使用 XML 来帮助构建和运行应用。概括来说，这些是：

1.  我们已经介绍过的应用清单。

2.  资源定义，特别是字符串等常量。

3.  活动规划，这是一个很大的话题，但是可以一步步来。

### 查看 Android 清单 XML 文件

不管您对 XML 的熟悉程度如何——不管您是否已经使用它很多年了，也不管您是否参加了本章前半部分概述的速成班——我们现在都可以详细探讨 Android 清单。清单 8-1 再次引用了`androidmanifest.xml`内容：

```markdown
# Android 清单文件与资源定义

## 清单文件回顾

在第四章中，我们强调了这个文件的一些元素和其他部分，例如，使用一个名称空间来唯一标识所有具有`"android"`名称空间的 Android 资源元素，绑定到唯一的 `xmlns` 引用`xmlns:android="http://schemas.android.com/apk/res/android"`，以及使用`<manifest>`作为 Android Manifest XML 文档的根元素。但是我们现在可以回顾一些其他的元素和属性。

> **Note**
> 如果你还没有发现的话，Google 倾向于在 Android 开发中的所有 XML 使用中广泛利用属性。有时，许多人强调这太过分了，许多重属性的元素可以被重新设计为包含数据值的子元素。这是一个永无止境的理论争论，你现在可以加入了！

在您的清单中通常会有一个`<application>`元素标签。该标记的突出属性是`android:icon`和`android:roundIcon`选项以及`android:label`和`android:theme`属性——后一个示例充当一组其他样式和设计 XML 设置的名称，您可以采用这些设置来赋予您的应用特定的外观和感觉。你会注意到它们都使用了`"@path/detail"`形式。`"@"`符号是引用项目的`res/`层次结构中的关键资源的简写——无论是由 mipmap 图像控制的应用图标，还是值层次结构中的`strings.xml`文件中的字符串值(稍后讨论),等等。

我们已经简要介绍了清单 8-1 中的`<activity>`元素，并指出这个特定条目如何将您的`MainActivity` java 活动链接到 Android 应用启动时触发的`"MAIN"`动作。

您的清单可以并且将会包含更多的`<activity>`元素，每个元素对应于您为应用创建的一个活动。请记住，对于您可以为您的应用创建多少个活动没有真正的限制，所以您最终可以看到许多这样的元素。

随着本书的进展，我们将继续学习您对 Android 清单及其 XML 细微差别的知识。

## 使用 XML 进行资源定义

Android 利用 XML 的另一个主要领域是常量或引用值的定义和使用，其中给定的数据在一系列用例中以只读方式使用。有大量的例子可以说明恒定数据如何有助于简化应用的构建，并减少从确保所有活动和可视元素的一致外观到确保关键数据值(如珠穆朗玛峰的高度(8848 米)、应用的名称(“MyFirstApp”)或其他不变的数据值可以在一个地方声明，但在许多其他地方使用。

一些关键的资源定义文件是：

1.  `colors.xml`: 一个参考文件，用于为各种红绿蓝(RGB)十六进制颜色表示提供对您有意义的有用名称。
2.  `strings.xml`: 一个引用文件，用于抽象文本字符串，如简单的单词、短语、句子和段落，以便可以在各种源代码和其他文件中引用它们，而无需将文本复制到许多地方。
3.  `styles.xml`: 一个参考文件，用于在自我声明的样式下收集颜色定义和其他样式元素，以便该样式可以在整个应用中用作公共设计主题。
4.  `dimens.xml`: 提供不同尺寸和大小设置的抽象表示的参考文件，允许您在一个位置控制密度/大小的变化，而不必在许多不同的文件中编辑许多值。

这些资源文件的定义对于高层次的概念理解来说是很好的，但是对于理解*它们是如何使用的*来说还有待改进。让我们开始动手混合一些东西，并向这些资源文件中添加新的内容。

### 改变颜色

最容易修改的 XML 文件是您的`colors.xml`文件。该文件可以包含任意数量的颜色别名。默认内容如清单 8-2 所示。

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="colorPrimary">#6200EE</color>
    <color name="colorPrimaryDark">#3700B3</color>
    <color name="colorAccent">#03DAC5</color>
</resources>
```

*清单 8-2 The default colors.xml file content*

是时候对您的`MyFirstApp`应用进行更多的修改了。通过用`"colorPrimary"`的 name 属性改变 color 元素，我们可以在布局引用这个颜色资源定义的地方改变应用的外观。当在整个应用设计中使用一致的颜色选择和调色板时，您可以看到这是如何使开发变得更加容易的。

选择任何你感兴趣的 RGB 颜色表示。就我个人而言，我非常喜欢漂亮的森林绿色，所以我会选择十六进制值`#2F8800`，这样您的`colors.xml`定义就会更新，如清单 8-3 所示。

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="colorPrimary">#2F8800</color>
    <color name="colorPrimaryDark">#3700B3</color>
    <color name="colorAccent">#03DAC5</color>
</resources>
```

*清单 8-3 Altering color definitions centrally via colors.xml*

保存这些更改，然后再次运行您的`MyFirstApp`应用。你应该看到颜色变化生效，如图 8-1 所示。

![img/499629_1_En_8_Fig1_HTML.jpg](img/499629_1_En_8_Fig1_HTML.jpg)

*图 8-1 在 MyFirstApp 中更改颜色*

将此与您的项目使用 Android 默认设置运行的相同应用进行比较，如第三章图 3-19 所示。在你运行的应用中，颜色的差异应该是显而易见的，即使它们在本书中以黑白形式打印出来看起来没有什么不同。

### 获得描述性信息

`strings.xml`档是安卓世界里一个沉睡的巨人。在这里，您可以定义各种各样的常量，这些常量基本上很少改变，或者至少在您的应用上下文中以固定的初始值开始。当你想到常数时，你可以超越我之前给出的幽默例子(为什么把自己限制在以米为单位的珠穆朗玛峰的高度——为什么不是英尺、杆、弗隆或链？！).

更严重的是，您应该随时注意(没有双关的意思)在您的代码中输入文字字符串，并问自己是否将单个条目放入`strings.xml`文件中会更好。从字面上看，程序员几十年的经验教训都可以归结为一句格言“从你的代码中抽象出文字串——你以后会感谢我的。”

让我们向`strings.xml`文件添加一个条目，目的是替换您在`MyFirstApp`应用中看到的屏幕文本。除了定义新的参考值之外，还有更多工作要做，但我们将在下一节讨论。现在，打开`strings.xml`文件，它看起来应该很像清单 8-4 。
```

## 用 XML 定义活动布局

也许 Android 依赖 XML 的最大和最复杂的领域是视图布局的定义和管理——也就是说，定义和控制屏幕用户界面如何呈现给用户，以及应用如何以编程方式控制它。

```java
<resources>
    <string name="app_name">MyFirstApp</string>
</resources>
```

**Listing 8-4** The default `strings.xml` file for `MyFirstApp`

添加一个新行，创建一个属性为 `name` 的`<string>`元素条目，等于一个名为`welcome_text`的文本字符串。`<string>`元素的值应该是你希望用户在屏幕上看到的任何文本。您的`strings.xml`文件应该类似于清单 8-5。

```java
<resources>
    <string name="app_name">MyFirstApp</string>
    <string name="welcome_text">Hello Android, from the strings.xml file!</string>
</resources>
```

**Listing 8-5** Adding a new `<string>` element to `strings.xml`

记住，这是 XML。`name` 属性的值可以是您喜欢的任何值——`"welcome_text"`, `"look_at_my_great_string"`, `"text1"`，等等。只要您在将来正确地引用它，您就会获得可扩展标记语言的“可扩展”好处！让我们在下一节看看如何使用这个新字符串。

```java
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello Android!"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

**Listing 8-6** The default `activity_main.xml` layout file for `MyFirstApp`

我们默认的`MyFirstApp`应用是通过新建项目向导生成的，默认情况下，它为您的`MainActivity`活动选择了默认布局`"ConstraintLayout"`。这是您的活动可以使用的众多布局类型之一，从父`视图`类派生而来。我们将在接下来的几章中深入研究视图、布局以及它们的排列。现在，让我们开始在你现有的布局上工作。

一个`ConstraintLayout`被设计来给你非常灵活的控制其他 UI 元素的大小和位置——被称为窗口小部件——出现在它里面。从清单 8-6 中，您可以看到我们只描述了一个小部件，它是一个`TextView`。我们将在接下来的两章中添加更多的小部件。现在，让我们通过使用小部件文本的`strings.xml`引用值的能力，而不是硬编码值，使我们的屏幕问候更加灵活。

让我们更新布局 XML，将硬编码的字符串`"Hello Android!"`替换为对`welcome_text`常量的引用，该常量是我们在前面的`strings.xml`文件中定义的。更改`android:text`属性，使其引用`"@string/welcome_text"`，这是前面创建的字符串别名的名称。您的布局现在应该看起来如清单 8-7 所示，更改以粗体显示。

```java
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/welcome_text"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

**Listing 8-7** Changing `TextView` text to reference `strings.xml` constant

> **Note**
> 有点烦人的是，虽然引用值 XML 文件以复数命名——`strings.xml`、`colors.xml` 和 `styles.xml`——但当我们实际引用它们包含的定义时，我们使用单数引用——`string`、`@color` 和 `@style`。Android Studio 会在你输入的时候提示你。

随着我们的布局 XML 被更改为引用我们的 `strings.xml` `welcome_text` 值，是时候再次运行您的应用来查看实际效果了，如图 8-2 所示。

![img/499629_1_En_8_Fig2_HTML.jpg](img/499629_1_En_8_Fig2_HTML.jpg)

**图 8-2** MyFirstApp 中新的欢迎文本完全通过 XML 定义控制

瞧啊。您已经用可用的 XML 定义更改了应用中的颜色和欢迎文本。使用 XML 作为定义和控制机制的 Android 应用越来越多，当结合 Java 处理 XML 的能力时，结果可能会令人震惊。但是现在，您已经掌握了继续 Android 之旅所需的 XML 基础知识。

## 摘要

在这一章中，你已经对 XML 以及 Android 如何利用 XML 进行了快速的介绍。XML 是一个很大的主题，一章无法很好地解释它，我鼓励您在网上和其他书籍中寻找更多的信息。XML 在 Android 开发领域的最大优势之一是既能使用它来控制应用逻辑，又能通过应用逻辑来控制它。我们将在接下来的两章中更深入地探讨这个问题，在那里我们将更深入地了解 Android 布局和小部件的世界！