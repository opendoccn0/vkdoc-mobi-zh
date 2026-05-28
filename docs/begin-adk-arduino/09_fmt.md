# 九、让东西动起来

业余电子爱好最有趣的方面之一可能是制造机器人或让你的项目移动。根据使用情况，有许多方法可以实现一般的移动。推动项目的一种常见方式是通过`马达`。马达被称为`致动器`，因为它们作用于某物，而不是像传感器那样感知某物。不同种类的马达提供不同程度的运动自由度和动力。三种最常见的电机是 DC 电机、伺服电机和步进电机(见图 9-1 )。

`DC 汽车`是靠直流电(DC)运行的电动机，主要用于遥控车等玩具。它们提供轴的连续旋转，轴可以连接到齿轮以实现不同的动力传输。它们没有位置反馈，这意味着你不能确定电机转动了多少度。

例如，伺服系统通常用于机器人移动手臂或腿的关节。它们的旋转大多被限制在一定的度数范围内。大多数伺服系统不提供连续旋转，仅支持 180 度范围内的运动。然而，有特殊的伺服能够旋转 360 度，甚至有黑客的限制伺服压制他们的 180 度限制。伺服系统具有位置反馈，这使得通过发送特定信号将它们设置到某个位置成为可能。

`步进电机`主要用于扫描仪或打印机中的精密机器运动。它们提供带有精确位置反馈的全旋转。当齿轮或传送带连接到步进电机上时，它们可以移动到准确的位置。

由于步进电机项目不像 DC 电机项目和伺服项目那样受欢迎，所以在本章中我将只描述后者。不过，如果你想试试步进电机，你可以在 Arduino 网站的`arduino.cc/hu/Tutorial/StepperUnipolar`和`arduino.cc/en/Tutorial/MotorKnob`找到一些教程。

![images](img/9781430241973_Fig09-01.jpg)

**图 9-1。**电机(DC 电机、伺服电机、步进电机)

### 项目 10:控制伺服系统

伺服系统非常适合控制有限的运动。为了控制一个伺服系统，你需要通过你的 ADK 板的数字引脚发送不同的波形给伺服系统。为了定义您的伺服系统应该向哪个方向移动，您将编写一个利用您设备的加速度传感器的 Android 应用。因此，当你沿着 x 轴的某个方向倾斜你的设备时，你的伺服系统也会反映相对运动。

设备的`加速度计`实际上做的是测量施加到设备上的加速度。加速度是相对于一组轴的速度变化率。重力影响测得的加速度。当 Android 设备放在桌子上时，不会测量到加速度。当沿设备的一个轴倾斜设备时，沿该轴的加速度发生变化。(参见图 9-2 )。

![images](img/9781430241973_Fig09-02.jpg)

**图 9-2。**设备轴概述(谷歌公司的图像财产，在知识共享 2.5 下，`developer.android.com/reference/android/hardware/SensorEvent.html`)

#### 零件

幸运的是，伺服系统不需要复杂的电路或额外的部件。它们只有一条数据线接收波形脉冲，以将伺服设置在正确的位置。所以除了一个伺服系统，你只需要你的 ADK 板和一些电线(如图 9-3 所示)。

*   ADK 板
*   servo
*   Some wires

![images](img/9781430241973_Fig09-03.jpg)

**图 9-3。**项目 10 部分(ADK 板、电线、伺服)

##### ADK 董事会

在之前的项目中，您必须生成波形，您将使用 ADK 板的一个数字引脚。ADK 板将向伺服系统发送电脉冲。这些脉冲的宽度负责将伺服设置到特定的位置。为了产生必要的波形，您可以通过在定义的时间周期内将数字引脚设置为交替的`HIGH` / `LOW`信号来自行实现逻辑，也可以使用 Arduino `Servo`库，稍后将详细介绍。

##### 伺服

如前所述，伺服机构是一种马达，在很大程度上只能在预定范围内转动其轴。业余爱好伺服的范围通常是 180 度。当内部齿轮到达预定位置时，通过阻止内部齿轮机械地实现限制。你可以在网上找到黑客来摆脱这种阻碍，但你必须打开你的伺服来打破这种阻碍，然后做一些焊接。获得更多旋转自由度的另一种可能性是使用特殊的 360 度伺服系统。这些往往有点贵，这就是为什么黑客的低预算 180 度伺服似乎是一个很好的选择，对一些人来说。无论如何，在大多数情况下，你不会需要一个完整的旋转伺服大多数项目。在这些情况下，你最好使用 DC 电机或步进电机。

那么伺服系统是如何工作的呢？基本上，伺服系统只是一个电动机，它将其动力传递给一组齿轮，这些齿轮可以在预定义的角度范围内转动轴。旋转轴的范围受到机械限制。集成电路与电位计相结合，接收发送到伺服机构的波形脉冲，并确定伺服机构必须设置的角度。通常的业余爱好伺服系统用频率为 50Hz 的脉冲操作，这描述了大约 20 毫秒的信号周期。信号设置为`HIGH`的时间量指定了伺服角度。根据伺服行业标准，信号必须设置为`HIGH`1 ms，然后在剩余时间内设置为`LOW`，以将伺服移动到其最左边的位置。要将伺服移动到最右边的位置，必须将信号设置为`HIGH`2 ms，然后在剩余时间内设置为`LOW`。(参见图 9-4 。)注意，这些信号时间是缺省值，并且实际上它们可能因伺服机构而异，因此对于左侧位置，这些值可能更低，而对于右侧位置，这些值可能更高。在某些情况下，你甚至不需要坚持 20 毫秒的时间，所以即使这样也可以定义为更短。一般来说，您应该首先坚持使用默认值，只有在遇到问题时才更改这些值。

