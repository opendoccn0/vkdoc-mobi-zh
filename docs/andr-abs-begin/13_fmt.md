# 十三、为 Android 处理声音、音频和音乐

是时候转移到为 Android 开发应用的一些更复杂和有趣的方面了。在接下来的几章中，我们将探讨如何向您的应用添加音频、视频和静止图像，以及创建和记录这些媒体类型以及显示和使用它们的机制。

让我们先来看看音频功能。本章剩余部分有一个警告：印刷书籍不能真正提供音频示例（尽管在线版本可以）。为了充分利用本章中的示例代码，您绝对应该尝试在设备或 AVD 上运行这些应用。

## 播放音频

Android 提供了在应用中访问和使用音频的丰富方式。事实上，随着时间的推移，方式的数量已经增长得如此之多，以至于选择几乎太多了。不要害怕。Android 还建立了一个结构良好的方法来帮助管理所有这些不同的方法——称为媒体包——我们很快就会谈到。

### 选择您的音频方法

首先，让我们看看 Android 中利用音频播放的主要方式。根据您的需求以及您计划从何处获取音频，每种不同的方法都为您提供了优势和选择。

#### 使用原始音频资源

原始音频资源是一个声音文件或音频源，它被打包成一个文件，并捆绑在您的应用的`raw`文件夹中。`raw`方法意味着您可以保证您希望使用的音频始终可用，这种方法非常常用于音频，如游戏、通知等中的声音效果。原始方法的缺点是，只能通过替换（升级）整个应用来更改与应用的 APK 打包在一起的音频。

#### 使用音频素材

音频资源也与您的应用打包在一起，因此具有与原始方法相同的优点和缺点。素材方法提供的额外好处是通过 URI 命名方案使您的音频可用，例如，`file:///android_asset/some_URL.`这在您使用任何期望或需要 URI 的 API 时都有好处，Android 中有许多这样的 API。

#### 将文件存储用于音频

对于胆小的人来说，文件存储方法甚至比原始方法更基本。您可以使用设备的板载或可移动存储来保存音频文件。访问是通过文件 I/O API 进行的（我们将在本书后面介绍）。虽然这是一个更大的管理负担，但这意味着理论上您可以下载新文件、更改文件和删除文件，而不必升级应用。

#### 访问音频流服务

如果你想完全摆脱存储音频的烦恼，流媒体就是答案。您可以从其他设备上的服务或 Android 内容供应器（他们自己可能从其他地方流式传输）流式传输音频，或者直接从基于互联网的服务流式传输。流式传输让您不必担心存储、文件管理、空间需求或升级。它用连接焦虑取代了这些担忧——只有在数据连接正常的情况下，你才能进行流媒体播放。

## 使用媒体包

处理音频的丰富选择可能是一件好事，也可能是一件坏事。有一种机制可以满足你的每一个突发奇想，但是随着选择而来的是复杂性。幸运的是，Android 配备了多才多艺的媒体包，有助于简化您作为开发人员的生活，同时保留您可用的选项。

`Media`包提供了两个关键的类供您使用，一个是用于播放音频的`MediaPlayer`，我们将首先处理它，另一个是用于设备上录制的`MediaRecorder`，我们将在本章的后面处理它。

## 创建音频应用

为了使媒体包和`MediaPlayer`类变得生动，我们将创建一个您几乎肯定会熟悉的标志性应用。如果你曾经拥有过 iPod、智能手机或类似的设备，你可能会播放你最喜欢的音乐、播客或类似的 MP3 音频文件。是时候制作自己的 MP3 播放器应用了。

### 在素材和资源之间选择

如本章前面所述，您可以选择使用哪种方法来管理音频文件，以便应用可以访问它们。

如果我们想使用原始音频资源，我们首先需要在项目中创建一个原始文件夹来存放音频文件。这可以在 Android Studio 中完成，通过导航到层级中的`res`文件夹并选择菜单选项`File` ➤ `New` ➤ `Directory`。将该目录命名为“raw”，您的`raw`文件夹现在就已经准备好了。

如果我们想要使用基于素材的方法，我们同样需要为我们的应用创建素材文件夹。要在 Android Studio 中创建一个`assets`文件夹，请在您的项目层次结构中突出显示`app`父级文件夹，然后在 Android Studio 中选择`File` ➤ `New` ➤ `Folder` ➤ `Assets Folder`菜单选项，这将提示为您的项目创建一个`assets`文件夹，如图 13-1 所示。

![img/499629_1_En_13_Fig1_HTML.jpg](img/499629_1_En_13_Fig1_HTML.jpg)

图 13-1

