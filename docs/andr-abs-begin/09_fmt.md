# 九、探索 Android 概念：核心 UI 小部件

在本书的第一部分中，您快速浏览了为您的 Android 应用创建新的 Android Studio 项目所需的步骤，并探索了默认 Android 项目的结构、文件和各个部分的用途。您深入研究了使用应用配色方案的 XML 配置创建自己的行为的初始步骤，并利用文本资源在应用的主活动中个性化欢迎消息。

在这一章中，我们将超越前面章节的表面变化，直接进入所有 Android 应用中可用的主要用户界面元素，以及那些将成为您为所有未来 Android 工作开发和部署的许多活动的主体的元素。您将学习如何部署、调整和控制作为 Android 开发人员可用的许多用户界面小部件，并开始打造更复杂的 Android 用户体验之旅。

## 一切从视野开始

在 Android 世界中，你可以在用户界面上显示的每一个主要元素——一个活动——都继承自一个叫做 `View` 的基类。任何源自视图的小部件，无论是文本框、按钮、选择列表还是其他什么，都为您提供了一系列源自这种视图谱系的常见行为和好处。这些常见的行为和属性包括以一致的方式设置和控制字体、颜色和其他样式特征。

除了这些共同的特征之外，由于所有小部件都有共同的视图遗产，所以还有一系列的方法和属性可用。接下来我们将讨论这些遗传特征。

### 从视图派生的关键方法

从 `View` 基类派生的任何小部件都继承了一系列方法和属性，这些方法和属性有助于管理基本状态管理、与其他小部件分组、布局中的父对象和子对象等等。您将看到的属性包括

1.  `findViewById()`:查找具有给定 ID 的小部件，广泛用于将 XML 中定义的小部件链接到 Java(和 Kotlin)中的控制逻辑。

2.  `getParent()`:查找父对象，无论是小工具还是容器。

3.  `getRootView()`:获取从活动对 `setContentView()` 的原始调用中提供的树根。

4.  `setEnabled()`, `isEnabled()`:设置并检查任何小部件的启用状态，例如，复选框、单选按钮等。

5.  `isClickable()`:报告该视图(如按钮)是否对点击或按压事件做出反应。

6.  `onClickListener()`:对于像按钮这样可以点击的视图，定义了一个回调，当相关的视图被点击时会被触发。回调实现包含您决定需要的任何逻辑。

### 从视图派生的关键属性和特性

除了 `View` 基类的核心方法，所有小部件还继承了一些关键属性。这些属性包括

1.  `android:contentDescription`:这是一个与辅助工具可以使用的任何部件相关的文本值，其中部件的视觉方面对用户帮助很小或没有帮助。

2.  `android:visibility`:决定小部件在第一次实例化时是可见还是不可见。

3.  `android:padding`, `android:paddingLeft`, `android:paddingRight`, `android:paddingTop`, `android:paddingBottom`:在小工具的所有边上填充值的各种方法。

    **注意**小部件的填充也可以在运行时用 `setPadding()` 方法设置。

## 介绍 Android 中的核心 UI 小部件

在构建 Android 应用时，您会一次又一次地使用一组核心 UI 小部件，因为它们提供了计算机、智能手机等用户在过去几十年中已经学会期待的许多常见用户界面体验。让我们一步一步地看这些核心部件的例子。

### 用文本视图标记事物

提供一个可读的文本标签可能是所有 UI 小部件中最基本的，你会在几乎所有发明的设计工具包中找到一个标签或静态文本等价物。Android 提供了 `TextView` 小部件来实现这个功能，允许您在活动 UI 的任何地方放置一个静态字符串(或者至少一开始是静态的，因为 `TextView` 的值可以通过编程来更改)。该字符串的文本完全由您决定，是提供相邻小部件的描述、标题、一些评论还是注释——选择权在您。

Android 提供了两种主要的方法来定义一个 `TextView` 和所有的 UI 小部件。第一种方法是完全通过使用 Java 代码定义您的 `TextView`,设置像屏幕上的位置、大小、文本有效载荷等属性。任何以前有过开发重要用户界面经验的人都会告诉你这是一个很大的工作量，很容易出错，你会很快看到你的代码变得难以管理。但是有更好的方法，你已经用过了！