![images](img/9781430241973_Fig09-04.jpg)

**图 9-4。**伺服控制信号波形(上:最左位置，下:最右位置)

对于不同的使用情况，伺服系统有许多不同的外形规格(图 9-5 )。在业余爱好电子产品中，你会发现模型飞机或机器人的小型伺服系统。这些伺服系统可以区分大小和速度，但它们通常很小，很容易安装。

![images](img/9781430241973_Fig09-05.jpg)

**图 9-5。**不同的伺服外形尺寸

大多数伺服系统都有不同的驱动轴附件，所以你可以用它们作为机器人的关节或控制模型飞机或轮船的方向舵。(参见图 9-6 )。

![images](img/9781430241973_Fig09-06.jpg)

**图 9-6。**伺服驱动轴附件

因为你不需要一个特殊的电路来控制一个伺服系统，如果你有一个能够产生所需波形的微控制器，连接一个伺服系统是非常简单的。一个伺服系统有三根电线与之相连。通常它们以某种方式着色。红线是 Vin，它连接到+5V。但是，您应该阅读数据手册，看看您的伺服系统是否有不同的输入电压额定值。黑线必须接地(GND)。最后一根线是数据线，通常为橙色、黄色或白色。这是连接微控制器数字输出引脚的地方。它用于将脉冲传输到伺服系统，伺服系统进而移动到所需的位置。

#### 设置

由于你不必为这个项目建立一个特殊的电路，你可以直接连接你的伺服到你的 ADK 板。如前所述，将红线连接到+5V，黑线连接到 GND，橙线、黄线或白线连接到数字引脚 2。伺服系统通常带有母连接器，所以你要么直接将电线连接到连接器，要么在中间使用公对公连接器。(参见图 9-7 )。

![images](img/9781430241973_Fig09-07.jpg)

**图 9-7。**项目 10 设置

#### 软件

为了控制伺服系统，您将编写一个 Android 应用，请求更新其加速度计传感器在 x 轴上的当前倾斜度。当你向左或向右倾斜你的设备时，你将把产生的方向更新发送到 ADK 板。Arduino 草图接收新的倾斜值，并向伺服系统发送相应的定位脉冲。

##### Arduino 草图

Arduino 草图负责接收加速度计数据，并将伺服设置到正确的位置。你有两种可能做那件事。您可以实现自己的方法来创建想要发送到伺服系统的波形，也可以使用 Arduino IDE 附带的`Servo`库。就个人而言，我更喜欢使用库，因为它更精确，但是我将在这里向您展示这两种方法。您可以决定哪种解决方案更符合您的需求。

###### 手动波形生成

第一种方法是自己实现波形生成。先看看完整的清单 9-1 。

**清单 9-1。**项目 10: Arduino 草图(自定义波形实现)

```
#include <Max3421e.h>
#include <Usb.h>
#include <AndroidAccessory.h>

#define COMMAND_SERVO 0x7
#define SERVO_ID_1 0x1
#define SERVO_ID_1_PIN 2

int highSignalTime;
float microSecondsPerDegree;

// default boundaries, change them for your specific servo
```

# 用伺服库产生波形

如您所见，实现波形生成并不特别困难，但是如果您使用 Arduino IDE 附带的 `Servo` 库，它会变得更加容易。清单 9-2 显示了使用 `Servo` 库重写的草图。

清单 9-2。项目 10: Arduino 草图(使用伺服库)

```cpp
#include <Max3421e.h>
#include <Usb.h>
#include <AndroidAccessory.h>
#include <Servo.h>

#define COMMAND_SERVO 0x7
#define SERVO_ID_1 0x1
#define SERVO_ID_1_PIN 2

Servo servo;

int leftBoundaryInMicroSeconds = 1000;
int rightBoundaryInMicroSeconds = 2000;

AndroidAccessory acc("Manufacturer", "Model", "Description",
                     "Version", "URI", "Serial");

byte rcvmsg[6];

void setup() {
    Serial.begin(19200);
    pinMode(SERVO_ID_1_PIN, OUTPUT);
    acc.powerOn();
    microSecondsPerDegree = (rightBoundaryInMicroSeconds - leftBoundaryInMicroSeconds) / 180.0;
}

void loop() {
    if (acc.isConnected()) {
        int len = acc.read(rcvmsg, sizeof(rcvmsg), 1);
        if (len > 0) {
            if (rcvmsg[0] == COMMAND_SERVO) {
                if (rcvmsg[1] == SERVO_ID_1) {
                    int posInDegrees = ((rcvmsg[2] & 0xFF) << 24)
                                      + ((rcvmsg[3] & 0xFF) << 16)
                                      + ((rcvmsg[4] & 0xFF) << 8)
                                      + (rcvmsg[5] & 0xFF);
                    posInDegrees = map(posInDegrees, -100, 100, 0, 180);
                    moveServo(SERVO_ID_1_PIN, posInDegrees);
                }
            }
        }
    }
}

void moveServo(int servoPulsePin, int pos) {
    // calculate time for high signal
    highSignalTime = leftBoundaryInMicroSeconds + (pos * microSecondsPerDegree);
    // set Servo to HIGH
    digitalWrite(servoPulsePin, HIGH);
    // wait for calculated amount of microseconds
    delayMicroseconds(highSignalTime);
    // set Servo to LOW
    digitalWrite(servoPulsePin, LOW);
    // delay to complete waveform
    delayMicroseconds(20000 - highSignalTime);
}
```

