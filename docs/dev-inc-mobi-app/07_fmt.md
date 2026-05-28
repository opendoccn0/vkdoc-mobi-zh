# 七、iOS 辅助功能——概述

苹果的人机界面指南 <sup>1</sup> (通常被称为 HIG)是任何为 iOS 开发移动应用的人的必读之作——不仅仅是设计师。HIG 阐述了苹果如何让 UIKit 对你这个应用开发者变得灵活，同时对你的用户变得清晰而有意义。

在考虑如何为你的 iOS 应用引入可访问性时，关于可访问性的章节 <sup>2</sup> 是一个起点。HIG 为您提供了使用 iOS 内置可访问性注意事项的最佳概览。让你的应用与本指南保持一致(不仅仅是可访问性部分)将有助于你的用户在你的应用中有宾至如归的感觉，因为苹果设计的许多系统模式将移植到你的应用和其他应用中。此外，遵循本指南并确保高水平的可访问性意味着您的应用更有可能出现在 App Store 上。UIKit 和 SwiftUI 都提供了强大的定制选项，允许您在保持可访问性的同时，为您的应用提供独特的外观和感觉。

> *人们使用* *苹果的辅助功能* *，例如降低透明度、画外音和增加文本大小，以适合他们的方式个性化他们与设备的交互方式。可访问的应用通过设计支持这种个性化，并为每个人提供出色的用户体验，无论他们的能力或他们如何使用他们的设备。*
>
> —苹果人机界面指南:可访问性

我向苹果的可访问性团队询问了他们从客户那里收到的关于第三方应用可访问性的反馈。他们告诉我:

> *我们收到的关于第三方应用可访问性的两个最常见的反馈涉及元素标签和 VoiceOver 的导航顺序。此外，调色板选择、黑暗模式支持和媒体字幕都是很好的实践。*
>
> —苹果无障碍团队 <sup>3</sup>

我们在第六章的“可访问性协议”一节中介绍了可访问性标签。在这一章的后面，我们还包括了改进导航顺序的技术，比如语义视图。有关选择颜色的可访问性规则，请参见第三章中的可区分指南。有关包含字幕的指南，请参见第十章。

在这一章中，我们将介绍 iOS 系统范围的辅助功能，为什么有人会启用它们，以及启用它们会如何影响你的应用。这不是辅助功能设置的完整列表；从最终用户的角度来看，更多关于可用内容的详细信息，请参阅 Apple 网站的可访问性部分。相反，本章关注的是可能会改变你的应用外观或工作方式的可访问性设置，或者可能需要你添加代码或做出决定来最好地支持它们的设置。

如果您使用推荐的系统 APIs 动态类型、可访问性特征等。，您将免费获得其中的许多功能。SwiftUI 的可访问性支持远远好于 UIKit，原因在前一章中已经提到，但是仍然需要一些定制。如果你通过 web 视图或其他跨平台系统创建一个非本地应用，辅助工具通常会模仿你正在编译的系统。最终，就像任何跨平台的东西一样，特性会有所不同，而且可能会受到限制。虽然苹果会尽可能地为你做，但有些设置需要你查询 iOS 的`UIAccessibility`框架进行设置，并自行决定如何处理。

从 iOS 13 开始，辅助功能菜单现在是系统设置中的顶级菜单(图 7-1 )，分为四个标题，涵盖了该技术旨在帮助的障碍类别——一般、视觉、听觉以及身体和运动。在 iOS 12 和更早的版本中，这些功能可以在设备的“系统设置”中的`通用➤辅助功能`下找到。

![img/486920_1_En_7_Fig1_HTML.jpg](img/486920_1_En_7_Fig1_HTML.jpg)

图 7-1

iOS 13 中的辅助功能设置(右)位于设备设置的顶层(左)

该菜单中的每个辅助功能选项都提供了启用该选项的简短描述。每个选项一旦被触发，就会立即启用并呈现在整个系统中。启用后，引导式访问需要一个额外的步骤来激活该功能。

