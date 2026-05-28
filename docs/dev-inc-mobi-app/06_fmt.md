# 六、iOS 可访问性模型

在我们深入研究可用的辅助功能之前，了解一下苹果的辅助功能在底层是如何工作的是很有用的。我们都熟悉我们的应用所呈现的可视化用户界面。它是你在我们设备的屏幕上看到的和与之互动的东西。我们的可视化用户界面由我们在代码中或通过界面构建器添加的控件、文本和图像组成。这些是用堆栈或约束组合在一起的，并以某种适当的颜色完成。但是你的应用有第二个用户界面，可访问性用户界面，或者可访问性树。

## 可访问性树

当您的 UIKit 屏幕出现时，iOS 会按照自然阅读顺序(在大多数语言中是从左上到右下)在屏幕上构建一个元素的可访问性树。这为用户选择的辅助技术创建了一个辅助用户界面(苹果称之为 AUI)。

由于 SwiftUI 的声明性，iOS 不必从视觉表示中推断我们的意图。相反，iOS 通过删除任何仅支持布局的元素，从 SwiftUI 代码构建 AUI。

AUI 上的每个可访问性元素包括关于可用元素的以下信息:标签、值、提示、特征和动作；我们将在这一章中一一介绍。AUI 不会为仅布局元素(如堆栈视图)创建可访问性树节点。但是 iOS 确实使用它们来帮助决定顺序元素应该出现在可访问性树中。

## 辅助功能协议和辅助功能附件修饰符

可访问性协议由 Apple 提供的所有 UIKit 元素实现。该协议负责处理关于每个元素的可访问元数据。苹果为每个视图设置了合理的默认值。这意味着您创建的任何自定义子类应该只需要调整，而不是完全实现该协议。

SwiftUI 的可访问性附件修饰符包含 UIKit 的大多数可访问性协议属性的等价物。为了避免重复，我在这里介绍了这两个方面。

### 可访问性元素

iOS 从视图中标记为可访问的任何元素创建可访问性用户界面，并忽略任何标记为不可访问的元素。苹果为他们提供的控件设置了一些合理的默认值。默认可访问的视图包括`UILabel`、`UITextField`、`UIProgressView`以及任何扩展`UIControl`的视图。其他视图，如`UIImageView`和`UIView`本身，默认情况下是不可访问的。

有时，使不可访问的元素对辅助技术可用可能是合适的(例如，参见第三章中关于图像替代文本的讨论)，反之亦然，禁用通常可访问的视图(参见本章后面的“语义视图”一节了解更多信息)。标记为可访问的视图太多或不合适会给辅助技术用户带来噪音。太少意味着这些用户失去了上下文和功能。

为了定制哪些元素是可访问的，每个 UIKit 元素都有一个`isAccessibleElement`属性(清单 6-1 )。这可以根据代码要求设置为 true 或 false。界面构建器在身份检查器的可访问性标题下有一个相应的复选框(图 6-1 )。SwitftUI 元素可以设置为 accessible，或者通过在视图中添加一个布尔值修饰符`.accessibility(hidden: )`来设置(清单 6-2 )。

![img/486920_1_En_6_Fig1_HTML.jpg](img/486920_1_En_6_Fig1_HTML.jpg)

图 6-1

界面构建器中的辅助功能元素复选框

```java
Image(systemName: "heart.fill")
    .accessibility(hidden: false)

Listing 6-2Setting a view visible to accessibility in SwiftUI
```

```java
detailLabel.isAccessibleElement = false

Listing 6-1Setting a view hidden to accessibility in UIKit
```

Caution

如果要创建具有交互性的自定义控件或视图，请避免创建 UIView 的子类。UIControl 通常是一个更好的选择，因为这个类已经设置了合理的可访问性默认值。如果您选择子类化 UIView，请确保与可访问性用户一起对此进行彻底的测试。

### 标签

当辅助功能元素获得焦点时，元素的辅助功能标签是 VoiceOver 读取的第一个字符串。它应该用于快速识别该元素是什么或做什么，而不一定是该元素的内容。请将此视为您的元素名称。默认情况下，大多数视图已经有一个可访问性标签。这是你的元素的文本值。如果您的视图没有文本值，例如带有图像的按钮，或者如果您的标签很长，您可能需要添加一个辅助功能标签。

理想情况下，标签应该用一个词来表达意思，比如“玩”或“喜欢”。你的标签应该大写，不要以句号结尾。不要包含元素的类型，因为这是多余的，会增加噪声。

可以在“身份检查器”选项卡下的界面生成器中设置元素的可访问性标签。或者可以用代码中的`accessibilityLabel`属性来设置它(清单 6-3 )。在 SwiftUI 中，这可以使用`.accessibility(label: "Send")`(列表 6-4 )来设置。

```java
Image(systemName: "heart.fill")
    .onTapGesture { ... }
    .accessibility(label: "Like")

Listing 6-4Setting an accessibility label in SwiftUI
```

```java
playButton.accessibilityLabel = "Play"

Listing 6-3Setting an accessibility label in UIKit
```

### 价值