像往常一样，让我们从草图的变量开始。

```cpp
#define COMMAND_SERVO 0x7
#define SERVO_ID_1 0x1
#define SERVO_ID_1_PIN 2
```

您可以看到为伺服控制消息定义了一个新的命令类型常量。第二个常量是伺服的 ID，如果你想在你的 ADK 板上安装多个伺服，应该控制这个 ID。第三个常量是连接伺服系统的 ADK 板上的相应引脚。接下来，您有一些变量来指定以后的波形。

```cpp
int highSignalTime;
float microSecondsPerDegree;
int leftBoundaryInMicroSeconds = 1000;
int rightBoundaryInMicroSeconds = 2000;
```

变量 `highSignalTime` 稍后被计算，它描述了信号被设置为 `HIGH` 的时间量(以微秒计)。正如你所记得的，将信号设置到 `HIGH` 大约 1ms 意味着将伺服向左转，将信号设置到 `HIGH` 大约 2ms 导致伺服向右转。`microSecondsPerDegree` 变量用于转换目的，顾名思义，它描述了每度需要添加到 `HIGH` 信号时间中的微秒数。最后两个变量是以微秒为单位的伺服边界。如前所述，约 1ms 的 `HIGH` 信号应导致伺服系统向左完全移动，2ms 应导致向右完全移动。然而，在实践中，情况通常并非如此。如果你用这些默认值工作，你可能会看到你的伺服不会把它的全部潜力。您应该试验边界值来调整代码以适应您的伺服，因为每个伺服都是不同的。我甚至不得不将我的一个伺服系统的默认值改为从 600 到 2100 的边界，这意味着如果我施加一个 `HIGH` 信号 0.6 毫秒，伺服系统将完全移动到左边，如果我施加一个 `HIGH` 信号大约 2.1 毫秒，它将完全移动到右边。正如你所看到的，你可以使用默认值，但是如果你遇到问题，你应该尝试伺服系统的边界。

在 `setup` 方法中，您必须将伺服信号引脚的 `pinMode` 设置为输出。

```cpp
pinMode(SERVO_ID_1_PIN, OUTPUT);
```

您还应该在这里计算每度的微秒数，以便您可以在以后的定位计算中使用该值。

```cpp
microSecondsPerDegree = (rightBoundaryInMicroSeconds - leftBoundaryInMicroSeconds) / 180.0;
```

计算很简单。由于您的伺服很可能只有 180 度的范围，您只需要将右边界值和左边界值之差除以 180。

接下来是 `loop` 方法。在从 Android 应用中读取接收到的数据消息后，您需要使用移位技术对传输的值进行解码。

```cpp
int posInDegrees = ((rcvmsg[2] & 0xFF) << 24)
                  + ((rcvmsg[3] & 0xFF) << 16)
                  + ((rcvmsg[4] & 0xFF) << 8)
                  + (rcvmsg[5] & 0xFF);
```

您将在后面编写的 Android 应用将从-100 到 100 的范围内为左侧位置和右侧位置传输值。因为您需要为伺服位置提供相应的度数，所以您需要首先使用 map 函数。

```cpp
posInDegrees = map(posInDegrees, -100, 100, 0, 180);
```

位置值现在可以与相应伺服系统的信号引脚一起提供给自定义的 `moveServo` 方法。

```cpp
moveServo(SERVO_ID_1_PIN, posInDegrees);
```

`moveServo` 方法的实现描述了控制伺服所需波形的构造。

```cpp
void moveServo(int servoPulsePin, int pos) {
    // calculate time for high signal
    highSignalTime = leftBoundaryInMicroSeconds + (pos * microSecondsPerDegree);
    // set Servo to HIGH
    digitalWrite(servoPulsePin, HIGH);
    // wait for calculated amount of microseconds
    delayMicroseconds(highSignalTime);
    // set Servo to LOW
    digitalWrite(servoPulsePin, LOW);
    // delay to complete waveform
    delayMicroseconds(20000 - highSignalTime);
}
```

让我们通过一个例子来解决这个问题。假设你得到了一个 90 度的理想位置。要确定 `HIGH` 信号的时间，你可以用 90 乘以 `microSecondsPerDegree` 并加上左边界值。如果您使用默认边界值，则您的计算如下所示:

```cpp
highSignalTime = 1000 + (90 * 5.55556);
```

这导致 `HIGH` 信号时间约为 1500 微秒，所以应该是伺服的中间位置。你现在要做的是将伺服系统的信号引脚设置为数字 `HIGH` 等待计算好的时间，然后再次将其设置为 `LOW`。现在可以计算一个 20ms 信号周期的剩余延迟，以完成一个完整的脉冲。仅此而已。

## Arduino 代码

```cpp
AndroidAccessory acc("Manufacturer", "Model", "Description", "Version", "URI", "Serial");

byte rcvmsg[6];

void setup() {
    Serial.begin(19200);
    servo.attach(SERVO_ID_1_PIN);
    acc.powerOn();
}

void loop() {
    if (acc.isConnected()) {
        int len = acc.read(rcvmsg, sizeof(rcvmsg), 1);
        if (len > 0) {
            if (rcvmsg[0] == COMMAND_SERVO) {
                if (rcvmsg[1] == SERVO_ID_1) {
                    int posInDegrees = ((rcvmsg[2] & 0xFF) << 24)
                        + ((rcvmsg[3] & 0xFF) << 16)
                        + ((rcvmsg[4] & 0xFF) << 8)
                        + (rcvmsg[5] & 0xFF);
                    posInDegrees = map(posInDegrees, -100, 100, 0, 180);
                    servo.write(posInDegrees);
                    // give the servo time to reach its position
                    delay(20);
                }
            }
        }
    }
}
```

