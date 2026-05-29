# 三、在 Android Studio 中编程

本章讲述了如何在 Android Studio 中编写和生成代码。Android Studio 利用其面向对象编程的知识来生成极其相关且格式良好的代码。本章涵盖的功能包括覆盖方法、用 Java 块包围语句、使用模板插入代码、使用自动完成、注释代码和移动代码。如果你阅读这本书的目标是掌握 Android Studio，你会想要特别关注这一章，因为这里描述的工具和技术将对你的编程效率产生最大的影响。

我们开始吧。如果您在第一章中创建的 HelloWorld 应用尚未打开，请立即打开它。

## 使用代码折叠

代码折叠是节省编辑器屏幕空间的一种方式。代码折叠允许您隐藏特定的代码块，以便您可以专注于您感兴趣的那些代码块。如果`MainActivity.java`没有打开，按`Ctrl+N | Cmd+O`并键入 Main 将其打开。按 Enter 键打开`MainActivity.java`类，如图 3-1 所示。

![A978-1-4302-6602-0_3_Fig1_HTML.jpg](img/A978-1-4302-6602-0_3_Fig1_HTML.jpg)

图 3-1。Use the Enter Class Name dialog box to open MainActivity.java

如果默认情况下不显示行号，请导航以帮助➤找到操作。键入显示行号并选择显示行号活动编辑器选项，如图 3-2 所示。

![A978-1-4302-6602-0_3_Fig2_HTML.jpg](img/A978-1-4302-6602-0_3_Fig2_HTML.jpg)

图 3-2。Use the Enter Action or Option Name dialog box to show line numbers

当你观察`MainActivity.java`中的行号时，你会注意到一些奇怪的事情:行号不是连续的。在图 3-3 中，行号从 1、2、3 开始，然后跳到 7、8、9。仔细看图 3-3 中的第 3 行。您会注意到在 import 语句的左边有一个加号，后面有一个省略号。如果您仔细查看自己的代码，您还会注意到省略号以淡绿色突出显示。所有这些视觉元素都在告诉你，Android Studio 隐藏了一段已经折叠的代码。

![A978-1-4302-6602-0_3_Fig3_HTML.jpg](img/A978-1-4302-6602-0_3_Fig3_HTML.jpg)

图 3-3。Folded block of code at the import statement

一条称为折叠轮廓的细虚线位于左边距的长度方向，在灰色装订线和白色编辑器之间。折叠轮廓可以包含三个图标:包围在方框中的加号图标(如图 3-3 的第 3 行)和上下箭头，上下箭头内有水平线(见图 3-3 的第 12 行和第 15 行)。向下箭头表示可折叠代码块的开始，而向上箭头表示可折叠代码块的结束。如上所述，加号框表示代码块已经被折叠。单击这些图标中的任何一个都可以将相应的块切换到折叠或展开状态。表 3-1 包含所有代码折叠操作的描述和键盘快捷键。

表 3-1。Code-Folding Options

| 选项 | 电脑钥匙 | Mac 密钥 | 描述 |
| --- | --- | --- | --- |
| 发展 | `ctrl+数字加` | `cmd+数字加` | 展开光标所在的折叠块 |
| 倒塌 | `ctrl+数字-减号` | `cmd+数字-减号` | 折叠光标所在的展开块 |
| 全部展开 | `ctrl+Shift+数字加` | `cmd+Shift+数字加` | 展开窗口中的所有代码 |
| 全部折叠 | `ctrl+Shift+数字-减号` | `cmd+Shift+数字-减号` | 折叠窗口中的所有代码 |
| 切换折叠 | `ctrl+句点` | `cmd+句点` | 折叠/展开光标所在的块 |

将光标放在`MainActivity.java`的`onCreate()`方法内的任何地方。现在按几次`Ctrl+句点| Cmd+句点`来切换此块的展开和折叠。还可以尝试使用展开键盘快捷键`Ctrl+Numeric-Plus | Cmd+Numeric-Plus`和折叠键盘快捷键`Ctrl+Numeric-Minus | Cmd+Numeric-Minus`。

最后，通过单击折叠轮廓中的代码折叠图标，使用鼠标切换折叠和展开的块。请记住，为了节省屏幕空间，折叠单个块、多个块甚至文件中的所有块只是将它们从视图中删除。然而，编译器仍然会在您构建时尝试编译它们。同样，折叠包含有问题或错误代码的块不会从标记栏中删除任何警告或错误。您可以通过选择菜单选项设置➤编辑器➤代码折叠来更改代码折叠选项。

