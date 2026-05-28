# 七、温度感应

温度传感器广泛用于许多家用设备和工业机械中。它们的目的是测量附近的当前温度。它们通常用于预防目的，例如防止敏感部件过热，或者仅仅是监测温度的变化。

有几种非常常见的低成本元件可以用来测量环境温度。一种这样的元件叫做热敏电阻。它是一个可变的温度相关电阻，必须通过分压电路（见第六章）进行设置，以测量电路电压的变化。其他类型是小型集成电路（IC），如谷歌 ADK 演示盾上的 `LM35`，或通常可以直接连接到微控制器而无需特殊电路设置的传感器。

本章将向您展示如何使用热敏电阻，因为它是测量温度的最便宜、最普遍的元件。您将了解如何在元件数据手册和一些公式的帮助下计算温度。您将编写一个 Android 应用，通过使用定制的视图组件在设备屏幕上直接绘制形状和文本来可视化温度的变化。

## 项目 8：用热敏电阻感应温度

项目 8 将指导您完成构建温度传感器的过程。您将使用热敏电阻来计算与其电阻值相对应的温度。为此，您必须设置一个分压器电路，并将其连接到 ADK 板的模拟输入引脚。您将测量电压的变化，并应用一些公式来计算温度。您将了解如何借助器件数据手册和施泰因哈特-哈特方程计算温度。之后，您将把确定的值传输到 Android 设备。Android 应用将通过在屏幕上绘制温度计和文本值来可视化测量的温度。

### 零件

除了前面提到的热敏电阻之外，您还需要一个 10k 的电阻、ADK 板、试验板和一些电线。在本项目描述中，我将使用 4.7k 热敏电阻。4.7k 电阻值是 25 摄氏度时的电阻。选择哪个电阻值并不重要，但热敏电阻的系数是负还是正，以及数据手册提供的规格值都很重要（稍后将详细介绍）。本项目所需的零件如图 7-1 所示：

*   ADK 董事会
*   面包板
*   4.7kω热敏电阻
*   10kω电阻
*   一些电线

![images](img/9781430241973_Fig07-01.jpg)

**图 7-1。** 项目 8 部分（ADK 板、试验板、电线、4.7k 热敏电阻、10k 电阻）

### 热敏电阻

*热敏电阻*是一个可变电阻，其电阻值取决于环境温度。它的名字是由*热敏*和*电阻*两个字组成。热敏电阻没有方向性，也就是说，它与普通电阻一样，与电路的连接方式无关。它们可以具有负的或正的系数，这意味着当它们具有负的系数时，它们对应于温度的电阻增加，而当它们具有正的系数时，电阻减小。与光敏电阻一样，它们也依赖于能带理论，详见第六章光敏电阻一节。温度变化对热敏电阻的电子有直接影响，促使它们进入导电带，导致电导率和电阻发生变化。热敏电阻有不同的形状，但最常见的是带引线的盘形热敏电阻，它类似于典型的陶瓷电容器。（参见图 7-2 。）

![images](img/9781430241973_Fig07-02.jpg)

**图 7-2。** 热敏电阻

选择热敏电阻时，最重要的事情是先看看它的数据手册。数据手册需要包含温度计算的一些重要细节。有些数据手册包含查找表，每个电阻值都映射到一个温度值。虽然您可以使用这样的表，但是将它转换到您的代码中是一项繁琐的任务。

更好的方法是用施泰因哈特-哈特方程计算当前温度。下面的摘要将向你展示计算温度的必要方程。不要害怕这里的数学。一旦你知道你要把哪些值放进方程，这就相当容易了。

#### 施泰因哈特-哈特方程

施泰因哈特-哈特方程描述了一种模型，其中半导体的电阻取决于当前温度 *T*。该公式如下所示：

![images](img/p163-01.jpg)

为了应用这个公式，你需要三个系数——*a*、*b*、和*c*——此外，还有热敏电阻的当前电阻值 *R*。如果您的热敏电阻数据手册包含这些值，您可以很好地使用它们，但大多数数据手册只提供所谓的 *B* 或*β*系数。幸运的是，对于特定的温度 *T*，施泰因哈特-哈特方程还有另一种表示，它与这个 *B* 参数和一对温度 `T0` 和电阻 `R0` 一起工作：

