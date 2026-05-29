# 三、从草图到游戏商店

在这一章中，我们将回顾创建完整的 Android 项目处理过程中涉及的步骤，从草图绘制、调试到将项目导出为已签名的应用，以便上传到谷歌 Play 商店。我们将使用上一章的草图作为例子。

## 草图绘制和调试

在前面的章节中，我们强调了“代码草图”的重要性，其中即时的视觉输出和快速迭代是处理项目开发的核心要素。另一个至关重要的组成部分是识别和解决代码中的错误或“bug”，这个过程称为调试。

调试需要的时间和编写代码本身一样多。使调试具有挑战性的是，一些错误是错误的逻辑或不正确的计算的结果，并且因为代码中没有打字错误或任何其他语法错误，所以处理能够运行草图。不幸的是，没有简单的技术可以消除程序中的所有错误，但是 Processing 提供了一些实用工具来帮助我们。

### 从控制台获取信息

调试程序最简单的方法是在程序执行流程的不同点打印变量值和消息。Processing 的 API 包括文本打印函数`print()`和`println()`，它们输出到 PDE 中的控制台区域。这两个函数的唯一区别是`println()`在末尾增加了一个新的换行符，而`print()`没有。清单 3-1 展示了一个草图，它使用`println()`来指示一个事件的发生(在本例中是鼠标按压)和一个内置变量的值。

```java
void setup() {
  fullScreen();
}

void draw() {
  println("frame #", frameCount);
}

void mousePressed() {
  println("Press event");
}

Listing 3-1.Using println() in a Sketch to Show Information on the Console
```

加工控制台显示这些功能打印的任何内容，以及指示草图执行过程中出现问题的任何警告或错误信息(图 3-1 )。

![A432415_1_En_3_Fig1_HTML.jpg](img/A432415_1_En_3_Fig1_HTML.jpg)

图 3-1。PDE’s console outlined with red

将消息打印到控制台进行调试的主要问题是，它需要为我们想要跟踪的每个变量添加这些额外的函数调用。一旦我们完成了调试，我们需要删除或注释掉所有这些调用，这对于大型草图来说会变得很麻烦。

### 使用 logcat 获取更多信息

我们可以从处理控制台获得许多有用的信息，但有时这不足以找出我们的草图有什么问题。Android SDK 包括几个命令行工具，可以帮助我们进行调试。最重要的 SDK 工具是`adb` (Android Debug Bridge)，它使我们用于开发的计算机和设备或仿真器之间的通信成为可能。事实上，在从 PDE 运行草图时，处理使用`adb`来查询哪些设备可用，并将草图推送到设备或仿真器。

我们也可以手动使用`adb`，例如，获得更详细的调试消息。为此，我们需要打开一个终端控制台，进入后，我们必须切换到 Android SDK 的安装目录。如果 SDK 是通过处理自动安装的，那么它应该位于`android`子文件夹中的 sketchbook 文件夹中。在该文件夹中，SDK 工具位于`sdk/platform-tools`中。在那里，我们可以使用`logcat`选项运行`adb`工具，打印出包含所有消息的日志。例如，图 3-2 显示了我们在 Mac 上运行`logcat`所需的命令序列。

![A432415_1_En_3_Fig2_HTML.jpg](img/A432415_1_En_3_Fig2_HTML.jpg)

图 3-2。Terminal session on Mac displaying the commands to run logcat