花些时间浏览一下这份菜单；启用每个选项，浏览您的应用，查看每个选项如何改变您的应用的外观和行为。没有任何设置是破坏性的，可以立即禁用。但是，某些设置(如 VoiceOver)会改变设备的功能。因此，首先阅读一些关于这些特性的内容是值得的，至少这样你就知道如何在完成后禁用它们。该菜单完全是关于可定制性的，因此您可以找到您想要在您的个人设备上保持启用的选项。

## 一般特征

苹果将其无障碍考虑分为四类——认知、运动、视觉和听觉(图 7-2 )。出于这个原因，我将可访问性设置分成了四个相似的类别。运动、视觉和听觉反映了苹果的类别。虽然没有具体的设置来帮助那些有认知障碍的人，但许多其他设置也会帮助那些属于这一类别的人。在第一部分，我们将介绍 iOS 的一些常规设置和功能。

![img/486920_1_En_7_Fig2_HTML.jpg](img/486920_1_En_7_Fig2_HTML.jpg)

图 7-2

苹果在 2018 年 WWDC 车展上展示了其四类无障碍考虑因素

### 辅助功能快捷方式

我首先提到这一点，因为这将允许您快速简便地在 iOS 上启用许多辅助功能。因此，这是测试您的应用与许多 iOS 辅助工具协同工作的最佳方式。启用这个简单的特性将鼓励您将这些特性作为开发和测试工作流的一个常规部分来激活。重要的是，这也是禁用这些功能的最简单方法，一旦您启用了改变设备工作方式的功能，这可以省去很多麻烦。

Tip

在尝试本章中的任何内容之前，请启用辅助功能快捷方式。

进入`设置➤辅助功能➤辅助功能快捷方式`，在设备的辅助功能设置中启用辅助功能快捷方式。您会发现辅助功能快捷方式是列表中的最后一项。我强烈建议启用列表中的每一项，这样你就可以在需要的时候快速地尝试一下。

![img/486920_1_En_7_Fig3_HTML.jpg](img/486920_1_En_7_Fig3_HTML.jpg)

图 7-3

启用此列表中的每个可用选项，以便以后轻松访问该功能

该菜单上可用的选项有辅助触摸、经典反色、智能反色、滤色器、放大镜、减少白点、开关控制、画外音、缩放、引导访问和语音控制(图 7-3 )。但是，具体选项可能会因设备的设置而异。我建议在您的测试设备上启用这些功能；我们将在本章中更详细地介绍这些特性。

![img/486920_1_En_7_Fig4_HTML.jpg](img/486920_1_En_7_Fig4_HTML.jpg)

图 7-4

按下主屏幕或睡眠按钮三次后激活的辅助功能快捷方式

然后，您可以在需要时激活辅助功能快捷方式，方法是在旧设备上连按三次侧边按钮或主屏幕按钮。这将显示一个模式菜单(图 7-4 ),您可以在其中激活或取消激活您从前面列表中选择的功能。我强烈建议启用这个快捷方式，因为它不会影响你对 iPhone 的正常使用，但当你想查看一些东西时，它会让你轻松地访问辅助工具。

### 控制中心

切换辅助功能的第二种快速访问方式是通过控制中心，尽管这种方式比较有限。从屏幕顶部向下滑动，或者在带有 home 按钮的设备上从下向上滑动，将显示一串按钮，提供对常用设备控制的快速访问(图 7-5 )。显示的控件可通过您设备的设置应用进行自定义。跟随`➤控制中心定制控制`。此处可用的辅助功能控件有黑暗模式、引导式访问和文本大小。还有一个选项，可以用我们在上面看到的设置中选择的相同选项来切换辅助功能快捷方式。配有助听器的用户也可以在这里控制它们。

![img/486920_1_En_7_Fig5_HTML.jpg](img/486920_1_En_7_Fig5_HTML.jpg)

图 7-5

底部一行带有辅助功能控件的控制中心。l–R 文本大小、辅助功能快捷方式、黑暗模式和引导式访问

### 引导访问

引导式访问允许设备仅锁定到当前应用，并禁用某些应用和系统功能。引导式访问使设备成为独立的信息亭设备，通常用于零售场所，在这些场所，您可能不希望让公众不受限制地访问设备。然而，引导式访问主要是为了帮助有各种不同需求的人:那些有学习困难的人很容易被新事物弄糊涂，或者不能完全理解特定行为的后果。患有运动障碍的人有时会导致意外输入，然后无法将设备恢复到他们可以使用的状态。患有注意力缺陷障碍焦虑症的人会被太多的刺激压垮。在所有这些情况下，限制可用的选项是可取的。