![images](img/p164-01.jpg)

这个方程中不同的参数只是代表了 *a*、*b* 和 *c*。

`a = (1 / T0) - (1 / B)×ln(R0)`
`b = 1 / B`
`c = 0`

`R0` 指定为 `T0` 处的电阻，通常为 298.15 开尔文，等于 25 摄氏度。下面是 *B* 参数方程的简化公式：

`R = R∞e^(B/T)`

`R∞` 描述了趋于无穷大的电阻，可通过下式计算：

`R∞ = R0 × e^(-B/T0)`

现在，您可以计算所有必要的值，您可以重新排列之前的公式，以最终计算温度。

![images](img/p164-02.jpg)

这些等式将在稍后的 Arduino 草图中应用，因此您稍后会再次遇到它们。

### 设置

当热敏电阻的电阻变化时，你必须设置一个分压电路来测量电压的变化。分压器的组成取决于您使用的热敏电阻的类型。如果您使用负系数热敏电阻（NTC），您的基本电路设置如图 7-3 所示。

![images](img/9781430241973_Fig07-03.jpg)

**图 7-3。** NTC 热敏电阻分压器

如果你使用正系数热敏电阻（PTC），你需要一个如图图 7-4 所示的电路。

![images](img/9781430241973_Fig07-04.jpg)

**图 7-4。** PTC 热敏电阻分压器

在这个项目中，温度上升时，模拟输入引脚上测得的电压会增加，温度下降时，测得的电压会降低。因此，请确保根据您使用的热敏电阻构建您的分压器电路，如上所示。图 7-5 显示了 NTC 热敏电阻的项目设置。

![images](img/9781430241973_Fig07-05.jpg)

**图 7-5。** 项目 8 设置

### 软件

这个项目的 Arduino 草图将使用 Arduino 平台的一些数学函数。您将使用自己编写的方法来表达公式，以计算当前温度。温度值将随后传输到 Android 设备。Android 应用将演示如何在 Android 设备的屏幕上绘制简单的形状和文本，以可视化测量的温度。

#### Arduino 草图

您将首次在 Arduino 草图中编写自己的自定义方法。自定义方法必须在强制设置和循环方法之外编写。它们可以有返回类型和输入参数。

此外，您将使用 Arduino 平台的一些数学函数。您将需要 `log` 和 `exp` 函数来应用施泰因哈特-哈特方程计算温度。计算出的温度值需要进行比特移位，以便正确传输到 Android 设备。看一下完整的清单 7-1；我描述一下上市后的细节。

**清单 7-1。** 项目 8： Arduino 草图

```
#include <Max3421e.h>
#include <Usb.h>
#include <AndroidAccessory.h>

#define COMMAND_TEMPERATURE 0x4
#define INPUT_PIN_0 0x0

//-----
//change those values according to your thermistor's datasheet
long r0 = 4700;
long beta = 3980;
//-----

double T0 = 298.15;
long additional_resistor = 10000;
float v_in = 5.0;
double r_inf;
double currentThermistorResistance;

AndroidAccessory acc("Manufacturer",
                     "Model",
                     "Description",
                     "Version",
                     "URI",
                     "Serial");

byte sntmsg[6];

void setup() {
  Serial.begin(19200);
  acc.powerOn();
  sntmsg[0] = COMMAND_TEMPERATURE;
  sntmsg[1] = INPUT_PIN_0;
  r_inf = r0 * (exp((-beta) / T0));
}

void loop() {
  if (acc.isConnected()) {
    int currentADCValue = analogRead(INPUT_PIN_0);
    float voltageMeasured = getCurrentVoltage(currentADCValue);
    double currentThermistorResistance = getCurrentThermistorResistance(voltageMeasured);
    double currentTemperatureInDegrees =
        getCurrentTemperatureInDegrees(currentThermistorResistance);
```

## 变量定义与数据协议