## 执行代码完成

大多数当代 ide 都提供某种形式的代码完成，Android Studio 也不例外。Android Studio 随时准备提供帮助，即使你没有主动寻求帮助。在实践中，这意味着 Android Studio 会在你输入的时候默认建议各种选项来完成你的代码。Android Studio 生成的建议列表并不总是完美的，但是这些建议是根据最佳实践排序的，并且它们通常符合适当的命名约定。Android Studio 对 Android SDK 和 Java 编程语言都非常了解；事实上，它可能比你更了解这些学科。如果你带着谦逊和渴望学习的态度来使用这个工具，不管你以前的编程经验如何，你最终都会看起来像一个摇滚明星。

代码完成特性是上下文相关的，因为根据光标的范围，提供给你的建议会有所不同。如果您在类范围内键入代码，代码完成建议将与您在方法范围内键入的建议不同。即使您选择不接受代码补全建议，出于上述原因，您也应该注意它们。

表 3-2 列出了 Android Studio 中的四种代码补全:

表 3-2。Code-Completion Options

| 选项 | 电脑钥匙 | Mac 密钥 | 描述 |
| --- | --- | --- | --- |
| 默认 | 没有人 | 没有人 | 默认代码完成行为。Android Studio 会在您输入时在光标旁边显示一个建议列表。您可以使用上下箭头键在建议列表中的条目间导航，并使用 Enter 键选择一个条目。 |
| 基础 | `ctrl+空格` | `ctrl+空格` | 基本代码完成功能类似于默认代码完成，但也在当前选定的条目旁边显示 Javadoc 窗口。单击 Javadoc 窗口中的向上箭头图标会显示详细的文档。 |
| 智能类型 | `ctrl+Shift+空格键` | `ctrl+Shift+空格键` | SmartType 代码完成功能类似于 Basic，但会生成一个更具选择性和相关性的建议列表。 |
| 循环扩展字 | `Alt+/` | `Alt+/` | 提供文档中已经使用过的单词。循环往复。 |
| 循环扩展字(向后) | `Alt+Shift+/` | `Alt+Shift+？` | 提供文档中已经使用过的单词。循环下降。 |

*   一旦您开始键入，默认代码自动完成。
*   基本代码完成的行为类似于默认代码完成，但还会在建议列表中当前所选项的旁边显示一个 Javadoc 窗口。
*   SmartType 代码完成也显示 Javadoc，但也生成更具选择性和相关性的建议列表。
*   循环展开单词循环显示源文档中已经使用的单词，并允许您选择它们。

让我们开始编码来演示代码完成是如何工作的。右键单击(在 Mac 上按住 Ctrl 键)包`com.apress.gerber.helloworld`并选择新建➤ Java 类，弹出新建类对话框，如图 3-4 所示。将该类命名为 Sandbox，然后单击“确定”。

![A978-1-4302-6602-0_3_Fig4_HTML.jpg](img/A978-1-4302-6602-0_3_Fig4_HTML.jpg)

图 3-4。Create New Class dialog box

在`Sandox.java`中`Sandbox`类的括号内，通过输入 private Li 开始定义成员，如图 3-5 所示。将出现一个代码完成菜单，其中列出了可供您完成代码的可能选项。使用上下箭头键导航代码完成菜单。用向下箭头键选择`List<E>`选项，然后按回车键。

![A978-1-4302-6602-0_3_Fig5_HTML.jpg](img/A978-1-4302-6602-0_3_Fig5_HTML.jpg)

图 3-5。A code-completion menu appears when you start typing

# Android Studio 代码完成与代码生成

Android Studio 中的默认行为是在开始输入时显示代码完成建议列表。您不需要激活任何键盘快捷键来调用默认代码完成—它会自动发生。你现在应该有一行代码显示为`private List`，如图 3-6 所示。直接在单词`List`后面，键入用于在 Java 中定义泛型的左尖括号(<)。请注意，Android Studio 用一个右尖括号来结束括号子句，并将光标放在括号内。

![A978-1-4302-6602-0_3_Fig6_HTML.jpg](img/A978-1-4302-6602-0_3_Fig6_HTML.jpg)

