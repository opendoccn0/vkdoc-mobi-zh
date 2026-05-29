# 四、重构代码

你在 Android Studio 中开发的解决方案从设计到完成不会总是遵循一条直线。要成为一名高效的 Android 程序员，你需要在开发、调试和测试的过程中保持灵活性并重构代码。在前一章中，你学习了 Android Studio 如何生成代码；在这一章中，你将看到 Android Studio 如何重构你的代码。重构代码的最大风险是你可能会引入意想不到的错误。Android Studio 通过分析某些有风险的重构操作的后果来降低这些风险，然后激活查找工具窗口，在提交之前，您可以在其中预览您的更改(标记有任何错误或冲突)。

本章介绍的许多重构操作也可以在没有 Android Studio 重构工具的情况下执行。然而，您应该避免强力重构(例如，借助全局查找替换选项)，因为 Android Studio 并不总是能够避免您在这些情况下引入错误。相比之下，如果 Android Studio 检测到你正在尝试重构操作，它会试图阻止你犯任何愚蠢的错误。例如，在“项目工具”窗口中，将 Java 源文件从一个包拖到另一个包将强制执行重构➤移动操作，该操作分析移动操作的结果，允许您预览更改，然后将整个项目中该类的任何导入语句优雅地更改为新的完全限定包名。

大多数重构操作都局限于一个方法或一个类，因此不太可能在项目中引入错误。有风险的重构操作是那些涉及两个或更多素材的操作。如果重构操作引入了编译错误，检查管理器将在编辑器中用红色标签标记受影响的素材。此时，您可以尝试修复它们，或者通过按 `Ctrl+Z | Cmd+Z` 来简单地撤消整个重构操作。如果重构操作成功且没有编译错误，但仍然涉及大量素材，您仍然应该运行您的测试来验证您没有引入任何运行时错误。第十一章涵盖了测试。

### Tip

您应该将任何重要的重构更改作为单个 Git 提交，以便您可以在以后轻松地恢复该提交。第七章涵盖了 Git。

这一章主要关注最有用的重构操作。在我们开始讨论单独的重构操作之前，我们想指出 Android Studio 有一个非常方便的重构操作，叫做重构➤重构这个。选择这个选项会显示一个上下文菜单，如图 4-1 所示，它聚集了最有用的重构操作。这个操作的键盘快捷键是 `Ctrl+Alt+Shift+T | Ctrl+T`，在 PC 上你可以通过它方便记忆的首字母缩略词:CAST 来记住它。

![A978-1-4302-6602-0_4_Fig1_HTML.jpg](img/A978-1-4302-6602-0_4_Fig1_HTML.jpg)

图 4-1。The Refactor This menu with the most useful refactoring operations

在开始学习本章中的例子之前，修改第三章中的`Sandbox.java`文件，使其不扩展任何内容，既不包含方法也不包含成员，如下所示:

```
public class Sandbox {

}
```

## 重新命名

从项目工具窗口选择`Sandbox`，然后导航到重构➤重命名或按 `Shift+F6`。产生的对话框允许您重命名您的类，并重命名注释、测试用例以及继承的类中出现的该名称。将`Sandbox`重命名为 `Playpen`，点击重构按钮，如图 4-2 所示。您应该会在项目中看到重命名操作的结果。现在通过按 `Ctrl+Z | Cmd+Z` 撤消重命名操作。

![A978-1-4302-6602-0_4_Fig2_HTML.jpg](img/A978-1-4302-6602-0_4_Fig2_HTML.jpg)

图 4-2。Rename Sandbox to Playpen

## 更改签名

更改签名操作使您能够更改方法的以下属性:可见性、名称、返回类型、参数和引发的异常。在`Sandbox.java`中创建一个方法，如下面的代码片段所示:

```
public String greetings(String message) {
    return "Hello " + message;
}
```

将光标放在单词`greetings`(以粗体突出显示)上的任意位置，然后按 `Ctrl+F6 | Cmd+F6`，或者导航到重构➤更改签名。出现的对话框允许你修改方法的签名，如图 4-3 所示。

![A978-1-4302-6602-0_4_Fig3_HTML.jpg](img/A978-1-4302-6602-0_4_Fig3_HTML.jpg)

图 4-3。The Change Signature dialog box

