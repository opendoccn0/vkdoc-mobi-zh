# 五、常见和不常见的错误和问题

本章处理你在编写本书或其他增强现实(AR)应用中的示例应用时可能遇到的错误和问题。我们将看看与布局、相机、清单和地图相关的错误。我们也有一个不属于这些类别的部分。

### 布局错误

首先，我们来看看布局中出现的错误。有许多这样的错误，但我们将只关注那些容易在 AR 应用中出现的错误。

#### 用户界面对齐问题

大多数 AR 应用在基本布局文件中使用相对布局。然后，`RelativeLayout` 将所有小部件、表面视图和定制视图作为其子视图。这是首选的布局，因为它很容易让我们将 UI 元素一个接一个地叠加起来。

使用 `RelativeLayout` 时面临的一个最常见的问题是，布局最终看起来不像预期的那样。元素最终遍布整个位置，而不是按照你放置它们的顺序。最常见的原因是缺少 ID 或者没有定义某些布局规则。例如，如果你在文本视图的定义中漏掉了一个 `android:layout_*`，文本视图没有设置布局选项，因为它不知道屏幕上的位置，所以布局最终看起来很混乱。此外，在对齐中使用上述 `TextView` 的任何其他小部件也将最终出现在屏幕上的随机位置。

解决方法很简单。您只需要检查所有的对齐值，并修复任何拼写错误，或者添加任何缺失的值。一个简单的方法是使用 Eclipse 中内置的图形编辑器，或者从 `[code.google.com/p/droiddraw/](http://code.google.com/p/droiddraw/)` 获得的开源程序 DroidDraw。在这两种情况下，在图形布局中移动一个元素都会改变其对应的 XML 代码。它允许您轻松地检查和更正布局。

#### 类种姓例外

使用布局时经常遇到的另一个问题是，当试图从 Java 代码中引用特定的小部件时，会出现 `ClassCastException`。假设我们有一个如下声明的 `TextView`:

**清单 5-1。** *一个例子 TextView*

```xml
<TextView
    android:id="@+id/textView1"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignParentLeft="true"
    android:layout_alignParentTop="true"
    android:text="@string/hello" />
```

在 XML 中定义了它之后，我们从 Java 代码中引用它，如下所示:

**清单 5-2。** *引用文本视图*

```java
TextView textView = (TextView) findViewById(R.id.textView1);
```

编译时，我们有时会在前面的代码中得到一个 `ClassCastException`。在我们的 XML 文件发生大的变化后，通常会收到这个错误。当我们引用 `TextView` 时，我们使用 `View` 类中的方法 `findViewById()` 来获取与作为参数传递的 ID 相对应的视图。然后我们将由 `findViewById()` 返回的视图转换成一个文本视图。应用的所有 `R.*.*` 部分都存储在编译应用时生成的 `R.java` 文件中。有时这个文件没有正确更新，并且 `findViewById()` 返回一个不是我们正在寻找的视图(例如，一个按钮而不是一个文本视图)。然后，当我们试图将不正确的视图转换为 `TextView` 时，我们会得到一个 `ClassCastException`，因为您不能将这两个视图相互转换。

解决这个问题很简单。您只需在 Eclipse 中进入**项目** ![Image](img/U001.jpg) **清理**或者从命令行运行 `ant clean` 来清理项目。

这个错误的另一个原因是你实际上引用了一个不正确的视图，比如一个按钮而不是一个文本视图。要解决这个问题，您需要仔细检查您的 Java 代码，并确保您的 id 是正确的。

### 相机误差

相机是任何 AR 应用不可或缺的一部分。如果你仔细想想，它增加了大部分的真实性。相机也是一个稍微不稳定的实现在一些设备上工作良好，但在其他设备上完全失败的部分。我们将查看最常见的 Java 错误，并在 AndroidManifest 部分处理单个清单错误。

#### 无法连接到相机服务

