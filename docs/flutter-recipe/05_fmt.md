# 五、布局小部件

在构建用户界面时，布局总是一项具有挑战性的任务。就移动应用而言，考虑到设备的大量不同屏幕分辨率，布局要复杂得多。本章介绍了 Flutter 布局的相关方法。

## 5.1 了解 Flutter 中的布局

### 问题

你想知道在 Flutter 中布局是如何工作的。

### 解决办法

Flutter 中的布局是由一组小部件实现的。这些布局小部件包装其他小部件，以应用不同的布局约束。

### 讨论

对于移动应用，布局必须能够适应不同的屏幕分辨率，而无需编写大量难以维护的代码。幸运的是，随着布局技术的发展，现在构建响应式布局更容易了。如果你有使用 CSS 进行 web 开发的经验，你可能听说过 W3C 的 CSS 灵活框布局模块规范(`https://www.w3.org/TR/css-flexbox-1/`)。flex 布局模型非常强大，因为它允许开发人员表达布局应该是什么样子，而不是如何实现实际的布局。这种声明式方法将繁重的工作转移到底层框架。结果布局代码更容易理解和维护。

例如，如果您想在容器的中心放置一个盒子，旧的方法可能需要计算盒子和容器的大小来确定盒子的位置。使用 flex 布局时，布局可以简化为清单 5-1 中的 CSS 代码。

```css
.container {
  display: flex;
  width: 400px;
  height: 400px;
  justify-content: center;
  align-items: center;
  border: 1px solid green;
}

.item {
  width: 200px;
  height: 200px;
  border: 1px solid red;
}
```

Listing 5-1 CSS code to center an item

flex 布局的理念现在不仅用于网页设计，也用于移动应用。React Native 使用 flex 布局(`https://facebook.github.io/react-native/docs/flexbox`)。Flutter 也采用了 flex 布局的思想。正如菜谱 4-1 中所讨论的，布局是作为小部件实现的。你可以在 Flutter 中看到像`Flex`、`Row`、`Column`和`Flexible`这样的小部件类，它们的名字来源于 flex 布局概念。CSS 中的 flex 布局模型超出了本书的范围。然而，理解这个 W3C 规范仍然是有价值的，它可以帮助您更好地理解 Flutter 中的 flex 布局。

### 渲染对象

Flutter 中的布局算法负责确定渲染树中每个`RenderObject`实例的尺寸和位置。`RenderObject` class 非常灵活，可以使用任何坐标系或布局协议。`RenderObject`类用`layout()`方法定义了基本的布局协议。`layout()`方法有一个必需的`Constraints`类型的位置参数。类指定了孩子必须遵守的布局约束。对于一个特定的`Constraints`实例，可能有多个结果可以满足它。只要允许，孩子可以自由使用这些结果。有时，一个`Constraints`实例可能只给子进程留下一个有效的结果。这种`Constraints`实例据说很紧。严格约束通常不太灵活，但是它们提供了更好的性能，因为具有严格约束的小部件不需要重新布局。

`layout()`方法有一个命名参数`parentUsesSize`来指定父节点是否需要使用子节点计算的布局信息。如果`parentUsesSize`为真，意味着父布局依赖于子布局。在这种情况下，每当孩子需要布局时，家长可能也需要布局。布局完成后，每个`RenderObject`实例将有一些字段被设置为包含布局信息。实际存储的信息取决于布局实现。这条布局信息存储在`parentData`属性中。

默认情况下，Flutter 使用由`RenderBox`类实现的 2D 笛卡尔坐标系。`RenderBox`类用`BoxConstraints`类实现了盒子布局模型。在盒子布局模型中，每个`RenderBox`实例被视为一个矩形，其大小被指定为一个`Size`实例。每个盒子都有自己的坐标系。左上角的坐标是(0，0)，右下角的坐标是(宽度，高度)。`RenderBox`类使用`BoxParentData`作为布局数据的类型。`BoxParentData.offset`属性指定在父坐标系中绘制子对象的偏移量。

### 框约束

一个`BoxConstraints`实例由四个命名的双参数指定:`minWidth`、`maxWidth`、`minHeight`和`maxHeight`。这些值必须满足以下规则。`double.infinity`是约束的有效值:

*   0.0 <= `minWidth` < = `maxWidth` < = `double.infinity`

*   0.0 <= `minHeight` < = `maxHeight` < = `double.infinity`

在框布局之后，`RenderBox`实例的大小必须满足应用于它的`BoxConstraints`实例的约束:

*   `minWidth` < = `Size.width` < = `maxWidth`

*   `minHeight` < = `Size.height` < = `maxHeight`。

如果轴中的最小约束和最大约束相同，则该轴被严格约束。例如，如果`minWidth`和`maxWidth`的值相同，那么 width 是紧的。当宽度和高度都很紧的时候，一个`BoxConstraints`实例被称为是紧的。如果一个轴上的最小约束是`0.0`，那么这个轴是松散的。如果最大约束在一个轴上不是无限的，那么这个轴是有界的；否则，这个轴是无界的。

### 布局算法

在长方体布局模型中，布局是使用渲染树一次完成的。它首先通过传递约束来遍历渲染树。在此阶段，渲染对象使用其父对象传递的约束进行布局。在第二阶段，它通过传递确定每个渲染对象的大小和偏移的具体结果来遍历渲染树。

### 布局小部件

Flutter 为不同的布局需求提供了一组布局小部件。这些小部件有两类。第一类是包含单个子组件的小部件，它们是`SingleChildRenderObjectWidget`类的子类。第二类是可以包含多个孩子的小部件，这些孩子是`MultiChildRenderObjectWidget`类的子类。这些小部件的构造函数也有类似的模式。第一个命名参数是类型为`Key`的`key`。单个子布局小部件构造器的最后一个命名参数是`Widget`类型的`child`，而多个子布局小部件构造器的最后一个命名参数是`List<Widget>`类型的`children`。

这些布局小部件是`RenderObjectWidget`类的子类。`RenderObjectWidget`类用于配置`RenderObjectElement`包`RenderObjectElement`包`RenderObject`包

## 5.2 将小部件放在中央

### 问题

您希望将一个小部件放在另一个小部件的中心。

### 解决办法

用一个`Center`小部件包装这个小部件。

### 讨论