在参数选项卡中，点击`String`信息项。将`String`参数的名称从`message`改为问候语，如图 4-3 所示。绿色加号和红色减号图标分别允许您向方法中添加参数或从中减去参数；您可以在列表中编辑它们的类型和名称。除了修改当前方法之外，您还可以通过重载方法单选按钮来选择委托。选择这个单选按钮将使您的原始方法不受影响，但是会用您定义的新签名生成另一个方法。在 Java 中，如果一组方法具有相同的名称，但是参数顺序和/或参数类型不同，则可以认为它们是重载的。但是，我们所做的更改并没有使这个方法适合重载。如果您愿意，可以在提交更改前通过单击预览按钮来预览更改。若要完成操作并关闭对话框，请单击“重构”按钮。

## 类型迁移

顾名思义，类型迁移允许您从一种 Java 类型迁移到另一种类型。让我们假设您创建了一个`Person`类。在进一步的开发中，您发现`Person`过于一般化，因此您创建了一个扩展`Person`的`Manager`类。如果您想将`Person`的所有实例迁移到`Manager`，您可以通过类型迁移轻松完成。

将光标放在`greetings`方法的`String`声明上(在下面的代码片段中以粗体突出显示),然后按 `Ctrl+Shift+F6 | Cmd+Shift+F6`，或者选择“重构➤类型迁移”。出现的对话框如图 4-4 所示。

![A978-1-4302-6602-0_4_Fig4_HTML.jpg](img/A978-1-4302-6602-0_4_Fig4_HTML.jpg)

图 4-4。Type migration from string to date

```
public String greetings(String message) {
    return "Hello " + greet;
}
```

将`java.lang.String`改为 `java.util.Date`，如图 4-4 所示。从选择范围下拉列表中选择打开文件。与大多数重构操作一样，您可以通过单击预览按钮来预览您的更改。单击重构按钮。

## 移动

您可以通过以下三种方式之一移动源文件:

*   通过在项目工具窗口中将源文件从一个包拖到另一个包
*   通过选择源文件并从主菜单导航到重构➤移动
*   通过在项目工具窗口中选择文件并按下 `F6`

右键单击(在 Mac 上按住 Ctrl 键单击)这个`com.apress.gerber.helloworld`包，然后选择“新建➤包”。将包命名为 `refactor`。从项目工具窗口中，将`Sandbox`类拖放到`refactor`包中，当出现如图 4-5 所示的对话框时，点击 OK。您在“项目工具”窗口中执行的任何拖放操作都会自动强制执行重构➤移动操作，这允许您将类从一个包安全地移动到另一个包。

![A978-1-4302-6602-0_4_Fig5_HTML.jpg](img/A978-1-4302-6602-0_4_Fig5_HTML.jpg)

图 4-5。The Move dialog box, resulting from drag-and-drop

除了移动类，您还可以移动成员。在您的`Sandbox`类中，定义一个新成员，如下所示:

```
public static final String HELLO = "Hello Android Studio";
```

将光标放在这行代码上，然后按 `F6`。出现的对话框允许你将成员从一个类移动到另一个类，如图 4-6 所示。单击“取消”按钮取消此操作。

![A978-1-4302-6602-0_4_Fig6_HTML.jpg](img/A978-1-4302-6602-0_4_Fig6_HTML.jpg)

图 4-6。The Move Members dialog box

## 复制

“复制”与“移动”类似，可通过按键盘快捷键 `F5` 或从主菜单中选择“重构➤复制”来访问。在项目工具窗口中，选择`refactor`包中的`Sandbox`类，然后按 `F5`。在目的包下拉菜单中选择`com.apress.gerber.helloworld`包，点击确定，如图 4-7 所示。像我们在这里所做的那样不加选择地复制 Java 源文件并不是一个好主意，因为解析是不明确的，因此容易产生潜在的错误。

![A978-1-4302-6602-0_4_Fig7_HTML.jpg](img/A978-1-4302-6602-0_4_Fig7_HTML.jpg)

图 4-7。The Copy Class dialog box

## 安全删除

# 重构：提取操作

让我们删除我们创建的复制类。您可以在 Android Studio 中删除文件和资源，方法是在项目工具窗口中选择它们，然后按下 delete 键。点击`refactor`包中的`Sandbox`文件，按 Delete 键。出现的对话框允许您通过选中安全删除复选框来使用安全删除选项。使用安全删除的好处是，我们可以在执行删除之前搜索素材上任何可能被破坏的依赖关系，如图 4-8 所示。如果在您的项目中发现此素材的任何依赖项，您将可以选择查看它们，或者通过单击“仍然删除”来强制执行删除操作。

![A978-1-4302-6602-0_4_Fig8_HTML.jpg](img/A978-1-4302-6602-0_4_Fig8_HTML.jpg)

图 4-8。The Safe Delete dialog box

## 提取

提取不只是一个操作，而是几个操作。本节涵盖了一些更重要的提取操作：提取变量、提取常数、提取字段、提取参数和提取方法。在`Sandbox`类中，让我们删除所有成员和方法，从头开始：