图 3-6。Code completion of a list with String as the generic

在尖括号内键入 Str，然后按`Ctrl+Space`调用基本代码完成。您会注意到，在建议列表中当前选定的项目(`String`)旁边会出现一个 String Javadoc 窗口的文档。滚动 Javadoc 窗口查看`String`的 Javadoc 文档。单击 Javadoc 窗口中的向上箭头，在默认浏览器中显示`String`的详细 API 文档。返回 Android Studio，选择`String`作为通用类，通过按回车键定义`List<String>`时使用。

Android Studio 最好的特性之一就是它会为你建议变量名。在`private List<String>`后直接输入一个空格，按`Ctrl+Space`激活基本代码补全。Android Studio 生成了一个建议列表，但是没有一个变量名具有足够的描述性，所以改为键入`mGreetings`。小写的`m`代表成员(也称为字段)，在类成员名前面加上`m`是 Android 中的命名约定。同样，静态类成员的前缀是小写的`s`。您不需要遵循这种命名约定，但是如果您这样做，您的代码将更容易被他人理解。请记住，局部(方法作用域)变量不遵循`m`和`s`前缀命名约定。

修改您的代码行，使其现在显示为`private List<String> mGreetings = new`。通过按`Ctrl+Shift+Space`调用 SmartType 代码完成。选择`ArrayList<>()`完成该语句，包括终止分号，如图 3-7 所示。SmartType 代码完成类似于基本代码完成，只是在建议列表中生成项目时，它考虑的变量范围比默认和基本代码完成更广。例如，在赋值操作符的右侧使用 SmartType 代码完成时，建议列表通常会包含相关的工厂方法。

![A978-1-4302-6602-0_3_Fig7_HTML.jpg](img/A978-1-4302-6602-0_3_Fig7_HTML.jpg)

图 3-7。SmartType code completion Note

如果您在 Android Studio 中的 JDK 设置为 7 或更高，那么代码完成生成的代码可能会使用菱形符号。例如，`ArrayList<String>`可能以`ArrayList<>`的形式出现在使用泛型的赋值语句的声明的右侧，如图 3-7 所示。

循环展开词有个花里胡哨的名字，其实很简单。按住`Alt`键，同时按几次正斜杠，调用循环展开 Word。提供给您的单词与您的文档中出现的单词相同。当你循环阅读单词时，注意黄色的高亮部分。现在通过按住`Alt`和`Shift`键同时按下正斜杠(Mac 上的问号)几次来调用循环向后展开单词。请注意，提供/突出显示的单词现在向下循环并远离光标，而不是向上循环并远离光标。

## 注释代码

如果你曾经做过任何编程，你就会知道注释是被编译器忽略的代码行，但是它包含了对编码者和他们的合作者来说很重要的信息和元数据。注释可以是以两个正斜杠开始的行注释，也可以是以一个正斜杠和一个星号开始并以一个星号和一个正斜杠结束的块注释。从主菜单中，您可以通过选择代码➤注释来激活注释。然而，激活注释的最佳方式是使用表 3-3 中列出的键盘快捷键。

表 3-3。Commenting Options

| [计]选项 | 电脑钥匙 | Mac 密钥 | 描述 |
| --- | --- | --- | --- |
| 切换注释行 | `Ctrl+/` | `Cmd+/` | 使用 Java 行注释样式(例如`// …`)在注释或取消注释之间切换行。您可以通过选择这些行将此操作应用于多行。 |
| 切换注释块 | `Ctrl+Shift+/` | `Alt+Cmd+/` | 使用 Java 块注释样式(如`/* … */`)在注释块和未注释块之间切换选定的文本。将注释块应用到所选文本将包括注释块中的所有所选文本。 |

在`mGreetings`声明上方键入`refactor initial ization to constructor`。按`Ctrl+/` | `Cmd+/`将此文本转换为注释，如图 3-7 所示。使用快捷键`Ctrl+/` | `Cmd+/`，尝试打开和关闭此注释。

## 使用代码生成

如果使用得当，代码生成将会为您节省最多的时间。代码生成有能力为你生成各种各样的方法，包括构造器、getters、setters、`equals()`、`hashCode()`、`toString()`等等。

