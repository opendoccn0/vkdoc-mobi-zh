# 七、读取传感器数据

Android 设备使用众多传感器从我们周围的物理世界读取数据，如加速度计、陀螺仪和磁力计。在本章中，我们将学习如何使用 Android SDK 和 Ketai 库从我们的处理草图中访问这些数据。

## Android 设备中的传感器

如今，从智能手机到活动追踪器，几乎所有移动设备都配备了各种硬件传感器来捕捉设备的移动、环境和位置数据(以及我们自己的数据)。Android 设备通常包含加速度计、陀螺仪、磁力计和位置传感器。这些传感器让我们能够以多种方式访问大量信息，用于处理草图，从控制屏幕上图形元素的行为和创建不限于触摸手势的用户界面，到推断和可视化我们自己的运动模式。

让我们从安卓手机、平板电脑或手表上最典型的传感器开始(查看谷歌官方开发者指南了解更多细节: [`https://developer.android.com/guide/topics/sensors/sensors_overview.html`](https://developer.android.com/guide/topics/sensors/sensors_overview.html) )。

### 加速计

加速度传感器能够测量沿三个坐标轴的加速度，如图 7-1 所示。加速度是以米/秒 <sup>2</sup> 来衡量的，而 Android 将重力产生的加速度也包括在内。加速度数据有许多用途；例如，它可以是确定空间方向的基础，也可以帮助检测突然的运动，如冲击或振动。

![A432415_1_En_7_Fig1_HTML.jpg](img/A432415_1_En_7_Fig1_HTML.jpg)

图 7-1。

Physical axes that Android uses to describe acceleration and other sensor data

### 陀螺仪

陀螺仪测量设备的角速度；即围绕图 7-1 中加速度计传感器定义的相同三个轴的旋转速率(弧度/秒)。虽然它与加速度计相似，都可以用来确定器件的方位，但陀螺仪可以检测旋转，而加速度计则不能。因此，当我们需要测量旋转运动时，陀螺仪非常有用，例如旋转、转动等。

### 磁力计

磁力计是一种测量地磁场强度和方向的传感器——也使用图 7-1 中描述的坐标系——通过以μT(微特斯拉)为单位提供沿每个轴的磁场的原始分量。这种传感器的一个典型应用(我们将在下一章详细讨论)是使用指南针来显示设备相对于磁北的角度。

### 位置

这不是一个实际的传感器，而是从不同来源(全球定位系统，或 GPS，cell-ID 和 Wi-Fi)收集的数据的组合，使我们能够以不同的分辨率水平(粗略或精细)确定设备的地理位置(纬度/经度)。GPS 数据是从环绕地球运行的卫星网络中获得的，在开阔的天空下( [`http://www.gps.gov/systems/gps/performance/accuracy/`](http://www.gps.gov/systems/gps/performance/accuracy/) )精度约为 4.9 米(16 英尺)。从蜂窝塔或 Wi-Fi 接入点 id 获得的位置信息准确度低得多(在 5，300 英尺和 1 英里之间)，但由于它是被动工作的，与 GPS 进行的主动定位相比，它消耗的能量非常少。

## 从处理中访问传感器

Processing 语言没有专门的函数来读取传感器数据，但是有两种简单的方法可以从我们的代码中访问这些数据。第一种是依赖 Android API，我们可以通过导入所有相关的 Android 包从处理中调用它，就像我们在第四章中从外部存储器读取文件一样。第二种方法是使用贡献的库，它扩展了 Android 模式的功能。我们将学习访问传感器数据的两种方式，从使用草图中的 Android SDK 开始。

### 创建传感器管理器

使用 Android sensor API 的第一步是获取包含草图的应用的“上下文”。我们可以把这个上下文看作是一个接口，允许我们访问关于我们的应用的有用信息。例如，一旦我们获得了上下文，我们就可以从中创建一个传感器管理器。该经理将在草图中创建我们需要的任何传感器。

让我们看一个读取加速度计数据的具体例子。我们将传感器管理器的初始化放在`setup()`函数中，如清单 7-1 所示，其中我们还为加速度计创建了传感器对象。

```java
import android.content.Context;
import android.hardware.Sensor;
import android.hardware.SensorManager;

Context context;
SensorManager manager;
Sensor sensor;

void setup() {
  fullScreen();  
  context = getContext();
  manager = (SensorManager)context.getSystemService(Context.SENSOR_SERVICE);
  sensor = manager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);
}

void draw() {
}

Listing 7-1.Accessing the Accelerometer
```

在这段代码中，我们必须从 Android SDK 导入几个包来访问`Context`、`SensorManager`和`Sensor`类。

### 添加传感器监听器

在下一步中(清单 7-2 ，我们添加一个监听器对象，通知草图传感器有新数据可用。我们通过实现两个方法`onSensorChanged()`和`onAccuracyChanged()`，从 Android API 的基类`SensorEventListener`中派生出特定于我们的草图的监听器类。前者在新数据可用时调用，后者在传感器的精度改变时调用。一旦我们获得了 listener 类的实例，我们必须向管理器注册它，这样它就可以生成数据了。

```java
import android.content.Context;
import android.hardware.Sensor;
import android.hardware.SensorManager;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;

Context context;
SensorManager manager;
Sensor sensor;
AccelerometerListener listener;

void setup() {
  fullScreen();  
  context = getActivity();
  manager = (SensorManager)context.getSystemService(Context.SENSOR_SERVICE);
  sensor = manager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);
  listener = new AccelerometerListener();
  manager.registerListener(listener, sensor,
                           SensorManager.SENSOR_DELAY_NORMAL);
}

void draw() {
}

class AccelerometerListener implements SensorEventListener {
  public void onSensorChanged(SensorEvent event) {
  }
  public void onAccuracyChanged(Sensor sensor, int accuracy) {
  }
}

Listing 7-2.Creating a Listener
```

您可能已经注意到监听器注册中的`SensorManager.SENSOR_DELAY_NORMAL`参数。此参数设置传感器用新数据更新的速率。更快的速率意味着更高的响应速度，但也意味着更多的电池消耗。默认的`SENSOR_DELAY_NORMAL`为屏幕方向变化设置足够快的速率，而`SENSOR_DELAY_GAME`和`SENSOR_DELAY_UI`分别适用于游戏和用户界面。最后，`SENSOR_DELAY_FASTEST`让我们尽可能快地获得传感器数据。

### 从传感器读取数据

正如我们刚才提到的，事件监听器有两个方法，`onSensorChanged()`和`onAccuracyChanged()`。我们只需要用`onSensorChanged()`从传感器上获取数据。对于加速度计，数据由三个浮点数组成，代表器件沿 x、y 和 z 轴的加速度。

在清单 7-3 中，我们简单地将这些值打印到屏幕上。我们可以验证，如果我们将手机平放在桌子上，屏幕朝上，我们应该会看到 9.81 m/s 的 Z 加速度 <sup>2</sup> (实际加速度会在该值附近波动，因为加速度计数据有噪声)，这对应于重力加速度。

```java
import android.content.Context;
import android.hardware.Sensor;
import android.hardware.SensorManager;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;

Context context;
SensorManager manager;
Sensor sensor;
AccelerometerListener listener;
float ax, ay, az;

void setup() {
  fullScreen();  
  context = getContext();
  manager = (SensorManager)context.getSystemService(Context.SENSOR_SERVICE);
  sensor = manager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);
  listener = new AccelerometerListener();
  manager.registerListener(listener, sensor,
                           SensorManager.SENSOR_DELAY_NORMAL);

  textFont(createFont("SansSerif", displayDensity * 24));
  textAlign(CENTER, CENTER);
}

void draw() {
  background(157);
  text("X: " + ax + "\n" + "Y: " + ay + "\n" + "Z: " + az, width/2, height/2);
}

public void resume() {
  if (manager != null) {
    manager.registerListener(listener, sensor,
                             SensorManager.SENSOR_DELAY_NORMAL);
  }
}

public void pause() {
  if (manager != null) {
    manager.unregisterListener(listener);
  }
}
class AccelerometerListener implements SensorEventListener {
  public void onSensorChanged(SensorEvent event) {
    ax = event.values[0];
    ay = event.values[1];
    az = event.values[2];
  }
  public void onAccuracyChanged(Sensor sensor, int accuracy) {
  }
}
```

Listing 7-3. Reading the Accelerometer

此外，我们在草图暂停时注销监听器，在草图恢复时重新注册。图 7-2 显示了我们第一个传感器草图的输出，这只是 X、Y 和 Z 加速度值的打印输出。

![A432415_1_En_7_Fig2_HTML.jpg](img/A432415_1_En_7_Fig2_HTML.jpg)
图 7-2. Output of the accelerometer sensor example

作为使用传感器的最佳实践，我们应该在草图的活动暂停时取消注册关联的侦听器，以减少电池使用，然后在活动恢复时再次注册它。

### 来自其他传感器的读数

我们在前面的例子中放在一起的结构可以重复使用，对于其他类型的传感器几乎没有变化。例如，如果我们想使用陀螺仪读取每个轴的旋转角度，我们需要做的就是请求一个`TYPE_GYROSCOPE`传感器，如清单 7-4 所示。

```java
import android.content.Context;
import android.hardware.Sensor;
import android.hardware.SensorManager;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;

Context context;
SensorManager manager;
Sensor sensor;
GyroscopeListener listener;
float rx, ry, rz;

void setup() {
  fullScreen();  
  context = getContext();
  manager = (SensorManager)context.getSystemService(Context.SENSOR_SERVICE);
  sensor = manager.getDefaultSensor(Sensor.TYPE_GYROSCOPE);
  listener = new GyroscopeListener();
  manager.registerListener(listener, sensor,
                           SensorManager.SENSOR_DELAY_NORMAL);

  textFont(createFont("SansSerif", displayDensity * 24));
  textAlign(CENTER, CENTER);
}

void draw() {
  background(157);
  text("X: " + rx + "\n" + "Y: " + ry + "\n" + "Z: " + rz, width/2, height/2);
}

public void resume() {
  if (manager != null) {
    manager.registerListener(listener, sensor,
                             SensorManager.SENSOR_DELAY_NORMAL);
  }
}

public void pause() {
  if (manager != null) {
    manager.unregisterListener(listener);
  }
}

class GyroscopeListener implements SensorEventListener {
  public void onSensorChanged(SensorEvent event) {
    rx = event.values[0];
    ry = event.values[1];
    rz = event.values[2];    
  }
  public void onAccuracyChanged(Sensor sensor, int accuracy) {
  }
}
```

Listing 7-4. Reading the Gyroscope

## 科泰图书馆

我们已经学会了从草图中直接调用 Android API 来访问传感器数据。这种方法的优点是我们可以随时访问 Android API，但缺点是我们需要额外的代码来创建传感器管理器和监听器。这些额外的代码没有遵循处理 API 的约定，因此新用户可能很难理解。

我们不得不使用 Android 传感器 API，因为 Android 的处理不包括一个。然而，我们可以通过使用贡献的库为处理添加新的功能。正如我们在第一章中看到的，贡献库是封装了不属于处理核心的额外函数和类的模块。我们可以将这些库导入到草图中，以使用它们的特性和功能。事实证明，有一个旨在以简化、类似处理的方式使用 Android 传感器的库。它被称为科泰( `http://ketai.org/` )，由丹尼尔·索特和耶稣·杜兰创造。

### 安装科泰

贡献库，比如 Ketai，可以使用贡献管理器(Contributions Manager，或 `CM`)轻松地安装在进程中。要打开 `CM`，我们进入草图菜单，然后选择“导入库|添加库…”我们已经使用 `CM` 来安装 Android 模式，但它也是安装库、工具和示例的主界面。

打开 `CM` 后，我们选择 `Libraries` 选项卡；在那里，我们可以通过向下滚动列表或按名称搜索来搜索感兴趣的库。一旦我们找到了 Ketai 的条目，我们需要做的就是点击 `Install` 按钮(图 7-3 )。

![A432415_1_En_7_Fig3_HTML.jpg](img/A432415_1_En_7_Fig3_HTML.jpg)

图 7-3。Installing the Ketai library through the Contributions Manager

### 使用 Ketai

Ketai 库为我们的 Android 设备中的传感器提供了一个简单的接口，遵循核心处理 API 的风格。Ketai 需要一些初始化代码来导入库并创建 `KetaiSensor` 对象，但是读取传感器值非常容易。我们只需要在我们的草图中添加一个“事件处理程序”函数，每当有来自传感器的新值时就会调用这个函数（类似于内置的 `mousePressed()` 或 `touchMoved()` 函数的工作方式）。

清单 7-5 中展示了一个简单的草图，它读取加速度计并将数值显示为文本，就像我们在清单 7-3 中所做的那样。其输出如图 7-4 所示。

![A432415_1_En_7_Fig4_HTML.jpg](img/A432415_1_En_7_Fig4_HTML.jpg)

图 7-4。Output of Ketai accelerometer example

```java
import ketai.sensors.*;

KetaiSensor sensor;
float accelerometerX, accelerometerY, accelerometerZ;

void setup() {
  fullScreen();  
  sensor = new KetaiSensor(this);
  sensor.start();
  textAlign(CENTER, CENTER);
  textSize(displayDensity * 36);
}

void draw() {
  background(78, 93, 75);
  text("Accelerometer: \n" +
    "x: " + nfp(accelerometerX, 1, 3) + "\n" +
    "y: " + nfp(accelerometerY, 1, 3) + "\n" +
    "z: " + nfp(accelerometerZ, 1, 3), 0, 0, width, height);
}

void onAccelerometerEvent(float x, float y, float z) {
  accelerometerX = x;
  accelerometerY = y;
  accelerometerZ = z;
}

Listing 7-5. Reading the Accelerometer with Ketai
```

来自其他传感器的数据以同样的方式被访问；我们只需要添加一个不同的事件处理程序。例如，为了读取陀螺仪的值，我们使用 `onGyroscopeEvent`（列表 7-6）。

```java
import ketai.sensors.*;

KetaiSensor sensor;
float rotationX, rotationY, rotationZ;

void setup() {
 fullScreen();
  sensor = new KetaiSensor(this);
  sensor.start();
  textAlign(CENTER, CENTER);
  textSize(displayDensity * 24);
}

void draw() {
  background(78, 93, 75);
  text("Gyroscope: \n" +
    "x: " + nfp(rotationX, 1, 3) + "\n" +
    "y: " + nfp(rotationY, 1, 3) + "\n" +
    "z: " + nfp(rotationZ, 1, 3), 0, 0, width, height);
}

void onGyroscopeEvent(float x, float y, float z) {
  rotationX = x;
  rotationY = y;
  rotationZ = z;
}

Listing 7-6. Reading the Gyroscope with Ketai
```

### Ketai 中的事件处理程序

对于 Ketai，我们通过添加相应的事件处理函数来指示要读取哪些传感器数据。这里显示了一些 Ketai 支持的处理程序，完整的列表可以在库的参考（[`http://ketai.org/reference/sensors`](http://ketai.org/reference/sensors)）中找到。Daniel Sauter 的《Android 快速开发》，可以在 [`https://www.mobileprocessing.org`](https://www.mobileprocessing.org) 在线获得，也是了解科泰所有细节的好资源。

*   `void onSensorEvent(SensorEvent e)`: 这个处理程序返回一个“原始的”Android sensor 事件对象，它包含描述事件的所有相关信息，包括类型、值等等。这个 `SensorEvent` 类在官方 Android 参考中有完整的文档，在这里可以找到：[`https://developer.android.com/reference/android/hardware/SensorEvent.html`](https://developer.android.com/reference/android/hardware/SensorEvent.html)

*   `void onAccelerometerEvent(float x, float y, float z, long a, int b)`: 我们接收加速度计数据，`x, y, z` 为沿三个轴的加速度，单位为米/秒 <sup>2</sup>，`a` 为事件的时间戳（单位为纳秒），`b` 为当前的精度水平。

*   `void onAccelerometerEvent(float x, float y, float z)`: 与之前相同，但没有给出时间戳或精确度

*   `void onGyroscopeEvent(float x, float y, float z, long a, int b)`: 提供 `x, y, z` 弧度/秒的角速度，事件时间戳 `a`，精度等级 `b`

*   `void onGyroscopeEvent(float x, float y, float z)`: 仅角速度

*   `void onPressureEvent(float p)`: 当前环境压力 `p`，单位为百帕（hPa）

*   `void onTemperatureEvent(float t)`: 当前温度 `t`，单位为摄氏度

我们可以通过添加所有需要的事件处理程序来同时使用几个传感器。然而，设备可能不包括特定的传感器。为了正确处理这种情况，我们可以使用 `KetaiSensor` 中的 `isXXXAvailable()` 函数来检查任何支持的传感器的可用性。让我们将前面的例子合并到一个草图中，该草图读取并显示加速度计和陀螺仪数据，但前提是器件具有这些传感器。一般来说，几乎所有的 Android 手机都配有加速度计，但更便宜的入门级设备往往没有陀螺仪。

清单 7-7 包括 `setup()` 函数中的传感器可用性代码，并使用长度代表传感器值大小的条图形显示加速度计和陀螺仪值（图 7-5）。它的灵感来自 Tiago Martins 创造的一个更全面的例子，他还写了几个其他草图来说明传感器在处理中的使用（[`https://github.com/tms-martins/processing-androidExamples`](https://github.com/tms-martins/processing-androidExamples)）。

![A432415_1_En_7_Fig5_HTML.jpg](img/A432415_1_En_7_Fig5_HTML.jpg)

图 7-5。Showing values from the accelerometer and the gyroscope

# 使用Ketai库检测传感器

```java
import ketai.sensors.*;

KetaiSensor sensor;
boolean hasAccel = false;
boolean hasGyro = false;
PVector dataAccel = new PVector();
PVector dataGyro = new PVector();

void setup() {
  fullScreen();  
  sensor = new KetaiSensor(this);
  sensor.start();

  if (sensor.isAccelerometerAvailable()) {
    hasAccel = true;
    println("Device has accelerometer");
  }
  if (sensor.isGyroscopeAvailable()) {
    hasGyro = true;
    println("Device has gyroscope");
  }  

  noStroke();
}

void draw() {
  background(255);
  float h = height/6;
  float y = 0;
  translate(width/2, 0);
  if (hasAccel) {
    fill(#C63030);
    rect(0, y, map(dataAccel.x, -10, +10, -width/2, +width/2), h);
    y += h;
    rect(0, y, map(dataAccel.y, -10, +10, -width/2, +width/2), h);
    y += h;
    rect(0, y, map(dataAccel.z, -10, +10, -width/2, +width/2), h);
    y += h;
  }
  if (hasGyro) {
    fill(#30C652);
    rect(0, y, map(dataGyro.x, -10, +10, -width/2, +width/2), h);
    y += h;
    rect(0, y, map(dataGyro.y, -10, +10, -width/2, +width/2), h);
    y += h;
    rect(0, y, map(dataGyro.z, -10, +10, -width/2, +width/2), h);
  }  
}

void onAccelerometerEvent(float x, float y, float z) {
  dataAccel.set(x, y, z);
}

void onGyroscopeEvent(float x, float y, float z) {
  dataGyro.set(x, y, z);
}
```

Listing 7-7. Checking Sensor Availability with Ketai

## 摘要

本章为我们在加工草图中使用传感器数据奠定了基础，无论是通过 Android API 还是通过 Ketai 库。在接下来的章节中，我们将基于这些技术来创建由设备的移动或位置驱动的图形和交互。