可访问性值是元素的当前值。例如，这可以是在文本字段中输入的文本、滑块的当前数值或开关的当前状态。通常，您的可访问性值将由您的控件为您定义。例如，`UISlider`子类总是将可访问性值设置为当前滑块值。

有时候您需要自己设置这个值。如果您正在创建一个自定义视图子类，您将需要确定您认为值的数据。如果您将子视图组合成一个具有不同值的语义视图，您将需要决定显示哪个值或者以什么顺序显示。如果多个元素有值，语义视图可能不是最佳选择。

您可以使用 UIKit 中的`accessibilityValue`属性进行设置(清单 6-5 )。在 SwiftUI 中。可以应用`accessibility(value: )`修改器(列表 6-6 )。两者都以字符串作为参数。

```java
Image(systemName: "heart.fill")
    .accessibility(value: "100")

Listing 6-6Setting an accessibility value in SwiftUI
```

```java
playButton.accessibilityValue = "100"

Listing 6-5Setting an accessibility value in UIKit
```

使用 VoiceOver 时，将值添加到控制与将值添加到标签末尾的意思相同。因此，我经常看到在标签上添加值。虽然这对于 VoiceOver 来说很好，但对于盲文键盘和语音控制用户来说会有负面影响。盲文键盘在单独的寄存器中显示值，表明它们是可调的。语音控制将监听元素标签。在此基础上增加价值需要您的客户提供更高的准确性。

### 暗示

短暂停顿后，VoiceOver 会最后朗读元素的辅助功能提示。使用提示来给出关于执行这个元素的动作的结果的进一步的上下文，但是只有当这个结果从元素的可访问性标签中不是立即明显的时候。VoiceOver 用户可以停用提示，通常只是跳过它们。因此，最好假设您的客户不会听到这些声音。使用提示作为后备来提供额外的信息，而不是对你的 UI 至关重要的东西。

在他们关于编写良好的可访问性提示的指导中， <sup>1</sup> 苹果建议你想象向一个朋友描述控件的动作。例如，您可以说“轻按“发送”按钮发送您的信息。”如果您的可访问性特征和标签已经正确设置，那么通知您的用户元素的名称、控件的类型以及它执行的操作是多余的。所以，如果我们把这些去掉，你的提示就是“发送你的信息”避免“发送你的信息”,因为这听起来像一个指示，而不是指导。提示应该以大写字母开头，以句号结尾。

元素可访问性提示是一个字符串属性，可以在身份检查器选项卡下的界面构建器中设置(图 6-2 )。它可以在代码中用`accessibilityHint`属性进行配置(清单 6-7 )。在 SwiftUI 中，这可以使用`.accessibility(hint: "Sends your message.")`来设置(清单 6-8 )。

![img/486920_1_En_6_Fig2_HTML.jpg](img/486920_1_En_6_Fig2_HTML.jpg)

图 6-2

在界面构建器中设置辅助功能提示和标签

```java
Button("Send") { ... }
    .accessibility(hint: "Sends your message.").

Listing 6-8Setting an accessibility hint in SwiftUI
```

# 可访问性特征

```java
sendButton.accessibilityHint = "Sends your message."
```

*Listing 6-7: 在 UIKit 中设置可访问性提示*

## 特征

可访问性特征是 iOS 构建可访问性模型的基础。可访问性特征在任何 `UIView` 子类中都是可用的。苹果在他们提供的每一个视图和控件上设置默认值做得非常好。这意味着，在很大程度上，你不必改变苹果提供的东西。但这并不意味着不值得你花时间去检查这些默认特征是否合理。苹果并不确切知道你是如何使用你挑选的元素的。此外，特征可以随着控制状态的变化而变化。例如，如果您创建了一个秒表应用，当秒表运行时，时间标签将每秒或毫秒更新一次。这里使用特征 `updatesFrequently` 是有意义的。假设用户按下 Lap 按钮，我们冻结这个时间，并在继续计时的 `UITableView` 中添加一个新行。原来的标签现在已经把时间冻结了，不会变了。把这个标签标为 `updatesFrequently` 已经没有意义了。相反，我们应该将标识符设置为 `staticText`。

可访问性特征可以在界面构建器中设置（图 6-3），方法是勾选（或取消勾选）您想要更改的特征旁边的方框。在代码中，这些可以使用任何 `UIView` 上的 `accessibilityTraits` 属性来设置（清单 6-9 到 6-14）。`accessibilityTraits` 是一个位掩码，使它能够同时拥有多个特征。

![img/486920_1_En_6_Fig3_HTML.jpg](img/486920_1_En_6_Fig3_HTML.jpg)

*图 6-3: 在界面生成器中设置可访问性特征*

```java
accessibilityTraits = .none
```

*Listing 6-9: 在 UIKit 中设置单个特征并移除所有其他特征*

```java
accessibilityTraits.insert(.button)
```

*Listing 6-10: 在 UIKit 中向现有特征添加一个特征*

```java
accessibilityTraits.remove(.selected)
```

*Listing 6-11: 在 UIKit 中移除单个特征*

```java
.accessibility(addTraits: .isHeader)
```

*Listing 6-12: 在 SwiftUI 中添加单个可访问性特征*

