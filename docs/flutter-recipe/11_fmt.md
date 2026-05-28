# 十一、动画

动画在移动应用中扮演着重要的角色，为最终用户提供视觉反馈。本章涵盖了与 Flutter 中的动画相关的配方。

## 11.1 创建简单的动画

### 问题

你想要创建简单的动画。

### 解决办法

使用`AnimationController`类创建简单的动画。

### 讨论

Flutter 中的动画有一个值和一个状态。动画的价值可能会随着时间而改变。动画使用抽象的`Animation<T>`类来表示。`Animation`类从`Listenable`类扩展而来。您可以向`Animation`对象添加监听器，以便在值或状态发生变化时得到通知。

`AnimationController`类是`Animation<double>`类的子类。`AnimationController`类提供对它创建的动画的控制。要创建一个`AnimationController`对象，您可以提供一个下限、一个上限和一个持续时间。`AnimationController`对象的值随着持续时间从下限变化到上限。还需要一个`TickerProvider`对象。对于有状态的小部件，可以使用`TickerProviderStateMixin`或`SingleTickerProviderStateMixin`类作为 state 类的 mixin。如果只有一个`AnimationController`对象用于状态，使用`SingleTickerProviderStateMixin`会更有效。

清单 11-1 展示了一个在有状态小部件中使用`AnimationController`来动画显示图像大小的例子。在`initState()`方法的主体中创建`AnimationController`对象，并在`dispose()`方法中对其进行处理。这是典型的使用`AnimationController`的模式。`_GrowingImageState`类有`SingleTickerProviderStateMixin` mixin，所以`AnimationController`构造函数使用这个对象作为`vsync`参数。在`AnimationController`对象的监听器中，调用`setState()`方法来触发小部件的重建。`forward()`方法开始向前播放动画。在`build()`方法中，`AnimationController`对象的当前值用于控制`SizedBox`小部件的大小。在运行时，`SizedBox` widget 的大小在 10 秒内从`0`增长到`400`。

```dart
class GrowingImage extends StatefulWidget {
  @override
  _GrowingImageState createState() => _GrowingImageState();
}

class _GrowingImageState extends State<GrowingImage>
    with SingleTickerProviderStateMixin {
  AnimationController controller;

  @override
  void initState() {
    super.initState();
    controller = AnimationController(
      lowerBound: 0,
      upperBound: 400,
      duration: const Duration(seconds: 10),
      vsync: this,
    )
      ..addListener(() {
        setState(() {});
      })
      ..forward();
  }

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      width: controller.value,
      height: controller.value,
      child: Image.network('https://picsum.photos/400'),
    );
  }

  @override
  void dispose() {
    controller.dispose();
    super.dispose();
  }
}
```

Listing 11-1 Using `AnimationController`

表 11-1 显示了`AnimationController`控制动画进度的方法。

**表 11-1 控制动画的方法**

| 名字 | 描述 |
| --- | --- |
| `forward()` | 开始向前播放动画。 |
| `reverse()` | 开始反向播放动画。 |
| `stop()` | 停止动画的运行。 |
| `repeat()` | 开始运行动画，并在动画完成时重新启动。 |
| `reset()` | 将值设置为下限并停止动画。 |

动画可能处于不同的状态。`AnimationStatus` enum 代表动画的不同状态。表 11-2 显示了该枚举的所有值。您可以使用`addStatusListener()`方法添加一个监听器，以便在状态改变时得到通知。

**表 11-2 动画状态的价值**

| 名字 | 描述 |
| --- | --- |
| `forward` | 动画正向播放。 |
| `reverse` | 动画是反向播放的。 |
| `dismissed` | 动画在开始时停止。 |
| `completed` | 动画在结束时停止。 |

在清单 11-2 中，状态监听器被添加到`AnimationController`对象中。当动画处于`completed`状态时，它开始反向运行。

```dart
var controller = AnimationController(
  lowerBound: 0,
  upperBound: 300,
  duration: const Duration(seconds: 10),
  vsync: this,
)
  ..addListener(() {
    setState(() {});
  })
  ..addStatusListener((AnimationStatus status) {
    if (status == AnimationStatus.completed) {
      controller.reverse();
    }
  })
  ..forward();
```