要将一个小部件放在另一个小部件的中央，只需将该小部件包装在一个`Center`小部件中。这个小部件将被水平和垂直放置在`Center`小部件的中心。这个`Center`小部件将是原始父小部件的子部件。中心构造函数有两个命名参数`widthFactor`和`heightFactor`，分别指定宽度和高度的尺寸因子。清单 5-2 展示了一个使用`Center`小部件的例子。

```dart
Center(
  widthFactor: 2.0,
  heightFactor: 2.0,
  child: Text("Center"),
)
```

Listing 5-2 Example of Center widget

`Center` widget 实际上是`Align` widget 的子类，带有`Alignment.center`的`alignment`集合。`Center`微件的行为与配方 5-3 中讨论的`Align`微件相同。

## 5.3 对齐小部件

### 问题

您希望将一个小部件与其父小部件的不同位置对齐。

### 解决办法

用一个`Align`小部件包装这个小部件。

### 讨论

使用`Align`微件，您可以在不同位置对齐子微件。`Align`小部件构造器有一个`AlignmentGeometry`类型的命名参数 alignment 来指定对齐。`Center` widget 实际上是一种特殊的`Align` widget，其`alignment`总是设置为`Alignment.center`。`Align` widget 构造器也有命名参数`widthFactor`和`heightFactor`。

class 有两个子类用于不同的情况。`Alignment`类代表视觉坐标中的对齐。`Alignment`有两个属性`x`和`y`来表示 2D 坐标系矩形中的位置。属性`x`和`y`分别指定水平和垂直方向上的位置。`Alignment(0.0, 0.0)`表示矩形的中心。单位 1.0 表示从矩形的中心到一边的距离。单位 2.0 表示矩形在特定方向上的长度。例如，x 的值 2.0 表示矩形的宽度。`x`的正值表示位置在中心的右侧，而`x`的负值表示位置在左侧。同样的规则也适用于`y`的值。`Align`有几个常用位置的常量；见表 5-1 。

表 5-1 对齐常数

| 名字 | 价值 | 描述 |
| --- | --- | --- |
| `bottomCenter` | `Alignment(0.0, 1.0)` | 底边的中心点。 |
| `bottomLeft` | `Alignment(-1.0, 1.0)` | 底边最左边的点。 |
| `bottomRight` | `Alignment(1.0, 1.0)` | 底边最右边的点。 |
| `center` | `Alignment(0.0, 0.0)` | 水平和垂直居中。 |
| `centerLeft` | `Alignment(-1.0, 0.0)` | 左边缘的中心点。 |
| `centerRight` | `Alignment(1.0, 0.0)` | 右边缘的中心点。 |
| `topCenter` | `Alignment(0,0, -1.0)` | 顶边的中心点。 |
| `topLeft` | `Alignment(-1.0, -1.0)` | 顶边最左边的点。 |
| `topRight` | `Alignment(1.0, -1.0)` | 顶边的最右点。 |

如果要在对齐时考虑文本方向，需要使用`AlignmentDirectional`类而不是`Alignment`类。`AlignmentDirectional`类拥有`start`属性而非`x`。`start`值的增长方向与文本方向相同。当文本方向为从左向右时，start 的值与`Alignment`中的`x`含义相同。如果文本方向是从右向左，则`start`的值与`Alignment`中的`x`相反。`AlignmentDirectional`类也有几个常量用于常用的位置；见表 5-2 。这些常量用`start`和`end`代替`left`和`right`来表示不同的方向。

表 5-2 alignmentdireactional 常数

| 名字 | 价值 | 描述 |
| --- | --- | --- |
| `bottomCenter` | `AlignmentDirectional (0.0, 1.0)` | 底边的中心点。 |
| `bottomStart` | `AlignmentDirectional(-1.0, 1.0)` | 起点侧的底角。 |
| `bottomEnd` | `AlignmentDirectional(1.0, 1.0)` | 端侧的底角。 |
| `center` | `AlignmentDirectional (0.0, 0.0)` | 水平和垂直居中。 |
| `centerStart` | `AlignmentDirectional(-1.0, 0.0)` | 起始边的中心点。 |
| `centerEnd` | `AlignmentDirectional(1.0, 0.0)` | 末端边缘的中心点。 |
| `topCenter` | `AlignmentDirectional(0,0, -1.0)` | 顶边的中心点。 |
| `topStart` | `AlignmentDirectional(-1.0, -1.0)` | 起点侧的顶角。 |
| `topEnd` | `AlignmentDirectional(1.0, -1.0)` | 端侧的顶角。 |

`AlignmentGeometry`的`resolve()`方法接受一个类型为`TextDirection`的参数，并返回一个`Alignment`实例。您可以使用这个方法将一个`AlignmentDirectional`实例转换成一个`Alignment`实例。

传递给其子对象的 `constrained` 是在这个小部件的 `constraints` 对象上调用`loosen()`方法的结果。这意味着孩子可以选择不超过这个部件的尺寸。小部件本身的大小取决于参数`widthFactor`和`heightFactor`的值及其约束对象。对于宽度，如果`widthFactor`不为空或者`constraints.maxWidth`为`double.infinity`，则宽度是受约束条件约束的最接近`childWidth * (widthFactory ?? 1.0)`的值。否则，宽度由约束决定。同样的规则也适用于身高。

清单 5-3 展示了一个使用`Align`小部件的例子。

```dart
Align(
  alignment: Alignment.topLeft,
  child: SizedBox(
    width: 200,
    height: 200,
    child: Center(
      child: Text("TopLeft"),
    ),
  ),
)
```

## 5.4 对小部件施加约束

### 问题

您希望对小部件施加布局约束。

### 解决办法

使用`ConstrainedBox`或`SizedBox`。

### 讨论

如配方 5-1 所述，`Constraints`和`BoxContraints`实例通常分别用于`RenderObject`和`RenderBox`的`layout()`方法中。构建小部件树时，您可能还想对小部件施加布局约束。在这种情况下，可以使用`ConstrainedBox` widget。`ConstrainedBox`构造函数有一个必需的类型为`BoxConstraints`的命名参数约束，用于指定施加在子对象上的约束。