默认情况下，`logcat`打印 Android 设备或模拟器生成的所有消息——不仅仅是来自我们正在调试的草图的消息，还有来自所有其他当前正在运行的进程的消息——所以我们可能会得到太多的消息。如果将`logcat`与`–I`选项一起使用，可显示加工的打印信息。`logcat`有额外的选项，只显示错误消息(`-E`)或警告(`-W`)。完整的选项列表可以在谷歌的开发者网站上找到( [`https://developer.android.com/studio/command-line/logcat.html`](https://developer.android.com/studio/command-line/logcat.htmlCode%20inline) )。

### 使用集成调试器

Java mode in Processing 3.0 引入了一个集成的调试器，使我们更容易跟踪正在运行的草图的内部状态。即使调试器在 Android 模式下不可用，我们仍然可以使用它来调试 Android 草图。如果一个处理草图不依赖于 Android 特定的功能，它应该兼容 Android 和 Java 模式，因为这两种模式的代码 API(几乎)是相同的。在这种情况下，我们可以暂时切换到 Java 模式，利用它的调试器，然后回到 Android 模式，继续在设备或仿真器上工作。

我们打开调试器的方法是，按下模式选择器旁边菜单栏左侧带有蝴蝶图标的按钮，或者在 Debug 菜单中选择“Enable Debugger”。启用后，我们可以访问 PDE 中的几个附加选项，以便在草图运行时使用。例如，我们可以在草图的代码中的任何一行添加检查点。检查点指示草图的执行应该在哪里停止，以允许我们检查草图中所有变量的值，包括用户定义的和内置的变量。

我们可以通过双击代码编辑器左边的行号来创建一个新的检查点。菱形标志将表示该线已用检查点标记。当我们运行一个包含一个或多个检查点的草图时，处理将在到达每个检查点时停止执行，此时我们可以使用变量检查器窗口检查变量的值(图 3-3 )。我们通过按工具栏上的继续按钮来恢复执行。我们也可以通过按下 step 按钮来一行一行地查看每个变量在每行之后如何改变它的值。

![A432415_1_En_3_Fig3_HTML.jpg](img/A432415_1_En_3_Fig3_HTML.jpg)

图 3-3。Debugging session with the integrated debugger in Java mode

集成调试器中的所有这些功能可以帮助我们在不添加打印指令的情况下识别代码中的错误，尽管修复棘手的错误总是具有挑战性，即使使用调试器也可能需要很长时间。最后，根据我们从调试器或打印指令中获得的信息，它归结为理解草图中代码的逻辑及其可能的结果和边缘情况。这样，我们可以缩小包含 bug 的代码部分。

### 报告处理错误

有时，处理草图中的意外或错误行为可能不是草图本身的错误，而是处理核心中的错误。如果你非常怀疑你发现了一个处理 bug，你可以在项目的 GitHub 页面上报告。如果是影响 Android 模式的 bug，请在 [`https://github.com/processing/processing-android/issues`](https://github.com/processing/processing-android/issues) 的处理-android 存储库中打开一个新问题，并尽可能多地包含重现该 bug 的信息，帮助开发人员检查该问题并最终修复它。

## 准备发布草图

在 PDE 中调试了一个草图之后，我们可能想要打包它，通过谷歌 Play 商店公开发布。当从 PDE 工作时，处理创建一个调试应用包，它只能安装在我们自己的设备上用于测试目的。创建一个适合普遍发行的应用需要一些额外的步骤和考虑，以确保它可以上传到 Play Store。

### 调整设备的 DPI

为了准备公开发布我们的草图，我们必须首先确保它可以在(大多数)正在使用的 Android 设备上运行。在编写和调试草图时，我们经常使用一个或几个不同的设备，因此很难预测我们无法访问的硬件上的问题。一个常见的情况是，在不同的设备上运行处理草图时，图形看起来要么太大，要么太小。手机、平板电脑和手表的分辨率(像素数量)和物理屏幕尺寸可能会有很大差异，因此，在特定尺寸的屏幕上观看时，以一种分辨率设计的图形元素在另一种设备上可能会看起来不正确。由于 Android 设计为支持各种屏幕尺寸和分辨率的组合，我们需要一种处理方法来适应我们草图的视觉设计，以便它在不同设备上看起来像预期的那样。

# Android 屏幕密度与模拟器

## DPI 与密度分类

分辨率与屏幕尺寸的比率就是所谓的`DPI`（每英寸点数，在计算机屏幕的上下文中相当于每英寸像素，或`PPI`）。`DPI`是比较不同设备的基本数值。请务必记住，较高的`DPI`并不一定意味着较高的分辨率，因为具有相同分辨率的两台不同设备可能具有不同的屏幕尺寸。例如，Galaxy Nexus（对角线 4.65 英寸）的分辨率为 720 × 1280 像素，而 Nexus 7（对角线 7 英寸）的分辨率为 800 × 1280 像素。这些设备的`dpi`分别为 316 和 216，即使 Galaxy Nexus 的分辨率实际上略低于 Nexus 7。

Android 根据以下六个广义密度将设备分类到“密度桶”中（具体设备将根据哪个最接近其实际`DPI`而归入其中一个类别）：

*   `ldpi`（低）120 dpi
*   `mdpi`（中等）∼160 dpi
*   `hdpi`（高）240 dpi
*   `xhdpi`（超高）320 dpi
*   `xxhdpi`（超高）480 dpi
*   `xxxhdpi`（超高）640 dpi

## 使用 `displayDensity`

正如我们将在本章后面看到的，在生成应用图标时，广义密度水平在处理过程中很重要，但在编写代码时就不那么重要了。为了确保我们草图中的视觉元素能够跨不同设备适当缩放，还有一个来自 Android 的参数，Processing 通过它的 API 提供了这个参数。这是显示密度，一个代表与参考 160 dpi 屏幕（例如，320 × 480，3.5 英寸屏幕）相比，我们设备中的像素大（或小）多少的数字。因此，在 160 dpi 的屏幕上，这个密度值将是 1；在 120 dpi 的屏幕上，它将是 0.75，等等。

> **Note**
> Google 关于多屏支持的 API 指南给出了 Android 上密度独立的详细信息：`https://developer.android.com/guide/practices/screens_support.html`。

显示密度作为名为`displayDensity`的常量在处理中可用，我们可以在代码中的任何地方使用它。调整设备`DPI`输出的最简单方法是将草图中所有图形元素的大小乘以`displayDensity`，这是清单 3-2 中所示的方法。正如我们在图 3-4 中看到的，草图绘制的圆圈大小在具有不同`dpi`的设备中是相同的。同样，这个例子使用`fullScreen()`来初始化我们的草图输出到整个屏幕的大小，不管它的分辨率如何。

![A432415_1_En_3_Fig4_HTML.jpg](img/A432415_1_En_3_Fig4_HTML.jpg)

图 3-4。 From left to right: output of our sketch on a Samsung Galaxy Tab 4 (7", 1280 × 800 px, 216 dpi), Nexus 5X (5.2", 1920 × 800 px, 424 dpi), and a Moto E (4.3", 960 × 540 px, 256 dpi)

```java
void setup() {
  fullScreen();
  noStroke();
}

void draw() {
  background(0);
  float r = 50 * displayDensity;
  int maxi = int(width/r);
  int maxj = int(height/r);
  for (int i = 0; i <= maxi; i++) {
    float x = map(i, 0, maxi, 0, width);
    for (int j = 0; j <= maxj; j++) {
      float y = map(j, 0, maxj, 0, height);
      ellipse(x, y, r, r);
    }
  }
}
```

清单 3-2。Using `displayDensity` to Adjust Our Sketch to Different Screen Sizes and Resolutions

我们现在可以回到上一章的藤蔓绘制草图，在需要缩放图形的代码部分添加`displayDensity`。更具体地说，任何代表形状大小或屏幕上顶点位置的变量或值都应该乘以`displayDensity`。清单 3-3 显示了应用于原始草图的这些变化。

```java
void drawFlower(float xc, float yc) {
  pushMatrix();
  pushStyle();
  noStroke();
  translate(xc, yc);  
  fill(random(60, 79), random(50, 60), 85, 190);
  beginShape();
  int numLobes = int(random(4, 10));
  for (int i = 0; i <= numLobes; i++) {
     float a = map(i, 0, numLobes, 0, TWO_PI);
     float a1 = map(i + 1, 0, numLobes, 0, TWO_PI);
     float r = random(10, 50) * displayDensity;
     ...
}

void drawSpiral(float xc, float yc, float a) {
  pushMatrix();
  pushStyle();
  translate(xc, yc);  
  rotate(PI + a);
  noFill();
  beginShape();
  float maxr = random(20, 70) * displayDensity;
  ...
  fill(random(310, 360), 80, 80);
  float x1 = (maxr/maxt) * cos(sign * maxt) - x0;
  float y1 = (maxr/maxt) * sin(sign * maxt) - y0;
  float r = random(5, 10) * displayDensity;
  ellipse(x1, y1, r, r);
  popStyle();
  popMatrix();
}
```

清单 3-3。Adding `displayDensity` to the Vine-drawing Sketch from Chapter 2

## 使用模拟器

我们在第一章简要讨论了模拟器。即使我们有自己的设备，模拟器也是有用的，因为它允许我们测试我们无法访问的硬件配置。处理过程会创建一个默认的 Android 虚拟设备（AVD）来在模拟器中运行，但它的分辨率只有 480 × 800 像素，以确保在不同的计算机上有合理的性能。我们可以使用命令行工具`avdmanager`创建其他具有不同属性的`avd`，它包含在 Android SDK 中。我们必须记住，模拟器的运行速度可能会比实际设备慢，尤其是如果您使用的是高分辨率`avd`或具有其他高端功能的`avd`。

由于`avdmanager`是一个命令行工具，我们首先需要打开一个终端控制台并切换到工具目录，其中`avdmanager`和模拟器启动器位于 SDK 文件夹中。图 3-5 显示了使用 Nexus 5X 手机的设备定义创建新的 AVD，然后使用仿真器启动它的步骤顺序。

![A432415_1_En_3_Fig5_HTML.jpg](img/A432415_1_En_3_Fig5_HTML.jpg)

图 3-5。 Creating and launching a new AVD from the command line using the `avdmanager` and emulator tools

在运行`avdmanager`命令的行中，我们提供了四个参数：

*   AVD 的名称，可以是我们希望使用的任何名称
*   `-k "system-images;android-26;google_apis;x86"`：用于 AVD 的 SDK 包；为了找出 SDK 中可用的 SDK 包，我们需要查看 SDK 文件夹中的`system-images`子文件夹。
*   `-d: "Nexus 5X"`：包含我们想要仿真的设备的硬件参数的设备定义。我们可以通过运行命令`'./avdmanager list devices'`列出所有可用的设备定义。
*   `-p ∼/Documents/Processing/android/avd/n5x`：我们将存储该 AVD 的文件夹；在这种情况下，我们使用 sketchbook 文件夹中的`android/avd/n5x`，因为这是 Android 模式用于默认 AVDs 的默认位置。

## Android 应用发布准备

图 3-5 中的下一行实际上启动了模拟器，但是在此之前，我们需要设置 AVD 的“皮肤”，告诉模拟器它应该呈现手机屏幕的实际尺寸。目前，`avdmanager`没有设置设备皮肤的选项，但我们可以手动将其添加到 AVD 的配置文件中，在本例中，该文件位于`∼/Documents/Processing/android/avd/n5x`中，名为`config.ini`。我们可以用任何文本编辑器打开这个文件，然后在末尾添加一行`skin.name=widthxheight`，使用设备的宽度和高度，尽管我们也可以使用我们偏好的其他值，如图 3-6 所示。

![A432415_1_En_3_Fig6_HTML.jpg](img/A432415_1_En_3_Fig6_HTML.jpg)

图 3-6。Adding a skin resolution to the AVD’s config.ini file

一旦我们将皮肤分辨率添加到 AVD 的`config.ini`文件中，我们就可以运行前面显示的仿真器行，它包括以下参数:

*   `-avd n5x`:我们要启动的 AVD 的名称
*   `-gpu auto`:使仿真器能够使用计算机上的硬件加速来更快地渲染 AVD 的屏幕(如果可用的话)。否则，它将使用较慢的软件渲染器。
*   `-port 5566`:设置连接控制台和 adb 与仿真器的 TCP 端口号。

要使用我们的新 AVD 来代替 Processing 的默认 AVD，我们应该手动启动它，就像我们在本例中所做的那样，然后 Processing 会在其中安装我们的草图，而不是在默认 AVD 中。但是，我们需要确保使用正确的端口参数，因为处理将只能与运行在端口 5566 上的电话模拟器和端口 5576 上的手表模拟器通信。

**Note**

谷歌的 Android 开发者网站包括 `avdmanager` ([`https://developer.android.com/studio/command-line/avdmanager.html`](https://developer.android.com/studio/command-line/avdmanager.html)) 和从命令行运行仿真器 ([`https://developer.android.com/studio/run/emulator-commandline.html`](https://developer.android.com/studio/run/emulator-commandline.html)) 的页面。在那里，我们可以找到关于这些工具的更多信息。

### 设置图标和包名

Android 应用要求在应用启动器菜单中以不同的像素密度显示各种大小的图标。从 PDE 运行草图时，处理使用一组默认的通用图标，但这些图标不应用于公开发布。

为了将我们自己的图标添加到项目中，我们需要在中创建以下文件:图标-36、图标-48、图标-72、图标-96、图标-144 和图标-192。ldpi (36 × 36)、mdpi (48 × 48)、hdpi (72 × 27)、xhdpi (96 × 96)、xxhdpi (144 × 144)和 xxxhdpi (192 × 192)分辨率的 PNG 格式。一旦我们有了这些文件，在导出签名包之前，我们把它们放在草图的文件夹中。

对于上一章的藤蔓绘制应用，我们将使用如图 3-7 所示的一组图标。

![A432415_1_En_3_Fig7_HTML.jpg](img/A432415_1_En_3_Fig7_HTML.jpg)

图 3-7。Set of icons for the vine-drawing app

谷歌发布了一套遵循公司材质 UI 风格的图标创建指南和资源，可在 [`https://www.google.com/design/spec/style/icons.html`](https://www.google.com/design/spec/style/icons.html) 获得。

### 设置包名和版本

Google App Store 中的应用由一个包名唯一标识，包名是一串类似于`com.example.helloworld`的文本。这个包名称遵循 Java 包命名惯例，其中应用名称(`helloworld`)在最后，以相反的顺序(`com.example`)在开发应用的公司或个人的网站之前。

处理通过在草图名称前添加`processing.test`来自动构建这个包名。在我们第一次从 PDE(在设备上或者在仿真器中)运行之后，我们可以通过编辑处理在 sketch 文件夹中生成的`manifest.xml`文件来改变默认的包名。我们还可以设置版本代码和版本名称。例如，在下面处理生成的清单文件中，包名为`com.example.vines_draw`，版本号为 10，版本名为 0.5.4:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
          android:versionCode="10" android:versionName="0.5.4"
          package="com.example.vines_draw">
    <uses-sdk android:minSdkVersion="17" android:targetSdkVersion="25"/>
    <application android:icon="@drawable/icon"
                 android:label="Vines Draw">
        <activity android:name=".MainActivity"
                  android:theme=
                  "@style/Theme.AppCompat.Light.NoActionBar.FullScreen">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
    </application>
</manifest>
```

请注意，我们的应用的包名必须是唯一的，因为谷歌 Play 商店上不能有两个应用具有相同的包名。此外，我们应该使用应用标签中的`android:label`属性来设置应用名称。Android 将使用这个标签作为应用在启动器和 UI 其他部分的可见标题。

### 作为签名包导出

Android 模式通过签名和对齐应用简化了我们草图的发布，因此我们可以非常轻松地将其上传到 Google Play 开发人员控制台。签名过程包括创建一个包含公钥/私钥对的公钥的公钥证书，这样当应用包被签名时，它会嵌入一个唯一的指纹，该指纹将包与其作者相关联。这确保了该应用的任何未来更新都是真实的，并且来自原作者([`https://developer.android.com/studio/publish/appsigning.html`](https://developer.android.com/studio/publish/appsigning.html))。需要对齐来优化封装内的数据存储，从而减少运行应用时消耗的 RAM 量。虽然 Processing 将为我们进行签名和对齐，但我们仍然需要创建一个 Google Play 开发者帐户来使用 Play 控制台，这需要在撰写本文时一次性支付 25 美元([`https://support.google.com/googleplay/androiddeveloper/answer/6112435`](https://support.google.com/googleplay/androiddeveloper/answer/6112435))。从处理开始，我们需要做的就是选择文件菜单下的“导出签名包”选项(图 3-8 )。

![A432415_1_En_3_Fig8_HTML.jpg](img/A432415_1_En_3_Fig8_HTML.jpg)

图 3-8。“Export Signed Package” option in the PDE’s File menu

选择此选项后，处理将要求创建一个新的密钥库来保存发布密钥，以便对应用包进行签名。密钥库需要密码和关于密钥库发行者的附加信息(名称、组织、城市、州、国家)，尽管这些是可选的。允许我们输入所有这些信息的密钥库管理器窗口显示在图 3-9 中。

![A432415_1_En_3_Fig9_HTML.jpg](img/A432415_1_En_3_Fig9_HTML.jpg)

图 3-9。

Entering the information needed to create a keystore in Processing

请记住此密码，因为每次导出新的签名包时都必须使用它。尽管您可以重置它并创建一个新的密钥，但您应该记住，一旦应用上传到 Play Store，您就不能更改密钥——应用的任何后续更新都需要使用与原始密钥相同的密钥进行签名，否则它将被拒绝，您必须使用新密钥创建一个新包。

已签名(并对齐)的包将保存在草图文件夹内的 build 子文件夹中，名为`[Sketch name in lowercase]_release_signed_aligned.apk`。一旦我们有了这个包，我们就可以按照谷歌的指示来完成应用发布过程: [`https://support.google.com/googleplay/android-developer/answer/113469`](https://support.google.com/googleplay/android-developer/answer/113469) 。

如果我们按照葡萄藤草图的所有这些步骤，我们应该能够生成一个签名包，准备上传到 Play Store。我们也可以使用 `adb` 工具在我们的设备上手动安装它(参见图 3-10 )。

![A432415_1_En_3_Fig10_HTML.jpg](img/A432415_1_En_3_Fig10_HTML.jpg)

图 3-10。

Installing a signed package from the command line using `adb`

如果我们手动或通过 Play Store 安装最终的应用包，我们应该会在应用启动器中看到我们为其创建的图标(图 3-11 )。

![A432415_1_En_3_Fig11_HTML.jpg](img/A432415_1_En_3_Fig11_HTML.jpg)

图 3-11。

The vine-drawing app installed on our device

## 摘要

本章涵盖了许多技术主题，包括使用 Processing 的控制台、集成调试器或 `adb` 中的 logcat 选项调试我们的代码；根据设备的 DPI 缩放草图的输出；并将我们的草图导出为签名包，准备上传到 Play Store。有了这些工具，我们已经准备好与全世界的 Android 用户分享我们的创作了！