让我们看看草图顶部定义的变量。您在这里看到的第一个变量是数据协议的定义。为了确认传输了温度数据，选择了字节常数`COMMAND_TEMPERATURE 0x4`。用于测量的模拟输入引脚被定义为`INPUT_PIN_0 0x0`。

现在已经定义了特定于数据表的值:

```
long r0 = 4700;
long beta = 3980;
```

我在这个项目中使用了一个 4.7kω的热敏电阻，这意味着热敏电阻在 25 摄氏度时的电阻(`R0`)为 4.7kω。这就是为什么`r0`被定义为 4700。在我的例子中，热敏电阻的数据表只定义了`B`值，即 3980。查看热敏电阻数据表，必要时调整这些值。

接下来，您将看到用于计算目的的常量值的一些定义:

```
double ?? = 298.15;
long additional_resistor = 10000;
float v_in = 5.0;
```

你需要 25 摄氏度时的开尔文温度(`??`)来计算`R∞`。此外，还需要分压器电路中的第二个电阻值(10k)和输入电压来计算热敏电阻的电流电阻。

计算当前温度时，施泰因哈特-哈特方程的`B`参数变量中需要最后两个变量。

现在让我们看看程序流中发生了什么。在设置方法中，您将计算`R∞`的值，因为它只需要在开始时计算一次。

```
r_inf = r0 * (exp((-beta) / ??));
```

循环方法中的重复步骤可描述如下:

1.  读取当前 ADC 值。
2.  根据 ADC 值计算引脚上的实际电压。
3.  计算当前热敏电阻的电阻。
4.  计算当前温度。
5.  将温度转换为整数以便于传输。
6.  传输数据。

现在让我们来看看单个步骤的详细描述。

`analogRead`方法返回当前读取的 ADC 值。您将使用它来计算施加于模拟输入引脚的实际电压。为此，您可以使用自己编写的自定义方法:

```
float getCurrentVoltage(int currentADCValue) {
    return v_in * currentADCValue / 1024;
}
```

`getCurrentVoltage`方法将`currentADCValue`作为输入参数，并将计算出的电压作为`float`返回。由于 Arduino 平台将 0V 到 5V 的电压范围映射为 1024 个值，所以你只需将`currentADCValue`乘以 5.0V，再除以 1024，就可以计算出当前的电压。

现在你已经有了测量的电压，你可以用自己编写的方法`getCurrentThermistorResistance`计算热敏电阻的实际电阻。

```
double getCurrentThermistorResistance(float voltageMeasured) {
    return ((v_in * additional_resistor) - (voltageMeasured * additional_resistor)) /
           voltageMeasured;
}
```

`getCurrentThermistorResistance`方法将测得的电压作为输入参数，计算电阻，并将其作为`double`返回。

最后可以进行最重要的计算。你用自己写的方法`getCurrentTemperatureInDegrees`来计算温度。

```
double getCurrentTemperatureInDegrees(double currentThermistorResistance) {
    return (beta / log(currentThermistorResistance / r_inf)) - 273.15;
}
```

该方法将当前热敏电阻的电阻作为输入参数。它使用施泰因哈特-哈特方程的`B`参数变量来计算当前温度，单位为开尔文。要把它转换成摄氏度，你必须减去 273.15。该方法以摄氏度为单位返回当前温度作为`double`。这里使用的 Arduino `log`函数是上面公式中使用的自然对数函数 ln。

在将数据传输到 Android 设备之前，剩下的最后一步是转换温度值，以便于传输。例如，您可能已经计算出 22.52 摄氏度的双精度值。因为您只传输字节，所以您必须将值转换成非浮点数。小数点后有一个数字的精度就足够了，因此转换就像将该值乘以 10 一样简单，从而得到 225。

```
int convertedValue = currentTemperatureInDegrees * 10;
```

在乘法过程中，小数点向右移动一位。由于乘法运算也会将值转换为非浮点数，因此小数点后的数字用于在删除前一个数字之前向上或向下舍入。因此，值 22.52 将变成 225，值 22.56 将变成 226。