`SizedBox` widget 可以被视为一种特殊的`ConstrainedBox`。`SizedBox`已经命名了参数`width`和`height`，用于使用`BoxConstraints.tightFor()`方法创建一个紧约束。`SizedBox(width: width, height: height, child: child)`与`ConstrainedBox(constraints: BoxConstraints.tightFor(width: width, height: height), child: child)`相同。如果你想施加严格的约束，那么`SizedBox`比`ConstrainedBox`更方便。`SizedBox`有其他常用用例的命名构造函数；见表 5-3 。

表 5-3 SizedBox 构造函数

| 名字 | 意义 | 描述 |
| --- | --- | --- |
| `SizedBox.expand()` | `SizedBox(width: double.infinity, height: double.infinity)` | 只要它的父节点允许。 |
| `SizedBox.shrink()` | `SizedBox(width: 0.0, height: 0.0)` | 尽可能小。 |
| `SizedBox.fromSize()` | `SizedBox(width: size.width; height: size.height)` | 具有指定大小的盒子。 |

应用于子部件的实际约束是提供的`constraints`参数和由`ConstrainedBox`或`SizedBox`的父部件提供的约束的组合。通过调用`providedContraints.enforce(parentContraints)`完成组合。结果约束尊重父约束，并尽可能接近所提供的约束。`ConstrainedBox`或`SizedBox`的大小是布局后子控件的大小。

清单 5-4 展示了使用`ConstrainedBox`和`SizedBox`的四个例子。第一个例子是典型的`SizedBox`使用模式。带有`SizedBox.shrink()`的第二个示例导致图像不显示。第三个例子是典型的`ConstrainedBox`使用模式。最后一个例子显示了一个`ConstrainedBox`实例如何考虑来自父实例的约束。

```dart
SizedBox(
  width: 100,
  height: 100,
  child: Text('SizedBox'),
)

SizedBox.shrink(
  child: Image.network('https://picsum.photos/50'),
)

ConstrainedBox(
  constraints: BoxConstraints(
    maxWidth: 50,
    minHeight: 50,
  ),
  child: Text('ConstrainedBox'),
)

ConstrainedBox(
  constraints: BoxConstraints(
    maxWidth: 200,
  ),
  child: ConstrainedBox(
    constraints: BoxConstraints(
      maxHeight: 200,
    ),
    child: Image.network('https://picsum.photos/300'),
  ),
)
```

Listing 5-4 Examples of `ConstrainedBox` and `SizedBox`

## 5.5 不对小部件施加任何限制

### 问题

您希望对小部件施加约束，以允许它们以自然大小呈现。

### 解决办法

使用`UnconstrainedBox`。

### 讨论

`UnconstrainedBox`是配方 5-4 中`ConstrainedBox`的反义词。`UnconstrainedBox`对其子不加约束。孩子可以在`UnconstrainedBox`实例提供的无限空间上自由渲染。`UnconstrainedBox`将通过遵循自身约束的限制，尝试使用子部件的大小来确定自身的大小。

如果子微件的尺寸大于`UnconstrainedBox`所能提供的最大尺寸，子微件将被裁剪。否则，子小部件将根据类型`AlignmentGeometry`的参数`alignment`的值进行对齐。如果子级溢出了父级，则在调试模式下会显示一条警告。使用`UnconstrainedBox`时，仍然可以使用`Axis`类型的参数`constrainedAxis`向一个轴添加约束。则仅允许子对象在另一个轴上不受约束地进行渲染。

在清单 5-5 中，`UnconstrainedBox`小部件被放置在一个具有固定宽度和高度的`SizedBox`小部件中。`UnconstrainedBox`小部件被限制在水平轴上，这意味着最小和最大宽度都是 100 像素。图像的宽度是 200 像素，因此它被缩小到 100 像素以满足宽度限制。这导致图像高度缩小到 150 像素，超过了父`SizedBox`小部件的最大高度 100 像素。在调试模式下运行时，您可以看到警告消息，上面和下面溢出了 25px。

```dart
SizedBox(
  width: 100,
  height: 100,
  child: UnconstrainedBox(
    constrainedAxis: Axis.horizontal,
    child: Image.network('https://picsum.photos/200/300'),
  ),
)
```

Listing 5-5 Example of `UnconstrainedBox`

## 5.6 忽略父窗口时对窗口小部件施加约束

### 问题

无论小部件放在哪里，您都希望施加约束。

### 解决办法

使用`OverflowBox`。

### 讨论

当对小部件施加约束时，通常会考虑父小部件的约束。尊重父约束使得小部件的布局灵活，以适应不同的用例。有时，您可能希望小部件只考虑显式提供的约束，而忽略父约束。在这种情况下，可以使用`OverflowBox`。

`OverflowBox`构造器已经命名了参数`alignment`、`minWidth`、`maxWidth`、`minHeight`和`maxHeight`。如果任何约束相关参数为空，则使用父约束的相应值。如果为所有四个约束相关的参数提供非空值，那么`OverflowBox`的子元素的布局与当前的小部件完全无关。

在清单 5-6 中，`OverflowBox`小部件是用所有四个约束相关参数的非空值创建的，所以即使它被放在`SizedBox`小部件中，它的大小也总是`Size(200, 200)`。

```dart
SizedBox(
  width: 100,
  height: 100,
  child: OverflowBox(
    minWidth: 200,
    minHeight: 200,
    maxWidth: 200,
    maxHeight: 200,
    child: Image.network('https://picsum.photos/300'),
  ),
)
```

Listing 5-6 Example of `OverflowBox`

## 5.7 限制大小以允许子部件溢出

### 问题

您希望小部件有一个大小，并允许子小部件溢出。

### 解决办法

使用`SizedOverflowBox`。

### 讨论

`SizedOverflowBox`是用尺寸创建的。小部件的实际大小符合其约束条件，并尽可能接近请求的大小。子布局仅使用`SizedOverflowBox`小部件的约束。

在清单 5-7 中，`SizedOverflowBox`小部件被放置在带有约束`BoxConstraints.loose(Size(100, 100))`的`ConstrainedBox`小部件中。`SizedOverflowBox`小工具的请求大小为`Size(50, 50)`。`SizedOverflowBox`的实际尺寸也是`Size(50, 50)`。子`Image`小部件只使用`SizedOverflowBox`的约束。结果是图像小部件的大小为`Size(100, 100)`，溢出了它的父对象。

```dart
ConstrainedBox(
  constraints: BoxConstraints.loose(Size(100, 100)),
  child: SizedOverflowBox(
    size: Size(50, 50),
    child: Image.network('https://picsum.photos/400'),
  ),
)
```