提示将素材文件夹添加到 Android Studio 中的项目

项目中 Android Studio assets 文件夹对应的文件系统位置是`./app/src/main/assets`（在 Windows 下是`.\app\source\main\assets`）。

如果想继续使用传统的`raw`文件夹，可以在项目的`./app/src/main/res`文件夹下找到（或创建）它。

### 编写音频回放代码

本着学习`MediaPlayer`的精神以及如何将音频播放器的所有部分组装在一起的基本原则，我们将回避媒体包中的一些其他好东西，包括捆绑特殊的屏幕小部件和其他有吸引力的素材，它们会让您快速获得一个外观精美的媒体播放器，但会剥夺您了解其工作方式和原因的任何机会。

我们将简单地开始，在接下来的几章中逐步建立，并探索媒体框架的后续部分。

### 以简单的方式播放音频

为了初步探索音频播放的媒体框架，我们将使用一个非常简单的初始界面，如图 13-2 所示。别担心。我们将在接下来的几章中对此进行扩展和改进。

![img/499629_1_En_13_Fig2_HTML.jpg](img/499629_1_En_13_Fig2_HTML.jpg)

图 13-2

最初简单的音频播放器界面

虽然这种简朴的设计并不花哨，但它让我们探索开始回放和停止回放的机制。布局 XML 如清单 13-1 所示，可作为`Ch13/AudioPlayExample`项目的一部分获得。

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <Button

        android:id="@+id/startButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_above="@+id/stopButton"
        android:layout_marginTop="268dp"
        android:onClick="onClick"
        android:text="Start ♫"
        android:textSize="24sp"
        app:layout_constraintTop_toTopOf="parent"
        tools:layout_editor_absoluteX="-16dp" />

    <Button
        android:id="@+id/stopButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentStart="true"
        android:layout_alignParentLeft="true"
        android:layout_centerVertical="true"
        android:onClick="onClick"
        android:text="Stop ♫"
        android:textSize="24sp"
        app:layout_constraintTop_toBottomOf="@+id/startButton"
        tools:layout_editor_absoluteX="0dp" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

Listing 13-1 The layout for the `AudioPlayExample` project

## 音频播放示例

简而言之，该布局提供了两个按钮，标记为“开始”和“停止”，并附加了一个用于音符的 Unicode 符号。重要的是，这两个按钮中的每一个都添加了`android:onClick`属性，这使我们能够连接一个在按钮被单击时调用的方法。我们为每个按钮使用了相同的目标方法名—`onClick`。单击任一按钮都会调用这个方法，我们将使用`android:id`值驱动该方法中的逻辑来决定要做什么。

### 为 AudioPlayExample 编写 Java 逻辑

清单 13-2 显示了我们的音频播放示例的 Java 逻辑，它也可以在`Ch13/AudioPlayExample`项目中获得。

```java
package org.beginningandroid.audioplayexample;

import androidx.appcompat.app.AppCompatActivity;

import android.media.AudioManager;
import android.media.MediaPlayer;
import android.os.Bundle;
import android.view.View;

public class MainActivity extends AppCompatActivity {

    private MediaPlayer mp;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }

    public void onClick(View view) {
        switch(view.getId()) {
            case R.id.startButton:
                doPlayAudio();
                break;
            case R.id.stopButton:
                doStopAudio();
                break;
        }
    }

    private void doPlayAudio() {
        mp = MediaPlayer.create(this, R.raw.audio_file);
        mp.setAudioStreamType(AudioManager.STREAM_MUSIC);
        mp.start();
    }

    private void doStopAudio() {
        if (mp != null) {
            mp.stop();
        }
    }

    public void onPrepared(MediaPlayer mp) {
        mp.start();
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        if(mp != null) {
            mp.release();
        }
    }

}
```

在我们深入研究代码之前，后退一步，看看有多少行代码。很少，其中许多是您期望看到的生命周期回调方法样板。正如您将看到的，这是因为即使以低级方式使用`MediaPlayer`，编码效率仍然很高。

除了预期导入的`view.View`(针对所有标准 Android 小部件和其他部件)和`os.Bundle`，我们还导入了用于音频播放的关键媒体框架包:

*   `AudioManager` 提供了一系列支持功能，使各种音频的音频处理变得更加简单。您可以使用`AudioManager`来标记音频源是流、语音、机器生成的音调等等。

*   `MediaPlayer` 是媒体包的主力，它让您可以完全控制本地和远程音频的准备和播放。

*   异步播放的关键，`OnPreparedListener` 是一个接口，它可以在线程外准备完成后回调播放音乐。