```java
.accessibility(addTraits: [.isHeader, .updatesFrequently])
```

*Listing 6-13: 在 SwiftUI 中添加多个可访问性特征*

```java
.accessibility(removeTraits: .playsSound)
```

*Listing 6-14: 在 SwiftUI 中移除可访问性特征；如上所示，可以使用数组移除多个特征*

特性在 UIKit、SwiftUI 和界面构建器中的名称和可用性略有不同（表 6-1）。我们将依次讨论每一个特征及其影响。

### 表 6-1: 可访问性特征名称

| 界面生成器 | UIKit | SwiftUI |
| :--- | :--- | :--- |
| 纽扣 | `.button` | `.isButton` |
| 图像 | `.image` | `.isImage` |
| 静态文字 | `.staticText` | `.isStaticText` |
| 搜索字段 | `.searchField` | `.isSearchField` |
| 播放声音 | `.playsSound` | `.playsSound` |
| 键盘键 | `.keyboardKey` | `.isKeyboardKey` |
| 汇总元素 | `.summaryElement` | `.isSummaryElement` |
| 启用用户交互 | `.notEnabled`（IB 复选框的反码） | 没有直接特征，但是从控件的 `.enabled()` 构造函数中推断出来 |
| 频繁更新 | `.updatesFrequently` | `.updatesFrequently` |
| 开始媒体会话 | `.startsMediaSession` | `.startsMediaSession` |
| 可调节的 | `.adjustable` | `--` |
| 允许直接互动 | `.allowsDirectInteraction` | `.allowsDirectInteraction` |
| 导致翻页 | `.causesPageTurn` | `.causesPageTurn` |
| 页眉 | `.header` | `.isHeader` |
| 链接 | `.link` | `.isLink` |
| 挑选 | `.selected` | `.isSelected` |
| - | `--` | `.isModal` |
| - | `.tabBar` | `--` |
| （取消选择所有复选框） | `.none` | `--` |

### 没有人

这个元素没有特别的可访问性特征。

### 纽扣

这个元素是一个交互式按钮。这种特性会导致 VoiceOver 在阅读项目文本后发出“按钮”的声音。它还使元素对语音控制和开关控制可见。

### 链接

导航到不同屏幕的内嵌链接，如网页中的链接。这种特性会导致 VoiceOver 在阅读项目文本后宣布“链接”。这个特性告诉语音控制和开关控制这个元素是交互的。

### 搜索字段

允许您的客户输入要搜索的字符串的文本字段。这一特征将该字段与标准文本字段区分开来。它提示用户，在这里输入文本会导致 UI 在其他地方更新。

### 图像

任何没有文本和动作的图像或视觉元素，也就是说，你不应该把这个特性应用到图像按钮上。请参见第三章中关于图像替代文本的讨论，了解何时使图像可访问。

### 挑选

当前选定的项，如选项卡或分段控件上的项。

### 播放声音

一旦被激活就会触发声音的元素。这将告诉 VoiceOver 在激活此元素时停止任何发声。

### 键盘键

用作键盘上的键的项，例如，如果您正在实现自定义输入控件。这允许与按键直接交互，以及 VoiceOver 焦点。

### 静态文字

在视图的整个生命周期中不变的文本。

### 汇总元素

摘要元素特征描述了在屏幕上提供信息概览的区域。这方面最好的例子就是苹果内置的天气 app（图 6-4）。打开一个位置时，VoiceOver 会聚焦在标记为摘要元素的顶部区域。然后，VoiceOver 会朗读所选位置的当前天气状况摘要。

![img/486920_1_En_6_Fig4_HTML.jpg](img/486920_1_En_6_Fig4_HTML.jpg)

*图 6-4: 苹果的天气应用，带有突出顶部摘要元素的 VoiceOver*

### 未启用

此项目已被禁用，如果被激活，将不会发生任何事情。请注意，Interface Builder 以相反的方式显示此复选框，启用用户交互。在 SwiftUI 中，这种特性没有直接的对等物。SwiftUI 从视图的 `.disabled()` 构造函数中确定这个属性。

### 经常更新

这种特性适用于更新标签或值过于频繁而无法发布 `UIAccessibilityLayoutChangedNotification` 通知的元素。这告诉用户选择的辅助技术以适当的时间间隔轮询该元素的值和标签变化。这方面的一个用例是时间显示。

### 开始媒体会话

用于激活后开始播放或录制媒体的元素。一旦元素被激活，这种特性会导致 VoiceOver 语音暂停，从而防止媒体会话被中断。

### 可调节的

将这一特性用于滑块或选择器等元素，用户可以从一系列值中进行选择。确保你的控件也实现了 `accessibilityIncrement()` 和 `accessibilityDecrement()`。我们将在本章的后面讨论这些。这个特质在 SwiftUI 中没有对应的特质。

### 允许直接互动

允许直接交互告诉 VoiceOver 此视图不应偏离标准 UIKit 触摸控制。

假设你创建了一个音乐 app，提供钢琴键盘给用户弹奏（图 6-5）。使用划动按键和双击的 VoiceOver 范例不会产生太多的曲调。允许直接交互仅对此控制停用 VoiceOver 手势导航。这允许您的用户通过轻按按键来弹奏键盘，而无需为 UI 的其余部分停用 VoiceOver。不恰当地使用这一特性会给 VoiceOver 用户带来更糟糕的体验。