现在您有了一个整数值，您需要再次使用移位技术将它转换成一个四字节数组。

```
sntmsg[2] = (byte) (convertedValue >> 24);
sntmsg[3] = (byte) (convertedValue >> 16);
sntmsg[4] = (byte) (convertedValue >> 8);
sntmsg[5] = (byte) convertedValue;
acc.write(sntmsg, 6);
```

Arduino 部分到此为止，让我们来看看 Android 应用。

## Android 应用

正如您已经知道的，Android 应用的第一步是建立与 ADK 板的通信，读取传输的数据并将其转换回原来的整数值。完成后，你可以通过在设备屏幕上绘制 2D 图形来可视化当前温度。这个应用将向你展示如何使用一些 2D 图形类和方法在屏幕的画布上绘制简单的形状。清单 7-2 显示了当前项目活动的一个片段，重点是新的和重要的部分。

清单 7-2。项目八:ProjectEightActivity.java

```
package project.eight.adk;

import …;

public class ProjectEightActivity extends Activity {
    …

    private static final byte COMMAND_TEMPERATURE = 0x4;
    private static final byte TARGET_PIN = 0x0;
    private TemperatureView temperatureView;

    /** Called when the activity is first created. */
    @Override
```

## 清单 7-3。项目八:TemperatureView.java

```java
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    // ...
    setContentView(R.layout.main);
    temperatureView = (TemperatureView) findViewById(R.id.temperature_view);
}

/**
 * Called when the activity is resumed from its paused state and immediately
 * after onCreate().
 */
@Override
public void onResume() {
    super.onResume();
    // ...
}

/** Called when the activity is paused by the system. */
@Override
public void onPause() {
    super.onPause();
    closeAccessory();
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

private final BroadcastReceiver mUsbReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        // ...
    }
};

private void openAccessory(UsbAccessory accessory) {
    mFileDescriptor = mUsbManager.openAccessory(accessory);
    if (mFileDescriptor != null) {
        mAccessory = accessory;
        FileDescriptor fd = mFileDescriptor.getFileDescriptor();
        mInputStream = new FileInputStream(fd);
        mOutputStream = new FileOutputStream(fd);
        Thread thread = new Thread(null, commRunnable, TAG);
        thread.start();
        Log.d(TAG, "accessory opened");
    } else {
        Log.d(TAG, "accessory open fail");
    }
}

private void closeAccessory() {
    try {
        if (mFileDescriptor != null) {
            mFileDescriptor.close();
        }
    } catch (IOException e) {
    } finally {
        mFileDescriptor = null;
        mAccessory = null;
    }
}

Runnable commRunnable = new Runnable() {
    @Override
    public void run() {
        int ret = 0;
        byte[] buffer = new byte[6];
        while (ret >= 0) {
            try {
                ret = mInputStream.read(buffer);
            } catch (IOException e) {
                Log.e(TAG, "IOException", e);
                break;
            }
            switch (buffer[0]) {
                case COMMAND_TEMPERATURE:
                    if (buffer[1] == TARGET_PIN) {
                        final float temperatureValue = (((buffer[2] & 0xFF) << 24)
                                + ((buffer[3] & 0xFF) << 16)
                                + ((buffer[4] & 0xFF) << 8)
                                + (buffer[5] & 0xFF))
                                / 10;
                        runOnUiThread(new Runnable() {
                            @Override
                            public void run() {
                                temperatureView.setCurrentTemperature(temperatureValue);
                            }
                        });
                    }
                    break;
                default:
                    Log.d(TAG, "unknown msg: " + buffer[0]);
                    break;
            }
        }
    }
};
```

首先看看变量的定义。前两个消息字节必须与 Arduino 草图中定义的字节相匹配，因此您可以按如下方式定义它们:

```java
private static final byte COMMAND_TEMPERATURE = 0x4;
private static final byte TARGET_PIN = 0x0;
```

然后你可以看到另一个类型为`TemperatureView`的变量。

```java
private TemperatureView temperatureView;
```