在使用代码生成之前，让我们验证 Android Studio 是否被正确配置为忽略成员名前缀`m`和`s`。单击文件➤设置➤代码样式➤ Java ➤代码生成打开设置对话框，其中代码生成选项卡处于选中状态。如果字段和静态字段文本框没有分别包含`m`和`s`，现在在那里输入，点击应用，然后点击确定，如图 3-8 所示。

![A978-1-4302-6602-0_3_Fig8_HTML.jpg](img/A978-1-4302-6602-0_3_Fig8_HTML.jpg)

图 3-8。Adding m and s to Field and Static Field in the Code Generation tab

### 构造器

将光标放在`Sandbox.java`的类范围内。要在 Android Studio 中生成构造函数，按`Alt+Insert` | `Cmd+N`，选择构造函数。如图 3-9 所示，选择由构造函数初始化的字段对话框允许你选择类成员作为参数。我们需要一个无参数的构造函数，所以单击“不选”按钮。在 Java 中，重载构造函数以接受不同类型和数量的参数是很常见的。例如，您可以再次调用这个对话框，生成一个构造函数，它将一个`List<String>`作为参数，并将这个参数赋给我们的成员`mGreetings:List<String>`。

![A978-1-4302-6602-0_3_Fig9_HTML.jpg](img/A978-1-4302-6602-0_3_Fig9_HTML.jpg)

图 3-9。Choose Fields to Initialize by Constructor dialog box

### getter/setter

Java 类通常是封装的，这意味着类成员通常被声明为私有的，这些成员的公共接口是通过公共访问器(getter)和公共赋值器(setter)方法提供的。单击将光标放在`Sandbox.java`的类范围内，然后按`Alt+Insert` | `Cmd+N`。您会注意到，有一个 Getter 选项，一个 Setter 选项，以及一个 Getter 和 Setter 选项。Getter 和 setter 方法通常是成对出现的，所以除非你有充分的理由省略其中的一个，否则最好同时生成两个方法。从列表中选择 Getter 和 Setter，如图 3-10 所示。在随后的“选择字段以生成 Getters 和 Setters”对话框中，从列表中选择`mGreetings:List<String>`并单击“确定”。你的类现在有了一个`mGreetings`的 getter 和 setter，如图 3-11 所示。注意，在生成方法名时，生成的代码忽略了前缀`m`，因为您在之前的设置中声明了前缀`m`和`s`。

![A978-1-4302-6602-0_3_Fig11_HTML.jpg](img/A978-1-4302-6602-0_3_Fig11_HTML.jpg)

图 3-11。Generated getter and setter methods

![A978-1-4302-6602-0_3_Fig10_HTML.jpg](img/A978-1-4302-6602-0_3_Fig10_HTML.jpg)

图 3-10。Generating the getter and setter

### 覆盖方法

代码生成理解类的层次结构，因此您可以覆盖任何超类或实现的接口中包含的方法。`Sandbox.java`是一个简单明了的老式 Java 对象(POJO)。现在修改`Sandbox`类，使其扩展`RectShape`。当您键入`extends RectShape`时，单词`RectShape`可能会以红色突出显示。如果是这种情况，按`Alt+Enter`导入`RectShape`类，如图 3-12 所示。

![A978-1-4302-6602-0_3_Fig12_HTML.jpg](img/A978-1-4302-6602-0_3_Fig12_HTML.jpg)

图 3-12。

Extending the superclass

如果您通过按 `Ctrl+H` 调用层次视图，您将看到以 `RectShape`、`Shape` 和 `Object` 为其祖先的 `Sandbox` 的类层次，正如您通过检查图 3-13 所看到的。现在按 `Alt+Insert | Cmd+N` 并选择覆盖方法。让我们从 `Shape` 开始覆盖 `hasAlpha()` 方法，如图 3-14 所示。从版本 Java 5 开始的惯例是用 `@Override` 注释被覆盖的方法，所以让我们保持 Insert @Override 复选框处于选中状态。`@Override` 注释告诉编译器验证方法的名称和签名，以确保该方法确实被覆盖。修改 `hasAlpha()` 的返回语句，使其总是返回 `true`。

![A978-1-4302-6602-0_3_Fig14_HTML.jpg](img/A978-1-4302-6602-0_3_Fig14_HTML.jpg)

图 3-14。

Modifying the hasAlpha( ) method

![A978-1-4302-6602-0_3_Fig13_HTML.jpg](img/A978-1-4302-6602-0_3_Fig13_HTML.jpg)

