# 十二、附录 A：使用 Android 开发环境

谷歌向开发者提供 Android SDK，允许他们为 Android 平台创建应用。SDK 包含创建可部署到 Android 设备的应用所需的所有工具和库。谷歌还提供 Android 原生开发套件(NDK)。NDK 用于创建比 Java 代码执行效率更高的本地代码库。这对于某些应用(如游戏)非常重要。本附录将介绍设置 Android SDK、Eclipse IDE 和 Android NDK 的过程，然后构建一个示例应用。

## 设置 Android SDK 和 Eclipse

Google 在一个预配置的下载中提供了他们的 SDK 和 Eclipse IDE。在撰写本文时，这可以在`http://developer.android.com/sdk/index.html`找到。

这些软件包和软件版本相当频繁地更新。您可以在以下网址找到该软件包的最新安装说明：[`developer.android.com/sdk/installing/bundle.html`](http://developer.android.com/sdk/installing/bundle.html)。

一旦安装了这个包，就该尝试构建一个 Java 应用了。构建 Java 应用的过程是使用 NDK 构建应用的基础。谷歌在这里提供了构建你的第一个基于 Android SDK 的应用的最新说明：`http://developer.android.com/training/basics/firstapp/index.html`。

## 安装安卓 NDK

Android NDK 是一套独立的库和命令行工具，可以从 Android SDK 单独下载。可从`http://developer.android.com/tools/sdk/ndk/index.html`下载适合您平台的 NDK 版本。

下载完 NDK 的压缩包后，应该将其解压缩到计算机上合适的文件夹中。

一旦我们安装了 NDK，我们需要让 Eclipse 知道 NDK 文件夹在我们计算机上的位置。我们可以通过选择窗口(OS X 上的应用)➤首选项选项来启动首选项对话框。打开首选项对话框后，我们可以通过浏览 Android ➤ NDK 来设置 NDK 位置，然后设置 NDK 位置字段。

## 构建原生应用

在我们可以构建一个示例本机应用之前，我们需要在 Eclipse 中创建一个项目来保存代码。

1.  When we first run Eclipse, we will be shown the welcome screen as in Figure A-1.

    ![9781430258308_App-01.jpg](img/9781430258308_App-01.jpg)

    图 A-1 。月食欢迎屏幕

2.  We then create a new project by Selecting File ➤ New ➤ Project. This will show the New Project dialog which we see in Figure A-2.

    ![9781430258308_App-02.jpg](img/9781430258308_App-02.jpg)

    图 A-2 。“新建项目”对话框

3.  After clicking Next, we will be presented with the New Android Application dialog. Figure A-3 shows this dialog with the Application Name, Project Name, and Package Name fields all set. We also set the Minimum Required SDK field to API 9 and the Theme to None.

    ![9781430258308_App-03.jpg](img/9781430258308_App-03.jpg)

    图 A-3 。新的 Android 应用对话框

4.  单击“下一步”后，我们将看到“配置项目”对话框。在这个对话框中，我们应该取消选中创建自定义启动器图标和创建活动图标。最后，我们单击“完成”。

我们现在有了一个基本的 Android SDK 应用。在我们与 NDK 合作之前，我们必须让 NDK 支持这个项目。要做到这一点，右键单击项目名称，然后选择 Android 工具➤添加本地支持。显示的对话框将包含一个库名:保留默认值并单击 Finish。

此时，我们将能够右键单击项目名称并选择 Build Project 来让 Android 构建默认代码。

此时，让我们将 Android NDK 的`samples`目录下的`native-activity`样本中的`main.c`内容复制到`Native-Sample.cpp`中。

### 列出 A-1。Android.mk

列出 A-1 包含我们需要放入你的`Android.mk`文件中的内容。这个文件可以在`jni`文件夹中找到。

```cpp
LOCAL_PATH := $(call my-dir)

include $(CLEAR_VARS)

LOCAL_MODULE    := native-activity
LOCAL_SRC_FILES := Native-Sample.cpp
LOCAL_LDLIBS    := -llog -landroid -lEGL -lGLESv1_CM
LOCAL_STATIC_LIBRARIES := android_native_app_glue

include $(BUILD_SHARED_LIBRARY)

$(call import-module,android/native_app_glue)
```

### 清单 A-2。申请. mk

您还需要在`jni`文件夹中创建一个`Application.mk`文件，其单行显示在清单 A-2 中。

```cpp
APP_PLATFORM := android-9
```

### 清单 A-3。AndroidManifest.xml

最后，`AndroidManifest.xml`文件应该包含来自清单 A-3 的内容。

```cpp
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.begingamecode.native_sample"
    android:versionCode="1"
    android:versionName="1.0" >

    <uses-sdk
        android:minSdkVersion="9"
        android:targetSdkVersion="17" />

    <application
        android:allowBackup="true"
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme" >

        <activity
            android:label="@string/app_name"
            android:configChanges="orientation|keyboardHidden"
            android:name="android.app.NativeActivity">
                <!-- Tell NativeActivity the name of or .so -->
                <meta-data
                    android:name="android.app.lib_name"
                    android:value="native-activity"/>
                <intent-filter>
                    <action android:name="android.intent.action.MAIN"/>
                    <category android:name="android.intent.category.LAUNCHER"/>
                </intent-filter>
        </activity>
    </application>
</manifest>
```

完成所有配置后，我们现在可以右键单击项目并选择`Run As` ➤ `Android Application`，让应用在您选择的设备或仿真器上运行。