`onCreate()`回调实现做我们非常熟悉的工作，将我们的布局膨胀到应用的 UI 中。然后，它将控制权交给其他方法，以响应用户与按钮的交互。

从前面对布局 XML 的描述中，您知道实现了`onClick()`来根据传递给它的`View`确定动作。当用户决定点击`startButton`或`stopButton`按钮时，Android 会将代表被点击按钮的相应`View`的引用传递给`onClick()`方法。Java switch 语句检测哪个`View`被传递给该方法，并暗示哪个按钮被点击。如果点击了`startButton`，则调用`doPlayAudio()`方法。或者，如果是`stopButton`，我们就调用`doStopAudio()`方法。

当用户点击“开始”按钮并调用`startButton`逻辑时，一系列意料之中和意料之外的事情发生了。事情从创建一个`MediaPlayer`对象开始，我们将音频文件绑定到这个对象。`R.raw.audio_file`符号在概念上类似于你已经见过的布局膨胀符号，比如`R.layout.activity_main`。Android 将遍历与应用打包在一起的 raw 文件夹中的`.apk`文件，并尝试查找名为`audio_file`的具有任何支持的音频扩展名(例如，mp3、m4a 等)的素材。–我们示例中的文件名`audio_file.m4a`。

文件确定后，我们通过`mp.setAudioStreamType()`方法第一次使用`AudioManager`类。`AudioManager`可以为你做很多事情，其中之一就是为给定的音频资源设置流类型。Android 支持一系列音频流类型，允许它为所讨论的音频提供音量、保真度等方面的最佳支持。我们使用`STREAM_MUSIC`流类型，表明我们想要设备支持的最高动态范围等等。其他选项包括 DTMF 音调的`STREAM_DTMF`——Android 过滤任何以这种方式标记的流以符合 DTMF 标准——和`STREAM_VOICE_CALL`流类型，它触发 Android 调用或抑制语音音频的各种回声消除技术。

因为我们直接使用原始素材，所以我们可以立即调用`doPlayAudio()`中的`mp.start()`。这将触发`MediaPlayer`对象开始实际播放文件，并向扬声器或耳机发送音频。

用户点击“Stop”触发`doStopAudio()`方法，这在很大程度上是不言自明的。如果被实例化，我们首先调用`MediaPlayer`对象上的`stop()`方法。我们使用`if{}`块测试结构进行实例化，以检查如果用户从未点击开始(例如，如果他们打开应用并错误地点击停止作为他们的第一个动作)，我们不会试图停止任何事情。

接下来是`onPrepared()`回调方法。该方法链接到包定义，其中`AudioExample`实现了`OnPreparedListener`接口。从技术上讲，在`AudioExample`应用的第一次调用中，我们不使用`onPrepared()`回调，但是在这里包含它是为了强调在`MediaPlayer`对象被实例化并且`AudioManager`被调用来设置流类型之后，有时您不能立即开始回放。何时以及为何使用`onPrepared()`将在流回放示例中进一步讨论。

我们以`onDestroy()`回调来结束，以释放`MediaPlayer`对象(如果它之前已经被创建的话)。

至此，您已经准备好亲自尝试一下了。启动一个 AVD 图像，运行这个例子，或者如果你修改了`Ch13/AudioPlayExample`代码的话，运行你的变体，让你自己确信最终的工作产品实际上会产生一些噪音！

### 使用流媒体播放音频

虽然回放 MP3 文件和其他存储的音频在 iPod 和其他音乐播放器出现时被认为是非常流行的，但显然时代在变化，Android 不跟上这种趋势将是失职。Android 完全支持流媒体，包括设备上和远程的其他服务的音频。媒体框架再次为您处理事情。

图 13-3 显示了我们修改的`AudioPlayExample`，作为一个新的和改进的`AudioStreamExample`。我将把文本中重复出现的 XML 保存下来——请随意在`Ch13/AudioStreamExample`中查看。

![img/499629_1_En_13_Fig3_HTML.jpg](img/499629_1_En_13_Fig3_HTML.jpg)

图 13-3

音频流示例用户界面

为了以流的形式获取和播放音频，我们的 Java 代码需要做更多的工作，这可以在清单 13-3 中看到。

```markdown
## Listing 13-3 AudioStreamExample logic

```java
package org.beginningandroid.audiostreamexample;

import androidx.appcompat.app.AppCompatActivity;
import android.media.AudioManager;
import android.media.MediaPlayer;
import android.media.MediaPlayer.OnPreparedListener;
import android.os.Bundle;
import android.view.View;
import android.widget.EditText;

public class MainActivity extends AppCompatActivity implements OnPreparedListener {