`TemperatureView`顾名思义，是扩展安卓系统`View`类的自编自定义`View`。我们很快就会看到这个类，但是首先让我们继续 activity 类的剩余代码。

在读取接收到的消息后，您必须将字节数组转换回它原来的整数值。您只需反转 Arduino 部分中完成的位移来获得整数值。此外，您需要将整数除以 10，以获得您最初计算的浮点值。

```java
final float temperatureValue = (((buffer[2] & 0xFF) << 24)
        + ((buffer[3] & 0xFF) << 16)
        + ((buffer[4] & 0xFF) << 8)
        + (buffer[5] & 0xFF))
        / 10;
```

收到的值 225 现在将被转换为 22.5。

最后要做的事情是将值传递给`TemperatureView`，这样您就可以在它的画布上绘制温度可视化。

```java
runOnUiThread(new Runnable() {
    @Override
    public void run() {
        temperatureView.setCurrentTemperature(temperatureValue);
    }
});
```

请记住，您应该只在 UI 线程上更新 UI 元素。您必须在`runOnUIThread`方法中设置`TemperatureView`的温度值，因为它会在以后重新绘制时使自己失效。

2D 绘图是在`TemperatureView`类中实现的，所以先看看完整的清单 7-3 。

```java
package project.eight.adk;

import android.content.Context;
import android.content.res.TypedArray;
import android.graphics.Canvas;
import android.graphics.Color;
import android.graphics.Paint;
import android.graphics.RectF;
import android.util.AttributeSet;
import android.view.View;

public class TemperatureView extends View {
    private float currentTemperature;
    private Paint textPaint = new Paint();
    private Paint thermometerPaint = new Paint();
    private RectF thermometerOval = new RectF();
    private RectF thermometerRect = new RectF();
    private int availableWidth;
    private int availableHeight;
    private final float deviceDensity;
    private int ovalLeftBorder;
    // ... (类的其余部分)
}
```

# TemperatureView 实现详解

## 变量

如前所述，`currentTemperature` 变量将由包含 `TemperatureView` 的活动设置。

```java
private float currentTemperature;
```

接下来你可以看到两个 `Paint` 引用。一个 `Paint` 对象定义了颜色、大小、笔划宽度等等。当你在绘制图形或文本时，你可以为相应的方法调用提供一个 `Paint` 对象来优化绘制结果。您将使用两个 `Paint` 对象，一个用于文本可视化，另一个用于稍后将绘制的形状。

```java
private Paint textPaint = new Paint();
private Paint thermometerPaint = new Paint();
```

`RectF` 对象可以理解为用于定义形状边界的边界框。

```java
private RectF thermometerOval = new RectF();
private RectF thermometerRect = new RectF();
```

你将画一个温度计，所以你将画两个不同的形状：一个椭圆形的底部和一个矩形的温度条（见图 7-6）。

![images](img/9781430241973_Fig07-06.jpg)

**图 7-6。** 2D 形状创建温度计（椭圆形+长方形=温度计）

接下来的两个变量将包含 `View` 的宽度和高度。它们被用来计算你将画温度计的位置。

```java
private int availableWidth;
private int availableHeight;
```

为了能够根据设备的屏幕属性调整文本大小，您必须确定您的屏幕密度（稍后会详细介绍）。

```java
private final float deviceDensity;
```

您将绘制的描绘温度计的 2D 图形具有定义的边界。这些边界需要动态计算，以适应任何屏幕尺寸，因此您也可以将它们保存在全局变量中。

```java
private int ovalLeftBorder;
private int ovalTopBorder;
private int ovalRightBorder;
private int ovalBottomBorder;
private int rectLeftBorder;
private int rectTopBorder;
private int rectRightBorder;
private int rectBottomBorder;
```

变量就是这样。现在我们将看看方法的实现，从 `TemperatureView` 的构造函数开始。