```java
public class Sandbox {

}
```

### 提取变量

在您的`Sandbox.java`类中，定义一个方法，如下所示：

```java
private String saySomething(){
    return "Something";
}
```

将光标放在硬编码的`Something`值（以粗体突出显示）上的任意位置，并选择重构 ➤ 提取 ➤ 变量，或者按 `Ctrl+Alt+V` | `Cmd+Alt+V`，然后在不选中声明最终值复选框的情况下按 Enter。Android Studio 提取一个局部变量，按照硬编码的`String`命名。您应该会得到这样的结果：

```java
private String saySomething(){
    String something = "Something";
    return something;
}
```

### 提取常数

当你在 Android 中开发应用时，你会发现自己使用了大量的`Strings`作为键——例如，在`Maps`和`Bundles`中。所以提取常量会节省你很多时间。

定义一个方法，如下面的代码片段所示。将光标放在`name_key`字符串上的任意位置，然后按 `Ctrl+Alt+C` | `Cmd+Alt+C`。出现的对话框应该如图 4-9 所示。在这里，Android Studio 为名字提供了几个建议。按照惯例，Java 中的常量都是大写的。选择`NAME_KEY`并按下回车键。

![A978-1-4302-6602-0_4_Fig9_HTML.jpg](img/A978-1-4302-6602-0_4_Fig9_HTML.jpg)

图 4-9。Extract Constant NAME_KEY Note

您将需要`import android.os.Bundle`来创建没有编译时错误的 proceeding 方法。

```java
private void addName(String name, Bundle bundle ){
    bundle.putString("name_key", name);
}
```

您最终应该得到一个名为`NAME_KEY`的常数，它应该这样定义：

```java
public static final String NAME_KEY = "name_key";
```

### 提取字段

提取字段将局部变量转换为类的字段（也称为成员）。

Note：为了创建没有编译时错误的 proceeding 方法，您需要导入`java.util.Date`。

在您的`Sandbox`类中定义一个方法：

```java
private Date getDate(){
    return new Date();
}
```

将光标放在`Date`（粗体突出显示）的任意位置，按 `Ctrl+Alt+F` | `Cmd+Alt+F`。您将看到如图 4-10 所示的对话框。在 Android 中，命名约定是在字段（也称为成员）前加一个 m。您还会注意到一个下拉菜单，允许您在当前方法、字段声明或构造函数中初始化字段。选择字段声明并按回车键。

![A978-1-4302-6602-0_4_Fig10_HTML.jpg](img/A978-1-4302-6602-0_4_Fig10_HTML.jpg)

图 4-10。The Extract Field dialog box

您应该会得到这样的结果：

```java
private final Date mDate = new Date();
...
private Date getDate(){
    return mDate;
}
```

删除`final`关键字，使声明行看起来像下面的代码片段：

```java
private Date mDate = new Date();
```

### 提取参数

Extract Parameter 允许您提取一个变量，并将其作为封闭方法的参数。在您的`Sandbox`类中定义一个方法：

```java
private void setDate(){
    mDate = new Date();
}
```

将光标放在`Date()`上的任意位置（以粗体突出显示），按 `Ctrl+Alt+P` | `Cmd+Alt+P`，然后按 Enter。结果方法应该类似于下面的代码片段：

```java
private void setDate(Date date){
    mDate = date;
}
```

### 提取方法

“提取方法”允许您选择一行或多行连续的代码，并将它们放在单独的方法中。你想这么做有两个原因。第一个原因是你有一个太复杂的方法。将一个算法分成大约 10-20 行的离散块，比一个有 100 行代码的方法更容易阅读，也更不容易出错。

重复代码块几乎从来都不是一个好主意，所以如果您发现重复的代码块，最好提取一个方法并调用该方法来代替重复的代码块。通过提取一个方法并在您之前使用重复代码块的地方调用它，您可以在一个地方维护您的方法，并且如果您需要修改它，您只需要修改它一次。在你的`Sandbox`类中重新创建以下两个方法，如清单 4-1 所示。随意复制粘贴。

**Listing 4-1. Extract Method Code**

```java
private String methodHello (){
    String greet = "Hello";
    StringBuilder stringBuilder = new StringBuilder();
    for(int nC = 0; nC < 10; nC++){
        stringBuilder.append(greet + nC);
    }
    return stringBuilder.toString();
}

private String methodGoodbye (){
    String greet = "Goodbye";
    StringBuilder stringBuilder = new StringBuilder();
    for(int nC = 0; nC < 10; nC++){
        stringBuilder.append(greet + nC);
    }
    return stringBuilder.toString();
}
```