    // useful for debugging
    // String mySourceFile=
    //         "https://ia801400.us.archive.org/2/items/rhapblue11924/rhapblue11924_64kb.mp3";
    private MediaPlayer mp;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }

    public void onClick(View view) {
        switch(view.getId()) {
            case R.id.startButton:
                try {
                    EditText mySourceFile=(EditText)findViewById(R.id.sourceFile);
                    doPlayAudio(mySourceFile.toString());
                } catch (Exception e) {
                    // error handling logic here
                }
                break;
            case R.id.stopButton:
                doStopAudio();
                break;
        }
    }

    private void doPlayAudio(String audioUrl) throws Exception {
        mp = new MediaPlayer();
        mp.setAudioStreamType(AudioManager.STREAM_MUSIC);
        mp.setDataSource(audioUrl);
        mp.setOnPreparedListener(this);
        mp.prepareAsync();
    }

    private void doStopAudio() {
        if (mp != null) {
            mp.stop();
        }
    }

    // The onPrepared callback is for you to implement
    // as part of the OnPreparedListener interface
    public void onPrepared(MediaPlayer mp) {
        mp.start();
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        if(mp != null) {
            mp.release();
        }
    }

}
```

我们的代码从第一个 `AudioPlayExample` 以两种方式发展而来，这可以在 `doClick()` 和 `doStartAudio()` 方法中看到。`doClick()` 方法已经改变，接受用户在 `EditText` 对象 `mySourceFile` 中输入的 URL，并将其作为选择的音频文件进行播放。我们使用 `EditText` 的 `String` 值传递给后续调用中修改过的 `doPlayAudio()` 方法。`try-catch` 块用于覆盖 `doPlayAudio()` 现在可以抛出的异常，例如，如果没有找到 URL 或者没有返回流。

`doPlayAudio()` 方法现在避免了直接文件访问。相反，我们简单地创建新的 `MediaPlayer` 对象。我们调用 `AudioManager` 包，并声明最终的数据源将是 `STREAM_MUSIC`。随后，我们使用传递的 URL 调用 `setDataSource()` (这个方法还有许多其他有用的选项，但是我们将这些留到以后讨论)。

为了成功使用 `setDataSource()` 调用，我们需要在清单文件中授予我们的应用 `android.permission.INTERNET` 权限，这样它就可以获取源(音乐)流。我们将在第十九章中深入介绍权限，但是现在你需要做的就是将以下内容添加到你的项目的 `AndroidManifest.xml` 文件中:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

最后，调用 `MediaPlayer` 对象上的 `.prepareAsync()`。

### Synchronous vs. Asynchronous Playback

无论音频来源如何，尝试立即播放音频都有利弊。简而言之，作为一名开发人员，您需要回答这样一个问题:在用户点击 Play(或类似功能)和音乐实际准备好并可以通过设备播放之间的时间间隔内发生了什么？你是阻止所有活动，等待还是让其他事情继续？这是一个有着一系列细微差别的更深入的话题，你可以在本书网站 [`www.beginningandroid.org`](http://www.beginningandroid.org) 上阅读更多内容。

### 播放音乐流

掌握了这些变化后，我们的 `AudioStreamExample` 将最终接收到对 `onPrepared()` 的回调，这样音乐(或声音、鸟鸣声或其他声音)将开始播放。`onPrepared` 的逻辑与前面的例子没有变化。

## 探索其他回放选项

使用媒体包和 `MediaPlayer` 对象并不是你在 Android 下处理音频和音乐的唯一选择。其他选项包括:

*   **SoundPool**: media player 的精简版本，sound pool 简化了处理设备上声音文件的方法。它无需任何流或服务提供的音频，并利用文件/资源访问，使用 `FileDescriptor` 来访问应用打包的音频文件。apk 文件通过简单的方法，包括 `.load()` 和 `.getAssets().openFd()`。

*   **AsyncPlayer**: `MediaPlayer` 为音频回放的异步准备提供了一些支持，但是您在 `AudioPlayExample` 应用中看到的许多实际回放机制是同步的。`AsyncPlayer` 使用完全异步的两步方法。首先，实例化一个 `AsyncPlayer` 对象，然后用要播放的音频的 URI 调用它的 `.play()` 方法。此后的某个时间，音频将开始播放，但是考虑到这种方法的异步特性，所涉及的时间是不确定的。

*   **JetPlayer**: 复杂性谱的另一端是 `JetPlayer`。使用 `JetPlayer`，您可以使用与 Android SDK 和 API 捆绑在一起的外部工具来为您的应用打包和管理音频，并通过 MIDI 标准提供对音频的访问。从那里，你的 Android 应用就可以使用这个音频，并且可以访问一些非常复杂的操作选项，这些已经超出了本书的范围。

*   **ExoPlayer**: 最新且越来越受欢迎的播放方式。`ExoPlayer` 是谷歌的开源产品，在正常的 Android 机制之外发布，并提供实验性或新颖的功能，如平滑流式自适应播放。它是专门为像您这样的开发人员扩展和修改而设计的。详见 [`https://github.com/google/ExoPlayer`](https://github.com/google/ExoPlayer)。