```java
public TemperatureView(Context context, AttributeSet attrs) {
    super(context, attrs);
    textPaint.setColor(Color.BLACK);
    thermometerPaint.setColor(Color.RED);
    deviceDensity = getResources().getDisplayMetrics().density;
    TypedArray attributeArray = context.obtainStyledAttributes(attrs,
            R.styleable.temperature_view_attributes);
    int textSize = attributeArray.getInt(
            R.styleable.temperature_view_attributes_textSize, 18);
    textSize = (int) (textSize * deviceDensity + 0.5f);
    textPaint.setTextSize(textSize);
}

@Override
protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
    super.onMeasure(widthMeasureSpec, heightMeasureSpec);
    availableWidth = getMeasuredWidth();
    availableHeight = getMeasuredHeight();
    ovalLeftBorder = (availableWidth / 2) - (availableWidth / 10);
    ovalTopBorder = availableHeight - (availableHeight / 10) - (availableWidth / 5);
    ovalRightBorder = (availableWidth / 2) + (availableWidth / 10);
    ovalBottomBorder = availableHeight - (availableHeight / 10);
    //setup oval with its position centered horizontally and at the bottom of the screen
    thermometerOval.set(ovalLeftBorder, ovalTopBorder, ovalRightBorder, ovalBottomBorder);
    rectLeftBorder = (availableWidth / 2) - (availableWidth / 15);
    rectRightBorder = (availableWidth / 2) + (availableWidth / 15);
    rectBottomBorder = ovalBottomBorder - ((ovalBottomBorder - ovalTopBorder) / 2);
}

public void setCurrentTemperature(float currentTemperature) {
    this.currentTemperature = currentTemperature;
    //only draw a thermometer in the range of -50 to 50 degrees celsius
    float thermometerRectTop = currentTemperature + 50;
    if(thermometerRectTop < 0) {
        thermometerRectTop = 0;
    } else if(thermometerRectTop > 100){
        thermometerRectTop = 100;
    }
    rectTopBorder = (int) (rectBottomBorder - (thermometerRectTop *
            (availableHeight / 140)));
    //update rect borders
    thermometerRect.set(rectLeftBorder, rectTopBorder, rectRightBorder, rectBottomBorder);
    invalidate();
}

@Override
protected void onDraw(Canvas canvas) {
    super.onDraw(canvas);
    //draw shapes
    canvas.drawOval(thermometerOval, thermometerPaint);
    canvas.drawRect(thermometerRect, thermometerPaint);
    //draw text in the upper left corner
    canvas.drawText(getContext().getString(
            R.string.temperature_value, currentTemperature),
            availableWidth / 10, availableHeight / 10, textPaint);
}
```

# 自定义 View 开发指南

## 构造函数与属性初始化

如果您想将自定义的 `View` 嵌入到一个 XML 布局文件中，您需要实现一个构造函数，它不仅接受一个 `Context` 对象，还接受一个 `AttributeSet`。一旦 `View` 充气，这些将由系统设置。`AttributeSet` 包含您可以进行的 XML 定义，比如宽度和高度，甚至自定义属性。您还需要调用父 `View` 的构造函数来正确设置属性。该构造函数也用于设置 `Paint` 对象。这只需要一次，所以你可以在这里设置颜色和文本大小。

当定义文本大小时，你必须考虑到设备有不同的屏幕属性。它们可以有从小到特大的不同尺寸，每种尺寸也可以有不同的密度，从低密度到超高密度。尺寸描述了以屏幕对角线测量的实际物理尺寸。密度描述了定义的物理区域中的像素数量，通常表示为每英寸点数(dpi)。如果您要为文本定义一个固定的像素大小，它将在具有相同大小的设备之间显示非常不同。在低密度的设备上，它可以呈现得非常大，而相同大小的其他设备会呈现得非常小，因为它们具有更高的密度。