在 Android 上使用相机时，最常见的错误可能是无法连接到相机服务。当您试图访问正在被应用(您自己的或其他)使用或已被一个或多个设备管理员完全禁用的摄像机时，会出现此错误。设备管理员是可以在运行 Froyo 和更高版本的设备中更改最小密码长度和相机使用等内容的应用。您可以通过使用 `android.app.admin` 中的 `DeviceManagerPolicy.getCameraDisabled()` 来检查管理员是否禁用了摄像头。您可以在检查时传递管理员的名称，或者传递 `null` 来检查所有管理员。

如果另一个应用正在使用相机，您将无能为力，但是您可以通过正确释放相机对象来确保您的应用不是导致问题的那个。这个的主代码一般在 `onPause()` 和 `surfaceDestroyed()` 里。您可以在应用中使用其中一种或两种。整本书，我们都在 `onPause()` 发行。两者的代码如下所示:

**清单 5-3。** *释放相机*

```java
@Override
public void surfaceDestroyed(SurfaceHolder holder) {
    if (mCam != null) {
        mCam.stopPreview();
        mCam.setPreviewCallback(null);
        mCam.release();
        mCam = null;
    }
}

@Override
public void onPause() {
    super.onPause();
    if (mCam != null) {
        mCam.stopPreview();
        mCam.setPreviewCallback(null);
        mCam.release();
        mCam = null;
    }
}
```

在前面的代码中，`mCam` 是相机对象。这两种方法中都可能有额外的代码，这取决于您的应用的用途。

#### Camera.setParameters()失败

最常见的错误之一就是 `setParameters()` 的失败。出现这种情况有几个原因，但在大多数情况下，这是因为为预览提供了不正确的宽度或高度。

解决这个问题非常简单。你需要确保你传给 Android 的预览尺寸是受支持的。为了实现这一点，我们在本书的所有示例应用中使用了一个 `getBestPreviewSize()` 方法。该方法如清单 5-4 所示:

**清单 5-4。** *计算最佳预览尺寸*

```java
private Camera.Size getBestPreviewSize(int width, int height, Camera.Parameters parameters) {
    Camera.Size result = null;
    for (Camera.Size size : parameters.getSupportedPreviewSizes()) {
        if (size.width <= width && size.height <= height) {
            if (result == null) {
                result = size;
            } else {
                int resultArea = result.width * result.height;
                int newArea = size.width * size.height;
                if (newArea > resultArea) {
                    result = size;
                }
            }
        }
    }
    return (result);
}
```

要使用它，请执行以下操作:

**清单 5-5。** *调用最佳预览尺寸的计算器*

```java
public void surfaceChanged(SurfaceHolder holder, int format, int width, int height) {
    Camera.Parameters parameters = camera.getParameters();
    Camera.Size size = getBestPreviewSize(width, height, parameters);
    if (size != null) {
        parameters.setPreviewSize(size.width, size.height);
        camera.setParameters(parameters);
        camera.startPreview();
        inPreview = true;
    }
}
```

`surfaceChanged()` 是我们 app 的 `SurfaceHolder.Callback` 部分的一部分。

#### setPreviewDisplay()中的异常

相机的另一个常见问题是在调用 `setPreviewDisplay()` 时出现异常。该方法用于告诉相机哪个表面视图用于实时预览，或者传递 `null` 来移除预览表面。如果向该方法传递了不合适的图面，该方法将引发 `IOException`。

# 修复方法

修复方法是确保传递的 `SurfaceView` 适用于相机。可以按如下方式创建合适的表面视图:

## 清单 5-6。创建适合相机的表面视图

```
SurfaceView previewHolder;

previewHolder = cameraPreview.getHolder();

previewHolder.addCallback(surfaceCallback);

previewHolder.setType(SurfaceHolder.SURFACE_TYPE_PUSH_BUFFERS);
```

我们将 `SurfaceView` 的类型改为 `SURFACE_TYPE_PUSH_BUFFERS`，因为它告诉 Android 它将从其他地方接收位图。因为 surface view 的类型改变后可能不会立即准备好，所以您应该在 `surfaceCallback` 中完成其余的初始化工作。

# AndroidManifest 错误