乍一看，您可以看到代码变得短了很多。您将不再需要任何计算或自定义方法。要使用`Servo`库，你首先必须将它包含在你的草图中。

```cpp
#include <Servo.h>
```

通过将它包含在你的草图中，你可以用一个`Servo`物体来为你做所有繁重的工作。

```cpp
Servo servo;
```

要初始化`Servo`对象，你必须调用`attach`方法，并提供连接伺服信号线的数字引脚。

```cpp
servo.attach(SERVO_ID_1_PIN);
```

为了实际控制伺服系统，你只需要调用它的`write`方法以及你想要的位置值(以度为单位)。

```cpp
servo.write(posInDegrees);
delay(20);
```

注意，你必须在这里调用`delay`方法，给伺服一些时间到达它的位置，并完成一个完整的脉冲。如果你不提供延迟，伺服会抖动，因为位置更新会太快。波形生成是在后台的`Servo`库中处理的，所以你再也不用担心了。简单多了，不是吗？

Arduino 部分到此为止。请记住，在实现 Arduino 草图时，您可以选择最适合您需求的方法。

## Android 应用

大多数 Android 设备都有识别其在三维空间中的方向的方法。通常，他们通过向加速度计传感器和磁场传感器请求传感器更新来实现这一点。对于 Android 部分，您还将从加速度计请求方向更新，这将直接关系到稍后的伺服运动。清单 9-3 显示了活动的实现，我将在后面详细讨论。

### 清单 9-3。项目 10:ProjectTenActivity.java

```java
package project.ten.adk;

import …;

public class ProjectTenActivity extends Activity {
    …

    private static final byte COMMAND_SERVO = 0x7;
    private static final byte SERVO_ID_1 = 0x1;
    private TextView servoDirectionTextView;
    private SensorManager sensorManager;
    private Sensor accelerometer;

    /** Called when the activity is first created. */
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        …
        setContentView(R.layout.main);
        servoDirectionTextView = (TextView) findViewById(R.id.x_axis_tilt_text_view);
        sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
        accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);
    }

    /**
     * Called when the activity is resumed from its paused state and immediately
     * after onCreate().
     */
    @Override
    public void onResume() {
        super.onResume();
        sensorManager.registerListener(sensorEventListener, accelerometer,
            SensorManager.SENSOR_DELAY_GAME);
        …
    }

    /** Called when the activity is paused by the system. */
    @Override
    public void onPause() {
        super.onPause();
        closeAccessory();
        sensorManager.unregisterListener(sensorEventListener);
    }

    /**
     * Called when the activity is no longer needed prior to being removed from
     * the activity stack.
     */
    @Override
    public void onDestroy() {
        super.onDestroy();
        unregisterReceiver(mUsbReceiver);
    }

    private final SensorEventListener sensorEventListener = new SensorEventListener() {
        int x_acceleration;

        @Override
        public void onAccuracyChanged(Sensor sensor, int accuracy) {
            // not implemented
        }

        @Override
        public void onSensorChanged(SensorEvent event) {
            x_acceleration = (int)(-event.values[0] * 10);
            moveServoCommand(SERVO_ID_1, x_acceleration);
            runOnUiThread(new Runnable() {
                @Override
                public void run() {
                    servoDirectionTextView.setText(getString( R.string.x_axis_tilt_text_placeholder, x_acceleration));
                }
            });
        }
    };

    private final BroadcastReceiver mUsbReceiver = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            …
        }
    };

    private void openAccessory(UsbAccessory accessory) {
        …
    }

    private void closeAccessory() {
        …
    }

    public void moveServoCommand(byte target, int value) {
        byte[] buffer = new byte[6];
        buffer[0] = COMMAND_SERVO;
        buffer[1] = target;
        buffer[2] = (byte) (value >> 24);
        buffer[3] = (byte) (value >> 16);
        buffer[4] = (byte) (value >> 8);
        buffer[5] = (byte) value;
        if (mOutputStream != null) {
            try {
```

**`mOutputStream.write(buffer);`**

**`} catch (IOException e) {`**

**`Log.e(TAG, "write failed", e);`**

**`}`**

**`}`**

**`}`**

正如 Arduino 草图中所做的那样，您首先必须为您打算稍后发送的控制消息定义相同的命令和目标 id。

```java
private static final byte COMMAND_SERVO = 0x7;
private static final byte SERVO_ID_1 = 0x1;
```

您将使用的唯一可视组件是一个简单的`TextView`元素，用于调试目的，并为您提供倾斜设备时 x 轴方向值如何变化的概述。

```java
private TextView servoDirectionTextView;
```

为了从你的 Android 设备的任何传感器请求更新，你首先需要获得对`SensorManager`和`Sensor`本身的引用。从某些传感器获取数据还有其他方法，但`SensorManager`是大多数传感器的通用注册表。

```java
private SensorManager sensorManager;
private Sensor accelerometer;
```

在`onCreate()`方法中完成内容视图元素的常规设置后，通过调用上下文方法`getSystemService`并提供常量`SENSOR_SERVICE`作为参数，您获得了前面提到的对`SensorManager`的引用。此方法提供对所有类型的系统服务的访问，例如连接服务、音频服务等等。