![img/486920_1_En_6_Fig5_HTML.jpg](img/486920_1_En_6_Fig5_HTML.jpg)

图 6-5

Apple 的 Garage Band 应用，带有突出显示键盘视图的 VoiceOver。这种观点具有允许直接互动的特点。允许在键盘上进行多点触控交互，同时保持键盘上方控件的 VoiceOver 导航

#### 导致翻页

这个特征向屏幕读者表明，这个内容代表一组页面中的一页，比如电子书。

这个特性导致屏幕阅读器在阅读完内容后立即调用这个视图上的`accessibilityScroll()`方法。然后，屏幕阅读器将开始读取任何新内容。如果调用此函数后内容没有变化，读取将停止。

#### 页眉

导航栏的标题或任何分隔内容的大文本标题元素。

通过垂直滑动或调整转子控制，VoiceOver 用户可以利用这一特性浏览您的内容。这有助于确定哪些内容与他们的需求相关，而不必扫描整个屏幕。

#### 选项卡栏

这一特征表明视图不是直接交互的，而是包含可以交互的选项卡按钮。任何具有该特征的元素都必须为`isAccessibilityElement`返回 false。

#### 情态的

这个特性只有 SwiftUI 才有。它是 UIKit 的`accessibilityViewIsModal`属性的 SwiftUI 版本。这一特性导致辅助技术忽略屏幕上任何其他视图的内容，只允许该视图的子视图访问。

### 语言

元素的辅助功能语言属性允许我们指定希望 VoiceOver 为该元素使用的语言规则（清单 6-15）。它是一个遵循 BCP 47 规范 <sup>2</sup> 的字符串值，告诉 VoiceOver 应该以用户系统语言之外的语言读取该元素的可访问性标签、值和提示。如果不需要替代语言，则不需要设置该值。

```java
// es-419 is the code for Latin American Spanish.
spanishGreeting.accessibilityLanguage = "es-419".

Listing 6-15Setting an element’s accessibility language
```

### 隐藏的元素

隐藏的元素，`accessibilityElementsHidden`（列表 6-16），是一个只有 UIKit 的布尔值。它告诉辅助技术任何子视图都是不可访问的。当一个视图被另一个动画视图部分遮挡时，可以使用此选项。

```java
contentView.accessibilityElementsHidden = true

Listing 6-16Setting children of contentView hidden to accessibility
```

### 视图是模态的

`accessibilityViewIsModal`（清单 6-17）是一个只有 UIKit 才有的布尔属性。它会导致辅助技术忽略屏幕上除此视图之外的任何视图。辅助技术只能访问设置了它的视图的子视图。在 SwiftUI 中，您可以通过应用`.isModal`特征来做同样的事情。

```java
customAlert.accessibilityViewIsModal = true

Listing 6-17Setting the customAlert view modal for assistive technologies in UIKit
```

## 元素顺序

辅助技术从左上到右下呈现屏幕。大多数时候，这对我们的界面是正确的。但有时这使得阅读屏幕不合逻辑。如果你的界面中有交错排列的元素，或者你是垂直显示元素，就会发生这种情况。

以 App Store 为例。在应用或游戏的列表页面上，应用图标的正下方是一个栏，显示了该应用的一些详细信息：下面是评级数量的星级评定，下面是应用类别的排名，下面是标题为“年龄”的年龄评定。如果 VoiceOver 在没有对我们的 AUI 进行任何修改的情况下阅读这篇文章，结果将是“4 星”。第一。12+.14K 收视率。策略。年龄。”这些信息杂乱无章，毫无意义。

相反，VoiceOver 读“4 颗星”会更有意义。14K 收视率。”为了做到这一点，我们的子视图可以告诉可访问性，它的元素是否应该以特定的顺序访问。我们创建的每个子视图都向 UIAccessibility 返回一个`accessibilityElements`数组。iOS 通常会为我们生成这个，但是我们可以有更多的控制权。在这个例子中（清单 6-18），我们使用一个`UIView`子类作为三个 header 和三个 detail 元素的容器。我们对每个元素都有一个`@IBOutlet`引用；然后我们告诉`UIAccessibility`我们希望这些元素被遍历的顺序。我们没有添加到这个数组中的任何元素都将被辅助技术忽略。

```java
class DetailView: UIView {

    @IBOutlet weak var header1: UILabel!
    @IBOutlet weak var header2: UILabel!
    @IBOutlet weak var header3: UILabel!
    @IBOutlet weak var detail1: UILabel!
    @IBOutlet weak var detail2: UILabel!
    @IBOutlet weak var detail3: UILabel!

    override var accessibilityElements: [Any]? {
        set{}
        get{
            return [header1!,
                    detail1!,
                    header2!,
                    detail2!,
                    header3!,
                    detail3!]
        }

    }
}

Listing 6-18Informing UIAccessibility of the order we’d like our elements traversed in a subview
```

## 逃跑