使用 Android 的其他 UI 设计方法要快得多，也容易得多，这是通过声明性 XML 实现的。在第三章中，您创建了自己的 `MyFirstApp` 应用，并负责 `TextView` 小部件中的文本。在第七章中，你进一步涉猎了控制 `TextView` 字符串的来源和其他一些装饰属性。您可以随时添加您认为有意义的任意数量的 `TextView` 小部件，或者直接通过在活动的 XML 定义文件中定义更多的 `<TextView>` 元素，或者使用图形化布局编辑器。

图形布局编辑器让您担心视觉样式，并在幕后自动生成必要的匹配 XML 来描述您的 `TextView` 小部件。让我们现在就来测试一下。即使你的 `MyFirstApp` 应用非常好，我们也不要把它放在眼里。在 Android Studio 中，通过 `File` ➤ `New...` ➤ `New Project` 菜单选项创建一个新项目。就像我们在第三章做的那样，给你的项目取一个有意义的名字，比如 `TextViewExample`，选择空的活动模板。这将创建您的新项目，并默认在 `activity_main.xml` 文件中放置一个 `TextView` 小部件(就像您创建 `MyFirstApp` 应用时发生的一样)。您的 `activity_main.xml` 内容应该类似于清单 9-1 。

```xml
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
        android:text="Hello World!"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

Listing 9-1 A fresh Android Studio application using the Empty Activity template

与其在这里编辑 XML，不如通过单击 Android Studio 视图最右侧的 Design 按钮来调用图形布局设计器。这应该会隐藏 XML 内容，而是为您的应用呈现等效的图形布局，如图 9-1 所示。

![img/499629_1_En_9_Fig1_HTML.jpg](img/499629_1_En_9_Fig1_HTML.jpg)

图 9-1

调用图形布局设计器

这个视图中有很多内容，但是最好的学习方法是依次试验每个领域。从 Palette 部分开始，您将看到一个小部件类型列表——Common、Text、Buttons 等等——在它的旁边是一个实际小部件的列表。在这个列表的顶部，你会看到 `TextView`，如图 9-1 所示。单击并拖动它到你在屏幕中间看到的微型屏幕上，你应该会看到一个微小的浮动标签在移动，直到你松开鼠标键。去做吧，在任何你认为“正确”的地方去做。

第二个 `TextView` 现在已经就位，但是您将会看到一个红色的错误标志——单击它将会通知您还没有对新的 `TextView` 设置“约束”,因此如果您实际构建并运行这个应用，您已经放置它的位置将不会被保留。别慌！我们现在要解决这个问题，但是是在你的 XML 定义中，并且在这个过程中学习更多关于 `TextView` 小部件的知识。通过单击最右侧的代码按钮，切换回布局的代码视图。

# Android UI 开发：TextView 和 Button

您的`activity_main.xml`文件现在将类似于清单 9-2 ，添加了一个新的`<TextView>`元素和相关属性。

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <TextView
        android:id="@+id/textView2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World!"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="176dp"
        android:layout_marginLeft="176dp"
        android:layout_marginBottom="252dp"
        android:text="TextView"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>

Listing 9-2Your revised activity_main.xml file
```

我们已经在前面的章节中修改了`<TextView>`属性，现在我们要去逛逛了！让我们介绍一些新的属性来帮助您控制`TextView`和其他小部件:

1.  `android:layout_marginStart`
2.  `android:layout_margin`
3.  `android:layout_marginLeft`
4.  `android:layout_marginRight`
5.  `android:layout_marginBottom`

顾名思义，这些都有助于在小部件的不同边缘设置边距。

我们还受益于应用的默认布局方法，称为`ConstraintLayout`。我们将在接下来的章节中更详细地讨论布局，但是现在你可以把它们看作是帮助你在活动中放置小部件的方法。有些布局会照顾到你的很多设置，代价是稍微少了一些艺术自由，而另一些会给你全权委托，但让你需要做更多的工作。`ConstraintLayout`是前一种，试图尽可能帮助你得到好看的布局。它为所有小部件的布局带来的几个关键属性包括

1.  `app:layout_constraintTop_toTopOf`
2.  `app:layout_constraintBottom_toBottomOf`
3.  `app:layout_constraintLeft_toLeftOf`
4.  `app:layout_constraintRight_toRightOf`

还有许多`layout_constraint*`样式属性的组合，它们都是为了能够指定如何根据与另一个小部件的顶部、底部、左侧或右侧边缘的接近度和关系，以及它的中心、相关小部件中任何文本的位置等等来对齐和调整小部件的大小！