```java
sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
```

随着`SensorManager`准备就绪，您可以访问 Android 设备的传感器。您特别想要加速度传感器，所以当您在`SensorManager`上调用`getDefaultSensor`方法时，您必须将它指定为一个参数。

```java
accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);
```

Android 系统提供了一种注册传感器变化的机制，因此您不必担心这一点。因为你不能直接从`Sensor`物体上获得传感器读数，你必须为那些`SensorEvent`注册。

在`onResume()`方法中，你调用`SensorManager`对象上的`registerListener`方法，并传递三个参数。第一个是`SensorEventListener`，它实现了对传感器变化做出反应的方法。(我一会儿会谈到这一点。)第二个参数是实际的`Sensor`参考，应该听听。最后一个参数是更新速率。

在`SensorManager`类中定义了不同的速率常数。我对`SENSOR_DELAY_GAME`常数有最好的体验。它的更新速度非常快。正常延迟在伺服运动中引起了一些滞后行为。我也不推荐使用`SENSOR_DELAY_FASTEST`常数，因为这通常会使伺服抖动很大；更新来得太快了。

```java
sensorManager.registerListener(sensorEventListener, accelerometer,
        SensorManager.SENSOR_DELAY_GAME);
```

因为您在`onResume()`方法中注册了监听器，所以您还应该确保应用释放了资源，并相应地取消了`onPause()`方法中的监听过程。

```java
sensorManager.unregisterListener(sensorEventListener);
```

现在让我们来看看监听器本身，因为它负责处理传感器更新。

```java
private final SensorEventListener sensorEventListener = new SensorEventListener() {
    int x_acceleration;

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
        // not implemented
    }

    @Override
    public void onSensorChanged(SensorEvent event) {
        x_acceleration = (int)(-event.values[0] * 10);
        moveServoCommand(SERVO_ID_1, x_acceleration);
        runOnUiThread(new Runnable() {
            @Override
            public void run() {
                servoDirectionTextView.setText(getString(
                        R.string.x_axis_tilt_text_placeholder, x_acceleration));
            }
        });
    }
};
```

当你实现一个`SensorEventListener`时，你将不得不写两个方法，即`onAccuracyChanged`方法和`onSensorChanged`方法。在这个项目中，第一个不是你真正感兴趣的；你现在不关心准确性。然而，第二个函数提供了一个名为`SensorEvent`的参数，它由系统提供并保存您感兴趣的传感器值。加速度计的`SensorEvent`值包含三个值，x 轴上的加速度、y 轴上的加速度和 z 轴上的加速度。你只对 x 轴上的加速度感兴趣，所以你只需要担心第一个值。返回值的范围从 10.0(完全向左倾斜)到-10.0(完全向右倾斜)。对于稍后看到这些值的用户来说，这似乎有点违背直觉。这就是这个示例项目中的值被否定的原因。为了更容易地传输这些值，最好将这些值乘以 10，这样以后就可以传输整数而不是浮点数。通过这样做，可传输的数字将在从-100 到 100 的范围内。

```java
x_acceleration = (int)(-event.values[0] * 10);
```

现在您已经有了 x 轴上的加速度数据，您可以更新`TextView`元素来给出视觉反馈。

```java
runOnUiThread(new Runnable() {
    @Override
    public void run() {
        servoDirectionTextView.setText(getString(
                R.string.x_axis_tilt_text_placeholder, x_acceleration));
    }
});
```

最后要做的事情是向 ADK 板发送控制消息。为此，您将使用自定义方法`moveServoCommand`，提供要控制的伺服 ID 和实际加速度数据。

```java
moveServoCommand(SERVO_ID_1, x_acceleration);
```

该方法的实现非常简单。您只需设置基本的数据结构，将整数加速度值位移到四个单字节，并通过输出流将完整的消息发送到 ADK 板。

```java
public void moveServoCommand(byte target, int value) {
    byte[] buffer = new byte[6];
    buffer[0] = COMMAND_SERVO;
    buffer[1] = target;
    buffer[2] = (byte) (value >> 24);
    buffer[3] = (byte) (value >> 16);
    buffer[4] = (byte) (value >> 8);
    buffer[5] = (byte) value;
    if (mOutputStream != null) {
        try {
            mOutputStream.write(buffer);
        } catch (IOException e) {
            Log.e(TAG, "write failed", e);
        }
    }
}
```

Android 部分到此为止，最终结果如图图 9-8 所示。当你准备好了，部署这两个应用，看看每当你倾斜你的 Android 设备时，你的伺服如何转动。

![images](img/9781430241973_Fig09-08.jpg)

**图 9-8。**项目 10:最终结果

## 项目 11:控制 DC 汽车公司

下一个项目将向您展示如何控制另一种电机，即所谓的 DC 电机。正如我在本章开始时已经解释过的，DC 马达提供连续的旋转，不像伺服马达那样受到人为的限制。您将再次使用设备的加速度计来控制 DC 电机，只是这次您将处理设备 y 轴上的加速度变化。因此，当你向前倾斜设备时，电机将开始旋转。你也可以在这样做的时候控制它的速度。注意，我没有涉及旋转方向的改变，这需要更多的硬件。在开始之前，你需要了解控制 DC 发动机所需的部件以及发动机是如何运转的。

### 零件

你不需要很多零件就能让马达运转起来。事实上，你将要建造的电路的唯一新元件是一个所谓的 NPN 晶体管。我一会儿会解释它的目的。