正如我们已经提到的，任何时候你发现自己重复代码块或者复制粘贴代码块，你应该考虑使用 Extract 方法。选择清单 4-1 中所有粗体突出显示的行。现在按 `Ctrl+Alt+M` | `Cmd+Alt+M` 提取方法。您将看到一个显示方法签名的对话框。将该方法重命名为 `getGreet`，如图 4-11 所示，点击确定。

![A978-1-4302-6602-0_4_Fig11_HTML.jpg](img/A978-1-4302-6602-0_4_Fig11_HTML.jpg)

图 4-11。The Extract Method dialog box

Android Studio 扫描您的文件，发现您有另一个完全相同的代码块实例。点击【是】接受流程复制对话框中的建议，如图 4-12 所示。

![A978-1-4302-6602-0_4_Fig12_HTML.jpg](img/A978-1-4302-6602-0_4_Fig12_HTML.jpg)

图 4-12。The Process Duplicates dialog box

您应该得到类似清单 4-2 的结果。结果方法更容易维护，因为它保存在一个地方。

**Listing 4-2. Code Resulting from Extract Method Operation**

```java
private String methodHello (){
    String greet = "Hello";
    return getGreet(greet);
}

private String methodGoodbye (){
    String greet = "Goodbye";
    return getGreet(greet);
}

private String getGreet (String greet){
    StringBuilder stringBuilder = new StringBuilder();
    for(int nC = 0; nC < 10; nC++){
        stringBuilder.append(greet + nC);
    }
    return stringBuilder.toString();
}
```

# 高级重构

本章剩余部分介绍的重构操作是高级的。如果你只是对快速使用 Android Studio 感兴趣，你已经有足够的知识来有效地使用重构操作，你可以跳过这一节。然而，如果你很好地理解了 Java，并且想要深入一些更高级的重构操作，请继续阅读。

通过删除`Sandbox.java`中的所有方法和成员，从头开始:

```java
public class Sandbox {

}
```

在项目工具窗口中右键单击(在 Mac 上按住 Ctrl 键单击)该`com.apress.gerber.helloworld`包，然后选择“新建➤ Java 类”。把你的班级命名为迷你箱。更改`Minibox`的定义，使其继承自`Sandbox`，并拥有一个名为`mShovel`的成员，如下所示:

```java
public class Minibox extends Sandbox {
    private String mShovel;
}
```

### 向下推动构件，向上拉动构件

向下推成员和向上拉成员与继承一起使用。注意，我们已经在`Minibox`类中定义了`mShovel`成员。假设我们后来决定`mShovel`可能对其他扩展`Sandbox`的类有用。为此，打开`Minibox`类并选择 Refactor ➤向上拉成员。出现的对话框如图 4-13 所示。

![A978-1-4302-6602-0_4_Fig13_HTML.jpg](img/A978-1-4302-6602-0_4_Fig13_HTML.jpg)

图 4-13。The Pull Members Up dialog box

由于`Sandbox`是`Minibox`的超类，默认情况下`mShovel`成员被选中，下拉成员组合框被设置为`com.apress.gerber.helloworld.Sandbox`类。单击重构。如果您现在检查`Sandbox`和`Minibox`，您会注意到`mShovel`成员属于`Sandbox`，不再出现在`Minibox`中。一般来说，如果您认为某个成员可能对其他扩展类有用，您应该将这些成员提升到层次结构中。要向下推动成员，可以遵循类似的步骤。

### 用委派替换继承

右键单击(在 Mac 上按住 Ctrl 键单击)这个`com.apress.gerber.helloword`包，然后选择“新建➤ Java 类”。将您的类命名为 Patio，并将其扩展为`Sandbox`:

```java
public class Patio extends Sandbox {

}
```

经过进一步分析，我们决定`Patio`不是一个`Sandbox`，而是有一个`Sandbox`。要更改这种关系，导航到重构➤用委托替换继承。在弹出的对话框中，点击为委托组件生成 Getter 复选框，如图 4-14 所示。

![A978-1-4302-6602-0_4_Fig14_HTML.jpg](img/A978-1-4302-6602-0_4_Fig14_HTML.jpg)

图 4-14。The Replace Inheritance with Delegation dialog box

您的`Patio`类现在应该有一个`Sandbox`成员，如下面的代码片段所示:

```java
public class Patio {
    private final Sandbox mSandbox = new Sandbox();

    public Sandbox getSandbox() {
        return mSandbox;
    }
}
```

### 封装字段