Listing 5-7 Example of `SizedOverflowBox`

## 5.8 无界时限制小部件的大小

### 问题

您有一个通常匹配其父级大小的小部件，但是您希望它用在需要大小约束的其他地方。

### 解决办法

使用`LimitedBox`。

### 讨论

一些部件通常被设计得尽可能大，以匹配它们父母的尺寸。但是这些小部件需要在其他地方进行约束。例如，当这些小部件被添加到垂直列表中时，需要限制高度。`LimitedBox`构造函数已经命名了参数`maxWidth`和`maxHeight`来指定限制。如果`LimitedBox`小部件的最大宽度没有限制，那么其子部件的宽度限制为`maxWidth`。如果这个`LimitedBox`的最大高度是无界的，那么它的子级高度被限制为`maxHeigth`。

在清单 5-8 中，一个`LimitedBox`小部件的`maxHeight`被设置为 100，所以孩子的最大高度是 100px。

```dart
LimitedBox(
  maxHeight: 100,
  child: Image.network('https://picsum.photos/400'),
)
```

Listing 5-8 Example of `LimitedBox`

## 5.9 缩放和定位小部件

### 问题

您想要缩放和定位一个小部件。

### 解决办法

使用不同装配模式和校准的`FittedBox`。

### 讨论

配方 5-3 中的对齐部件可以使用不同的对齐方式来定位其子部件。`FittedBox`小部件支持其子部件的缩放和定位。使用`BoxFit`类型的参数`fit`指定适合模式。`BoxFit`是枚举类型，其值如表 5-4 所示。

表 5-4 `BoxFit` 值

| 名字 | 描述 |
| --- | --- |
| `fill` | 填充目标框。源的纵横比被忽略。 |
| `contain` | 尽可能大以将源完全包含在目标框中。 |
| `cover` | 尽可能小以覆盖整个目标框。 |

| `fitWidth` | 仅确保显示源的整个宽度。 |
| `fitHeight` | 仅确保显示源的完整高度。 |
| `none` | 在目标框内对齐源，并丢弃框外的任何内容。 |
| `scaleDown` | 将源与目标框对齐，必要时缩小以确保源适合目标框。如果源被收缩，这与 `contain` 相同；否则和没有一样。 |

`FittedBox` 通常在显示图像时使用。清单 5-9 显示了一个示例，演示了 `BoxFit` 的不同值。`ImageBox` 小部件使用 `SizedBox` 小部件来限制其大小，并将图像放在 `FittedBox` 小部件中。`DecoratedBox` 小部件创建一个红色边框来显示 `ImageBox` 小部件的边界。

```dart
class FitPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Fit'),
      ),
      body: Center(
        child: Wrap(
          spacing: 20,
          runSpacing: 20,
          alignment: WrapAlignment.spaceAround,
          children: <Widget>[
            ImageBox(fit: BoxFit.fill),
            ImageBox(fit: BoxFit.contain),
            ImageBox(fit: BoxFit.cover),
            ImageBox(fit: BoxFit.fitWidth),
            ImageBox(fit: BoxFit.fitHeight),
            ImageBox(fit: BoxFit.none),
            ImageBox(fit: BoxFit.scaleDown),
          ],
        ),
      ),
    );
  }
}

class ImageBox extends StatelessWidget {
  const ImageBox({
    Key key,
    this.boxWidth = 150,
    this.boxHeight = 170,
    this.imageWidth = 200,
    this.fit,
  });

  final double boxWidth;
  final double boxHeight;
  final double imageWidth;
  final BoxFit fit;

  @override
  Widget build(BuildContext context) {
    return DecoratedBox(
      decoration: BoxDecoration(border: Border.all(color: Colors.red)),
      child: SizedBox(
        width: boxWidth,
        height: boxHeight,
        child: FittedBox(
          fit: fit,
          child: SizedBox(
            width: imageWidth,
            height: imageWidth,
            child: Image.network('https://dummyimage.com/${imageWidth.toInt()}'
                '&text=${fit.toString().substring(7)}'),
          ),
        ),
      ),
    );
  }
}
```

Listing 5-9 Different values of BoxFit

图 5-1 显示了清单 5-9 中的代码截图。图像中的文本显示了这个 `ImageBox` 小部件中使用的 `BoxFit` 值。

![img/479501_1_En_5_Fig1_HTML.jpg](img/479501_1_En_5_Fig1_HTML.jpg)

图 5-1 BoxFit 的不同值

## 5.10 旋转部件

### 问题

你想旋转一个部件。

### 解决办法

使用 `RotatedBox`。

### 讨论

`RotatedBox` 小组件在布局前旋转其子组件。旋转由带有 `quarterTurns` 参数的 `int` 类型的顺时针四分之一圈指定。`quarterTurns` 参数值 1 表示顺时针旋转 90 度。

在清单 5-10 中，`Text` 小部件旋转了四分之一圈。

```dart
RotatedBox(
  quarterTurns: 1,
  child: Text(
    'Hello World',
    textScaleFactor: 2,
  ),
)
```

Listing 5-10 Example of RotatedWidget

## 5.11 显示部件时添加填充

### 问题

您希望在小部件周围添加填充。

### 解决办法

使用 `Padding`。

### 讨论

填充小部件在其子部件周围创建空白空间。传递给其子级的布局约束是小部件通过填充缩小后的约束，这会导致子级以较小的尺寸布局。填充是在类型 `EdgeInsetsGeometry` 的必需 `padding` 参数中指定的。

与 `AlignmentGeometry` 类似，`EdgeInsetsGeometry` 有两个子类 `EdgeInsets` 和 `EdgeInsetsDirectional`。`EdgeInsets` 类表示视觉坐标中的偏移量。偏移值是针对 `left`、`right`、`top` 和 `bottom` 边缘指定的。表 5-5 显示了 `EdgeInsets` 类的构造函数。

表 5-5 EdgeInsets 构造函数

| 名字 | 描述 |
| --- | --- |
| `EdgeInsets.all()` | 所有的偏移量都有给定值。 |
| `EdgeInsets.fromLTRB()` | 指定左、上、右和下边缘的偏移值。 |
| `EdgeInsets.only()` | 它具有命名参数 `left`、`top`、`right` 和 `bottom`，默认值为 0.0。 |
| `EdgeInsets.symmetric()` | 它已命名参数垂直和水平，以创建对称的偏移。 |