![images](img/square.jpg) **注意**如果您使用基于 Arduino 设计的 ADK 板，并且碰巧使用工作电压高于 5V 的 DC 电机，或者如果其功耗超过 40mA，您可能需要额外的外部电源，因为板的输出引脚被限制在这些值。

零件清单如下所示(图 9-9 ):

*   网页净化器板
*   `breadboard`
*   Transistor NPN [`BC 547 b`]
*   DC motor
*   Partial wire
*   Optional: 1-10kω resistor, external battery

![images](img/9781430241973_Fig09-09.jpg)

***图 9-9。**项目 11 个零件(ADK 板、试验板、电线、NPN 晶体管、DC 电机)*

### ADK 董事会

稍后，您将使用输出引脚的脉宽调制(PWM)功能来产生影响电机速度的不同电压。

### DC 汽车

DC 汽车靠直流电运行，因此得名。有两种类型的 DC 电机:有刷 DC 电机和无刷 DC 电机。

*有刷* DC 电机的工作原理是固定磁铁干扰电磁场。驱动轴上安装的线圈在其电枢周围产生电磁场，不断被周围的固定磁铁吸引和排斥，导致驱动轴旋转。有刷 DC 电机通常比无刷 DC 电机便宜，这就是为什么它们更广泛地应用于爱好电子产品。

*无刷* DC 电机的制造与有刷 DC 电机正好相反。它们的驱动轴上安装有固定的磁铁，当电磁场作用于它们时，磁铁开始运动。它们的不同之处还在于电机控制器将直流电(DC)转换为交流电(AC)。无刷 DC 电机比他们的同类产品贵一点。不同的 DC 电机外形如图 9-10 所示。

![images](img/9781430241973_Fig09-10.jpg)

***图 9-10。**不同外形的 DC 汽车*

大多数爱好 DC 汽车有一个双线连接，`Vin` 和 `GND`。要改变旋转的方向，通常只需改变连接的极性。当你想在飞行中改变马达的旋转方向时，你需要一个比你在这里将要建立的电路更复杂的电路。出于这些目的，你需要一个特殊的电路设置，称为 H 桥或一个特殊的电机驱动器集成电路。关于这些的进一步细节，只需搜索网页，在那里你会找到大量的教程和信息。为了避免使项目复杂化，我将只坚持一个马达方向。电机的速度会受到所施加的电压水平的影响。你提供的越多，它通常会变得越快，但是注意不要提供超过它能处理的。快速浏览一下电机的数据表，你会对工作电压范围有一个大致的了解。

DC 发动机通常与齿轮和变速器一起使用，这样它们的扭矩就可以传递到齿轮上，从而转动例如车轮或其他机械结构。(参见图 9-11 。)

![images](img/9781430241973_Fig09-11.jpg)

***图 9-11。**带齿轮附件的 DC 电机*

请注意，大多数 DC 汽车不附带预先连接的电线，所以你可能必须先焊接电线。

### NPN 晶体管(`BC547B`)

晶体管是能够在电路中开关和放大功率的半导体。它们通常有三个连接器，称为基极、集电极和发射极(见图 9-12 )。

![images](img/9781430241973_Fig09-12.jpg)

***图 9-12。**晶体管(平面朝向:发射极、基极、集电极)*

晶体管能够通过向另一对施加较小的电压或电流来影响一对连接之间的电流。例如，当电流从集电极流向发射极时，可以将一小部分电流施加于流经发射极的基极，以控制更高的电流。所以基本上晶体管可以用作电路中电源的开关或放大器。

有几种不同类型的晶体管用于不同的任务。在这个项目中，你需要一个 NPN 晶体管。一个 `NPN 晶体管`在基极连接器被拉高的情况下工作，这意味着当高电压或电流施加到基极时，它被设置为“on”。所以当基极上的电压增加时，从集电极到发射极的连接会让更多的电流通过。NPN 晶体管的电气符号如图图 9-13 所示。

![images](img/9781430241973_Fig09-13.jpg)

***图 9-13。**NPN 晶体管的电气符号*

与 NPN 晶体管相反的是 PNP 晶体管，其工作方式完全相反。要在集电极和发射极之间切换电流，需要将基极拉低。因此，随着电压的降低，更多的电流通过集电极-发射极连接。PNP 晶体管的电气符号如图 9-14 所示。

![images](img/9781430241973_Fig09-14.jpg)

***图 9-14。**PNP 晶体管的电气符号*

稍后，您将使用 NPN 晶体管来控制应用于电机的电源，以便控制其速度。

## 设置

本章第二个项目的连接设置也相当简单(图 9-15 )。根据您使用的 DC 电机，您将电机的一根电线连接到+3.3V 或 5V，这由电机的额定电压决定。如果你碰巧使用一个额定电压更高的电机，你可能需要连接一个外部电池。在这种情况下，你必须确保连接电池和 ADK 板到一个共同的地面(`GND`)。电机的第二根线需要连接到晶体管的集电极。晶体管的发射极连接到 `GND`，晶体管的基极连接到数字引脚 2。如果你在晶体管上找不到正确的连接，只要把晶体管平的一面朝向你就行了。右边的引脚是集电极，中间的引脚是基极，左边的引脚是发射极。

![images](img/9781430241973_Fig09-15.jpg)

***图 9-15。**项目 11 设置*