Listing 11-2 Status listener

清单 11-1 展示了一个使用有状态窗口小部件动画的典型模式。widget 让动画的使用变得更加简单。`AnimatedWidget`构造函数需要一个`Listenable`对象。每当`Listenable`对象发出一个值时，小部件就重新构建自己。清单 11-3 显示了一个使用`AnimatedWidget`的例子。虽然`AnimatedWidget`类通常与`Animation`对象一起使用，但是你仍然可以将它与任何`Listenable`对象一起使用。

```dart
class AnimatedImage extends AnimatedWidget {
  AnimatedImage({Key key, this.animation})
      : super(key: key, listenable: animation);

  final Animation<double> animation;

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      width: animation.value,
      height: animation.value,
      child: Image.network('https://picsum.photos/300'),
    );
  }
}
```

Listing 11-3 Example of `AnimatedWidget`

## 11.2 使用线性插值创建动画

### 问题

您希望使用线性插值为其他数据类型创建动画。

### 解决办法

使用`Tween`类及其子类。

### 讨论

`AnimationController`类使用`double`作为它的值类型。双精度值对于有大小或位置的动画很有用。您可能仍然需要动画显示其他类型的数据。例如，您可以将背景颜色从红色变为绿色。对于这些场景，你可以使用`Tween`类及其子类。

`Tween`类表示开始值和结束值之间的线性插值。要创建一个`Tween`对象，您需要提供这两个值。`Tween`对象可以提供值给动画使用。通过对另一个`Animation`对象使用`animate()`方法，您可以创建一个新的`Animation`对象，它由提供的`Animation`对象驱动，但是使用来自`Tween`对象的值。`Tween`的子类需要实现`lerp()`方法，该方法获取动画值并返回插值。

在清单 11-4 中，`AnimatedColor`小部件使用`Animation<Color>`对象来更新背景颜色。`ColorTween`对象是用开始值`Colors.red`和结束值`Colors.green`创建的。

```dart
class AnimatedColorTween extends StatefulWidget {
  @override
  _AnimatedColorTweenState createState() => _AnimatedColorTweenState();
}

class _AnimatedColorTweenState extends State<AnimatedColorTween>
    with SingleTickerProviderStateMixin {
  AnimationController controller;
  Animation<Color> animation;

  @override
  void initState() {
    super.initState();
    controller = AnimationController(
      duration: const Duration(seconds: 10),
      vsync: this,
    );
    animation =
        ColorTween(begin: Colors.red, end: Colors.green).animate(controller);
    controller.forward();
  }

  @override
  Widget build(BuildContext context) {
    return AnimatedColor(
      animation: animation,
    );
  }

  @override

  void dispose() {
    controller.dispose();
    super.dispose();
  }
}

class AnimatedColor extends AnimatedWidget {
  AnimatedColor({Key key, this.animation})
      : super(key: key, listenable: animation);

  final Animation<Color> animation;

  @override
  Widget build(BuildContext context) {
    return Container(
      width: 300,
      height: 300,
      decoration: BoxDecoration(color: animation.value),
    );
  }

}

Listing 11-4Example of ColorTween
```

对于不同的对象，`Tween`还有很多其他的子类，包括`AlignmentTween`、`BorderTween`、`BoxConstraintsTween`、`DecorationTween`、`EdgeInsetsTween`、`SizeTween`、`TextStyleTween`等等。

## 11.3 创建曲线动画

### 问题

你想创造曲线动画。

### 解决办法

使用`CurvedAnimation`或`CurveTween`类。

### 讨论

除了线性动画之外，您还可以创建使用曲线来调整变化率的曲线动画。曲线是一个单位区间到另一个单位区间的映射。`Curve`类及其子类是曲线的内置类型。`Curve`类的`transform()`方法返回给定点的曲线映射值。曲线必须将输入`0.0`映射到`0.0`并将`1.0`映射到`1.0`。表 11-3 显示了不同类型的曲线。

表 11-3 不同类型的曲线