考虑到文字方向，应该用 `EdgeInsetsDirectional` 类代替 `EdgeInsets`。`EdgeInsetsDirectional` 级用 `start` 和 `end` 代替 `left` 和 `right`。它有 `EdgeInsetsDirectional.fromSTEB()` 构造器来从 `start`、`top`、`end` 和 `bottom` 的偏移量创建 insets。`EdgeInsetsDirectional.only()` 构造器与 `EdgeInsets.only()` 类似。

清单 5-11 展示了一个 `Padding` 小部件的例子。

```dart
Padding(
  padding: EdgeInsets.all(20),
  child: Image.network('https://picsum.photos/200'),
)
```

Listing 5-11 Example of Padding

## 5.12 根据纵横比确定部件的大小

### 问题

您希望调整小部件的大小以保持特定的纵横比。

### 解决办法

使用 `AspectRatio`。

### 讨论

`AspectRatio` 构造函数有必需的参数 `aspectRatio` 来指定宽高比的值。例如，4:3 的纵横比使用 4.0/3.0 的值。`AspectRatio` widget 试图找到最佳的尺寸来保持纵横比，同时遵守其布局约束。

该过程从将宽度设置为约束的最大宽度开始。如果最大宽度是有限的，那么高度由 `width / aspectRatio` 计算。否则，高度设置为约束的最大高度，宽度设置为 `height * aspectRatio`。可能需要额外的步骤来确保结果的宽度和高度符合布局约束。例如，如果高度小于约束的最小高度，则高度设置为该最小值，宽度根据高度和纵横比计算。一般规则是先检查宽度再检查高度，先检查最大值再检查最小值。最终尺寸可能不满足比例要求，但必须满足布局限制。

在清单 5-12 中，`AspectRatio`小部件被放在一个`ConstrainedBox`中，带有一个`Size(200, 200)`的松散约束。长宽比是`4.0/3.0`，所以高度是根据`200 / (4.0 / 3.0) = 150.0`计算的。`AspectRatio`的结果大小为`Size(200.0, 150.0)`。

```dart
ConstrainedBox(
  constraints: BoxConstraints.loose(Size(200, 200)),
  child: AspectRatio(
    aspectRatio: 4.0 / 3.0,
    child: Image.network('https://picsum.photos/400/300'),
  ),
)
```

Listing 5-12 Example of AspectRatio

## 5.13 转换小部件

### 问题

您想要在小部件上应用变换。

### 解决办法

使用`Transform`。

### 讨论

变换小部件可以在绘制之前对其子部件应用变换。使用`Matrix4`实例来表示转换。`Transform`构造器有命名参数，如表 5-6 所示。

表 5-6 转换的命名参数

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `transform` | `Matrix4` | 矩阵来变换子对象。 |
| `origin` | `Offset` | 要应用变换的坐标系的原点。 |
| `alignment` | `AlignmentGeometry` | 原点对齐。 |
| `transformHitTests` | `bool` | 执行点击测试时是否应应用转换。 |

`Transform`类有其他构造函数来创建公共转换:

*   `Transform.rotate()`–通过旋转指定角度来变换孩子。
*   `Transform.scale()`–用指定的比例因子均匀缩放，变换子对象。
*   `Transform.translate()`–通过平移指定的偏移量来变换子对象。

清单 5-13 展示了使用`Transform`的命名构造函数的例子。

```dart
Transform.rotate(
  angle: pi / 4.0,
  origin: Offset(10, 10),
  child: Text('Hello World'),
)

Transform.translate(
  offset: Offset(50, 50),
  child: Text('Hello World'),
)
```

Listing 5-13 Examples of Transform

## 5.14 控制小部件上不同的布局方面

### 问题

您希望为一个小部件定义不同的布局方面。

### 解决办法

使用容器。

### 讨论

Flutter 有许多小部件来控制布局的不同方面。比如`SizedBox` widget 控制大小，`Align` widget 控制对齐。如果您想在同一个小部件上控制不同的布局，您可以用嵌套的方式包装这些小部件。实际上，Flutter 提供了一个`Container`小部件，使得定义不同的布局方面变得更加容易。

表 5-7 显示了`Container`构造器的命名参数。您不能同时为`color`和`decoration`提供非空值，因为颜色只是用值`BoxDecoration(color: color)`创建装饰的一种速记。如果`width`或`height`不为空，它们的值用于收紧约束。

表 5-7 容器的命名参数

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `alignment` | `AlignmentGeometry` | 子对象的对齐方式。 |
| `padding` | `EdgeInsetsGeometry` | 装饰内部的空白空间。 |
| `color` | `Color` | 背景颜色。 |
| `decoration` | `Decoration` | 装饰要画在孩子背后。 |
| `foregroundDecoration` | `Decoration` | 装饰在孩子面前画画。 |
| `width` | `double` | 子对象的宽度。 |
| `height` | `double` | 孩子的身高。 |
| `constraints` | `BoxConstraints` | 附加约束。 |
| `margin` | `EdgeInsetsGeometry` | 装饰周围的空白空间。 |
| `transform` | `Matrix4` | 应用于容器的转换。 |

`Container`是基于参数值的不同小部件的组合。清单 5-14 显示了`Container`使用的不同部件的嵌套结构以及这些部件可能使用的参数。如果参数的值为 null，那么相应的小部件可能不存在。

```dart
Transform (transform)
  - Padding (margin)
    - ConstrainedBox (constraints, width, height)
      - DecoratedBox (foregroundDecoration)
        - DecoratedBox (decoration, color)
          - Padding (padding, decoration)
            - Align (alignment)
              - child
```

Listing 5-14 Structure of Container

清单 5-15 展示了一个使用所有命名参数的`Container`小部件的例子。

```dart
Container(
  alignment: Alignment.bottomRight,
  padding: EdgeInsets.all(16),
  color: Colors.red.shade100,
  foregroundDecoration: BoxDecoration(
    image: DecorationImage(
      image: NetworkImage('https://picsum.photos/100'),
    ),
  ),
  width: 300,
  height: 300,
  constraints: BoxConstraints.loose(Size(400, 400)),
  margin: EdgeInsets.all(32),
  transform: Matrix4.rotationZ(0.1),
  child: Text(
    'Hello World',
    textScaleFactor: 3,
  ),
)
```