我们需要这些布局边距属性和约束属性为我们的新`TextView`提供可预测的行为，以粗体显示:

```xml
<TextView
    android:id="@+id/textView"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="TextView"
    android:layout_marginStart="176dp"
    android:layout_marginLeft="176dp"
    android:layout_marginBottom="252dp"
    app:layout_constraintBottom_toBottomOf="parent"
    app:layout_constraintStart_toStartOf="parent" />
```

实际值相当容易理解。这三个不同的边距属性以像素为单位设置 TextView 周围的边距大小。布局约束属性将垂直和水平约束默认绑定到称为“父”的东西。在这种情况下，这意味着父活动本身。相反，您可以参考另一个小部件的`android:id`,让它作为约束小部件的指导因素。

有了这些修改，你应该保存你的`activity_main.xml`文件，然后运行你的`TextViewExample`应用，看看你的新标签是否在你指定的位置，如图 9-2 所示。

![img/499629_1_En_9_Fig2_HTML.jpg](img/499629_1_En_9_Fig2_HTML.jpg)

图 9-2 应用的更多 TextView 标签

为了完整地描述`TextView`部件，您应该知道有将近 100 种不同的属性可以控制`TextView`标签的行为、样式、大小、颜色等等。更多例子包括

1.  `android:hint`:要显示的提示。
2.  `android:typeface`:设置标签使用的字体(例如，monospace)。
3.  `android:textStyle`:指示应该对文本应用粗体(bold)、斜体(italic)和两者(bold_italic)的什么组合。
4.  `android:textAppearance`:一个综合属性，可以让您一次性组合文本颜色、字体、大小和样式！
5.  `android:textColor`:使用常见的十六进制 RGB 符号来选择标签的文本颜色。比如`#0000FF`就是蓝色。

您可以在`Ch09/TextViewExample`项目文件夹中找到这个例子的代码。

到目前为止，我们已经看到了 XML 在 Android 中可以做些什么，这是很有说明性的，也很有教育意义，但是开发应用的真正能力和灵活性来自于您选择的编程语言和 Android 的 XML 能力的结合。一旦我们转向更复杂的 UI 小部件，部署您的 Java(或 Kotlin)能力就变得既必要又可取，您将在接下来关于其他 UI 小部件的章节中看到这一点。

### 扣上完美的用户界面

按钮是任何 UI 开发的基础，可以追溯到模拟电视、收音机等电子设备上真实世界的模拟按钮(还记得那些吗？)，还有汽车仪表盘。Android 提供了几种类型的按钮，其中最简单的是`android.widget`包中的`Button`小部件，它在按钮的“表面”包含简单的文本。让我们开始创建一个新的应用，它使用一个按钮和一些 Java 逻辑来跟踪和控制出现在按钮上的文本。您可以在`Ch09/ButtonExample`项目文件夹中查看这个例子。

首先，使用 Android Studio 新建项目向导创建一个新项目，并选择空的活动模板作为起点。将您的项目命名为`ButtonExample`(或您认为同样具有描述性的名称)。创建项目后，打开`activity_main.xml`文件并删除默认的 TextView 元素。切换到布局编辑器中的设计视图，从面板中选择`Button`小部件并将其放在屏幕上。按钮的确切位置并不重要，因为我们将在以后让它完全填充我们的应用活动。你应该会看到一个与图 9-3 相似的布局。

![img/499629_1_En_9_Fig3_HTML.jpg](img/499629_1_En_9_Fig3_HTML.jpg)

## 图 9-3

向`ButtonExample`的设计蓝图添加按钮

请注意，这两个错误通知您该按钮不受约束。这是因为当您选择使用`ConstraintLayout`布局来容纳其他子 UI 小部件时，这些小部件中的每一个都需要至少一个水平和一个垂直“约束”，或者关于它们应该如何相对于父布局或另一个小部件的顶部、底部、开始和结束进行定位的指令。要解决这个问题，请在每条边的中点使用两个圆中的一个，然后单击并拖动连接器到设计蓝图的边上。这会将按钮的水平约束设置为活动的侧边，减去任何边距。然后选择按钮上边缘或下边缘中心的圆，单击并拖动连接符到活动的上边缘或下边缘，以设置垂直约束。切换到您的`activity_main.xml`文件的代码视图，它应该类似于清单 9-3 中所示。