| 名字 | 描述 |
| --- | --- |
| `Cubic` | 由两个控制点定义的三次曲线。用四个 double 值作为这两个点的 x 和 y 坐标创建。 |
| `ElasticInCurve` | 振荡曲线，当超过其界限时，其幅度增加。随着振荡的持续时间而产生。 |
| `ElasticOutCurve` | 超越界限时幅度缩小的振荡曲线。随着振荡的持续时间而产生。 |
| `ElasticInOutCurve` | 振荡曲线增长，然后缩小幅度，同时超越其界限。随着振荡的持续时间而产生。 |
| `Interval` | 用`begin`、`end`和一个`curve`创建。其值在`begin`之前为 0.0，在`end`之后为 1.0。开始和结束之间的值由曲线定义。 |
| `SawTooth` | 重复给定次数的锯齿曲线。 |
| `Threshold` | 在阈值之前为 0.0，然后跳到 1.0 的曲线。 |

您可以使用表 11-3 中`Curve`子类的构造函数来创建新曲线，或者使用`Curves`类中的常量。对于大多数情况来说，`Curves`类中的常量已经足够好了。对于一个`Curve`对象，你可以使用`flipped`属性得到一条新的曲线，它是这条曲线的反转。

使用`Curve`对象，你可以使用`CurvedAnimation`类创建曲线动画。表 11-4 显示了`CurvedAnimation`构造器的参数。如果`reverseCurve`参数为空，指定的曲线用于两个方向。

表 11-4 曲线动画参数

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `parent` | `Animation<double>` | 应用曲线的动画。 |
| `curve` | `Curve` | 向前使用的曲线。 |
| `reverseCurve` | `Curve` | 向后使用的曲线。 |

在清单 11-5 中，`AnimatedBox`小部件使用动画值来确定盒子的左边位置。`CurvedAnimation`物体是用`Curves.easeInOut`曲线创建的。

```dart
class CurvedPosition extends StatefulWidget {
  @override
  _CurvedPositionState createState() => _CurvedPositionState();
}

class _CurvedPositionState extends State<CurvedPosition>
    with SingleTickerProviderStateMixin {
  AnimationController controller;
  Animation<double> animation;

  @override
  void initState() {
    super.initState();
    controller = AnimationController(
      duration: const Duration(seconds: 5),
      vsync: this,
    )..forward();
    animation = CurvedAnimation(parent: controller, curve: Curves.easeInOut);
  }

  @override
  Widget build(BuildContext context) {
    return AnimatedBox(
      animation: animation,
    );
  }

  @override
  void dispose() {
    controller.dispose();
    super.dispose();
  }
}

class AnimatedBox extends AnimatedWidget {
  AnimatedBox({Key key, this.animation})
      : super(key: key, listenable: animation);

  final Animation<double> animation;
  final double _width = 400;

  @override
  Widget build(BuildContext context) {
    return Container(
      width: _width,
      height: 20,
      child: Stack(
        children: <Widget>[
          Positioned(
            left: animation.value * _width,
            bottom: 0,
            child: Container(
              width: 10,
              height: 10,
              decoration: BoxDecoration(color: Colors.red),
            ),
          )

        ],
      ),
    );
  }
}

Listing 11-5CurvedAnimation
```

`CurveTween`类使用一个`Curve`对象来转换动画的值。当需要用另一个`Tween`对象链接曲线动画时，可以使用`CurveTween`对象。

## 11.4 链接补间动画

### 问题

你想连锁补间。

### 解决办法

使用`Animatable`类的`chain()`方法或者动画类的`drive()`方法。

### 讨论

`Animatable`是`Tween`、`CurveTween`和`TweenSequence`类的超类。给定一个`Animatable`对象，你可以用另一个`Animatable`对象作为父对象来使用`chain()`方法。对于给定的输入值，首先评估父`Animatable`对象，然后将结果用作当前`Animatable`对象的输入。你可以使用多种`chain()`方法来创建复杂的动画。

在清单 11-6 中，`Tween`对象与另一个`CurveTween`对象链接在一起。

```dart
var animation = Tween(begin: 0.0, end: 300.0)
  .chain(CurveTween(curve: Curves.easeOut))
  .animate(controller);

Listing 11-6Chain tweens
```

你也可以使用`Animation`类的`drive()`方法来链接一个`Animatable`对象。