有辅助技术的导航通常比没有辅助技术的慢，原因有几个。有时，当把屏幕作为一个整体来看时，可能会更清晰的上下文会丢失。为此，苹果提供了一些全局快捷方式。其中之一是神奇的水龙头；我们将在本书后面的画外音部分讨论这一点。另一个支持 VoiceOver 和开关控制的快捷键是 Escape（清单 6-19）。

![img/486920_1_En_6_Fig6_HTML.jpg](img/486920_1_En_6_Fig6_HTML.jpg)

图 6-6

开关控制的退出命令

通过开关控制，当选择任何元素时，可以从动作菜单中选择退出选项（图 6-6）。使用 VoiceOver 时，可以用两个手指在屏幕上画一个 Z 形来进行转义。如果你使用的是标准的`UINavigationController`，你可以免费获得这个行为。您可能会发现，如果您要呈现定制的模态元素，就需要使用它。

```java
override func accessibilityPerformEscape() -> Bool {
      // Dismiss the current view.

      return true // return false if the view can’t be dismissed.
}

Listing 6-19Supporting the accessibility Escape command
```

## 自定义操作

加速辅助功能导航并为辅助功能用户创造更好体验的一个好方法是使用自定义辅助功能操作。自定义动作允许我们向只能通过辅助技术访问的元素添加动作。在开关控制中，当控制被聚焦时，这些动作显示在控制选项中（图 6-7）。使用 VoiceOver，当元素被选择时，控制将显示“可用操作”。然后可以通过垂直滑动来循环这些动作。

![img/486920_1_En_6_Fig7_HTML.jpg](img/486920_1_En_6_Fig7_HTML.jpg)

图 6-7

“10 个旅行者”的自定义可访问性操作

为了确定任何可用的自定义动作，可访问性 API 将查询视图的`accessibilityCustomActions`属性（清单 6-20）。这将返回任何可用操作的数组。通过初始化一个`UIAccessibilityCustomAction`对象来创建新的动作。如果成功，您的操作应该返回 true。

```markdown
# 自定义辅助功能操作

```swift
override var accessibilityCustomActions: [UIAccessibilityCustomAction]? {
    set {}
    get {
        return [UIAccessibilityCustomAction(name: "10 travelers") { customAction in
            self.slider.value = 10
                return true
            }]
        }
    }
```

**Listing 6-20** 返回视图子类的新自定义辅助功能操作

## 控制焦点

在某些情况下，通过辅助技术了解元素何时获得或失去焦点是很有用的，比如说，如果您需要更改视图的状态或想要添加辅助突出显示。可访问性 API 为您提供了两个函数来接收这些事件的更新。`accessibilityElementDidBecomeFocused()`和`accessibilityElementDidLoseFocus()`（列表 6-21）。这些事件由 VoiceOver 和开关控制触发。

```swift
override func accessibilityElementDidBecomeFocused() {
    // this element became focused, change status as needed.
}

override func accessibilityElementDidLoseFocus() {
    // this element lost focused, reset the elements status.
}
```

**Listing 6-21** 监听元素辅助功能焦点的变化

## 框架和激活点

`accessibilityFrame`（列表 6-22）标记了当聚焦于一个元素时，开关控制等辅助技术将用来绘制高亮的界限。这通常是视图的框架，但是如果您确实需要扩展框架，这个属性允许您这样做。

```swift
myView.accessibilityFrame = CGRect(x: myView.frame.origin.x - 10,
    y: myView.frame.origin.y – 10,
    width: myView.frame.size.width + 20,
    height: myView.frame.size.height + 20)