```java
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <Button
        android:id="@+id/button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Button"
        tools:layout_editor_absoluteX="161dp"
        tools:layout_editor_absoluteY="341dp" />

</androidx.constraintlayout.widget.ConstraintLayout>

Listing 9-3ButtonExample activity_main.xml file, showing Button definition
```

接下来，我们需要为我们的按钮提供一些魅力，让它真正做一些事情。因此，打开`ButtonExample`的`MainActivity.java`源文件，用清单 9-4 中的 Java 代码替换它的内容。

```java
package org.beginningandroid.buttonexample;

import androidx.appcompat.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;

public class MainActivity extends AppCompatActivity implements View.OnClickListener{

    Button myButton;
    Integer myInt;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        myButton = new Button(this);
        myButton.setOnClickListener(this);
        myInt = 0;
        updateClickCounter();
        setContentView(myButton);
    }

    @Override
    public void onClick(View v) {
        updateClickCounter();
    }

    private void updateClickCounter() {
        myInt++;
        myButton.setText(myInt.toString());
    }
}

Listing 9-4Modified Java code for ButtonExample
```

将这些代码一部分一部分地分解将帮助你理解正在发生的事情，并且展示一些你将用于所有开发的通用方法，而不仅仅是一个点击按钮的应用！

前面清单中的前几行介绍了包名和任何所需的或必需的 Java 类导入:

```java
package org.beginningandroid.buttonexample;

import androidx.appcompat.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
```

已经根据您在新建项目向导中输入的名称为您设置了包名。默认情况下，`androidx.appcompat.app.AppCompatActivity`和`android.os.Bundle`的类库导入也包含在新建项目向导中。然后，我显式地添加了`android.widget.Button`类，因为这是一个预构建的类，它提供了我想要连接到我放置在布局中的按钮的所有公共逻辑和行为。我最后添加了`android.view.View`类，因为它提供了预构建的能力，可以为从`View`类派生的小部件上发生的事件定义监听器——这意味着我们在本章中讨论的每个小部件。特别是，如下面几段所示，我定义并使用了一个`OnClick`监听器，这样`ButtonExample`应用就可以被通知点击事件并触发我想要的逻辑。

通过对`MainActivity`的类定义的更改，您可以看到启用`OnClick`监听的第一步。我修改了新建项目向导提供的默认类声明，还添加了实现`View.OnClickListener`，如下所示:

```java
public class MainActivity extends AppCompatActivity implements View.OnClickListener{

    Button myButton;
    Integer myInt;

    // more code here

}
```

对该类的这一修改使我们能够稍后提供`OnClick`逻辑。Android Studio 将通过一个警告提示您这样做，如果您还没有添加`android.view.View`导入，还会提示您添加。接下来我定义了两个方便的变量，一个是名为`myButton`的`Button`，它将被连接到 UI 小部件，另一个是名为`myInt`的整数，我用它作为计数器来跟踪按钮被点击的次数。

接下来，增强了`onCreate()`方法，让它在活动第一次运行时执行我们需要的设置任务。我们将在第十二章中深入探讨活动的四种主要生命周期方法，但是现在你可以相信这样一个事实，即`onCreate()`只在活动开始时被调用一次。在`ButtonExample`代码中，我们正在定义和实例化`myButton`对象，为`myButton`设置`OnClick`监听器，最初将`myInt`的值设置为`0`（零），然后调用私有方法`updateClickCounter()`。

两个非常简单的步骤组成了整个`updateClickCounter()`方法，如下所示:

```java
    private void updateClickCounter() {
        myInt++;
        myButton.setText(myInt.toString());
    }
```

首先，`myInt`值增加 1。随后，调用`myButton`对象的`.setText()` helper 方法，并将`myInt`值的`String`表示传递给它，以便更新按钮小部件上显示的文本来反映新的`myInt`值。简而言之，我们增加点击计数器的值，并将其显示为按钮文本。

我们跳过的最后一段代码是`onClick()`方法，每当单击按钮时，我们定义的监听器都会调用该方法。这个方法中的逻辑简单地调用私有的`updateClickCounter()`方法，这意味着我们在`onCreate()`时间和任何后续的按钮点击中重用相同的逻辑。