Listing 5-15 Example of Container

图 5-2 显示了清单 5-15 中容器小部件的结构。您可以清楚地看到这些小部件是如何嵌套的。

![img/479501_1_En_5_Fig2_HTML.jpg](img/479501_1_En_5_Fig2_HTML.jpg)

图 5-2 容器的结构

## 5.15 实施柔性框布局

### 问题

您有多个小部件要布局，并且您希望它们能够占据额外的空间。

### 解决办法

使用 `Flex`、`Column`、`Row`、`Flexible` 和 `Expanded`。

### 讨论

要使用 flex box 模型布局多个小部件，可以使用 Flutter 提供的一组小部件，包括 `Flex`、`Column`、`Row`、`Flexible`、`Expanded` 和 `Spacer`。事实上，只有 `Flex` 和灵活的小部件才是理解的重点。`Flex` 小部件用作布局容器，而 `Flexible` 小部件用于将子小部件包装在容器内。`Flex` 小部件在一维数组中显示其子部件。它支持水平和垂直两个方向的子布局。`Row` 和 `Column` 是 `Flex` 的子类，分别只在水平和垂直方向放置子元素。`Flex` 容器的灵活小部件可以控制子容器如何伸缩以占用额外的空间。`Flex` 小部件的子部件可以是灵活的，也可以不是。如果你想让一个孩子变得灵活，你可以简单地把它包在一个灵活的小部件里。

与 CSS flex 框布局相同，flex 小部件使用两个轴进行布局。儿童被放置的轴是主轴。另一根轴是*横轴*。使用轴类型的方向参数配置主轴。如果值是 `Axis.horizontal`，则主轴是水平轴，而横轴是垂直轴。如果值是 `Axis.vertical`，则主轴是垂直轴，而横轴是水平轴。`Row` 小工具总是以横轴为主轴，`Column` 小工具总是以纵轴为主轴。如果主轴是已知的，那么应该使用行或列小部件，而不是 `Flex` 小部件。

### 柔性框布局算法

Flex 子项的布局很复杂，需要多个步骤。第一步是用 `null` 或零伸缩因子来布局每个子元素。这些是不灵活的孩子。用于布局这些子项的约束取决于 `crossAxisAlignment` 的值。如果 `crossAxisAlignment` 的值为 `CrossAxisAlignment.stretch`，则约束将是横轴上最大尺寸的紧横轴约束。否则，约束仅设置横轴的最大值。例如，如果方向是 `Axis.horizontal`，而 `crossAxisAlignment` 是 `CrossAxisAlignment.stretch`，则这些非柔性子级的约束会将 `minHeight` 和 `maxHeight` 都设置为 `Flex` 约束的 `maxHeight`。这使得这些孩子占据了横轴上的所有空间。在第一步中，记录为这些子节点分配的总大小和跨轴大小的最大值。

第二步是用一个弹性系数来布置每个孩子。这些是灵活的孩子。从第一步开始，主轴的分配尺寸是已知的。可以根据主轴的最大大小和分配大小来计算空闲空间。自由空间根据弹性系数在所有弹性子节点之间分配。弹性系数为 2.0 的孩子将获得两倍于弹性系数为 1.0 的孩子的可用空间。假设有三个伸缩因子为 1.0、2.0 和 3.0 的子节点，如果可用空间为 120px，那么这些子节点将分别获得 20px、40px 和 60px 的空间。基于每个子项的弹性系数计算的值将是主轴上的最大约束。主轴上的最小约束取决于子项的 `FlexFit` 值。如果配合值为 `FlexFit.tight`，则最小值与最大值相同，这将在主轴上创建紧密约束。如果拟合值为 `FlexFit.loose`，则最小值为 0.0，这将在主轴上创建松散约束。横轴上的约束与 `Flex` 小部件的约束相同。最终约束用于布局这些 flex 子元素。

第三步是确定主轴和横轴的范围。如果 `mainAxisSize` 的值为 `MainAxisSize.max`，则主轴范围是当前 `Flex` 小部件的最大约束。否则，主轴范围就是为所有子级分配的大小。横轴的范围是所有子级的横轴约束的最大值。

最后一步是根据 `mainAxisAlignment` 和 `crossAxisAlignment` 的值确定每个子元素的位置。

表 5-8 显示了 enum `MainAxisAlignment` 的值。

表 5-8

`MainAxisAlignment` 值

| 名字 | 描述 |
| --- | --- |
| `start` | 将孩子放在靠近主轴起点的地方。水平方向的起始位置由 `TextDirection` 确定，垂直方向的起始位置由 `VerticalDirection` 确定。 |
| `end` | 把孩子们放在靠近主轴末端的地方。使用与开始相同的方式确定结束位置。 |
| `center` | Place the children close to the middle. |
| `spaceBetween` | 在孩子之间平均分配空闲空间。 |
| `spaceAround` | 在第一个和最后一个孩子前后各一半的空间，在孩子之间平均分配可用空间。 |
| `spaceEvenly` | 在子节点之间均匀分布可用空间，包括第一个和最后一个子节点的前后。 |

表 5-9 显示了枚举交叉轴分配的值。

表 5-9

交叉轴对齐值

| 名字 | 描述 |
| --- | --- |
| `start` | 放置子对象，使起始边与横轴的起始边对齐。水平方向的起始位置由 `TextDirection` 确定，垂直方向的起始位置由 `VerticalDirection` 确定。 |
| `end` | 放置子对象，使其端边与横轴的端边对齐。使用与开始相同的方式确定结束位置。 |
| `center` | 将孩子放在与横轴中心对齐的位置。 |
| `stretch` | 要求孩子们填写横轴。 |
| `baseline` | 在横轴上匹配子项的基线。 |

### 灵活的

`Flexible` 使用 `flex` 参数来指定伸缩因子，使用 `fit` 参数来指定 `BoxFit` 值。`flex` 参数的默认值为 1，而 `Fit` 的默认值为 `box fit . loose`。`Expanded` 是 `Flexible` 的子类，其 `fit` 参数设置为 `BoxFit.tight`。

在清单 5-16 中，`Column` 小部件被放在一个 `LimitedBox` 小部件中以限制其高度。`Column` 小部件的所有子部件都是非灵活的。