NPN 晶体管已被添加到电路中，以防您的电机需要比 ADK 板所能提供的更多的功率。因此，如果你遇到一个非常慢的电机运行或根本没有运动，你可以很容易地将外部电池连接到电路上。如果这样做，还应确保在数字引脚 2 上增加一个 1kω至 10k 范围内的高阻值电阻，以保护 ADK 板避免受来自高功率电路的功率异常影响。如果你需要一个外部电池，你的电路看起来会像图 9-16 。

![images](img/9781430241973_Fig09-16.jpg)

***图 9-16。**使用外部电池的项目 11 设置*

你应该先尝试使用第一个电路设置，但如果你的电机需要更多的电力，很容易切换到第二个电路设置。

## 软件

这个小项目的软件部分相当简单。您将再次使用 Android 设备的加速度计来获取设备倾斜时倾斜值的变化，只是这次您感兴趣的是 y 轴而不是 x 轴的倾斜值。y 轴倾斜描述的是设备屏幕朝上时的倾斜运动，其顶部边缘被向下推，底部边缘被向上拉。这就好像你要向前推一架飞机的油门杆。倾斜值将被传输到 ADK 板，运行的 Arduino 草图将把接收到的值映射到 0 到 255 之间的一个值，该值将只在 0 到 100 的范围内，因为您对另一个倾斜方向不感兴趣，以输入到 `analogWrite` 方法中。这导致数字引脚 2 以 PWM 模式工作，该引脚的输出电压将相应改变。请记住，晶体管的基极连接器连接到引脚 2，因此随着电压的变化，您将影响为电机提供的总功率，速度将根据您的倾斜而变化。

### Arduino 草图

Arduino 草图会比你写的控制伺服系统的草图短一点(如清单 9-4 所示)。Arduino IDE 没有官方的 DC 汽车库，但是对于这个例子，你不需要库，因为代码非常简单。在网站上有社区编写的自定义库，用于使用 H 桥控制旋转方向的情况，但这超出了本例的范围。您只需使用 `analogWrite` 方法，根据您将从连接的 Android 设备接收到的倾斜值，更改数字引脚 2 上的电压输出。

***清单 9-4。**项目 11: Arduino 草图*

```cpp
#include <Max3421e.h>
#include <Usb.h>
#include <AndroidAccessory.h>

#define COMMAND_DC_MOTOR 0x8
#define DC_MOTOR_ID_1 0x1
#define DC_MOTOR_ID_1_PIN 2

AndroidAccessory acc("Manufacturer", "Model", "Description",
                     "Version", "URI", "Serial");

byte rcvmsg[3];

void setup() {
  Serial.begin(19200);
  pinMode(DC_MOTOR_ID_1_PIN, OUTPUT);
  acc.powerOn();
}

void loop() {
  if (acc.isConnected()) {
    int len = acc.read(rcvmsg, sizeof(rcvmsg), 1);
    if (len > 0) {
      if (rcvmsg[0] == COMMAND_DC_MOTOR) {
        if(rcvmsg[1] == DC_MOTOR_ID_1) {
          int motorSpeed = rcvmsg[2] & 0xFF;
          motorSpeed = map(motorSpeed, 0, 100, 0, 255);
          analogWrite(DC_MOTOR_ID_1_PIN, motorSpeed);
        }
      }
    }
  }
}
```

这里要做的第一件事是像往常一样更改命令和目标字节。

`#define COMMAND_DC_MOTOR 0x8`

`#define DC_MOTOR_ID_1 0x1`

`#define DC_MOTOR_ID_1_PIN 2`

接下来，将数字引脚 2 配置为输出引脚。

`pinMode(DC_MOTOR_ID_1_PIN, OUTPUT);`

一旦你从连接的 Android 设备收到有效信息，你必须将原始倾斜值从`byte`转换为`int`。

`int motorSpeed = rcvmsg[2] & 0xFF;`

因为`analogWrite`方法处理 0 到 255 之间的值，而不是 0 到 100 之间的值，所以在将它们提供给`analogWrite`方法之前，必须先将它们映射到适当的范围。

`motorSpeed = map(motorSpeed, 0, 100, 0, 255);`

最后，您可以通过提供目标引脚 2 和电机速度的转换值来调用`analogWrite`方法。

`analogWrite(DC_MOTOR_ID_1_PIN, motorSpeed);`

这一小段代码是用来控制一个简单的 DC 马达的单向速度的。

## Android 应用

Android 应用与之前的伺服项目几乎相同。唯一需要改变的是消息字节和当`SensorEventListener`接收到`SensorEvent`时得到的值。让我们看看需要做些什么(清单 9-5 )。

**清单 9-5。项目 11:ProjectElevenActivity.java**