继续运行你的代码——或者书中的`Ch09/ButtonExample`代码——你应该会看到一个按钮填充的应用，用一个递增计数器作为按钮标签，类似于图 9-4 所示。

![img/499629_1_En_9_Fig4_HTML.jpg](img/499629_1_En_9_Fig4_HTML.jpg)

图 9-4

正在运行的按钮示例应用

### 使用 ImageView 和 ImageButton 获取图片

如果你的 Android 应用仅仅由文本和几个按钮组成，事情会变得非常枯燥——也许除了一个纵横字谜游戏。图像和图片是 UI 设计的核心部分，许多应用不只是装饰性地使用它们，而是作为相册、图像编辑器等核心应用功能的一部分。

Android 有一对与您已经使用过的`TextView`和`Button`相对应的支持图像的部件——它们是`ImageView`和`ImageButton`小部件，同样，它们是从基础`View`类派生而来的。

与本章中的许多小部件一样，通常最好在蓝图/设计模式和附带的代码视图中使用布局编辑器，用 XML 定义您的`ImageView`或`ImageButton`，而不是在 Java 中费力地以编程方式定义它们。

`ImageView`和`ImageButton`都在`android:src`值中为它们的相关元素 XML 定义引入了一个额外的属性。这个属性的值是对您提供的图像资源的引用，无论它是一个`.png`文件、`.jpg/.jpeg`文件、`.gif`文件还是其他一些受支持的图像格式。在第四章中，我介绍了项目结构，包括`res/drawable`层级。在这个文件夹中，您可以放置图像文件以供参考，Gradle 将在这个文件夹中查找参考图像，以便在构建时捆绑到应用包中。

`ImageButton`与`ImageView`的不同之处在于支持类似按钮的行为，你已经在本章前面看到过常规的`Button`小部件。这意味着`ImageButton`小部件可以(也应该)定义`onClick`监听器，并构建后续逻辑来处理当`ImageButton`被点击时您希望您的应用采取的任何动作或行为，就像您对`Button`小部件所做的那样。

如果你还记得我们在第三章中对典型项目布局的概述，你可能会猜到指定`android:src`值的默认方法是引用你放在项目的`res/drawable`目录中的图形资源(和/或其特定密度的变体)。

清单 9-5 展示了一个 ImageView 的例子，它被配置为引用`res/drawable`文件夹中的一幅图像，在这个例子中，它是我在大英博物馆拍摄的罗塞塔石碑的照片。

```java
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <ImageView
        android:id="@+id/imageView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:src="@drawable/rosettastone"
        android:contentDescription="The Rosetta Stone"
        tools:layout_editor_absoluteX="83dp"
        tools:layout_editor_absoluteY="144dp" />
</androidx.constraintlayout.widget.ConstraintLayout>

Listing 9-5Using an ImageView widget for the ImageViewExample layout
```

运行中的应用如图 9-5 所示。

![img/499629_1_En_9_Fig5_HTML.jpg](img/499629_1_En_9_Fig5_HTML.jpg)

图 9-5

正在运行的 ImageView 示例应用显示了 ImageView 及其资源

您可以在`Ch09/ImageViewExample`文件夹中找到这个例子的代码。

### 使用编辑文本编辑和输入文本

到目前为止，在您的 Android 小部件之旅中，您已经看到了静态文本标签、可以触发活动的按钮以及显示图像的方式。几乎每个应用都需要用户的输入，而输入通常是文本。没有某种可编辑的表单或字段小部件，任何小部件集都是不完整的，Android 通过`EditText`小部件满足了这一需求。

`EditText`有一个类层次结构，可以看到它是从你已经知道的`TextView`类派生出来的，然后最终是`View`类。成为`TextView`的子类意味着`EditText`继承了很多你在`TextView`中看到的功能、方法和数据成员，比如`textAppearance`。`EditText`还引入了一系列新的属性和特性，让您可以精确地控制文本字段的外观和行为。这些新属性包括

1.  `android:singleLine`:管理回车键的行为，决定是否应该在文本字段中创建新行，或者将焦点转移到活动布局中的下一个小部件

2.  `android:自动图文集`:管理内置拼写纠正功能的使用

3.  `android:password`:配置该字段，在输入字符时显示密码点

4.  `android:digits`:限制输入，只接受数字，隐藏字母类型的字符