图 3-13。

Selecting methods to override/Implement with RectShape

### toString()方法

Android Studio 可以为你生成 `toString()` 方法。让我们为 `Sandbox` 创建一个 `toString()` 方法，并包含 `mGreetings` 成员。按 `Alt+Insert | Cmd+N`，选择 `toString()`。选择您唯一的成员 `mGreetings`，然后单击确定。Android Studio 生成一个返回字符串如 `"Sandbox{" + "mGreetings=" + mGreetings + '}'`，如图 3-15 。如果在我们的类中有多个成员并选择了它们，它们也会被附加到这个方法的返回字符串中。当然，`toString()` 生成的代码并不是一成不变的；您可以随意更改这个方法，只要它返回一个 `String`。

![A978-1-4302-6602-0_3_Fig15_HTML.jpg](img/A978-1-4302-6602-0_3_Fig15_HTML.jpg)

图 3-15。

Generate the toString( ) method

### 委托方法

Android Studio 知道您的类成员，因此允许您将行为从类中定义的代理方法委托给类成员的方法。这听起来很复杂，但很简单。为了向您展示委托方法选项是如何工作的，让我们直接进入代码。

在 `Sandbox.java` 中，将光标放在类范围内。按 `Alt+Insert | Cmd+N`，然后选择委托方法。选择 `mGreetings:List<String>` 并按下 OK。`List` 接口有许多方法，您可以将行为委托给这些方法。为简单起见，选择 `add(object:E):boolean`，如图 3-16 所示。如果您想要委托多个方法，请在选择这些方法时按住 `Ctrl` 键(Mac 上为 `Cmd` 键)。单击确定。

![A978-1-4302-6602-0_3_Fig16_HTML.jpg](img/A978-1-4302-6602-0_3_Fig16_HTML.jpg)

图 3-16。

Selecting methods to generate delegates

生成的 `add()` methodin `Sandbox.java` 现在是一个代理，将行为委托给 `mGreetings` 成员的 `add()` 方法，如图 3-17 所示。注意，`add()` 方法的参数被定义为一个 `String`，以匹配 `mGreetings` 的通用定义 `List<String>`。委托方法不是被覆盖的方法，所以你可以把你的代理方法重命名为任何你想要的名字，但是名字 `add()` 很有意义，所以继续保持这个名字。

![A978-1-4302-6602-0_3_Fig17_HTML.jpg](img/A978-1-4302-6602-0_3_Fig17_HTML.jpg)

图 3-17。

Generated add( ) method

## 插入实时模板

Android Studio 附带了许多模板，允许您将预定义的代码直接插入到源文件中。在许多 ide 中，生成的代码只是从一个模板粘贴过来的，不考虑作用域；然而，Android Studio 的模板是范围感知的，也可以集成可变数据。

在您开始使用 Android Studio 中的实时模板之前，让我们探索现有的实时模板并创建一个我们自己的模板。导航到文件➤设置➤实时模板。选择普通模板组。现在单击右上角的绿色加号按钮，并选择 Live Template。填充缩写、描述和模板文本字段，如图 3-18 所示。在应用此模板之前，您必须单击 Define 按钮，该按钮看起来像窗口底部的蓝色超文本链接。现在选择 Java 并选择所有的作用域(语句、表达式、声明等等)。单击应用。

![A978-1-4302-6602-0_3_Fig18_HTML.jpg](img/A978-1-4302-6602-0_3_Fig18_HTML.jpg)

图 3-18。

Create a live template called cb (comment block)

您刚刚创建了一个名为 `cb` 的定制 live 模板，它在任何 Java 源文件和任何范围内编码时都是可用的。图 3-18 中的红色字 `$SELECTION$` 为变量。您将很快看到这个变量的作用。现场模板选项在表 3-4 中描述。

表 3-4。

Live Template Options

<colgroup><col> <col> <col> <col></colgroup> 

| [计]选项 | 电脑钥匙 | Mac 密钥 | 描述 |

| --- | --- | --- | --- |

| 插入实时模板 | `Ctrl+J` | `Cmd+J` | 调用范围敏感的实时模板列表。将在您的文档中插入模板代码。 |

| 用实时模板包围 | `Ctrl+Alt+J` | `Cmd+Alt+J` | 使用实时模板列表调用范围敏感的包围。将用一个范围敏感的实时模板包围所选内容。 |