封装是一种面向对象的策略，它通过将类成员的访问级别设为私有来隐藏类成员，然后通过公共 getter/setter 方法向这些成员提供公共接口。重构➤封装字段类似于代码➤生成➤ Getter 和 Setter，尽管当您选择重构➤封装字段时有更多的选择。打开您的`Sandbox`类并定义一个名为`mChildren`的新成员，在下一段代码中以粗体突出显示。从主菜单中，选择重构➤封装字段。

```java
public class Sandbox {
    private String mShovel;
    private int mChildren;
}
```

出现的对话框允许您准确选择字段的封装方式以及它们应该具有的访问级别。一个真正封装的字段将具有公共访问器(getter)和赋值器(setter)方法的私有可见性。点击 Refactor 按钮，如图 4-15 所示，注意 Android Studio 已经在我们的`Sandbox.java`类中为我们生成了 getters 和 setters。

![A978-1-4302-6602-0_4_Fig15_HTML.jpg](img/A978-1-4302-6602-0_4_Fig15_HTML.jpg)

图 4-15。The Encapsulate Fields dialog box

### 包装方法返回值

当您需要返回一个对象而不是一个原语时，包装一个返回值可能是有用的(尽管在其他情况下您可能希望包装一个返回值)。将光标放在`getChildren()`方法上，导航到重构➤包装方法返回值。选中使用现有类复选框，键入 java.lang.Integer 作为名称，键入 value 作为包装字段，如图 4-16 所示。现在单击 Refactor，注意您的`getChildren()`方法返回了一个`Integer`对象，而不是一个原语`int`。

![A978-1-4302-6602-0_4_Fig16_HTML.jpg](img/A978-1-4302-6602-0_4_Fig16_HTML.jpg)

图 4-16。The Wrap Return Value dialog box

### 用工厂方法替换构造函数

将光标放在`Sandbox`类定义的括号内。按 Alt+Insert | Cmd+N 并选择构造函数以生成新的构造函数。选择两个成员，如图 4-17 所示，点击确定。

![A978-1-4302-6602-0_4_Fig17_HTML.jpg](img/A978-1-4302-6602-0_4_Fig17_HTML.jpg)

图 4-17。The Choose Fields to Initialize by Constructor dialog box

将光标放在新定义的构造函数中的任意位置，如下面的代码片段所示，然后导航到重构➤用工厂方法替换构造函数。出现的对话框如图 4-18 所示。单击“重构”以生成工厂方法。

![A978-1-4302-6602-0_4_Fig18_HTML.jpg](img/A978-1-4302-6602-0_4_Fig18_HTML.jpg)

图 4-18。The Replace Constructor with Factory Method dialog box

```java
public Sandbox(String shovel, int children) {
    mShovel = shovel;
    mChildren = children;
}
```

注意，构造函数现在是私有的，一个新的静态方法返回了一个`Sandbox`类的实例，如下面的代码片段所示。如果您正在创建单例，此操作特别有用。

```java
public static Sandbox createSandbox(String shovel, int children) {
    return new Sandbox(shovel, children);
}
```

### 将匿名转换为内部

在`Sandbox`类的构造函数中，添加下面一行:

```java
new Thread(new Runnable()).start();
```

将光标放在`Runnable()`上，按 Alt+Enter 调用代码完成操作。然后选择实现方法。选择`run`方法并点击确定。您的代码应该类似于下面的代码片段:

```java
new Thread(new Runnable() {
    @Override
    public void run() {
        //do something
    }
}).start();
```

将光标放在`Runnable()`上，导航到重构➤将匿名转换为内部。Android Studio 给你建议`MyRunnable`作为类名，如图 4-19 。取消选中“使类成为静态”复选框，然后单击“确定”。注意，现在在`Sandbox.java`中有了一个名为`MyRunnable`的私有内部类，它实现了`Runnable`接口。这个例子没做多少；但是，在委派`Views`的行为时，您可能有机会使用此操作。

![A978-1-4302-6602-0_4_Fig19_HTML.jpg](img/A978-1-4302-6602-0_4_Fig19_HTML.jpg)

图 4-19。

# The Convert Anonymous to Inner dialog box

## 摘要

本章讨论了 Android Studio 中许多可用的重构操作。重构代码是任何编程项目的必要组成部分，Android Studio 中的重构工具就是其中的佼佼者。Android Studio 通过分析结果来降低执行某些重构操作的风险，并允许您在提交操作之前在 `Find tool` 窗口中预览结果。最重要的重构操作可从“`重构➤重构此对话框`”中获得，该对话框通过使用键盘快捷键 `Ctrl+Alt+Shift+T | Ctrl+T` 来调用。