```

**Listing 6-22** 设置自定义辅助功能框架

如果你调整你的元素的框架，你也应该设置激活点。这是屏幕上的点，辅助技术将在激活控件时合成一个点击。您可以通过向`accessibilityActivationPoint`传递一个`CGPoint`来实现这一点。

## 增量和减量

一些辅助技术改变了我们与屏幕上元素的交互方式。画外音和开关控制就是两个例子；我们将在后面的章节中更多地讨论他们如何以及为什么这样做。但这意味着我们需要一种新的控制模式，而不仅仅是简单的点击激活。滑块就是一个很好的例子。`UIKit`的`UISlider`控件实现了两个功能，`accessibilityIncrement()`和`accessibilityDecrement()`。

![img/486920_1_En_6_Fig8_HTML.jpg](img/486920_1_En_6_Fig8_HTML.jpg)

图 6-8 开关控制的增量和减量控制

任何使用`.adjustable`可访问性特征的视图都必须覆盖这两个函数。当用户的辅助技术执行递增或递减操作时，将调用这些函数。这可以是点击开关控制上的增量开关（图 6-8）或者用 VoiceOver 垂直滑动。然而，iOS 将`UISlider`控件呈现给可访问性的方式存在问题，所以让我们来看看如何解决这个问题。无论何时使用`UISlider`控件，你都应该在自己的应用中做类似的事情。如果你选择这样做的话，这也会给你知识来创建你自己的可访问的可调节控件。一般来说，我会一直推荐使用`UIKit`提供的控件。

### Accessible Slider

克隆这本书的 git repo，在第六章下，寻找滑块练习。这里我们将创建一个可访问的滑块控件。

这个例子是一个应用的一部分，它允许客户预订去我们太阳系不同地方的假期。这个例子中包含的屏幕是火星列表的细节。在屏幕中央，我们有一个滑块控件，让我们的客户输入他们为多少旅行者预订。当您增加或减少滑块时，我们会更新上面的标签以显示所选的数字。

如果您使用 VoiceOver 来尝试此控制，以下是读取的内容。"旅行者:0。"然后我们滑动到滑块。"百分之零，可调。"如果我们用 VoiceOver 向上滑动来执行辅助功能增量操作，答案是“10%”

这里有几个我们可以解决的可访问性问题。虽然太空是一个危险的地方，但我不认为我们的任何客户会愿意带着一定比例的旅行者，相反，他们更喜欢整个人。所以我们应该改变画外音的回应。此外，盲人用户如何知道这个滑块的用途？之前有一个“旅行者”的标签，但是我们怎么知道这个滑块控制这个值呢？

我们可以通过将这两个元素组合在一起来解决这两个问题。在本例中，我已经将这两个元素放在`UIView`子类中。当滑块改变时，子类处理标签更新。在您自己的项目中，将滑块和标签添加到视图中，如果您还没有这样做的话。

首先，我们需要告诉 accessibility API 一些关于容器视图的信息。它需要知道视图是可访问的并且是可调整的。让我们在`init`中这样做。

```swift
required init?(coder: NSCoder) {
    super.init(coder: coder)

    isAccessibilityElement = true
    accessibilityTraits.update(with: .adjustable)
}
```

现在，如果你在这个屏幕上运行 VoiceOver，你的容器视图将被聚焦，你会被告知它是可调的。但是没有标签，如果我们试图调整它，什么也不会发生。所以现在我们只是让体验变得更糟。让我们添加一个可访问性标签和值。

```swift
override var accessibilityLabel: String? {
    set{}
    get{
        return "Travelers"
    }
}

override var accessibilityValue: String? {
    set{}
    get{
        return "\(Int(slider.value))"
    }
}
```

现在辅助功能用户可以知道控件是做什么用的，但是他们仍然没有办法控制它。这就是我们使用`accessibilityIncrement()`和`accessibilityDecrement()`函数的地方。在这个例子中，我们只想改变我们的滑块，我们已经写的代码将处理其余的。所以我们需要做的就是将这些交互传递给滑块。如果您正在创建自己的自定义控件，您需要在这里添加适当的逻辑来处理每个交互。

```swift
override func accessibilityDecrement() {
    slider.accessibilityDecrement()
}

override func accessibilityIncrement() {
    slider.accessibilityIncrement()
}
```

我们还需要更新一个行为。使用原来的滑块时，每次我们更改滑块时，VoiceOver 都会告诉我们滑块的百分比值。这对我们没什么帮助，因为滑块控件的值是浮点数，所以 VoiceOver 总是给我们读一个百分比值。但那种行为比我们现在听到的要好得多，那根本不算什么。因此，让我们模仿这种行为，但使它更适合我们的使用。我们已经在`sliderValueChanged()`函数中更新了代码中的可视标签。这似乎也是更新 VoiceOver 客户的最佳机会。找到这个函数，我们在现有代码后添加一行。

```swift
@IBAction
func sliderValueChanged() {
    ...

    UIAccessibility.post(notification: .announcement,
        argument: "\(rounded)")
}
```

现在，当我们在这个控件上运行 VoiceOver 时，我们减少了滑动次数，增加了清晰度。以这种方式一起使用可访问性工具来创建复合可访问性视图是一种称为语义视图的技术。这是一个强大的工具，如果你想让最易访问的界面成为可能，这是必不可少的。

## 语义视图
```

如果你想让你的应用的可访问性更上一层楼，创建语义视图是必须的。语义视图是由多个元素组成的视图，这些元素组合在一起是为了便于访问，因为它们一起具有意义或语义。这项技术是关于把我们在本章中提到的所有可访问的用户界面工具整合在一起。目标是为易访问性客户创建一个更容易理解和更快导航的界面。

当你使用辅助技术导航时，你会注意到 iOS 中经常使用的语义视图。从 iOS 的“文件”应用中查看图 6-9 中的表格单元格。这里有几条信息:文件名、日期、大小和下载按钮。如果这些是单独呈现的，那就要用画外音扫四下。如果我们激活了下载按钮，将不会清楚哪个文件会被下载。相反，您可以看到 `VoiceOver` 将单元格高亮显示为一个元素。

![img/486920_1_En_6_Fig9_HTML.jpg](img/486920_1_En_6_Fig9_HTML.jpg)

图 6-9

`VoiceOver` 将单元格及其内容高亮显示为一个语义视图

有时候 iOS 可以聪明到在一些`UITableViewCell`设计上为你创建语义视图。大多数情况下，我们需要手动创建它们。有几种方法可以构建语义视图。

### 自定义视图

我们在前面的辅助滑块练习中介绍了这种技术。在那个练习中，我们使用了一个`UIView`作为容器。我们为视图创建了一个定制的`UIView`子类。然后，这个视图处理可访问性交互，并代表我们的控件将信息反馈给可访问性 API。这是我的首选方法，因为这个组件可以在你的应用中重用。iOS 也给了你很多免费使用标准的`UIAccessibility`和`UIView`功能。