任何 Android 项目中的一个主要错误来源是 `AndroidManifest.xml`。开发人员经常忘记更新它，或者将某些元素放在错误的部分。

## 安全异常

在使用应用时，您很可能会遇到一些安全异常。如果您看一下 LogCat，您会看到类似这样的内容:

```
04-09 22:44:36.957: E/AndroidRuntime(13347): java.lang.RuntimeException: Unable
to start activity
ComponentInfo{com.paar.ch2/com.paar.ch2.ProAndroidAR2Activity}:
java.lang.SecurityException: Provider gps requires ACCESS_FINE_LOCATION
permission
```

在这种情况下，抛出异常是因为我没有在清单中声明 `android.permission.ACCESS_FINE_LOCATION`，并且试图使用 GPS，这需要许可。

即使您已经声明了权限，但它不在清单的正确部分，您也可能会得到相同的错误。一个常见的问题是当开发者把它放在 `<application>` 或 `<activity>` 元素中时，它应该在根 `<manifest>` 元素中。此外，开发人员报告说，有时即使问题出现在正确的部分，也可以通过将其从 `<application>` 元素之后移到之前来解决。

表 5-1 列出了 AR 应用中的常用权限以及它们允许你做的事情。

![Image](img/t0501.jpg)

在某些设备上，缺少相机权限也可能导致无法连接到相机服务错误。

## <用途——图书馆>

`<uses-library>` 元素放在 Android 清单的 `<application>` 元素中。默认情况下，每个项目中都包含标准的 android 小部件等等。然而，有些库，比如谷歌地图库，需要通过清单的 `<uses-library>` 部分显式包含。地图库是 AR 应用中最常用的一个。您可以将它包含在 `<application>` 元素中，如下所示:

### 清单 5-7。将谷歌地图库添加到您的应用清单中

```
<uses-library android:name="com.google.android.maps" />
```

要包含这个库，您必须以 Google APIs 为目标。在我们所有带有地图的示例应用中，我们的目标是 Android 2.1 的 Google APIs。

## <用途-特性>

虽然严格来说，丢失 `<uses-feature>` 不是一个实际的错误，但最好将它放在你的应用中，因为它被各种发布渠道用来查看你的应用是否能在特定设备上工作。增强现实应用中最常见的两个是:

```
android.hardware.camera
android.hardware.camera.autofocus
```

# 与地图相关的错误

地图是许多 AR 应用的重要组成部分。但是，在使用它们时，会出现一些非常常见的错误。我们来看看他们两个。

## 钥匙

Google Maps API 用于提供本书中的地图，它要求每个应用获得一个调试证书的 API 密钥(Eclipse 在调试时用它来签署应用)和另一个发布证书的 API 密钥(在发布前用它来签署您的 `.apk`)。当从调试切换到生产时，开发人员通常会忘记更改密钥，或者根本忘记添加密钥。在这些情况下，您的地图工作正常，只是没有加载地图切片，并且您会得到一个带有网格的白色背景和一些叠加层(如果有)。

将这两个键作为注释保存在 XML 文件中是一个很好的实践，这样您就不必重复地在线生成它们。列表 5-8 显示了一个例子:

### 清单 5-8。带有两个键的示例地图视图

```
<com.google.android.maps.MapView
android:id="@+id/mapView"
android:layout_width="fill_parent"
android:layout_height="fill_parent"
android:clickable="true"
android:apiKey="0nU9aMfHubxd2LIZ_dht3zDDRBb2IG6T3NrnvUA" />

<!-- Debug Key: 0nU9aMfHubxd2LIZ_dht3zDDRBb2IG6T3NrnvUA-->
<!-- Production Key: 0nU9aMfHubxfPn5-rCLQ9uBWEixm3HLSovWC3hg -->
```

## 不扩展 MapActivity

要在您的应用中使用 Google Maps API，显示地图的活动必须扩展 `com.google.android.maps.MapActivity` 而不是通常的活动。如果不这样做，您将会得到类似如下的错误:

```
04-03 14:40:33.670: E/AndroidRuntime(414): Caused by:
java.lang.IllegalArgumentException: MapViews can only be created inside
instances of MapActivity.
```

要解决这个问题，只需将类声明修改如下:

### 正常活动

```
public class example extends Activity {
```

### 地图活动

```
public class example extends MapActivity {
```

要使用 `MapActivity`，您必须导入它，在清单中声明适当的 `<uses-library>`，并为 SDK 的 Google API 版本构建。

# 调试应用

本节讨论应用的调试。它将解释为了解决应用中的问题，您必须做些什么。

## 日志猫

我们先来看看 LogCat。在 Eclipse 的右上角有两个选项卡:Java 和 Debug。单击调试选项卡。你很可能会看到那里有两列。一个将有控制台和任务标签；另一个只有一个读 LogCat 的标签。如果 LogCat 选项卡不可见，进入**窗口** ![Image](img/U001.jpg) **显示视图** ![Image](img/U001.jpg) **LogCat** 。现在开始调试运行。通过 USB 插入设备后，如果启用了 USB 调试，您应该会在 LogCat 中看到类似图 5-1 的内容。

![Image](img/9781430239451_Fig05-01.jpg)

### 图 5-1。一个 logcat 输出的例子

异常和错误将在 LogCat 中显示为红色块，长度大约为 10-25 行，这取决于具体的问题。大约在中间点，会有一行写着“起因于:……”。在这一行和这之后，你会在你的应用文件中找到导致错误的确切行号。

## 使用相机时的黑白方块

只有一种方法可以解决这样的问题:使用模拟器中的摄像头运行应用。模拟器不支持摄像机或任何其他传感器，除了通过模拟位置的 GPS。当您尝试在模拟器中创建相机预览时，您会看到一个由黑白方块组成的网格，像棋盘一样排列。但是，所有覆盖都应该按预期显示。

# 杂项

有一些错误实际上不属于前面的任何类别。我们将在这个杂项部分讨论它们。

## 无法从 GPS 获得定位

在测试或使用你的应用时，有时你的代码是完美的，但你仍然无法在你的应用中获得 GPS 定位。这可能是由以下任何原因造成的:

*   **你在室内:**GPS 需要一个清晰的天空视野来定位。试着站在开着的门或窗户附近，或者到外面去。

*   **你在外面，但仍然没有定位:**这种情况有时会发生在暴风雨或多云的天气。你唯一的选择是等天气稍微放晴后再试。

*   **天气晴朗时没有 GPS 定位:**这种情况通常发生在你忘记打开手机的 GPS 时。如果某个应用试图在它关闭时使用它，一些设备会自动打开它，但大多数设备都需要用户这样做。另一个简单的检查是打开另一个使用 GPS 的应用。你可以试试谷歌地图，因为它已经预装在几乎所有安卓设备上。如果连这个都不能解决，那么问题可能不在你的应用上。

## 指南针不工作

如今，许多增强现实应用都使用大多数`Android`设备中存在的指南针。指南针有助于导航应用，为观星设计的应用等等。

## 指南针经常会给出不正确的读数

这可能是由于以下原因之一:

*   **指南针靠近金属/磁性物体或强电流:**这些会产生强局部磁场，使硬件产生错误读数。试着转移到一个空旷的地方。

*   **指南针没有校准:**有时候硬件指南针没有校准到某个区域的磁场。在大多数设备中，用力翻转和摇动设备，或者以 8 字形挥动设备，可以重置指南针。

如果您的指南针在尝试了之前给出的解决方案后仍未给出正确的读数，您可能应该将其送到服务中心进行检查，因为您的硬件可能有故障。

### 总结

本章讨论您在编写`AR`应用时可能会遇到的常见错误以及如何解决它们。根据你正在编写的应用的类型，你无疑会面临许多其他逻辑标准 Java 和其他 `Android` 错误，这些错误与应用的 `AR` 部分并不真正相关。讨论你可能面临的每一个可能的错误本身就可以写满一整本书，所以我们在这里只讨论与 `AR` 相关的错误。

在下一章，我们将创建我们的第一个示例应用。