在 `android.com` 网站上有大量关于这些音频替代品的文档。

## 录制音频
```

## Android 中的音频录制

讲述了音频播放的第一个基础知识后，是时候将我们的注意力转向录制音频和分享这些声音了。正如播放有许多替代方法一样，录制音频在 Android 中也有多种可能性。

### 使用 MediaRecorder 录制音频

对本章开头介绍的`MediaPlayer`的补充，`MediaRecorder`提供了一套广泛的工具，用于在各种环境下录制声音。了解它能提供什么的最好方法是深入一个例子，我们将通过扩展我们之前的例子，在`Ch13/AudioRecordExample`代码中加入记录特性来做到这一点。在图 13-4 中，你可以看到扩展的——尽管仍然很简单——用户界面，它在你已经看过的现有回放示例中添加了录制按钮。

![img/499629_1_En_13_Fig4_HTML.jpg](img/499629_1_En_13_Fig4_HTML.jpg)

图 13-4 添加到 AudioRecordExample 用户界面的录音按钮

清单 13-4 中显示了 AudioRecordExample 布局 XML。最值得注意的一点是，按照前面的模式，所有的按钮都将触发`onClick()`回调方法，这意味着记录和回放(以及二者的停止)将在补充的 Java 代码中处理。

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <Button
        android:id="@+id/startRecordingButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_above="@+id/stopRecordingButton"
        android:layout_marginTop="236dp"
        android:onClick="onClick"
        android:text="Start Recording ♫"
        android:textSize="24sp"
        app:layout_constraintTop_toTopOf="parent"
        tools:layout_editor_absoluteX="0dp" />

    <Button
        android:id="@+id/stopRecordingButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentStart="true"
        android:layout_alignParentLeft="true"
        android:layout_centerVertical="true"
        android:onClick="onClick"
        android:text="Stop Recording ♫"
        android:textSize="24sp"
        app:layout_constraintTop_toBottomOf="@+id/startRecordingButton"
        tools:layout_editor_absoluteX="-16dp" />

    <Button
        android:id="@+id/startButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_below="@+id/stopRecordingButton"
        android:onClick="onClick"
        android:text="Start Playback ♫"
        android:textSize="24sp"
        app:layout_constraintTop_toBottomOf="@+id/stopRecordingButton"
        tools:layout_editor_absoluteX="0dp" />

    <Button
        android:id="@+id/stopButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_below="@+id/startButton"
        android:onClick="onClick"
        android:text="Stop Playback ♫"
        android:textSize="24sp"
        app:layout_constraintTop_toBottomOf="@+id/startButton"
        tools:layout_editor_absoluteX="0dp" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

Listing 13-4 AudioRecordExample layout XML

`AudioRecordExample`布局有不言自明的按钮，用于开始和停止录制和回放。与我们前面的例子有一个显著的不同，它隐藏在幕后。为了访问任何 Android 设备的录音功能，您的应用将需要权限。它还需要将记录的内容写入存储的权限(假设您想要存储您记录的内容)。我们将在第十九章中详细介绍权限和安全性，但是现在下面两个权限声明应该添加到`AndroidManifest.xml`文件中:

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

运行时需要一个额外的权限步骤，提示用户允许写入外部存储器。有了相关的权限设置，您的代码现在可以访问记录并将它们存储起来。清单 13-5 显示了 AudioRecordExample 的 Java 逻辑。

# Listing 13-5 The AudioRecordExample code

```java
package org.beginningandroid.audiorecordexample;

import androidx.appcompat.app.AppCompatActivity;
import android.media.AudioManager;
import android.media.MediaPlayer;
import android.media.MediaRecorder;
import android.os.Bundle;
import android.view.View;
import java.io.File;

