# 十一、安卓外壳

Android 基于 Linux 构建，这意味着当使用 `adb`（Android 的专有命令行工具，允许与设备通信）时，您可以发出常见的 Linux 命令（如 `ls`、`cd`、`whoami` 等）以及几个 Android 操作系统特有的命令。

## 基本设备输入

以下是通过外壳进行基本设备输入的几个例子：

```java
input text "Hello World"
input swipe 50 050 450 100 #coordinates for swipe action
input tap 466 17 #coordinates for tap
service call phone 1 s16 098765432
service call statusbar 1
service call statusbar 2
```

## 系统属性与控制

要求 root 以下内容在所有其他活动之上显示引导映像。这不会阻止活动在动画后面的前景中运行。

```java
/system/bin/bootanimation
```

通过 `svc` 命令控制系统属性（需要 root）：

```java
svc -l
svc bluetooth enable/ disable
svc wifi enable/ disable
svc nfc enable/ disable
svc data enable/ disable
svc power reboot
svc power shutdown
svc power stayon true #[true|false|usb|ac|wireless]
svc usb getFunctions [function] #Possible values of [function] are any of 'mtp', 'ptp', 'rndis', 'midi'
```

## 屏幕操作

`screencap` 命令拍摄屏幕照片并保存到设备上的某个位置。类似地，`screenrecord` 命令记录最多 3 分钟的屏幕，并保存到磁盘：

```java
screencap -p /sdcard/screen.png
screenrecord /sdcard/MyVideo.mp4
```

## 进程管理

列出所有正在运行的进程：

```java
top
top | grep chrome
```

## 应用管理

在设备上安装应用，需要 root。`-g` 权限在没有用户交互的情况下接受所有运行时权限（这个选项在 Android 6.0 之前不存在，运行时权限也不存在）。

```java
pm install -g /data/local/tmp/one.apk
```

通过 Monkey 测试工具（一个 UI fuzzer）启动一个应用。将数字 1 替换为随机触摸输入的次数，作为测试的一部分：

```java
monkey -p com.android.chrome 1
```

如果您知道活动名称，您可以使用活动管理器启动应用：

```java
am start -n com.android.chrome/com.google.android.apps.chrome.Main
```

## 设备信息与输入设备

返回设备上可用的输入设备列表。这可以包括音频按钮、电源按钮、触摸屏、指纹读取器和鼠标。

```java
uinput-fpc - Finger print sensor
fts - screen
gpio-keys - volume button
qpnp_pon - volume / power buttons
ls /dev/input/ -l
lsof | grep input/event
# or get the name of the inputs and see when an event occurs on that input
getevent -l
# Return feedback if an input is in use. Useful for identifying if the screen is in use.
cat /dev/input/event2
# Send an event to one of these inputs. For example on my device the below sets the volume to 0.
sendevent /dev/input/event0 0 0 0
```

以下返回制造商、设备名称、版本、名称和日期，以及用户和释放键：

```java
getprop ro.build.fingerprint # i.e. google/blueline/blueline:9/PQ3A.190605.003/5524043:user/release-keys
# Returns the kernel version
uname -a
# Also returns the kernel version as well as the device architecture.
cat /proc/version
```

## 文件系统与内存访问

访问应用的内存（需要 root 用户）：

```java
#As Root access the locations used by applications as their internal storage.
cd /data/user/0
# For example accessing the saved offline pages in Chrome and storing it in the data/local/tmp directory for it to be pulled off device later.
su
cd /data/user/0
cd com.android.chrome/cache/Offline Pages/archives
cp 91-a05c-b3f3384516f4.mhtml /data/local/tmp/page.mhtml
chmod 777 /data/local/tmp/page.mhtml
```

以 root 身份读写挂载一个文件系统。在老设备上这可以用来设置系统应用目录读写。

```java
busybox mount -o remount,rw /system
```

## 系统信息与服务

中断允许接口设备与处理器通信：

```java
cat /proc/interrupts | grep volume
```

`dumpsys` 提供系统服务信息：

```java
dumpsys -l
dumpsys input
dumpsys meminfo
service call procstats 1
```

重启设备。应用需要 `android.permission.REBOOT` 权限或成为 root：

```java
/system/bin/reboot
reboot
svc power reboot
svc power shutdown
```

## 以编程方式运行命令

使用 `Runtime` 类，可以以编程方式运行 shell 命令。如果命令要求的权限级别高于应用所拥有的权限级别，命令将会失败，例如，试图在没有 `android.permission.REBOOT` 权限的情况下重新启动设备。

运行单个命令：

```java
String filesLocation = getApplicationContext().getDataDir().getAbsolutePath();

try {
    Runtime.getRuntime().exec("touch "+filesLocation+"/test.txt");
} catch (IOException e) {
    e.printStackTrace();
}
```