Android 还提供了一种更细致的——有些人会说是复杂的——方法来指定`EditText`的字段特征。可以使用`inputType`属性来捆绑`EditText`字段的所有期望属性。我们将在第十章中介绍`inputType`以及键盘和输入法的相关主题。清单 9-6 显示了`inputType`在其他选项中的作用。

清单 9-6 展示了`android:inputType`属性的介绍性用法，在这个例子中，标记用户文本的第一个单词的第一个字母应该自动大写。我们还将常规属性`android:singleLine`设置为 false，在`EditText`字段中启用多行文本。

```java
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <EditText
        android:id="@+id/myfield"
        android:layout_width="fill_parent"
        android:layout_height="fill_parent"
        android:inputType="textCapSentences"
        android:singleLine="false" />

</androidx.constraintlayout.widget.ConstraintLayout>

Listing 9-6Configuring EditText field behavior with XML properties
```

清单 9-7 展示了如何从附带的 Java 包中以编程方式处理一个`EditText`字段。你可以在`Ch09/EditTextExample`中找到这个例子。

# EditText小部件

```java
package org.beginningandroid.edittextexample;

import androidx.appcompat.app.AppCompatActivity;
import android.os.Bundle;
import android.widget.EditText;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        EditText myfield=(EditText)findViewById(R.id.myfield);
        myfield.setText("Our EditText widget");

    }
}
```

**Listing 9-7** `EditText`小部件可以轻松地从代码中进行操作。

## findViewById方法

注意，我们在这个清单中引入了`findViewById`方法。您可以想象，如果您有任意数量的小部件，那么您需要一种编程方式来找到您想要使用哪一个作为您的程序逻辑的一部分。通过使用形式为`R.id.named_id_from_XML_definition`的资源ID引用，您可以通过小部件的`android:id`属性隐式地查找并链接到XML布局中定义的匹配小部件。所以在这种情况下，`R.id.myfield`找到并匹配你的`EditText`、`@+id/myfield`的`android:id`。

你可以在图9-6中看到来自`EditText`示例的结果。

![img/499629_1_En_9_Fig6_HTML.jpg](img/499629_1_En_9_Fig6_HTML.jpg)

**图 9-6** `EditText`小部件的运行，包括通过键盘编辑文本

还有其他一些典型的迹象表明这是一个可编辑的字段。内置的字典和拼写检查器是可用的——试着拼错一个单词，它会以红色下划线出现。当字段具有文本输入焦点时，闪烁的光标也很明显。您还可以通过选择称为`AutoCompleteTextView`变体的兄弟窗口小部件(再次从`TextView`和`View`派生)来帮助您的用户更快地键入，它将在用户键入时自动提示完整的建议单词。

> **Note**
>
> 通过使用被称为`TextInputLayout`的布局，您可以在使用`EditText`小部件时变得更加复杂，这种布局包装并扩展了默认的`EditText`行为，具有文本提示、高亮显示、助手提示等特性。你可以在`developer.android.com`找到更多关于`TextInputLayout`的信息。

## CheckBox小部件

### 检查复选框

Android包含的另一个经典UI小部件是`CheckBox`，它提供二进制开/关、是/否或选中/未选中小部件。`CheckBox`是`View`(你猜对了)和`TextView`(可能会让你吃惊)的子类。这个类的祖先意味着你可以通过继承获得一系列有用的属性。`CheckBox`对象为您提供了一些Java助手方法，让您的复选框做一些有用的事情:

1.  `toggle()`: 切换复选框的状态
2.  `setChecked()`: 选中(设置)复选框，而不考虑当前状态
3.  `isChecked()`: 检查复选框是否被选中的方法

在清单9-8中，我们有一个带有简单Java逻辑的示例复选框布局，您可以在`Ch09/CheckboxExample`项目中找到。

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <CheckBox
        android:id="@+id/check"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="The checkbox is unchecked" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

**Listing 9-8** 一个包含`CheckBox`的布局。

虽然一个稍微有吸引力的`CheckBox`本身可能看起来不错，但它确实需要*为你或你的用户做一些有用的事情*。我们通过添加Java逻辑来配合我们的布局，从而释放了`CheckBox`的功能。清单9-9是演示如何将逻辑链接到复选框的Java包。