在离开实时模板的设置页面之前，快速浏览一下位于普通模板组中的一个现有实时模板，其缩写为 `psfs`。单击 `psfs` 检查其内容。您会注意到这个模板生成了一个带有 `public static final String` 的 `String` 常量，并且它只在 Java 和 Groovy 声明范围内可用。单击“确定”返回编辑器。

在 `Sandbox.java` 的声明部分，在 `mGreetings` 的定义下，键入 `psfs`，然后通过按 `Ctrl+J | Cmd+J` 调用实时模板，然后按 Enter。通过给该常量一个名称和赋值来完成该语句，如下所示:`public static final String HELLO = " HELLO Sandbox "；`。

Note

在 Java 中，常量的命名约定是全部大写。

在构造函数上方，键入单词 CONSTRUCTORS。现在将这个单词转换成一个注释块，以引起其他程序员的注意。选择整个单词,“构造函数”,然后按 `Ctrl+Alt+J | Cmd+Alt+J` 调用“用实时模板包围”。在 Live Templates 列表中选择 `cb`，按回车键，如图 3-19 所示。您刚刚应用了之前创建的实时模板。

![A978-1-4302-6602-0_3_Fig19_HTML.jpg](img/A978-1-4302-6602-0_3_Fig19_HTML.jpg)

图 3-19。

Apply the live template called cb (comment block)

## 移动您的代码

Android Studio 了解代码块是如何分隔的，因此移动代码行或代码块既简单又直观。Move 语句和 Move Line 的区别在于，Move 语句同时考虑边界和范围，而 Move Line 则两者都不考虑。如果选择用 move 语句移动代码语句，该语句将保留在其封闭块范围的边界内。如果你用 Move Line 移动同一个语句，Android Studio 会把这个语句当作一个简单的文本行，并把它移动到你想要它去的任何地方。

您也可以移动整个代码块。使用 Move 语句，您只需将光标放在要移动的块的起始行(带大括号的行)上的任意位置，然后按 `Ctrl+Shift+Down | Cmd+Shift+Down` 或 `Ctrl+Shift+Up | Cmd+Shift+Up`。整个区块将一起移动，同时尊重其他区块的边界，并保持在其封闭范围的边界内。“移动行”不理解范围或边界，但在应用“上移行”或“下移行”操作之前，您仍然可以通过先选择它们来移动多行，这两种操作在 PC 和 Mac 上分别是 `Alt+Shift+上移` 和 `Alt+Shift+下移`。

# 理解 Android Studio 中的 Move 操作

要理解 Android Studio 中的 move 操作，最好直接去做。让我们从在我们的`add()`方法中创建一个语句开始。在显示`return mGreetings.add(object);`的那一行之后，按 Enter 键开始新的一行，并键入`soutm`。然后按`Ctrl+J` | `Cmd+J`调用 Live Template，产生`System.out.println("Sandbox.add");`。您可能已经注意到，您的新代码行将不会到达，因为 return 语句在它上面，如图 3-20 所示。让我们用 move 语句上移这个语句。按住`Ctrl`|`Cmd`和`Shift`的同时，多次按向上箭头键。Android Studio 重新定位该语句，但不会让您意外地将该语句移动到可能没有任何意义的范围内。使用移动线(`Alt+Shift+Up`)再次尝试此操作，并再次观察其行为。

![A978-1-4302-6602-0_3_Fig20_HTML.jpg](img/A978-1-4302-6602-0_3_Fig20_HTML.jpg)

图 3-20。

Move Statement and Move Line

让我们尝试另一个例子，通过将你的构造函数移到类的底部来展示 Move 语句的强大功能。确保在`Sandbox()`声明和它上面的注释块之间没有空行。现在，将光标放在`Sandbox()`的声明行上的任意位置，通过按住`Ctrl`|`Cmd`和`Shift`键并重复按下向下箭头键来调用 Move Statement Down，直到您的构造函数是类中的最后一个方法。请注意，包括注释在内的整个块都跳到了类的底部，同时避开了其他方法。表 3-5 描述了移动代码操作及其键盘快捷键。

表 3-5。

Move Code Options