### 基本框架

创建语义视图的另一种方式是调整视图的`accessibilityFrame`来包含其他元素。然后，通过将`isAccessibleElement`设置为 `false`，您可以从可访问性树中移除重叠的元素。根据需要将任何其他元素的可访问性属性传递给带有扩展框架的视图。

这项技术要求您仔细计算框架，并在布局改变时重新计算它们。例如，假设您的客户更改了字体大小或旋转了屏幕。使用这种方法最适合简单的视图，比如没有任何交互的视图。如果你正在展开的视图是一个控件，你需要设置`accessibilityActivationPoint`来确保辅助技术激活你的控件，而不是你展开的框架的中心。

Semantic View Frame

![img/486920_1_En_6_Fig10_HTML.jpg](img/486920_1_En_6_Fig10_HTML.jpg)

图 6-10

用 `VoiceOver` 分别访问这两个标签是不必要的冗长

使用这种技术的一个例子是垂直堆叠的元素。如果我们想显示一个星级和下面的评论数量，将这些作为一个元素分组是有意义的。首先，让我们在我们的`viewDidLoad`回调中添加几行代码来设置标签并隐藏不需要的视图。

```java
class ViewController: UIViewController {

@IBOutlet weak var rating: UIButton!
@IBOutlet weak var responses: UILabel!

override func viewDidLoad() {
    super.viewDidLoad()

    responses.isAccessibilityElement = false
    rating.accessibilityLabel = "\(stars) stars from \(respondents) ratings"
    }
}
```

第二步是计算框架。我们需要在`viewDidLayoutSubviews`中这样做，以确保如果视图改变，iOS 重新计算可访问性框架。

![img/486920_1_En_6_Fig11_HTML.jpg](img/486920_1_En_6_Fig11_HTML.jpg)

图 6-11

我们新的语义视图只需一次滑动，更有意义

```java
override func viewDidLayoutSubviews() {
    super.viewDidLayoutSubviews()

    let ratingX = Float(rating.frame.offsetBy(dx: 0,
dy: 0).origin.x)
    let responsesX = Float(responses.frame.offsetBy(dx: 0,
dy: 0).origin.x)

    // Find the left-most item.
    let x = CGFloat(fmin(ratingX,
                             responsesX))
    let y = rating.frame.origin.y

    let ratingWidth = Float(rating.frame.offsetBy(dx: 0,
dy: 0).size.width)
    let responsesWidth = Float(responses.frame.offsetBy(dx: 0,
dy: 0).size.width)

    // Match the width of the widest element.
    let width = CGFloat(fmax(ratingWidth,
                                 responsesWidth))

    // Calculate the height of both elements plus the padding between each.
    let height = rating.frame.size.height + padding + responses.frame.size.height

    rating.accessibilityFrame = CGRect(x: x,
                                       y: y,
                                       width: width,
                                       height: height)
}
```

如果现在充当语义视图的元素是一个按钮，那么还需要一个步骤。记得告诉辅助技术人员`accessibilityActivationPoint`在按钮元素上，而不是在框架的中心。在`viewDidLayoutSubviews`中这样做，这样每次你的屏幕改变时都会被计算。

```java
override func viewDidLayoutSubviews() {
    super.viewDidLayoutSubviews()

    ...

    rating.accessibilityActivationPoint = CGPoint(x: rating.frame.midX,
        y: rating.frame.midY)
}
```

### SwiftUI 堆栈

SwiftUI 中引人注目的可访问性变化之一是使用单个修饰符创建语义视图的机制。在 SwiftUI 中，你的大部分布局都是使用堆栈来完成的，可以是`HStack`、`VStack`或`ZStack`。这些堆栈中的每一个都可以包含许多不同种类的视图。标准行为是堆栈按照视图在堆栈中出现的顺序将所有这些视图呈现给可访问性。使用`.accessibilityElement(children: )`修改器，我们可以改变这种行为。

如果我们传递了`.combine`给`accessibilityElement`修饰语，辅助技术并不单独关注每一个元素。相反，它们关注于堆栈，并且堆栈的每个子级的可访问性属性都被传递给堆栈。

通常情况下，使用`.ignore`值可以给客户带来更好的体验。可以预见，`Ignore` 会忽略堆栈中的所有视图。`Ignore` 也使堆栈成为可聚焦的。但是堆栈本身没有可访问性属性，所以我们需要添加任何标签、特征、提示和动作。如果我们想创建一个类似于前面评级视图的视图，我们的代码应该如清单 6-23 所示。

```java
VStack (alignment: .leading, spacing: 10) {

    Button("⭐⭐⭐⭐") { self.tappedRatings() }
        .font(.largeTitle)

    Text("1K ratings")
        .font(.subheadline)
}
.padding()
.accessibilityElement(children: .ignore)
.accessibility(label: Text("\(stars) stars from \(respondents) ratings"))
.accessibility(addTraits: .isButton)
.accessibilityAction { self.tappedRatings() }

// Listing 6-23 SwiftUI semantic view
```