## 11.5 创建补间序列

### 问题

您想要为不同的阶段创建补间序列。

### 解决办法

使用`TweenSequence`类。

### 讨论

通过使用`TweenSequence`类，你可以为动画的不同阶段使用不同的`Animatable`对象。一个`TweenSequence`对象由一列`TweenSequenceItem`对象定义。每个`TweenSequenceItem`对象都有一个`Animatable`对象和一个权重。权重定义了该`TweenSequenceItem`对象在其父`TweenSequence`对象的整个持续时间中的相对百分比。

在清单 11-7 中，动画是用 40%的线性补间和 60%的曲线补间创建的。

```dart
var animation = TweenSequence([
  TweenSequenceItem(
    tween: Tween(begin: 0.0, end: 100.0),
    weight: 40,
  ),
  TweenSequenceItem(
    tween: Tween(begin: 100.0, end: 300.0)
        .chain(CurveTween(curve: Curves.easeInOut)),
    weight: 60,
  )
]).animate(controller);

Listing 11-7Example of TweenSequence
```

## 11.6 运行同步动画

### 问题

您想要在`AnimatedWidget`中同时运行动画。

### 解决办法

使用`Animatable`类的`evaluate()`方法。

### 讨论

`AnimatedWidget`构造函数只支持一个`Animation`对象。如果你想在一个`AnimatedWidget`对象中使用多个动画，你需要在`AnimatedWidget`对象中创建多个`Tween`对象，并使用`evaluate()`方法获取`Animation`对象的值。

在清单 11-8 中，`_leftTween`和`_bottomTween`对象分别决定左边和底部的属性。

## 11.7 创建交错动画

### 问题

您想要创建连续或重叠的动画。

### 解决办法

使用`Interval`类。

### 讨论

使用`TweenSequence`类，你可以创建一个补间序列。然而，在`TweenSequence`对象中指定的补间不能重叠。要创建重叠动画，可以使用`Interval`曲线来指定动画的开始和结束时间。

在清单 11-9 中，三个`Tween`对象以`Interval`对象中指定的不同间隔进行动画。这些`Tween`对象由同一个`Animation`对象控制。

```dart
class AnimatedContainer extends StatelessWidget {
  AnimatedContainer({Key key, this.animation})
      : width = Tween(begin: 0.0, end: 300.0).animate(CurvedAnimation(
            parent: animation,
            curve: Interval(0.0, 0.5, curve: Curves.easeInOut))),
        height = Tween(begin: 0.0, end: 200.0).animate(CurvedAnimation(
            parent: animation,
            curve: Interval(0.2, 0.7, curve: Curves.bounceInOut))),
        backgroundColor = ColorTween(begin: Colors.red, end: Colors.green)
            .animate(CurvedAnimation(
                parent: animation,
                curve: Interval(0.3, 1.0, curve: Curves.elasticInOut))),
        super(key: key);

  final Animation<double> animation;
  final Animation<double> width;
  final Animation<double> height;
  final Animation<Color> backgroundColor;

  Widget _build(BuildContext context, Widget child) {
    return Container(
      width: width.value,
      height: height.value,
      decoration: BoxDecoration(color: backgroundColor.value),
      child: child,
    );
  }

  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: animation,
      builder: _build,
    );
  }
}
```

**清单 11-9** 交错动画

## 11.8 创建英雄动画

### 问题

您想要在两条路线上制作元素动画。

### 解决办法

使用`Hero`小工具。

### 讨论

当从当前路线切换到新路线时，最好在新路线中有一些元素来指示导航上下文。例如，当前路线显示项目列表。当用户点击一个项目来导航到详细路线时，新路线应该有一个小部件来显示所选项目的简要信息。

`Hero`微件在两条路线之间共享。用一个标签和一个子部件创建一个`Hero`部件。标签是`Hero`小部件的唯一标识符。如果源路线和目标路线都有一个带有相同标签的`Hero`小部件，那么在路线转换期间，源路线中的`Hero`小部件将被动画显示到目标路线中的位置。英雄小部件的标签在同一个小部件树中必须是唯一的。

在清单 11-10 中，`ImageHero`类包装了一个在`SizedBox`小部件中显示图像的`Hero`小部件。标签被设置为图像的 URL。