```java
package org.beginningandroid.checkboxexample;

import androidx.appcompat.app.AppCompatActivity;
import android.os.Bundle;
import android.widget.CheckBox;
import android.widget.CompoundButton;
import android.widget.CompoundButton.OnCheckedChangeListener;

public class MainActivity extends AppCompatActivity {

    CheckBox myCheckbox;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        myCheckbox = (CheckBox)findViewById(R.id.check);
        myCheckbox.setOnCheckedChangeListener(new OnCheckedChangeListener() {
            @Override
            public void onCheckedChanged(CompoundButton buttonView, boolean isChecked) {
                if (buttonView.isChecked()) {
                    myCheckbox.setText("The checkbox is checked");
                }
                else
                {
                    myCheckbox.setText("The checkbox is unchecked");
                }
            }
        });
    }
}
```

**Listing 9-9** 使用一些程序逻辑启动`CheckBox`。

很明显，这里的`CheckBox`代码比之前的例子如`EditText`要多一些。如果您首先查看导入的类，您会对正在发生的事情有所了解。我已经导入了`OnCheckedChangeListener`，并提供了`onCheckedChanged()`回调方法的实现。这意味着我们已经将`CheckBox`设置为它自己的事件监听器，用于状态改变动作，比如被点击。

当用户现在点击`CheckBox`来切换它时，就会触发`onCheckChanged()`回调。我们的回调实现的逻辑在切换后测试了`CheckBox`的当前状态，并用新状态的书面描述更新了复选框的文本。这是一种很好的方式，既可以将小部件的所有行为捆绑在一个地方，又可以让我们在用户输入时在相同的逻辑流中进行表单验证，而不需要传递一包用户或数据状态。您的代码和相关的运行时输入检查优雅地并排在一起。

图 9-7 和 9-8 显示了我们的 `CheckBoxExample` 应用处于选中和未选中状态。

![img/499629_1_En_9_Fig8_HTML.jpg](img/499629_1_En_9_Fig8_HTML.jpg)
图 9-8：该复选框现已选中

![img/499629_1_En_9_Fig7_HTML.jpg](img/499629_1_En_9_Fig7_HTML.jpg)
图 9-7：该复选框未选中

### 用开关打开它

这个小部件是在 Android 开发的后期引入的，但是它的用途正如它的名字所暗示的那样。一个 `Switch` 就像一个二元开关，提供开/关模式的状态，用户可以通过用手指滑动或拖动来激活它，就像他们正在切换一个灯开关一样。用户也可以像点击 `Checkbox` 一样点击 `Switch` 部件来改变它的状态。在 Android 的几个版本中，`Switch` 小部件已经被调整以处理兼容性和其他问题，所以其他变体如 `SwitchCompat` 小部件有时被用来代替最初的 `Switch` 小部件，但总体目的和处理是相似的。

除了从 `View` 继承的属性之外，还有一个 `Switch` 小部件提供了 `android:text` 属性来显示与 `Switch` 状态相关的文本。文本由两个辅助方法控制，`setTextOn()` 和 `setTextOff()`。

对于 `Switch` 小部件，还可以使用其他方法，包括：
1. `setChecked()`: 将当前开关状态变为开（类似复选框）
2. `getTextOn()`: 返回开关打开时使用的文本
3. `getTextOff()`: 返回开关关闭时使用的文本

`Ch09/SwitchExample` 项目提供了一个 `Switch` 的工作示例。清单 9-10 显示了一个简单的开关布局。

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <Switch
        android:id="@+id/switchexample"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="The switch is off" />

</androidx.constraintlayout.widget.ConstraintLayout>
```
Listing 9-10：`SwitchExample` 的布局

> **Note**
> 不要试图让你的 `android:id` 成为 `@+id/switch` 中的“开关”。Java 为其类似 case 的分支逻辑语句保留了单词 `switch`，所以你将需要使用其他的东西，就像我在这个例子中一样。

配置开关行为的逻辑存在于我们的 Java 代码中，如清单 9-11 所示。

```java
package org.beginningandroid.switchexample;

import androidx.appcompat.app.AppCompatActivity;
import android.os.Bundle;
import android.widget.Switch;
import android.widget.CompoundButton;
import android.widget.CompoundButton.OnCheckedChangeListener;

public class MainActivity extends AppCompatActivity {