需要在设备的辅助功能设置中启用引导式访问。启用后，可通过按下侧面或主屏幕按钮三次的辅助功能快捷方式激活(图 7-6 )。引导式访问针对每个应用会话启用，必须禁用才能退出应用。

![img/486920_1_En_7_Fig6_HTML.jpg](img/486920_1_En_7_Fig6_HTML.jpg)

图 7-6

设置引导式访问

您可以通过检查`isGuidedAccessEnabled`来检测引导式访问是否被激活，并在该设置改变时从`guidedAccessStatusDidChangeNotification`(列表 7-1 )接收更新。在您的应用中，您可以使用此设置的状态来决定是否锁定单个功能，如设置或破坏性操作。

## 注册引导式访问状态通知

```swift
import UIKit

class MyViewController: UIViewController {

    var guidedAccessStatus: Bool {
        get{
            return UIAccessibility.isGuidedAccessEnabled
        }
    }

    override func viewDidLoad() {
        super.viewDidLoad()

        NotificationCenter.default.addObserver(self, selector: #selector(guidedAccessChanged), name: UIAccessibility.guidedAccessStatusDidChangeNotification, object: nil)
    }

    @objc
    func guidedAccessChanged() {
      // check guidedAccessStatus for current status.
      // Hide features as appropriate.
    }
}
```

利用这一点的更好方法是在应用启动时实现`UIGuidedAccessRestrictionDelegate`。此委托允许您设置自定义操作，当客户在您的应用中启用引导式访问时，可以根据请求启用或禁用这些操作。例如，您可以为“设置”或“删除项目”添加限制，这可以由设置引导访问的人来配置，以使引导访问用户能够根据他们的偏好来定制设置，但是不允许他们删除任何项目。

## 定义限制枚举

首先，我们需要为用户可能想要禁用的每个特性创建唯一的字符串。将这些创建为`enum`允许我们保持这种类型的安全，并提供我们需要的额外数据。

```swift
enum Restriction: String, CaseIterable {
    case settings = "com.myCompany.myApp.restriction.settings"
    case delete = "com.myCompany.myApp.restriction.delete"
}
```

## 为限制添加可读字符串

接下来，我们需要在 iOS 上向客户显示人类可读的字符串——一个用作按钮标签的短字符串，然后是一个较长的描述性字符串。让我们扩展上面的枚举，将这些值与唯一的字符串关联起来。

```swift
extension Restriction {
    var title: String {
        switch self {
        case .settings:
            return "Settings"
        case .delete:
            return "Delete"
        }
    }

    var detail: String {
        switch self {
        case .settings:
            return "Allow changing settings"
        case .delete:
            return "Allow permanent deletion of items"
        }
    }
}
```

## 实现委托协议

现在我们需要通过符合`UIGuidedAccessRestrictionDelegate`在我们的应用委托中向 iOS 提供这些字符串。我们需要遵循两个协议方法和一个变量。`guidedAccessRestrictionIdentifiers`变量是一组唯一的字符串，供 iOS 和我们的应用用来识别功能。然后我们有两个函数，`textForGuidedAccessRestriction`和`detailTextForGuidedAccessRestriction`，在这里我们提供我们人类可读的字符串。为了让我们的应用委托更整洁，让我们在扩展中这样做。

```swift
extension AppDelegate: UIGuidedAccessRestrictionDelegate {
    var guidedAccessRestrictionIdentifiers: [String]? {
        return Restriction.allCases.map { $0.rawValue }
    }

    func textForGuidedAccessRestriction(withIdentifier restrictionIdentifier: String) -> String? {
        return Restriction(rawValue: restrictionIdentifier)?.title
    }

    func detailTextForGuidedAccessRestriction(withIdentifier restrictionIdentifier: String) -> String? {
        return Restriction(rawValue: restrictionIdentifier)?.detail
    }
}
```

## 处理状态变更回调