```dart
class ImageHero extends StatelessWidget {
  ImageHero({Key key, this.imageUrl, this.width, this.height})
      : super(key: key);

  final String imageUrl;
  final double width;
  final double height;

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      width: width,
      height: height,
      child: Hero(
        tag: imageUrl,
        child: Image.network(imageUrl),
      ),
    );
  }
}
```

**清单 11-10** `Hero`小部件

清单 11-11 显示了显示图像列表的当前路线。`ImageHero`小部件被包装在一个`GridTile`小部件中。用`ImageView`小工具点击图像导航到新路线。

```dart
class AnimatedBox extends AnimatedWidget {
  AnimatedBox({Key key, this.animation})
      : super(key: key, listenable: animation);

  final Animation<double> animation;
  final double _width = 400;
  final double _height = 300;
  static final _leftTween = Tween(begin: 0, end: 1.0);
  static final _bottomTween = CurveTween(curve: Curves.ease);

  @override
  Widget build(BuildContext context) {
    return Container(
      width: _width,
      height: _height,
      margin: EdgeInsets.all(10),
      decoration: BoxDecoration(border: Border.all()),
      child: Stack(
        children: <Widget>[
          Positioned(
            left: _leftTween.evaluate(animation) * _width,
            bottom: _bottomTween.evaluate(animation) * _height,
            child: Container(
              width: 10,
              height: 10,
              decoration: BoxDecoration(color: Colors.red),
            ),
          )

        ],
      ),
    );
  }
}
```

**清单 11-8** 同时动画

```markdown
# 11.9 使用常见转换

## 问题

你想有一个简单的方法来使用不同类型的`Tween`对象来制作动画。

## 解决办法

使用不同类型的过渡。

## 讨论

通常使用不同类型的`Tween`对象来为部件的不同方面制作动画。你可以使用`AnimatedWidget`或`AnimatedBuilder`类来处理`Tween`对象。Flutter SDK 提供了几个过渡小部件，使某些动画易于使用。

`ScaleTransition`微件动画显示微件的比例。要创建一个`ScaleTransition`对象，您需要提供一个`Animation<double>`对象作为标尺。`alignment`参数指定缩放坐标原点相对于框的对齐。清单 11-13 显示了一个`ScaleTransition`的例子。

```dart
class ScaleBox extends StatelessWidget {
  ScaleBox({Key key, Animation<double> animation})
      : _animation = CurveTween(curve: Curves.ease).animate(animation),
        super(key: key);

  final Animation<double> _animation;

  @override
  Widget build(BuildContext context) {
    return ScaleTransition(
      scale: _animation,
      alignment: Alignment.centerLeft,
      child: Container(
        height: 100,
        decoration: BoxDecoration(color: Colors.red),
      ),
    );
  }
}
```

清单 11-13 `ScaleTransition`示例

过渡小部件的另一个例子是制作不透明度动画的`FadeTransition`小部件。清单 11-14 显示了一个`FadeTransition`的例子。

```dart
class FadeBox extends StatelessWidget {
  FadeBox({Key key, Animation<double> animation})
      : _animation = CurveTween(curve: Curves.ease).animate(animation),
        super(key: key);

  final Animation<double> _animation;