```java
package project.eleven.adk;

import …;

public class ProjectElevenActivity extends Activity {

…

private static final byte COMMAND_DC_MOTOR = 0x8;

private static final byte DC_MOTOR_ID_1 = 0x1;

private TextView motorSpeedTextView;

private SensorManager sensorManager;

private Sensor accelerometer;

/** Called when the activity is first created. */

@Override

public void onCreate(Bundle savedInstanceState) {

super.onCreate(savedInstanceState);

…

setContentView(R.layout.main);

motorSpeedTextView = (TextView) findViewById(R.id.y_axis_tilt_text_view);

sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);

accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);

}

/**

* Called when the activity is resumed from its paused state and immediately

* after onCreate().

*/

@Override

public void onResume() {

super.onResume();

sensorManager.registerListener(sensorEventListener, accelerometer, SensorManager.SENSOR_DELAY_GAME);

…

}

/** Called when the activity is paused by the system. */

@Override

public void onPause() {

super.onPause();

closeAccessory();

sensorManager.unregisterListener(sensorEventListener);

}

/**

* Called when the activity is no longer needed prior to being removed from

* the activity stack.

*/

@Override

public void onDestroy() {

super.onDestroy();

unregisterReceiver(mUsbReceiver);

}

private final SensorEventListener sensorEventListener = new SensorEventListener() {

int y_acceleration;

@Override

public void onAccuracyChanged(Sensor sensor, int accuracy) {

// not implemented

}

@Override

public void onSensorChanged(SensorEvent event) {

y_acceleration = (int)(-event.values[1] * 10);

if(y_acceleration < 0) {

y_acceleration = 0;

} else if(y_acceleration > 100) {

y_acceleration = 100;

}

moveMotorCommand(DC_MOTOR_ID_1, y_acceleration);

runOnUiThread(new Runnable() {

@Override

public void run() {

motorSpeedTextView.setText(getString( R.string.y_axis_tilt_text_placeholder, y_acceleration));

}

});

}

};

private final BroadcastReceiver mUsbReceiver = new BroadcastReceiver() {

@Override

public void onReceive(Context context, Intent intent) {

…

}

};

private void openAccessory(UsbAccessory accessory) {

…

}

private void closeAccessory() {

…

}

public void moveMotorCommand(byte target, int value) {

byte[] buffer = new byte[3];

buffer[0] = COMMAND_DC_MOTOR;

buffer[1] = target;

buffer[2] = (byte) value;

if (mOutputStream != null) {

try {

mOutputStream.write(buffer);

} catch (IOException e) {

Log.e(TAG, "write failed", e);

}

}

}

}
```

此处命令和目标消息字节已被更改，以匹配 Arduino 草图中的字节。

```java
private static final byte COMMAND_DC_MOTOR = 0x8;

private static final byte DC_MOTOR_ID_1 = 0x1;
```

在伺服示例中，您将使用一个简单的`TextView`元素为用户提供视觉反馈，该元素显示设备沿 y 轴的当前倾斜值。

```java
private TextView motorSpeedTextView;
```

实际上，这里唯一有趣的新部分是`SensorEventListener`的实现。

```java
private final SensorEventListener sensorEventListener = new SensorEventListener() {

int y_acceleration;

@Override

public void onAccuracyChanged(Sensor sensor, int accuracy) {

// not implemented

}

@Override

public void onSensorChanged(SensorEvent event) {

y_acceleration = (int)(-event.values[1] * 10);

if(y_acceleration < 0) {
```

y_acceleration = 0;

} else if(y_acceleration > 100) {

y_acceleration = 100;

}

moveMotorCommand(DC_MOTOR_ID_1, y_acceleration);

runOnUiThread(new Runnable() {

@Override

public void run() {

motorSpeedTextView.setText(getString( R.string.y_axis_tilt_text_placeholder, y_acceleration));

}

});

}

};`

同样，您不需要实现`onAccuracyChanged`方法，因为您只想知道当前的倾斜值，而不是它的准确性。在`onSensorChanged`方法中，您可以看到您访问了事件值的第二个元素。您可能还记得，`SensorEvent`为这种传感器类型提供了三个值:x 轴、y 轴和 z 轴的值。因为需要 y 轴上的值变化，所以必须访问第二个元素。

`y_acceleration = (int)(-event.values[1] * 10);`

正如在伺服示例中所做的那样，您需要调整该值，以获得更好的用户可读性，并便于以后的传输。通常，如果您将设备向前倾斜，您会收到-10.0 到 0.0 之间的值。为了避免混淆用户，您将首先否定该值，这样向前倾斜的增加将显示一个增加的数字，而不是减少的数字。为了便于传输，只需将该值乘以 10，并将其转换为整数数据类型，就像前面的项目一样。

当向后倾斜时，您仍然可以接收到传感器值，您不希望稍后将这些值传输到 ADK 板，因此只需定义边界并调整接收到的值。

`if(y_acceleration < 0) {

y_acceleration = 0;

} else if(y_acceleration > 100) {

y_acceleration = 100;

}`

现在你已经有了最终的倾斜值，你可以更新`TextView`并将数据信息发送到 ADK 板。传输是通过一种叫做`moveMotorCommand`的独立方法完成的。

`public void moveMotorCommand(byte target, int value) {` `byte[] buffer = new byte[3];

buffer[0] = COMMAND_DC_MOTOR;

buffer[1] = target;

buffer[2] = (byte) value;

if (mOutputStream != null) {

try {

mOutputStream.write(buffer);

} catch (IOException e) {

Log.e(TAG, "write failed", e);

}

}

}`

Android 代码这次没有太大的麻烦，因为您只需要调整上一个示例中的一些代码行。然而，你已经完成了机器人的部分，现在你可以看到你的 DC 汽车在运行了(图 9-17 )。部署 Arduino sketch 和 Android 应用，当您向前倾斜设备时，可以看到您的电机在旋转。

![images](img/9781430241973_Fig09-17.jpg)

图 9-17。项目 11:最终结果

### 总结

这一章给了你一个简单的概述，让你的项目以任何方式前进。这一概述远未完成。有很多方法可以将运动带入游戏，但使用伺服或 DC 马达是最常见的方法，它给你进一步的实验提供了一个完美的开始。您学习了这些致动器如何操作，以及如何使用 ADK 板驱动它们。您还学习了如何处理 Android 设备的加速度传感器，以及如何使用它来读取其三个轴中任何一个轴的当前加速度或倾斜值。最后，您使用设备的加速度传感器来控制执行器。