最后，当用户改变某个特性的引导访问状态时，我们需要处理 iOS 的回调。为此，我们需要在我们的扩展中符合另一个委托函数，`guidedAccessRestriction(withIdentifier:didChange:)`。这个函数为我们提供了一个`.allow`或`.deny`的`newRestrictionState`枚举值。

```swift
extension AppDelegate: UIGuidedAccessRestrictionDelegate {

    // ... (其他方法)

    func guidedAccessRestriction(withIdentifier restrictionIdentifier: String,
                                 didChange newRestrictionState: UIAccessibility.GuidedAccessRestrictionState) {

        switch restrictionIdentifier {
        case Restriction.settings.rawValue:
            if newRestrictionState == .deny {
                // remove settings feature
            } else {
                // add settings feature
            }

        case Restriction.delete.rawValue:
            if newRestrictionState == .deny {
                // remove delete feature
            } else {
                // add delete feature
            }
        default:
            preconditionFailure()
        }
    }
}
```

## 查询当前限制状态

此外，您的应用可以随时查询`UIAccessibility` API 上的`guidedAccessRestrictionState(forIdentifier:)`函数，以确定限制的状态。这可以用来决定是否拒绝一个动作，或者更好的是，完全隐藏一个选项。

```markdown
# 本地化

整个 iOS 都在构建本地化。虽然将你的应用翻译成不同的语言可能会很复杂和微妙，但支持这一点的编码并不复杂。你可能觉得你的应用不需要本地化，因为你的业务目前只在一个国家可用，但这并没有反映我们的全球社会。在任何市场中，都有相当一部分人不会把市场的主要语言作为他们的第一语言。此外，从代码中删除硬编码的字符串通常有利于代码健康。

您可能会发现您的应用已经设置为开始本地化，即使您还没有本地化任何内容。但是要检查，请转到您项目的设置，并滚动到底部(图 7-7 )。在这里，您可以找到本地化部分。确保“使用基础国际化”被选中，您就可以开始了。

![img/486920_1_En_7_Fig7_HTML.jpg](img/486920_1_En_7_Fig7_HTML.jpg)

图 7-7 Xcode 项目的本地化设置

在这里，您可以按+按钮添加新的语言本地化，并开始翻译您的应用。若要将应用的字符串发送给翻译人员，请前往 Xcode 的编辑器菜单，然后选取“导出以进行本地化”。这将创建翻译需要的所有文件。当你得到你的翻译回来，访问同一个菜单，并选择进口本地化。但是，在此之前，您需要对您的应用进行一些更改。

## 视图

任何 xib 或故事板文件都可以本地化，这不仅仅意味着字符串。

使用 autolayout 对于本地化是必不可少的，正如它对于动态类型一样。不可能保证字符串的可视长度适用于每个本地化版本。许多语言比英语占用更多的空间。在德语中，英语的 12 个字符本地化为 13 个字符的 Lokalisierung，而在简体中文中，则为 3 个字符本土化。您可以使用伪语言来测试这一点；我们将在第十一章中对此进行介绍。

也考虑到一些语言，例如阿拉伯语，是从右向左书写的。iOS 可以很好地翻转你的 UI，但这是基于 autolayout 约束的。因此，未能完全解决这些问题可能会产生一些奇怪的影响。最后，确保你的文本对齐正确。如果这确实是你每次体验的意图，只使用左对齐文本。对于大多数用途，您应该使用自然对齐。这在大多数语言中从左到右显示文本，但在需要时会切换到从右到左。

当通过按下图 5-3 中的+按钮创建新的本地化时，Xcode 会显示一个对话框，询问您希望对项目中的每个视图文件执行什么操作。您有两个选项–一个新的视图文件和一个本地化的字符串文件。对于大多数用途，本地化字符串文件将是首选选项。关于如何工作的更多信息，请参见下一节关于字符串的内容。

更有效的方法是创建一个新的视图文件。这将复制现有文件，但允许您对视图进行修改，而不仅限于文本值。您可以使用这些文件来修改视图对于比您的开发语言短得多或长得多的语言的工作方式，或者那些以不同方向编写的语言的工作方式。请注意，您对一个视图文件所做的任何更改都不会反映在任何其他视图文件中，这意味着如果您支持五种本地化，那么您必须更改五个界面构建器文件。好消息是不同的本地化可以有不同的本地化方法。例如，可以用字符串文件支持四种本地化，而用新的界面构建器文件只支持一种本地化。

创建新的视图文件时，默认情况下这些文件不会本地化。如果您决定本地化，请在导航器中选择文件，并打开文件检查器。按下本地化按钮(图 7-8 )生成该视图的本地化版本。

![img/486920_1_En_7_Fig8_HTML.jpg](img/486920_1_En_7_Fig8_HTML.jpg)

图 7-8 Xcode 文件检查器的“本地化”按钮

## 用线串

并非你的应用的所有字符串都会嵌入到故事板中。对于这些，您需要创建一个 `Localizable.strings` 文件。访问文件➤新➤文件，并选择了一个字符串文件。称之为 `Localizable.strings`

该文件是应用中使用的字符串的键值对的集合。密钥可以是您希望的任何字符串格式，但通常最好在应用中保持格式一致。试着一眼就看出这是一把钥匙，而不是一根绳子。并尝试阐明字符串的使用位置和用途。出于这些原因，我更喜欢首先使用所有大写字母命名屏幕，然后是字符串的用途，用句点分隔的格式(清单 7-7 )。用分号结束每一行，即使你使用的是 Swift。

```java
"DETAIL_PAGE.TITLE" = "Listing Detail";
```

清单 7-7 一个用作应用详情页标题的“Listing Detail”的本地化值

要在代码中使用这些字符串，使用清单 7-8 中的 `NSLocalizedString`。这将字符串键作为参数和注释。Xcode 向您的翻译人员提供注释，指导他们如何最好地翻译意思。请注意，如果找不到您的本地化字符串，密钥就是显示给客户的字符串。因此，您可以选择传递一个 value 属性来提供默认值。

```java
pageTitle.text = NSLocalizedString("DETAIL_PAGE.TITLE",
    value: "Listing Detail",
    comment: "Header for the listing page")