    Switch mySwitch;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        mySwitch = (Switch) findViewById(R.id.switchexample);
        mySwitch.setOnCheckedChangeListener(new OnCheckedChangeListener() {
            @Override
            public void onCheckedChanged(CompoundButton buttonView, boolean isChecked) {
                if (buttonView.isChecked()) {
                    mySwitch.setText("The switch is on");
                } else {
                    mySwitch.setText("The switch is off");
                }
            }
        });
    }
}
```
Listing 9-11：在代码中控制开关行为

如果代码结构和逻辑对您来说很熟悉，那就应该如此！从概念上讲，一个 `Switch` 和一个 `CheckBox` 几乎是相同的，并且你对它们进行操作的逻辑几乎是可以互换的，至少在入门级上是这样。在图 9-9 和 9-10 中，你可以看到开关的动作，包括开和关。

![img/499629_1_En_9_Fig10_HTML.jpg](img/499629_1_En_9_Fig10_HTML.jpg)
图 9-10：开关打开，逻辑已触发更改其文本

![img/499629_1_En_9_Fig9_HTML.jpg](img/499629_1_En_9_Fig9_HTML.jpg)
图 9-9：处于关闭位置的开关部件

### 用单选按钮选择事物

结束我们对 Android 核心 UI 部件的详细观察后，是时候介绍一下 `RadioButton`。就像在大多数其他小部件工具包中一样，Android 的 `RadioButton` 共享你已经体验过的 `CheckBox` 和 `Switch` 小部件的双态逻辑，并通过成为 `View` 和 `CompoundButton` 的子类获得许多相同的功能。正如您在前面的例子中看到的，您可以通过像 `toggle()` 和 `isChecked()` 这样的方法设置或测试状态，并通过样式属性控制文本大小、颜色等等。

Android `RadioButton` widget 通过添加更多的功能层来进一步扩展这些功能，允许将多个单选按钮分组到一个逻辑集合中，然后在任何时候只允许设置其中一个按钮。如果您近年来使用过任何其他 UI 工具包、网页或智能手机应用，这听起来应该很熟悉。为了对多个 `RadioButtons` 进行分组，在 XML 布局中，每个都被添加到一个称为 `RadioGroup` 的容器元素中。

就像其他小部件一样，您可以通过 `android:id` 属性给 `RadioGroup` 分配一个 ID，使用该引用作为起点可以利用整个 `RadioButtons` 组上可用的方法。这些方法包括：
1. `check()`: 通过 ID 检查/设置特定的单选按钮，而不考虑其当前状态
2. `clearCheck()`: 清除 `RadioGroup` 中的所有单选按钮
3. `getCheckedRadioButtonId()`: 返回当前选中的 `RadioButton` 的 Id（如果没有选中 `RadioButton`，将返回-1）

清单 9-12 显示了带有单选按钮的单选按钮组的布局。

```markdown
```java
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <RadioGroup
        android:orientation="vertical"
        android:layout_width="fill_parent"
        android:layout_height="fill_parent" >

        <RadioButton android:id="@+id/radio1"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Red" />

        <RadioButton android:id="@+id/radio2"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Blue" />

        <RadioButton android:id="@+id/radio3"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Green" />

        <RadioButton android:id="@+id/radio4"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Yellow" />
    </RadioGroup>

</androidx.constraintlayout.widget.ConstraintLayout>
```

Listing 9-12 `RadioButton` and `RadioGroup` layout

你也可以在`RadioGroup`结构中散布和添加其他部件，这些部件将按照`ConstraintLayout`的约束规则或者我们将在下一章讨论的布局的其他放置规则在组内呈现。你可以在图 9-11 中看到行动中的基本`RadioButtons`。

![img/499629_1_En_9_Fig11_HTML.jpg](img/499629_1_En_9_Fig11_HTML.jpg)

图 9-11 `RadioGroup` 和 `RadioButton` 的作用

## 了解更多 UI 小部件

Android 总是有更多的小工具需要学习或掌握，你可以在网站上找到更多的例子，网址是 [`www.beginningandroid.org`](http://www.beginningandroid.org)。在这里，您可以找到更多的小部件示例，例如

1.  滑块

2.  模拟时钟

3.  数字显示式时钟

我们还将在第 13 和 14 章中看到更多以音频和视频为中心的小部件。

## 摘要

在这一章中，你已经了解了许多基本的小部件——或者视图——在构建 Android 用户界面时是可用的。在下一章中，我们将进一步介绍用户界面设计的概念，并介绍布局作为一个容器和框架，用于在活动和其他用户界面中放置、组织和嵌套您的小部件。
```