```dart
LimitedBox(
  maxHeight: 320,
  child: Column(
    crossAxisAlignment: CrossAxisAlignment.end,
    mainAxisAlignment: MainAxisAlignment.spaceAround,
    children: <Widget>[
      Image.network('https://picsum.photos/50'),
      Image.network('https://picsum.photos/70'),
      Image.network('https://picsum.photos/90'),
    ],
  ),
)
```

Listing 5-16 Flex widget with non-flexible children

在清单 5-17 中，列小部件既有灵活的子部件，也有非灵活的子部件。可以通过包装灵活或扩展的小部件来创建灵活的小部件。

```dart
LimitedBox(
  maxHeight: 300,
  child: Column(
    mainAxisAlignment: MainAxisAlignment.spaceBetween,
    children: <Widget>[
      Flexible(
        child: Image.network('https://picsum.photos/50'),
      ),
      Image.network('https://picsum.photos/40'),
      Expanded(
        child: Image.network('https://picsum.photos/50'),
      ),
      Expanded(
        flex: 2,
        child: Image.network('https://picsum.photos/50'),
      ),
    ],
  ),
)
```

Listing 5-17 Flex widget with flexible and non-flexible children

## 5.16 显示重叠的小部件

### 问题

您希望布局可能相互重叠的小部件。

### 解决办法

使用 `Stack` 或 `IndexedStack`。

### 讨论

堆栈小部件的子部件可以是定位的，也可以是非定位的。定位的子控件包装在一个定位的小部件中，至少有一个非空属性。堆栈小部件的大小由所有未定位的子部件决定。布局过程有两个阶段。

第一阶段是布局所有未定位的子节点。用于未定位子级的约束取决于 `StackFit` 类型的 `fit` 属性值:

*   `stack fit . Loose` – 由 `constraints.loosen()` 创建的松散约束
*   `stack filt . expand` – 由 `box constraints . Tight(constraints . maximum)` 创建的紧密约束
*   `Stack filt . pass through` – 与堆栈小部件具有相同的约束

堆栈小部件的大小由所有未定位子部件的最大大小决定。

在第二阶段，根据对齐属性定位所有未定位的子对象。用于定位子对象的约束由堆栈小部件的大小及其属性决定。定位的小部件有六个属性:左、上、右、下、宽度和高度。属性 `left`、`right` 和 `width` 用于确定紧密宽度约束。“顶部”、“底部”和“高度”属性用于确定紧密高度约束。例如，如果 `left` 和 `right` 值都不为 `null`，则紧宽度约束为 `width of stack–right–left`。然后，基于两个轴上的 `left`、`right`、`top`、`bottom` 值定位定位的子对象。如果所有这些值都为空，则基于对齐方式对其进行定位。

Stack 的子元素按顺序绘制，第一个子元素在底部。子数组中的顺序决定了子数组如何相互重叠。

`IndexedStack` 类是 `Stack` 的子类。`IndexedStack` 实例仅显示子级列表中的单个子级。`IndexedStack` 构造函数不仅具有与 `Stack` 构造函数相同的参数，还包括一个 `int` 类型的参数 `index`，用于指定要显示的子级的索引。如果参数 `index` 的值为 `null`，则不会显示任何内容。`IndexedStack` 的布局与 `Stack` 相同。`IndexedStack` 类只是用不同的方式来绘制自己。这意味着即使只显示了一个子元素，所有的子元素仍然需要像 `Stack` 一样进行布局。

清单 5-18 显示了一个带有定位子控件的堆栈小部件的例子。

```dart
Stack(
  children: <Widget>[
    Image.network('https://picsum.photos/200'),
    Image.network('https://picsum.photos/100'),
    Positioned(
      right: 0,
      bottom: 0,
      child: Image.network('https://picsum.photos/150'),
    ),
  ],
)
```

清单 5-18 `Stack` 示例

## 5.17 在多次运行中显示小部件

### 问题

您希望在多个水平或垂直方向上显示小部件。

### 解决办法

使用包装。

### 讨论

`Flex` widget 不允许子项的大小超过主轴的大小。包装部件创建新的运行；没有足够的空间容纳孩子们。表 5-10 显示了包装构造器的命名参数。

表 5-10 `Wrap` 的命名参数

| 名字 | 价值 | 缺省值 | 描述 |
| --- | --- | --- | --- |
| `direction` | `Axis` | `Axis.horizontal` | 主轴方向。 |
| `alignment` | `WrapAlignment` | `WrapAlignment.start` | 在主轴上对齐一个行程内的子件。 |
| `spacing` | `double` | `0.0` | 在主轴上跑步的孩子之间的距离。 |
| `runAlignment` | `WrapAlignment` | `WrapAlignment.start` | 横轴上的运行对齐。 |
| `runSpacing` | `double` | `0.0` | 横轴上运行之间的空间。 |
| `crossAxisAlignment` | `WrapCrossAlignment` | `WrapCrossAlignment.start` | 在横轴上排列一个行程内的子件。 |
| `textDirection` | `TextDirection` | | 水平排列子项的顺序。 |
| `verticalDirection` | `VerticalDirection` | `VerticalDirection.down` | 垂直排列子对象的顺序。 |
| `children` | `List<Widget>` | `[]` | 孩子们。 |

`WrapAlignment` 枚举与 `MainAxisAlignment` 具有相同的值。`WrapCrossAlignment` 枚举只有 `start`、`end` 和 `center` 值。

清单 5-19 展示了一个通过包装十个图像部件来包装部件的例子。

```dart
Wrap(
  spacing: 10,
  runSpacing: 5,
  crossAxisAlignment: WrapCrossAlignment.center,
  children: List.generate(
    10,
    (index) => Image.network('https://picsum.photos/${50 + index * 10}'),
  ),
)
```

清单 5-19 `Wrap` 示例

## 5.18 创建自定义单个子布局

### 问题

您希望为一个孩子创建自定义布局。

### 解决办法

使用 `CustomSingleChildLayout`。

### 讨论

如果那些针对单个子节点的内置布局小部件不能满足您的要求，您可以使用 `CustomSingleChildLayout` 创建一个自定义布局。`CustomSingleChildLayout` 小部件只是将布局委托给一个 `SingleChildLayoutDelegate` 实例。您需要创建自己的 `SingleChildLayoutDelegate` 子类来实现表 5-11 中所示的方法。