  @override
  Widget build(BuildContext context) {
    return FadeTransition(
      opacity: _animation,
      child: Container(
        height: 100,
        decoration: BoxDecoration(color: Colors.red),
      ),
    );
  }
}
```

清单 11-14 `FadeTransition`示例

# 11.10 创建物理模拟

## 问题

你想用物理模拟。

## 解决办法

使用`physics`库中的模拟。

## 讨论

`animation`库中的动画要么是线性的，要么是弯曲的。`physics`库提供物理模拟，包括弹簧、摩擦力和重力。`Simulation`类是所有模拟的基类。模拟也随着时间而变化。对于一个时间点，方法`x()`返回位置，方法`dx()`返回速度，方法`isDone()`返回模拟是否完成。给定一个`Simulation`对象，你可以使用`AnimationController`类的`animateWith()`方法来驱动这个模拟动画。

`SpringSimulation`类代表一个附着在弹簧上的粒子的模拟。要创建一个`SpringSimulation`对象，你可以提供表 11-5 中列出的参数。

表 11-5 弹簧模拟参数

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `spring` | `SpringDescription` | 对春天的描述。 |
| `start` | `double` | 开始距离。 |
| `end` | `double` | 终点距离。 |
| `velocity` | `double` | 初始速度。 |
| `tolerance` | `Tolerance` | 距离、持续时间和速度的差异幅度被视为相等。 |

```dart
class ImagesPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Images'),
      ),
      body: GridView.count(
        crossAxisCount: 2,
        children: List.generate(8, (int index) {
          String imageUrl = 'https://picsum.photos/300?random&$index';
          return GridTile(
            child: InkWell(
              onTap: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (BuildContext context) {
                    return ImageView(imageUrl: imageUrl);
                  }),
                );
              },
              child: ImageHero(
                imageUrl: imageUrl,
                width: 300,
                height: 300,
              ),
            ),
          );
        }),
      ),
    );
  }
}
```

清单 11-11 当前路由与`ImageHero`

清单 11-12 显示了`ImageView`小部件。它还有一个与所选图像标签相同的`ImageHero`小部件。这是动画工作所必需的。

```dart
class ImageView extends StatelessWidget {
  ImageView({Key key, this.imageUrl}) : super(key: key);
  final String imageUrl;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Image'),
      ),
      body: Row(
        children: <Widget>[
          ImageHero(
            width: 50,
            height: 50,
            imageUrl: imageUrl,
          ),
          Expanded(
            child: Text('Image Detail'),
          ),
        ],
      ),
    );
  }
}
```

清单 11-12 新路由与`ImageHero`
```

### 要创建`SpringDescription`对象，您可以使用带有参数的`SpringDescription()`构造函数来指定质量、刚度和阻尼系数。`SpringDescription.withDampingRatio()`构造器用阻尼比代替阻尼系数。清单`11-15`显示了一个创建`SpringSimulation`对象的例子。

```dart
SpringSimulation _springSimulation = SpringSimulation(
  SpringDescription.withDampingRatio(
    mass: 1.0,
    stiffness: 50,
    ratio: 1.0,
  ),
  0.0,
  1.0,
  1.0)
..tolerance = Tolerance(distance: 0.01, velocity: double.infinity);

Listing 11-15Spring simulation
```

### 使用弹簧模拟的一个更简单的方法是使用`AnimationController`类的`fling()`方法。该方法使用临界阻尼弹簧驱动动画。

### 代表一个遵循牛顿第二运动定律的粒子的模拟。表`11-6`显示了`GravitySimulation`构造器的参数。

表`11-6` 重力模拟参数

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `acceleration` | `double` | 粒子的加速度。 |
| `distance` | `double` | 初始距离。 |
| `endDistance` | `double` | 要进行模拟的结束距离。 |
| `velocity` | `double` | 初始速度。 |

在清单`11-16`中，`SimulationController` widget 使用一个模拟对象来驱动动画。

```dart
typedef BuilderFunc = Widget Function(BuildContext, Animation<double>);

class SimulationController extends StatefulWidget {
  SimulationController({Key key, this.simulation, this.builder})
      : super(key: key);
  final Simulation simulation;
  final BuilderFunc builder;

  @override
  _SimulationControllerState createState() => _SimulationControllerState();
}

class _SimulationControllerState extends State<SimulationController>
    with SingleTickerProviderStateMixin {
  AnimationController controller;

  @override
  void initState() {
    super.initState();
    controller = AnimationController(

      vsync: this,
    )..animateWith(widget.simulation);
  }

  @override
  Widget build(BuildContext context) {
    return widget.builder(context, controller.view);
  }

  @override
  void dispose() {
    controller.dispose();
    super.dispose();
  }
}

Listing 11-16Use simulation with animation
```

## 11.11 摘要

本章涵盖了与 Flutter 中的动画相关的配方。`AnimationController`类用于控制动画。`Tween`类的子类为不同类型的数据创建线性动画。`AnimatedWidget`和`AnimatedBuilder`是使用动画的有用小部件。在下一章，我们将讨论在 Flutter 中与本地平台的集成。