public class MainActivity extends AppCompatActivity {
    private MediaRecorder mr;
    private MediaPlayer mp;
    private String myRecording="myAudioRecording";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }

    public void onClick(View view) {
        switch(view.getId()) {
            case R.id.startRecordingButton:
                doStartRecording();
                break;
            case R.id.stopRecordingButton:
                doStopRecording();
                break;
            case R.id.startButton:
                doPlayAudio();
                break;
            case R.id.stopButton:
                doStopAudio();
                break;
        }

    }

    private void doStartRecording() {
        File recFile = new File(myRecording);
        if(recFile.exists()) {
            try {
                recFile.delete();
            } catch (Exception e) {
                // This code can be extended to deal with errors in recording here.
            }
        }

        mr = new MediaRecorder();
        mr.setAudioSource(MediaRecorder.AudioSource.MIC);
        mr.setOutputFormat(MediaRecorder.OutputFormat.DEFAULT);
        mr.setAudioEncoder(MediaRecorder.AudioEncoder.DEFAULT);
        mr.setOutputFile(myRecording);
        try {
            mr.prepare();
        } catch (Exception e) {
            // do exception handling here
        }
        mr.start();
    }

    private void doStopRecording() {
        if (mr != null) {
            mr.stop();
        }
    }

    private void doPlayAudio() {
        mp = new MediaPlayer();
        try {
            mp.setDataSource(myRecording);
        } catch (Exception e) {
            // do exception handling here
        }
        mp.setAudioStreamType(AudioManager.STREAM_MUSIC);
        try {
            mp.prepare();
        } catch (Exception e) {
            // This code can be extended to deal with errors in playback here.
        }
        mp.start();
    }

    private void doStopAudio() {
        if (mp != null) {
            mp.stop();
        }

    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        if(mr != null) {
            mr.release();
        }
        if(mp != null) {
            mp.release();
        }
    }

}
```

## 代码解析

`AudioRecordExample`的代码看起来应该很熟悉，因为它模拟了我们之前在`onClick()`方法中使用的控制逻辑。在`onClick()`中，我们根据用户点击的按钮进行切换，播放开始和停止基本上模仿了`AudioPlayExample`的早期代码，`doStopRecording()`的方法与`doStopAudio()`几乎相同，只是 `MediaRecorder` 和 `MediaPlayer` 对象的基础分别发生了变化。这两个类之间的相似之处是有意的，其中共同的目标由概念上匹配的方法来服务。

我们的代码中主要的新逻辑是使用`doStartRecording()`方法。首先，`doStartRecording()`确保文件对象 `myRecording` 是新创建的，如果需要，删除任何先前存在的对象。在这种情况下，我们利用`java.io.File`包来提供文件处理能力——严格地说，这是普通的 Java 在运行，访问标准的 Java 库，并且在 Android 的导轨之外。我们将在本书的后面介绍更多使用标准 Java 库的功能。

然后我们创建一个名为 `mr` 的 `MediaRecorder` 对象，并调用它的`setAudioSource()`方法通知应用想要访问麦克风(`MIC`)以便它可以记录声音。这就是在我们的清单文件中要求`RECORD_AUDIO`权限的逻辑。

给予我们的应用对麦克风的访问权后，我们就能够为音频设置所需的输出容器格式，并设置所需的编解码器来对将被记录并放入容器中的声音进行编码。这些是`setOutputFormat()`和`setAudioEncoder()`调用。在我们的例子中，我们在每种情况下都使用`DEFAULT`选项，它实际上根据硬件设备和使用的 Android 版本所提供的特定支持来选择容器和音频编解码器。

Android 支持的主要输出格式包括：

1.  `AAC_ADTS`: 苹果和 AAC 音频格式推广的容器。
2.  `AMR_NB`: 当您希望在 Android 设备之间实现最大的可移植性时，推荐使用 AMR 窄带容器类型。
3.  `MPEG_4`: MPEG-4 容器格式是最古老的格式之一，但也是最有可能在旧的平台和设备上被误解的格式。小心使用。
4.  `THREE_GPP`: 另一个广泛支持 Android 的推荐容器格式。
5.  `WEBM`: 该容器用于谷歌的 WEBM 格式，然后专利-未阻碍 Ogg 编码文件格式。

容器格式以及音频和视频编解码器的主题非常广泛，充满了大量的历史和行业阴谋。它本身会成为一本伟大的书，但是，唉，我们没有空间在这里深入探讨它。为了帮助您开始编写利用音频的 Android 应用，这里列出了 Android 中用于音频(和视频)编码的更流行的编解码器：

1.  `AAC` (以及 `AAC_ELD` 和 `HE_AAC`): 高级音频编码标准的音频编解码器。受到苹果和其他设备和平台的广泛支持。

2.  AMR _ NB:AMR 窄带的实际音频编码器。虽然没有在 Android 之外广泛使用，但这种编解码器提供了跨 Android 版本和设备的广泛支持。

3.  VORBIS:Ogg VORBIS 音频编解码器格式。

如果您再次查看`.doStartRecording()`方法，`.setOutputFile()`调用配置了我们之前创建的 Java 文件对象，作为用户将要记录的音频流的存储库。

最后，我们进入正常的两步，为我们的`MediaRecorder`对象调用`.prepare()`和`.start()`。正如`MediaPlayer`对象必须应对一系列潜在的延迟一样，`MediaRecorder`也是如此。这些延迟可能是无响应的远程服务、缓慢的机载存储或诸如此类的问题。无论在什么情况下，`.prepare()`负责保存您的录音，并在一切就绪后将控制权交还给调用者(您的应用)。此时，对`.start()`的调用实际上开始捕获音频输入。

体验这一切的最佳方式是在您选择的设备或 AVD 上亲自运行示例`Ch13/AudioRecordExample`。

## 扩展您的开发者音频工具集

已经向您介绍了 Android 下音频和声音的第一个方面，将音频内容引入 Android 应用的其他部分也值得了解。这些领域包括计算机和移动设备音频的一些基础知识，以及 Android Studio 之外的各种工具，这些工具对于在应用中充分利用声音和音频至关重要。

数字音频——即以数字形式捕获或创建的音频，用于在计算机、电话和其他数字设备上复制和使用——是一个巨大的话题。本章的其余部分将为您提供进一步探索的起点。

### 了解音频的主要方面

当谈到评估音频有多“好”时，有很多主观的意见——我不会告诉你我的音乐偏好，因为它们很好！但是，您也应该熟悉音频的一些客观方面，以便首先了解哪些属性有助于音频质量，然后了解如何影响这些质量以制造“更好的声音”

#### 音频采样和频率

您的 Android 设备及其音频播放、您编写的声音应用、您用来听音乐的计算机以及大多数现代电子音频设备都基于音频或声音的数字编码。这种编码以两种方式之一产生:或者通过直接创建数字值，或者更典型地(至少在历史上)通过采样连续的音频源或信号，并使用足够频繁地获取的足够多的样本，从而在数字“快照”中创建音频信号的良好近似

这是音频采样的基本原则。当你考虑应该多长时间采样一次模拟信号以获得足够的数字快照来提供一些保真度时，事情变得更加复杂——当重放时，声音几乎无法与模拟原始信号区分开来。这里使用的术语是采样频率，通常音频的采样速率为每秒 44100 次，例如 44.1 kHz。可能还有其他更高或更低的速率，这种选择会影响最终音频的质量和用于表示它的数据量。

#### 音频分辨率

如果我们以 44.1 kHz 的频率对音频进行采样，那么在对模拟信号进行采样时，我们究竟捕捉到了什么？答案是关于声波在样本时间点的振幅(大小)的信息。存储样本的空间越大，我们就能覆盖信号幅度的绝对高低，但更重要的是，我们就能更好地区分信号中的小阶跃。这也称为音频样本的“比特率”。

众所周知的音频分辨率比特率的一些历史示例包括光盘(CD)，其在 CD 标准中使用 8 比特比特率。这允许相当好的采样保真度，并产生在 44.1 kHz 采样速率下每秒大约 44 kB 的采样数据。DVD 提升了游戏的比特率，允许高达 16 位的音频，当代的“高清”音频通常被认为是比特率为 24 位或更高的任何东西。这些都有助于更好的数据采集，理论上更好的声音质量和保真度，但代价是需要越来越多的存储来保存结果数据。正是这些存储方面的考虑导致了以质量为代价节省空间的格式的激增，这就是编解码器的领域。

#### 编码、解码和数据丢失

人们希望找到编码音频的方法，从而大大减少所需的空间，这种愿望有很多途径。简而言之，在许多研究和商业环境中开发了一系列研究和技术，对采样的音频进行处理，以丢弃或删除代表声音或声音方面的数据，而一旦丢弃，人们大多不会注意到这些数据丢失了。最著名的例子是由德国弗劳恩霍夫协会开发的标准，MPEG-1 音频第三层——通常被称为 MP3。这种方法使用频率削波技术和其他方法来捕获数量少得多的数据，这些数据仍然可以用于创建原始音频的合理高保真再现。

这种编码音频的方法通常被称为“有损”压缩或编码，因为一些数据会丢失。另一种方法是“无损”编码，即不丢弃任何源数据。包括 WAVE(或 WAV，一种脉码调制形式)和 FLAC 在内的编码标准都是无损格式。你会经常听到所有这些方法被称为编解码器，这是两个缩写的组合:code 来自单词 encode，dec 来自单词 decode。

对于您使用音频开发 Android 应用的工作，您可以看到编解码器和有损与无损采集的选择将如何直接影响您使用的音频的大小和质量。

#### 更多音频理论

关于音频理论，还有很多东西需要学习和理解，这是一本 Android 书籍所缺乏的。诸如序列、合成等主题都有完整的书籍，网上也有大量关于这些主题的信息。Wikipedia 是一个很好的起点，有关采样、比特率、编码格式等实验的实践和教程，请查看下一节介绍的工具。

### 选择更多音频工具

回放已经创建的音频是对应用的一个很好的补充，无论是音乐、播客还是应用的声音效果。在某种程度上，你可能需要超越使用他人的音频素材，并希望创建自己的或混合和调整其他预先录制的声音。音频录制和编辑软件是一个很大的领域，但为了让你开始，你不会错看一些流行的(和免费的！)可供您选择的选项。

#### 介绍 Audacity

有几个软件领域，自由和开源软件有很强的影响力，甚至占据主导地位，音频编辑就是其中之一。十多年来，Audacity 一直是一个受欢迎的音频编辑套件，用 Audacity 网站

> *的 about 页面的话说，【Audacity】是一个免费的、易于使用的多声道音频编辑器和记录器，适用于 Windows、macOS、GNU/Linux 和其他操作系统。该界面被翻译成多种语言。*

Audacity 有大量的特性，但是最重要的特性可以总结如下:

1.  录制现场音频–从您的计算机上可用的任何输入源

2.  在计算机上录制回放–从您可能正在运行的其他系统中捕获音频

3.  完整的编辑功能和对所有关键音频格式的支持，包括 MP3、WAV、AIFF、FLAC、Ogg Vorbis 等(显然，这涵盖了几乎所有 Android 支持的格式——这是一个意外收获！)

4.  其他格式可通过丰富的附加库系统编辑，如 M4A 和 WMA

5.  用于拷贝、剪切、拼接、混音、音高和速度调整以及速度改变的完整工具

6.  支持 16 位、24 位和 32 位质量和全范围采样速率

7.  高级功能，如频谱分析和其他强大的选项

我还可以继续介绍更多的特性和功能，但是你可以在 Audacity 自己的优秀文档网站 [`https://manual.audacityteam.org`](https://manual.audacityteam.org) 上阅读更多内容。