| [计]选项 | 电脑钥匙 | Mac 密钥 | 描述 |
| --- | --- | --- | --- |
| 下移语句 | ctrl+Shift+向下 | Cmd+Shift+Down | 在范围边界内向下移动一条或多条语句。如果移动一个块，整个块将一起跳到下一个语法正确的位置。 |
| 将语句上移 | ctrl+Shift+向上 | cmd+Shift+向上 | 与下移语句相同，但上移。 |
| 下移一行 | Alt+Shift+Down | Alt+Shift+Down | 向下移动语句或行。不遵守范围边界或语法。 |
| 向上移动一行 | Alt+Shift+Up | Alt+Shift+Up | 与下移一行相同，但上移。 |

## 设计您的代码

代码风格约定不断发展。对于在方法后面应该放置多少空格，或者左大括号应该出现在方法签名的同一行还是紧接在方法签名的下面，没有严格的规则。组织倾向于定义他们自己的代码风格，但是代码风格也因程序员而异；您也可能有一种自己喜欢的代码风格。幸运的是，Android Studio 使得设计和组织代码变得简单。在开始设计代码样式之前，让我们检查一下代码样式的设置。选择文件➤设置➤码样式，弹出设置对话框，如图 3-21 所示。Java 和 XML 是我们对 Android 最感兴趣的语言。在左窗格中切换打开代码样式，选择 Java，并检查设置窗口中的每个选项卡。

![A978-1-4302-6602-0_3_Fig21_HTML.jpg](img/A978-1-4302-6602-0_3_Fig21_HTML.jpg)

图 3-21。

Settings dialog box with Code Style ➤ Java selected and showing the Wrapping and Braces tab

通过选择/取消选择各个选项卡中间窗格中的复选框来试验这些设置，并注意右窗格中的示例类如何相应地改变以适应您的风格。单击顶部的“管理”按钮，定义一个新方案。现在点击另存为，给你的方案起个名字，比如`android`，然后点击确定。如果您对已保存的方案做了进一步的更改，请单击“应用”按钮来应用这些更改。当您使用`Ctrl+Alt+L` | `Cmd+Alt+L`设置代码格式时，将应用您在代码样式选项卡中选择的设置。表 3-6 中描述了代码组织选项。

表 3-6。

Code-Organizing Options

| [计]选项 | 电脑钥匙 | Mac 密钥 | 描述 |
| --- | --- | --- | --- |
| 自动缩进行 | Ctrl+Alt+I | Ctrl+Alt+I | 根据方案设置对当前选定的一行或多行应用缩进。 |
| 优化导入 | Ctrl+Alt+O | Ctrl+Alt+O | 从 import 语句中删除任何未使用的导入。Android Studio 非常注意保持导入的干净和相关性，这个命令实际上是多余的。 |
| 重新排列代码 | 没有人 |   | 根据排列设置中建立的规则重新排列代码元素的顺序。 |
| 重新格式化代码 | Ctrl+Alt+L | Cmd+Alt+L | 为特定方案应用代码样式设置。 |

### 自动缩进行

自动缩进行对于在编码时保持行的正确缩进很有用。Java 中控制制表符和缩进的规则可以通过文件➤设置➤代码样式➤ Java ➤制表符和缩进来访问。自动缩进行应用于当前行，或者如果您选择了多行，则应用于所有选定的行。

在`Sandbox.java`中，选择整个方法代码块并按 Tab 键。该块应该向右移动一个制表符的距离。现在将光标放在该块的第一行，并在 PC 和 Mac 上按`Ctrl+Alt+I`。您会注意到，自动缩进会将该行重新定位到适当的缩进位置，尽管方法块的其余部分不受影响。现在，通过按`Ctrl+A` | `Cmd+A`选择该类中的所有代码，并再次按`Ctrl+Alt+I`。这一次，将对整个文件应用适当的缩进。

### 重新排列代码

排列决定了代码中元素的顺序。例如，大多数人喜欢将类成员声明放在类的顶部，然后是构造函数，最后是 getters 和 setters，等等。您可以通过文件➤设置➤代码风格➤ Java ➤排列访问排列选项卡，编辑排列设置。

在上一节中，您将构造函数移到了类的底部。这通常不属于它的位置。从主菜单中选择代码➤重排代码。你会注意到你的构造函数已经回到了它的预期位置，在声明部分的下面。重排代码根据排列设置中的规则执行此重排操作。

### 重新格式化代码