![images](img/square.jpg) **注意** 要了解更多关于屏幕尺寸和密度的信息，请访问位于 [`developer.android.com/guide/practices/screens_support.html`](http://developer.android.com/guide/practices/screens_support.html) 的 Android 开发者指南。

要解决这个问题，你需要做几件事。首先，您必须确定设备的密度，以计算您需要设置的实际像素大小，以便文本在不同设备上看起来一致。

```java
deviceDensity = getResources().getDisplayMetrics().density;
```

现在你有了密度，你只需要文本的相对大小来计算实际的像素大小。当编写自己的 `View` 元素时，您也可以为该视图定义自定义属性。在这个例子中，您将为 `TemperatureView` 定义属性 `textSize`。为了做到这一点，您必须创建一个新文件，定义所有的定制属性 `TemperatureView` 可以有。在 `res/values` 中创建一个名为 `attributes.xml` 的 XML 文件。文件的名字没有限制，你可以选择随便叫；只要确保它以 `.xml` 结尾。在这个 XML 文件中，你必须定义如清单 7-4 所示的属性。

### 清单 7-4。项目 8: attributes.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <declare-styleable name="temperature_view_attributes">
        <attr name="textSize" format="integer"/>
    </declare-styleable>
</resources>
```

接下来，您需要将 `TemperatureView` 添加到布局中，并设置它的 `textSize` 属性。如果您在 XML 布局文件中使用您自己的定制视图，您必须用它们的完全限定类名来定义它们，即它们的包名加上它们的类名。这个项目的 `main.xml` 布局文件看起来像清单 7-5 中的。

### 清单 7-5。项目 8: main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<project.eight.adk.TemperatureView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:temperatureview="http://schemas.android.com/apk/res/project.eight.adk"
    android:id="@+id/custom_view"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:background="#FFFFFF"
    temperatureview:textSize=”18”>
</project.eight.adk.TemperatureView
```

因为您不仅添加了系统属性，还添加了自己的属性，所以除了标准的系统名称空间之外，您还必须定义自己的名称空间。

```xml
xmlns:temperatureview="http://schemas.android.com/apk/res/project.eight.adk"
```

要定义您自己的名称空间，您需要指定一个名称，就像这里用 `temperatureview` 所做的那样，并添加模式位置。您之前添加的定制属性的模式位置是 [`schemas.android.com/apk/res/project.eight.adk`](http://schemas.android.com/apk/res/project.eight.adk)。模式位置的最后一个重要部分反映了您的包结构。一旦添加了模式，就可以通过添加名称空间名称作为前缀来定义定制属性 `textSize`。

```xml
temperatureview:textSize=”18”>
```

现在您已经成功配置了自定义属性 `textSize`。让我们看看如何在初始化 `TemperatureView` 时访问它的值。

```java
TypedArray attributeArray = context.obtainStyledAttributes(attrs,
    R.styleable.temperature_view_attributes);
int textSize = attributeArray.getInt(R.styleable.temperature_view_attributes_textSize, 18);
```

首先，您必须获得对一个 `TypedArray` 对象的引用，该对象包含给定的可样式化属性集的所有属性。为此，您调用当前上下文对象上的 `obtainStyledAttributes` 方法。这个方法有两个参数，当前视图的 `AttributeSet` 和您感兴趣的 styleable 属性集。在返回的 `TypedArray` 中你会找到你的 `textSize` 属性。要访问它，您可以在 `TypedArray` 上调用类型特定的 getter 方法，并提供您感兴趣的属性名称，如果找不到该属性，还可以提供一个默认值。

最后，您有了定义好的文本大小，可以用来计算设备密度所需的实际像素大小。

```java
textSize = (int) (textSize * deviceDensity + 0.5f);
```

对于 `TemperatureView` 的构造函数就是这样。接下来是 `onMeasure` 方法。

```java
@Override
protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
    super.onMeasure(widthMeasureSpec, heightMeasureSpec);
    availableWidth = getMeasuredWidth();
    availableHeight = getMeasuredHeight();
    ovalLeftBorder = (availableWidth / 2) - (availableWidth / 10);
    ovalTopBorder = availableHeight - (availableHeight / 10) - (availableWidth / 5);
    ovalRightBorder = (availableWidth / 2) + (availableWidth / 10);
    ovalBottomBorder = availableHeight - (availableHeight / 10);
    //setup oval with its position centered horizontally and at the bottom of the screen
    thermometerOval.set(ovalLeftBorder, ovalTopBorder, ovalRightBorder, ovalBottomBorder);
    rectLeftBorder = (availableWidth / 2) - (availableWidth / 15);
    rectRightBorder = (availableWidth / 2) + (availableWidth / 15);
```

rectBottomBorder = ovalBottomBorder - ((ovalBottomBorder - ovalTopBorder) / 2);

```

### `onMeasure` 方法

`onMeasure`方法继承自`View`系统类。系统调用它来计算显示`View`所需的尺寸。它在这里被覆盖以获得`View`的当前宽度和高度，以便以后可以以适当的比例绘制形状。注意，同样调用父类的`onMeasure`方法是很重要的，否则系统将抛出一个`IllegalStateException`。一旦你有了宽度和高度，你就可以定义椭圆形的边界框了，因为它以后不会改变。您还可以计算矩形四个边框中的三个。唯一依赖于当前温度的边界是顶部边界，因此将在以后进行计算。边界的计算定义了在每个设备上看起来成比例的形状。

### `setCurrentTemperature` 方法

为了更新测量的温度值以便可视化，您编写了一个名为`setCurrentTemperature`的 setter 方法，它将当前温度作为一个参数。`setCurrentTemperature`方法不仅仅是一个简单的变量设置器。它还用于更新温度计栏矩形的边界框，并使视图无效，以便重新绘制视图。

```java
public void setCurrentTemperature(float currentTemperature) {

    this.currentTemperature = currentTemperature;

    //only draw a thermometer in the range of -50 to 50 degrees celsius
    float thermometerRectTop = currentTemperature + 50;
    if(thermometerRectTop < 0) {
        thermometerRectTop = 0;
    } else if(thermometerRectTop > 100){
        thermometerRectTop = 100;
    }

    rectTopBorder = (int) (rectBottomBorder - (thermometerRectTop *
            (availableHeight / 140)));

    //update rect borders
    thermometerRect.set(rectLeftBorder, rectTopBorder, rectRightBorder, rectBottomBorder);

    invalidate();
}
```

更新矩形的边界后，你需要使`TemperatureView`无效。从`TemperatureView`的超类`View`继承而来的`invalidate`方法告诉系统这个特定的视图元素是无效的，需要重新绘制。

### `onDraw` 方法

最后一种方法是负责 2D 图形绘制的实际方法。每次需要更新时，在一个`View`上调用`onDraw`方法。你可以像在`setCurrentTemperature`方法中一样，通过调用`invalidate`方法告诉系统它需要重画。让我们来看看它的实现。

```java
@Override
protected void onDraw(Canvas canvas) {
    super.onDraw(canvas);

    //draw shapes
    canvas.drawOval(thermometerOval, thermometerPaint);
    canvas.drawRect(thermometerRect, thermometerPaint);

    //draw text in the upper left corner
    canvas.drawText(getContext().getString(
            R.string.temperature_value, currentTemperature),
            availableWidth / 10, availableHeight / 10, textPaint);
}
```

当系统调用`onDraw`方法时，它提供一个与`View`关联的`Canvas`对象。`Canvas`对象用于在其表面上绘图。draw 方法调用的顺序很重要。你可以把它想象成现实生活中的画布，你可以在上面一层一层地画。在这里你可以看到，首先一个椭圆形及其预定义的`RectF`和`Paint`对象被绘制。接下来，绘制象征温度计条的矩形。最后通过定义要绘制的文本来绘制文本可视化，其坐标和原点是左上角及其关联的`Paint`对象。编码部分到此为止。

### 测试与结果

算了这么多，终于到了看你自建温度计是否管用的时候了。部署您的应用，如果您用指尖加热热敏电阻，应该会看到温度升高。最终结果应该看起来像图 7-7 。

![images](img/9781430241973_Fig07-07.jpg)

`图 7-7。项目 8:最终结果`

### 总结

在这一章中，你学会了如何制作自己的温度计。您还学习了热敏电阻的基本知识，以及如何借助施泰因哈特-哈特方程计算环境温度。出于可视化的目的，您编写了自己的自定义 UI 元素。您还使用 2D 图形绘制了一个虚拟温度计以及当前测量温度的文本表示。