```

清单 7-8 在代码中使用本地化字符串设置 `pageTitle` `UILabel` 的文本

## Localizing a Project

让我们本地化一个现有的项目。如果你还没有，克隆这本书的 GitHub repo。在 Xcode 中打开练习 7-1。如果尚未选择，请从项目导航器顶部选择项目文件。然后在编辑器窗格中选择项目。

![img/486920_1_En_7_Fig9_HTML.jpg](img/486920_1_En_7_Fig9_HTML.jpg)

图 7-9 查找演示项目的本地化设置

您会注意到已经有两个本地化版本(图 7-9 )。基本本地化-默认；英语——我的发展语言。让我们继续添加另一个。我将使用 Google Translate 获取德语值；你也可以选择你喜欢的语言。

**警告** 切勿使用自动化服务翻译您的应用；始终使用专业的翻译服务。

如图 7-10 所示，按下本地化下方的+按钮并选择德语(de)。

![img/486920_1_En_7_Fig10_HTML.jpg](img/486920_1_En_7_Fig10_HTML.jpg)

图 7-10 更改您的方案的语言

我们将使用字符串文件，因此在下一个屏幕上(图 7-11 ，确保两个故事板文件都选择了可本地化字符串选项。

![img/486920_1_En_7_Fig11_HTML.jpg](img/486920_1_En_7_Fig11_HTML.jpg)

图 7-11 选择所有要本地化的文件，然后选择“可本地化的字符串”

在左侧的项目导航器中，两个文件旁边都出现了一个显示指示器。打开 `Main.storyboard` 旁边的文件，注意有两个子文件(图 7-12 ),一个基础本地化脚本和一个标记为 German 的新字符串文件。

![img/486920_1_En_7_Fig12_HTML.jpg](img/486920_1_En_7_Fig12_HTML.jpg)

图 7-12 项目导航器显示了我们本地化的故事板

首先，让我们看看故事板文件，看看我们有什么字符串。该应用用于预订太空度假(图 7-13 )，每个详细页面都为我们提供了关于我们可以访问的太空目的地的信息，并附有一张照片。将出现在这个视图中的大部分文本将根据列表而变化，所以我们没有将它们包含在这个故事板文件中。我们希望跨目的地重用的唯一字符串是“Destination”

![img/486920_1_En_7_Fig13_HTML.jpg](img/486920_1_En_7_Fig13_HTML.jpg)

图 7-13 我们的假日列表应用显示了我们需要本地化的字符串
```