重新格式化代码是最强大的代码样式操作，因为它为您提供了应用代码样式设置中定义的所有代码样式选项的选项。正如你已经看到的，代码风格设置可以从主菜单通过文件➤设置➤代码风格。此外，重新格式化代码允许您重新格式化当前选定的文件，或相同类型和目录的每个文件。此外，重新格式化代码允许你链接重排条目(这将在 Java 文件上应用重排代码)，并优化导入到命令中，如图 3-22 所示。尝试通过按`Ctrl+Alt+L` | `Cmd+Alt+L`来重新格式化`Sandbox.java`。

![A978-1-4302-6602-0_3_Fig22_HTML.jpg](img/A978-1-4302-6602-0_3_Fig22_HTML.jpg)

图 3-22。

Reformat Code dialog box with Rearrange Entries selected

### 围绕着

Surround With(`Ctrl+Alt+T` | `Cmd+Alt+T`)是 Live Template(`Ctrl+Alt+J` | `Cmd+Alt+J`)中功能的超集。但是，Surround With 还包括用 Java 块包围所选语句的选项，例如`if/else`、`for`、`try/catch`等等。虽然你的沙箱类中的简单代码不会威胁抛出任何检查过的异常，但是用`try/catch`块包围威胁抛出异常的语句是最好的环绕应用之一；这可能就是为什么快捷键`Ctrl+Alt+T` | `Cmd+Alt+T`中包含一个 T 的原因。环绕操作如表 3-7 所示。

表 3-7。

Surround With Options

| [计]选项 | 电脑钥匙 | Mac 密钥 | 描述 |
| --- | --- | --- | --- |
| 用...包围 | Ctrl+Alt+T | Cmd+Alt+T | 用 Java 代码块将所选语句括起来，如 if/else、for、try/catch 等。 |
| 展开/移除 | Ctrl+Shift+Delete | Cmd+Shift+Delete | 从选定的一条或多条语句中解开代码块。 |

在`Sandbox.java`的`add()`方法中，您希望确保没有重复。如图 3-23 所示，用`if/else`块将返回的`mGreetings.add(object);`围住。选择整行并按`Ctrl+Alt+T` | `Cmd+Alt+T`激活环绕。现在从菜单中选择`if/else`。在`if`语句的括号中，键入`!mGreetings.contains(object)`并且在 else 块类型中返回 false。

![A978-1-4302-6602-0_3_Fig23_HTML.jpg](img/A978-1-4302-6602-0_3_Fig23_HTML.jpg)

图 3-23。

Wrapping and unwrapping blocks of code with Surround With

假设您的业务规则已经改变，您不再关心`mGreetings`中的重复条目。使用展开/移除来移除您刚刚创建的`if/else`块。将光标放在`return mGreetings.add(object);`语句的任意位置，按`Ctrl+Shift+Delete` | `Cmd+Shift+Delete`，选择`unwrap if`。该方法现在看起来应该和您修改它之前一样。

## Surround With 的另一个伟大应用是迭代集合

在上一节中，您自动生成了一个`toString()`方法。现在修改这个方法，以便迭代`mGreetings`集合。从`toString()`方法中删除 return 语句，这样`toString()`方法的主体就是空的。现在键入`mGreetings`，然后按`Ctrl+Alt+T` | `Cmd+Alt+T`。从列表中选择`Iterate Iterable`，或者按`I`键。再次按回车键接受`greeting`作为单个元素的名称。产生的代码是一个`for-each`循环。注意，Android Studio 理解`mGreetings`包含`Strings`，并且它还生成了一个名为`greeting`的局部变量，其单数形式为`mGreetings`减去`m`。根据图 3-24 进一步修改`add()`方法。

![A978-1-4302-6602-0_3_Fig24_HTML.jpg](img/A978-1-4302-6602-0_3_Fig24_HTML.jpg)

图 3-24。

Using Surround With to iterate an iterable

## 摘要

本章介绍了 Android Studio 最重要的代码生成特性。我们建议您返回文件➤设置➤代码样式➤ Java 和文件➤设置➤代码样式➤，并花几分钟时间探索那里的各种设置。Android Studio 为编码提供了很多键盘快捷键，但你不必全部记住。如果你不知所措，你可以使用这本书作为参考，或导航到代码菜单，并探索其菜单项和子菜单作为参考。