表 5-11 `SingleChildLayoutDelegate` 的方法

| 名字 | 描述 |
| --- | --- |
| `getConstraintsForChild(BoxConstraints constraints)` | 获取子对象的约束。 |
| `getPositionForChild(Size size, Size childSize)` | 根据这个小部件和子部件的大小获取子部件的位置。 |
| `getSize(BoxConstraints constraints)` | 获取此小部件的大小。 |
| `shouldRelayout()` | 应该重新布局。 |

这个小部件的大小是应用约束后 delegate 的 `getSize()` 方法返回的大小的结果。使用委托的 `getConstraintsForChild()` 方法返回的约束完成子元素的布局。最后，用委托的 `getPositionForChild()` 方法返回的值更新 child 的位置。

在清单 5-20 中，`FixedPositionLayoutDelegate` 类覆盖 `getSize()` 方法来提供父小部件的大小。它还重写 `getPositionForChild()` 方法来提供子级的位置。`getConstraintsForChild()` 方法也被重写以返回紧缩约束。

```dart
class FixedPositionLayoutDelegate extends SingleChildLayoutDelegate {
  @override
  bool shouldRelayout(SingleChildLayoutDelegate oldDelegate) {
    return false;
  }

  @override
  Size getSize(BoxConstraints constraints) {
    return constraints.constrain(Size(300, 300));
  }

  @override
  BoxConstraints getConstraintsForChild(BoxConstraints constraints) {
    return constraints.tighten(width: 300, height: 300);
  }

  @override
  Offset getPositionForChild(Size size, Size childSize) {
    return Offset(50, 50);
  }
}
```

清单 5-20 自定义单子布局委托

清单 5-21 展示了如何使用 `FixedPositionLayoutDelegate`。

```dart
CustomSingleChildLayout(
  delegate: FixedPositionLayoutDelegate(),
  child: Image.network('https://picsum.photos/100'),
)
```

清单 5-21 `FixedPositionLayoutDelegate` 示例

## 5.19 创建自定义多个子布局

### 问题

您想要为多个子项创建自定义布局。

### 解决办法

请使用 `CustomMultiChildLayout` 和 `MultiChildLayoutDelegate`。

### 讨论

# 5.20 自定义多子布局

如果这些用于多个孩子的内置小部件不能满足您的要求，您可以使用 `CustomMultiChildLayout` 创建一个自定义布局。与 `CustomSingleChildLayout` 类似，`CustomMultiChildLayout` 将布局逻辑委托给 `MultiChildLayoutDelegate` 实例。`CustomMultiChildLayout` 的所有子级必须包装在 `LayoutId` 小部件中，以便为它们提供唯一的 Id。在表 5-12 中显示的所有方法中，必须实现 `performLayout()` 和 `shouldRelayout()` 方法。所有其他方法都有默认实现。在 `performLayout()` 方法的实现中，`layoutChild()` 方法必须为每个子级调用一次。

表 5-12 `MultiChildLayoutDelegate` 的方法

| 名字 | 描述 |
| --- | --- |
| `hasChild(Object childId)` | 检查具有给定 id 的子级是否存在。 |
| `layoutChild(Object childId, BoxConstraints constraints)` | 使用提供的约束布局子对象。 |
| `positionChild(Object childId, Offset offset)` | 用给定的偏移量定位子对象。 |
| `getSize(BoxConstraints constraints)` | 获取此小部件的大小。 |
| `performLayout(Size size)` | 实际布局逻辑。 |
| `shouldRelayout()` | 应该重新布局。 |

清单 5-22 显示了一个定制的多子布局委托。此委托使用递增的 int 值作为布局 id。子项的布局 id 必须从 0 开始。在 `performLayout()` 方法中，对每个子元素调用 `layoutChild()` 方法，从具有宽松约束的第一个子元素开始，这允许第一个子元素采用自然大小。记录第一个孩子的实际大小。然后用 `Offset.zero` 调用 `positionChild()` 方法，将第一个孩子放在左上角。在第一个子级之后，对所有其他子级调用 `layoutChild()` 和 `positionChild()` 方法，分别增加大小和位置偏移量。

```dart
class GrowingSizeLayoutDelegate extends MultiChildLayoutDelegate {
  @override
  void performLayout(Size size) {
    int index = 0;
    Size childSize = layoutChild(index, BoxConstraints.loose(size));
    Offset offset = Offset.zero;
    positionChild(index, offset);
    index++;

    while (hasChild(index)) {
      double sizeFactor = 1.0 + index * 0.1;
      double offsetFactor = index * 10.0;
      childSize = layoutChild(
          index,
          BoxConstraints.tight(Size(
              childSize.width * sizeFactor, childSize.height * sizeFactor)));
      offset = offset.translate(offsetFactor, offsetFactor);
      positionChild(index, offset);
      index++;
    }
  }

  @override
  bool shouldRelayout(MultiChildLayoutDelegate oldDelegate) {
    return false;
  }

  @override
  Size getSize(BoxConstraints constraints) =>
      constraints.constrain(Size(400, 400));
}
```

清单 5-23 显示了 `GrowingSizeLayoutDelegate` 的用法。`CustomMultiChildLayout` 的子级是 `SizedBox` 中嵌套的六个图像。包装 `LayoutId` 小部件需要将布局 Id 传递给委托。

```dart
CustomMultiChildLayout(
  delegate: GrowingSizeLayoutDelegate(),
  children: List.generate(
    6,
    (index) => LayoutId(
          id: index,
          child: DecoratedBox(
            decoration:
                BoxDecoration(border: Border.all(color: Colors.red)),
            child: SizedBox(
              width: 70,
              height: 70,
              child: Image.network(
                  'https://dummyimage.com/${50 + index * 10}'),
            ),
          ),
        ),
  ),
)
```

图 5-3 显示了使用 `GrowingSizeLayoutDelegate` 的结果。

![img/479501_1_En_5_Fig3_HTML.jpg](img/479501_1_En_5_Fig3_HTML.jpg)

图 5-3 使用 `GrowingSizeLayoutDelegate` 的结果

## 5.20 摘要

有了 Flutter 中的布局小部件，很容易满足构建 Flutter 应用的常见布局需求。本章涵盖了许多针对单个子节点和多个子节点的布局小部件。在下一章，我们将讨论表单小部件。