# 打开新的字符串文件

Xcode 已经为故事板中唯一的字符串生成了一个键值对。在这里，将目的地一词替换为“Ziel”。

其余的字符串是在代码中动态设置的，因此，我们需要一个本地化的字符串文件。转到文件➤新➤文件，并选择一个字符串文件。将此命名为`Localizable.strings`。我们需要将三个字符串从`ViewController.swift`移动到该文件中。使用合适的键添加这些字符串，如清单 7-9 中的示例。

```java
"DETAIL_PAGE.MARS.HEADING" = "Mars";

Listing 7-9An entry in a localizable strings file
```

现在我们需要告诉视图控制器使用这些新的本地化字符串。类似于清单 7-10 中的内容。

```java
     pageTitle?.text = NSLocalizedString("DETAIL_PAGE.MARS.HEADING",
     value: "Mars",
     comment: "Mars planet name")

Listing 7-10Accessing a localized string in code
```

对于另外两个字符串，请务必遵循上面的两个步骤，为每个字符串指定自己的标识符。一旦你完成了这些，我们需要为我们的字符串文件创建一个德语版本。在项目导航器中选择文件，并打开文件检查器。按下“本地化…”按钮(图 7-8 )。Xcode 然后会询问现有文件属于哪个本地化版本。选择英语并按本地化。回到文件检查器，你会注意到本地化按钮已经消失了，取而代之的是一个活动本地化列表，在英语旁边有一个复选标记。查德语。将为您创建一个内容与原始文件相同的新文件。在这里，我们可以开始添加新的德语本地化字符串。

德语中的火星就是火星。因此，让我们删除标题的键值对，因为我们将只使用默认值。将副标题值替换为“地球”，并替换描述。我将让您在这里创建自己的翻译。

要在不更改设备或模拟器设置的情况下用德语运行您的应用，请编辑您目标的方案(图 7-14 )。在运行➤选项下，有一个应用语言的下拉菜单(图 7-15 )。

![img/486920_1_En_7_Fig15_HTML.jpg](img/486920_1_En_7_Fig15_HTML.jpg)

图 7-15 使用应用语言选项更改应用的运行语言

![img/486920_1_En_7_Fig14_HTML.jpg](img/486920_1_En_7_Fig14_HTML.jpg)

图 7-14 编辑你的应用方案以更改运行语言

把这个换成德语，关上窗户。下次运行时，您的应用将显示您的新德语翻译。

## 摘要

*   阅读苹果的人机界面指南。这是让你的应用在 iOS 上对所有用户都有宾至如归的感觉的最后一句话。遵循苹果在这里提出的建议，你就更有可能让你的应用出现在 App Store 上，而不太可能被拒绝应用审查。

*   在继续阅读图书之前启用辅助功能快捷方式，即使在阅读完毕后也保持启用状态。它可以让你快速访问流行的可访问性工具，并有助于无障碍测试。

*   为本地化准备您的应用是一个很好的实践，因为它从您的代码中删除了硬编码的字符串，并使将来更改它们变得更容易。如果你决定本地化你的应用，大量的工作已经完成。

*   即使你的应用只在一个市场可用，你仍然可以通过本地化你的应用来扩大你的市场。

在接下来的三章中，我们将更深入地探讨 Apple 为有特殊残疾或需求的人而创建的辅助功能。下一章将涵盖最广泛的功能；视觉考虑。

<aside aria-label="Footnotes" class="FootnoteSection" epub:type="footnotes">
Footnotes

1. [`https://developer.apple.com/design/human-interface-guidelines/`](https://developer.apple.com/design/human-interface-guidelines/)
2. [`https://developer.apple.com/design/human-interface-guidelines/accessibility/overview/introduction/`](https://developer.apple.com/design/human-interface-guidelines/accessibility/overview/introduction/)
3. 给作者发邮件。
4. [`www.apple.com/uk/accessibility`](http://www.apple.com/uk/accessibility)
</aside>