在写这本书的时候，Audacity 的版本是 2.4.2。由于它是开源的，可以免费获得，我强烈建议您至少下载并安装它，试用一下 Audacity。在 [`https://manual.audacityteam.org/man/tutorials.html`](https://manual.audacityteam.org/man/tutorials.html) 有非常容易获得的教程，包括我推荐给每个初涉音频发烧友的两个教程:编辑音频文件和创建新录音。您将很快为您的 Android 应用创建素材。

#### 使用 WavePad

另一个强大的音频编辑工具的竞争者是 WavePad，它在最近几年越来越突出。WavePad 拥有至少和 Audacity 一样强大的功能集，在某些情况下甚至更强。

WavePad 更广泛功能的一个关键领域是它支持更深奥和罕见的音频文件格式，如 VOX。也许 WavePad 最有趣的部分是它有自己的移动版本，包括一个 Android 版本。这意味着您可以使用自己的移动设备来创建、编辑和完善您为同一设备编写的新应用所需的音频。

WavePad 使用“免费增值”模式，免费提供一些功能，但其他功能需要付费许可。你可以在 [`www.nch.com.au/wavepad/index.html`](http://www.nch.com.au/wavepad/index.html) 找到更多关于 WavePad 的信息。

#### 对于苹果 Mac 用户来说，有 GarageBand

对于那些拥有 Mac 电脑的人来说，还有一个选择值得考虑。过去十年或更长时间里，每台 Mac 都配备了 GarageBand，这是苹果自己的音乐编辑和创作软件。

GarageBand 有许多很棒的功能，并且围绕它有一个非常强大的社区。显然，由于 GarageBand 是与 Mac 捆绑在一起的，所以我没有给你提供下载，如果你有一台 Mac，GarageBand 已经包含在你购买机器的价格中——所以开始使用它没有边际费用。

## 摘要

在本章中，我们介绍了 Android 的一些核心音频和声音处理功能，包括媒体包和 `MediaPlayer` plus `MediaRecorder`。我们已经看到了各种播放和录制声音的方式，并简要介绍了 Android 为音频提供的替代包，包括 `SoundPool` 和 `JetPlayer`。

我们将在下一章讨论这个话题，届时我们将再次看到媒体包的威力。