### Twitter 示例

Twitter 提供了一个很好的案例研究，说明语义视图在哪里产生了巨大的影响。尝试在启用开关控制和 VoiceOver 的情况下导航 iOS Twitter 应用，并记录阅读推文时的体验。如果你有其他的 Twitter 客户端，试一试，看看它们的不同之处。

当你在视觉上浏览时间线时，你不会查看头像、Twitter 名称、句柄、推文、链接、喜欢、转发等等。你在看推特。但是每条推特都是由一大堆其他东西组成的。这里有一条来自 Accessibility London meetup 的推文(图 6-12)；VoiceOver 正在高亮显示该推文。如果 VoiceOver 关注每一个元素，这将使浏览 Twitter 变得非常令人沮丧。让我们看看如何创建类似的东西。

![img/486920_1_En_6_Fig12_HTML.jpg](img/486920_1_En_6_Fig12_HTML.jpg)

图 6-12

由画外音聚焦的推文

`Semantic` Cell

从本书的 GitHub repo 中，打开语义单元示例。这里我们有一个用于社交媒体帖子的自定义表格单元格。我们有用户的头像、姓名和帖子内容。下面是评论、喜欢和分享的数量。每个按钮都可以让我们评论、喜欢或分享。头像也是用户资料的一个按钮。

启动 VoiceOver 并查看为该单元格读取的内容。iOS 已经为我们做了很多工作，将所有单元格的内容组合在一起。滑动到下一个元素，你会看到这篇文章上的一个按钮，而不是时间线中的下一篇文章。这将使得浏览数百个帖子非常耗时。

首先，让我们从可访问性标签中删除用户名。这对 VoiceOver 用户来说并不重要，而且会增加噪音。我们通过设置自己的可访问性标签来做到这一点。

```java
class `SemanticCell`: `UITableViewCell` {

    ...

    var `model`: `TimelineEntry`! {
        didSet{
            ...

            `accessibilityLabel` = "\(`model`.`user`.`name`). \(`model`.`content`)"
        }
    }
}
```

接下来，我们应该从可访问性界面中移除按钮。这将意味着帖子之间的导航更加顺畅。

```java
class `SemanticCell`: `UITableViewCell` {

    ...

    var `model`: `TimelineEntry`! {

        didSet{
            ...

                `comment`.`isAccessibilityElement` = false
                `share`.`isAccessibilityElement` = false
                `like`.`isAccessibilityElement` = false
                `avatar`.`isAccessibilityElement` = false

        }
    }
}
```

很好，除了现在我们的可访问性用户不能访问这些功能。让我们将它们作为辅助功能操作添加回去。出于本练习的目的，我们实际上不会在动作中添加任何代码。在您自己的应用中，您会希望在这里添加一些代码。

```java
class `SemanticCell`: `UITableViewCell` {

    ...

    var `model`: `TimelineEntry`! {
        didSet{
            ...

                let `likeAction` = `UIAccessibilityCustomAction`(name: "Like, \(`model`.`likes`)") {_ in
                return true
            }
                let `shareAction` = `UIAccessibilityCustomAction`(name: "Share, \(`model`.`shares`)") {_ in
                return true
            }
                let `commentAction` = `UIAccessibilityCustomAction`(name: "Comment, \(`model`.`comments`)") {_ in
                return true

            }
                let `profileAction` = `UIAccessibilityCustomAction`(name: "view \(`model`.`user`.`name`) profile") {_ in
                return true
            }
            `accessibilityCustomActions` = [`commentAction`, `likeAction`, `shareAction`, `profileAction`]
        }
    }
}
```

## 摘要

*   控制辅助技术如何与您的应用交互的系统由所有 iOS 辅助技术共享。

*   苹果称之为无障碍用户界面；您可能熟悉同一个概念，称为可访问性树。

*   iOS 为我们做了很多开箱即用的事情；坚持使用标准的 iOS 视图控件，你的应用的可访问性会很好。测试你的应用，最好是有真正的可访问性用户，找出你需要调整的地方。

*   语义视图是将你的应用的可访问性提升到一个新水平的重要技术。

既然你已经知道了 iOS 可访问性是如何工作的；让我们来看看 iOS 为您的客户提供的一些辅助工具。我们将了解您如何最好地支持他们，以及如果您发现您的客户启用了其中一项功能，您可能需要考虑哪些事项。

<aside aria-label="Footnotes" class="FootnoteSection" epub:type="footnotes">Footnotes 1

[`https://developer.apple.com/library/archive/documentation/UserExperience/Conceptual/iPhoneAccessibility/Making_Application_Accessible/Making_Application_Accessible.html#//apple_ref/doc/uid/TP40008785-CH102-SW6`](https://developer.apple.com/library/archive/documentation/UserExperience/Conceptual/iPhoneAccessibility/Making_Application_Accessible/Making_Application_Accessible.html%2523//apple_ref/doc/uid/TP40008785-CH102-SW6)

 2

[`www.rfc-editor.org/rfc/bcp/bcp47.txt`](http://www.rfc-editor.org/rfc/bcp/bcp47.txt)

 </aside>