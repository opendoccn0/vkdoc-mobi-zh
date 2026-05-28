# 十、iOS 辅助功能——听觉

如果我要给有听力障碍的人提供一条关于改进应用的建议，那就是在任何视频内容上嵌入字幕，要么通过硬编码，要么最好通过添加字幕轨道并使用`AVPlayer`控件来播放视频。如果你的应用大量使用音频，考虑一种替代方式来提供引人入胜的体验，也许通过利用动画。

## 听力设备

有些助听器设备是为 iPhone 认证而制造的，可以与客户的设备配对，以通过设备传送音频，或使用实时聆听功能从 iPhone 的麦克风直接传送到助听器。如果您检测到助听器已配对，您可能需要为您的客户提供将所有音频移动到他们佩戴助听器一侧的选项。

如果需要，您可以通过注册`hearingDevicePairedEarDidChangeNotification`或检查`hearingDevicePairedEar`选项集是否包含`.left`、`.right`或`.both`来确定助听器配对状态（列表 10-1）。

```swift
import UIKit

class MyViewController: UIViewController {

    var hearingDeviceStatus: UIAccessibility.HearingDeviceEar {
        get{
            return UIAccessibility.hearingDevicePairedEar
        }
    }

    override func viewDidLoad() {
        super.viewDidLoad()

        NotificationCenter.default.addObserver(self, selector: #selector(hearingDevicesChanged), name: UIAccessibility.hearingDevicePairedEarDidChangeNotification, object: nil)
    }

    @objc
    func hearingDevicesChanged() {
        if hearingDeviceStatus.contains(.left) {
            // left ear device paired
        }

        if hearingDeviceStatus.contains(.right) {
            // right ear device paired
        }
        if hearingDeviceStatus.contains(.both) {
            // both ear devices paired
        }
        if hearingDeviceStatus.isEmpty {
            // no hearing devices paired
        }
    }
}
```

列表 10-1 检测配对助听器的变化

## 单声道声音

单声道音频禁用设备上所有音频的立体声。这是在系统级别完成的，不需要您的应用进行任何更改。单声道音频可以用于一侧听力损失的人，因为如果一些音频被平移到他们难以听到的一侧，立体声音频会导致他们丢失内容。例如，如果一段对话的视频被平移，使得一个人在左边，另一个人在右边，那么一侧听力丧失的人将只能听到对话的一半。

如果您依赖应用中的立体声音频，您可能想要了解此设置。例如，一个可能使用平移音频来提示敌人存在的游戏在启用此设置后将失去意义。

`monoAudioStatusDidChangeNotification`会告诉你该设置何时改变，`isMonoAudioEnabled`会返回当前状态（列表 10-2）。

```swift
import UIKit

class MyViewController: UIViewController {

    var monoAudioStatus: Bool {
        get{
            return UIAccessibility.isMonoAudioEnabled
        }
    }

    override func viewDidLoad() {
        super.viewDidLoad()

        NotificationCenter.default.addObserver(self, selector: #selector(monoAudioChanged), name: UIAccessibility.monoAudioStatusDidChangeNotification, object: nil)
    }

    @objc
    func monoAudioChanged() {
      // check monoAudioStatus for current status.
      // provide alternatives if your app uses stereo audio.
    }
}
```

列表 10-2 检测单声道音频状态

## 字幕和字幕

可以在设备的辅助功能设置中启用音频描述。`AVFoundation`包含对音频描述和隐藏字幕的内置支持，因此为您的媒体使用一个`AVPlayer`实例将免费为您提供该功能（图 10-1）——前提是您确保您的视频中嵌入了音频描述和隐藏字幕。

![img/486920_1_En_10_Fig1_HTML.jpg](img/486920_1_En_10_Fig1_HTML.jpg)

图 10-1 AVPlayer 显示嵌入的字幕

如果你不和`AVPlayer`玩视频怎么办？也许你正在使用一个不同的控件，也许你想在你的用户界面中显示标题，或者你在你的应用中播放了一段语音音轨。在这种情况下，你需要自己显示字幕。请记住这个选项，您不仅要负责显示字幕，还需要保持字幕与音频同步。要决定你是否应该显示或隐藏字幕，你可以听`isClosedCaptioningEnabled`来决定是否显示字幕，`closedCaptioningStatusDidChangeNotification`将报告任何变化（清单 10-3）。可以说，对于作为 UI 一部分而非内容的视频，默认显示字幕总是更好的选择。

```swift
import UIKit

class MyViewController: UIViewController {

    var captionsStatus: Bool {
        get{
            return UIAccessibility.isClosedCaptioningEnabled
        }
    }

    override func viewDidLoad() {
        super.viewDidLoad()

        NotificationCenter.default.addObserver(self, selector: #selector(captionsStatusChanged), name: UIAccessibility.closedCaptioningStatusDidChangeNotification, object: nil)
    }

    @objc
    func captionsStatusChanged() {
      // check captionsStatus for current status.
      // hide/show captions as requested.
    }
}
```

列表 10-3 检测字幕状态的变化

大多数专业视频编辑软件都允许你给视频添加字幕。理想情况下，这些应该是专业转录的，但 YouTube 提供了一个很好的免费自动生成的替代方案，作为其 YouTube Studio 软件的一部分。 <sup>1</sup> 如果你选择使用这项服务，请检查标题是否准确，并编辑 YouTube 猜错的任何内容。然后，您可以下载您生成的字幕，并将其导入您的视频编辑器。

由于 VoiceOver 会检测屏幕上的文本，因此它也可以作为一种替代方法，为没有音频描述轨道的视频添加音频描述。通过为您的视频启用字幕，在启用 VoiceOver 的情况下，您的字幕将在出现时被朗读。然而，这并不能真正取代精确的音频描述音轨。

## 摘要

*   如果您发现客户启用了听力辅助功能，他们可能很难确定语音或音频的方向性。如果这些对你的应用很重要，考虑提供替代方案。
*   使用您的视频编辑软件将字幕轨道嵌入到您的应用使用的任何视频内容中，并使用`AVPlayer`控件为您显示字幕。

既然我们已经涵盖了开发者可能需要考虑的所有 iOS 辅助功能，我们需要确保我们的更改对我们的客户产生了正确的影响。接下来，我们将考虑不同的技术来测试你的应用的可访问性。

Footnotes 1

[`https://support.google.com/youtube/answer/2734796?hl=en`](https://support.google.com/youtube/answer/2734796%253Fhl%253Den)