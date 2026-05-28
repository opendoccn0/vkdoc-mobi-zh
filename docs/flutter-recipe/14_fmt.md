# 十四、测试和调试

本章涵盖了与测试和调试 Flutter 应用相关的方法。

## 14.1 编写单元测试

### 问题

你想写单元测试。

### 解决办法

使用`test`包中的 API。

### 讨论

单元测试在应用开发中非常重要。要在 Flutter 应用中编写测试，您需要将`test: ¹.5.3`添加到`pubspec.yaml`文件的`dev_dependencies`部分。测试文件通常放在`test`目录中。清单 14-1 中的`MovingBox`类是要测试的类。`move()`方法更新内部`_offset`变量。

```dart
class MovingBox {
  MovingBox({Offset initPos = Offset.zero}) : _offset = initPos;
  Offset _offset;

  get offset => _offset;

  void move(double dx, double dy) {
    _offset += Offset(dx, dy);
  }
}

Listing 14-1Dart class to test
```

清单 14-2 显示了`MovingBox`类的测试。`group()`函数创建一个组来描述一组测试。`test()`函数用给定的描述和主体创建一个测试用例。主体是一个使用`expect()`函数声明期望来验证的函数。要调用`expect()`函数，您需要提供实际值和一个匹配器来检查该值。匹配器可以是来自`matcher`包的简单值或函数。常见的匹配器功能有`contains()`、`startsWith()`、`endsWith()`、`lessThan()`、`greaterThan()`、`inInclusiveRange()`。

```dart
void main() {
  group('MovingBox', () {
    test('position should be (0.0) by default', () {
      expect(MovingBox().offset, Offset.zero);
    });

    test('postion should be initial value', () {
      expect(MovingBox(initPos: Offset(10, 10)).offset, Offset(10, 10));
    });

    test('postion should be moved', () {
      final box = MovingBox();
      box.move(5, 5);
      expect(box.offset, Offset(5, 5));
      box.move(-1, -1);
      expect(box.offset, Offset(4, 4));
    });
  });
}

Listing 14-2Test of MovingBox
```

您可以使用`async`函数作为`expect()`函数的主体来编写异步测试。在清单 14-3 中，第一个测试用例使用一个带有`await`的`async`函数来获取一个`Future`对象的值。在第二个测试案例中，`completion()`函数等待一个`Future`对象的完成并验证该值。`throwsA()`函数验证`Future`对象抛出了给定的错误。在第三个测试用例中，`expectAsync1()`函数包装另一个函数来验证结果，并检查其调用次数。

```dart
void main() {
  test('future with async', () async {
    var value = await Future.value(1);
    expect(value, equals(1));
  });

  test('future', () {
    expect(Future.value(1), completion(equals(1)));
    expect(Future.error('error'), throwsA(equals('error')));
  });

  test('future callback', () {
    Future.error('error').catchError(expectAsync1((error) {
      expect(error, equals('error'));
    }, count: 1));
  });
}

Listing 14-3Asynchronous tests
```

您可以使用`setUp()`函数来添加一个在测试前运行的函数。类似地，`tearDown()`函数用于添加一个在测试后运行的函数。`setUp()`函数应该用来准备测试用例运行的环境。`tearDown()`函数应该用于运行清理任务。`setUp()`和`tearDown()`函数通常成对出现。在清单 14-4 中，`setUp()`和`tearDown()`函数会被调用两次。

```dart
void main() {
  setUp(() {
    print('setUp');
  });

  test('action1', () {
    print('action1');
  });

  test('action2', () {
    print('action2');
  });

  tearDown(() {
    print('tearDown');
  });
}

Listing 14-4setUp() and tearDown() functions
```

运行清单 14-4 中的测试用例后，输出应该如清单 14-5 所示。

```dart
setUp
action1
tearDown
setUp
action2
tearDown

Listing 14-5Output with setUp() and tearDown() functions
```

## 14.2 在测试中使用模拟对象

### 问题

您希望在测试用例中模仿依赖关系。

### 解决办法

使用`mockito`包。

### 讨论

当编写测试用例时，要测试的类可能具有需要外部资源的依赖性。例如，服务类需要访问后端 API 来获取数据。当测试这些类时，您不想使用真正的依赖项。依赖于外部资源，给测试用例的执行带来不确定性，并使它们不稳定。使用实时服务也很难测试所有可能的场景。

更好的方法是创建模拟对象来替换这些依赖关系。使用模拟对象，您可以很容易地模拟不同的场景。模拟对象是类的替代实现。您可以手动创建模拟对象或使用`mockito`包。要使用`mockito`包，需要在`pubspec.yaml`文件的`dev_dependencies`段添加`mockito: ⁴.0.0`。

清单 14-6 中的`GitHubJobsClient`类使用`http`包中的`Client`类来访问 GitHub Jobs API。

```dart
class GitHubJobsClient {
  GitHubJobsClient({@required this.httpClient}) : assert(httpClient != null);

  final http.Client httpClient;

  Future<List<Job>> getJobs(String keyword) async {
    Uri url = Uri.https(
        'jobs.github.com', '/positions.json', {'description': keyword});
    http.Response response = await httpClient.get(url);
    if (response.statusCode != 200) {
      throw Exception('Failed to get job listings');
    }
    return (jsonDecode(response.body) as List<dynamic>)
        .map((json) => Job.fromJson(json))
        .toList();
  }
}

Listing 14-6GitHubJobsClient class to test
```

为了测试`GitHubJobsClient`类，我们可以为`http.Client`对象创建一个模拟对象。在清单 14-7 中，`MockHttpClient`类是`http.Client`类的模拟类。在第一个测试用例中，当用指定的`Uri`对象调用`MockHttpClient`的`get()`方法时，一个带有 JSON 字符串的`Future<Response>`对象被用作结果。我们可以验证`GitHubJobsClient`的`getJobs()`方法可以解析响应并返回一个包含一个元素的`List`对象。在第二个测试用例中，`MockHttpClient`的`get()`方法的返回结果被设置为带有 HTTP 500 错误的`Future<Response>`。然后，我们通过调用`getJobs()`方法来验证是否抛出了异常。

```dart
import 'package:mockito/mockito.dart';
class MockHttpClient extends Mock implements http.Client {}

void main() {
  group('getJobs', () {
    Uri url = Uri.https(
        'jobs.github.com', '/positions.json', {'description': 'flutter'});

    test('should return list of jobs', () {
      final httpClient = MockHttpClient();
      when(httpClient.get(url))
          .thenAnswer((_) async => http.Response('[{"id": "123"}]', 200));
      final jobsClient = GitHubJobsClient(httpClient: httpClient);
      expect(jobsClient.getJobs('flutter'), completion(hasLength(1)));
    });

    test('should throws an exception', () {
      final httpClient = MockHttpClient();
      when(httpClient.get(url))
          .thenAnswer((_) async => http.Response('error', 500));
      final jobsClient = GitHubJobsClient(httpClient: httpClient);
      expect(jobsClient.getJobs('flutter'), throwsException);
    });
  });
}
```

清单 14-7 GitHubJobsClient test with mock

## 14.3 编写小部件测试

### 问题

您希望编写测试用例来测试小部件。

### 解决办法

使用`flutter_test`包。

### 讨论

使用`test`和`mockito`包足以编写 Dart 类的测试。然而，你需要使用`flutter_test`包来为小部件编写测试。`flutter_test`包已经包含在由`flutter create`命令创建的新项目的`pubspec.yaml`文件中。使用`testWidgets()`函数声明小部件的测试用例。调用`testWidgets()`时，需要提供一个描述和一个回调，在 Flutter 测试环境内部运行。回调接收一个`WidgetTester`对象来与小部件和测试环境交互。在创建了被测试的小部件之后，您可以使用`Finder`对象和匹配器来验证小部件的状态。

表 14-1 显示了`WidgetTester`类的方法。通过创建要测试的小部件，`pumpWidget()`方法通常是测试的入口点。当测试有状态小部件时，在改变状态后，需要调用`pump()`方法来触发重建。如果 widget 使用动画，您应该使用`pumpAndSettle()`方法等待动画结束。像`enterText()`和`ensureVisible()`这样的方法使用`Finder`对象来寻找要交互的小部件。

表 14-1 WidgetTester 方法

| 名字 | 描述 |
| --- | --- |
| `pumpWidget()` | 呈现指定的小工具。 |
| `pump()` | 触发导致小部件重建的帧。 |
| `pumpAndSettle()` | 重复调用`pump()`方法，直到没有帧被调度。 |
| `enterText()` | 在文本输入小部件中输入文本。 |
| `pageBack()` | 关闭当前页面。 |
| `runAsync()` | 异步运行回调。 |
| `dispatchEvent()` | 调度事件。 |
| `ensureVisible()` | 通过滚动其祖先`Scrollable`小部件使小部件可见。 |
| `drag()` | 按照给定的偏移量拖动小工具。 |
| `press()` | 按下小工具。 |
| `longPress()` | 长按 widget。 |
| `tap()` | 轻按 widget。 |

清单 14-8 中的小部件是要测试的有状态小部件。它有一个`TextField`小部件来输入文本。当按下按钮时，使用`Text`小部件显示输入文本的大写字母。

```dart
class ToUppercase extends StatefulWidget {
  @override
  _ToUppercaseState createState() => _ToUppercaseState();
}

class _ToUppercaseState extends State<ToUppercase> {
  final _controller = TextEditingController();

  @override
  Widget build(BuildContext context) {
    return Column(
      children: <Widget>[
        Row(
          children: <Widget>[
            Expanded(child: TextField(controller: _controller)),
            RaisedButton(
              child: Text('Uppercase'),
              onPressed: () {
                setState(() {});
              },
            ),
          ],
        ),
        Text((_controller.text ?? ").toUpperCase()),
      ],
    );
  }
}
```

清单 14-8 Widget to test

清单 14-9 显示了`ToUppercase`小部件的测试用例。在测试之前，`_wrapInMaterial()`函数将`ToUppercase`小部件包装在一个`MaterialApp`中。这是因为`TextField`小部件需要一个祖先`Material`小部件。在测试用例中，首先使用`pumpWidget()`呈现小部件。`find`对象是`CommonFinders`类的顶级常量。它有方便的方法来创建不同种类的`Finder`对象。这里我们找到了类型为`TextField`的小部件，并使用`enterText()`来输入文本“abc”。然后点击`RaisedButton`小部件，状态改变。触发重建需要`pump()`方法。最后，我们验证带有文本“ABC”的`Text`小部件是否存在。

表 14-2 共同点的方法

| 名字 | 描述 |
| --- | --- |
| `byType()` | 按类型查找小部件。 |
| `byIcon()` | 通过图标数据找到`Icon` widgets。 |
| `byKey()` | 通过特定的`Key`对象查找小部件。 |
| `byTooltip()` | 找到带有给定消息的`Tooltip`小部件。 |
| `byWidget()` | 通过给定的小部件实例查找小部件。 |

# 14.4 编写集成测试

## 问题

您希望编写在模拟器或真实设备上运行的集成测试。

## 解决办法

使用`flutter_driver`包。

## 讨论

单元测试和小部件测试只能测试单独的类、函数或小部件。这些测试在开发或测试机器上运行。这些测试不能测试应用不同组件之间的集成。这个场景应该使用集成测试。

集成测试分为两部分。第一部分是部署到模拟器或真实设备的仪表化应用。第二部分是驱动应用和验证应用状态的测试代码。测试中的应用与测试代码相隔离，以避免干扰。

编写集成测试需要`flutter_driver`包。您需要将`flutter_driver`包添加到`pubspec.yaml`文件的`dev_dependencies`部分；见清单 14-10 。

```dart
dev_dependencies:
  flutter_driver:
    sdk: flutter
```

集成测试文件通常放在`test_driver`目录中。测试的目标是在 GitHub 上搜索职位列表的页面。重要的是提供`ValueKey`对象作为集成测试需要使用的小部件的`key`参数。这使得在测试用例中更容易找到这些小部件。在清单 14-11 中，`Key('keyword')`创建一个名为“keyword”的`ValueKey`对象。

```dart
TextField(
  key: Key('keyword'),
  controller: _controller,
)
```

`test_driver`目录中的`github_jobs.dart`文件包含要测试的页面的检测版本。清单 14-12 显示了`github_jobs.dart`文件的内容。`flutter_driver`包中的`enableFlutterDriverExtension()`函数使 Flutter Driver 能够连接到 app。

```dart
void main() {
  enableFlutterDriverExtension();
  runApp(SampleApp());
}
```

清单 14-13 显示了`github_jobs_test.dart`文件的内容。通过在应用文件的名称后添加`_test`后缀来选择文件名。这是 Flutter 驱动程序用来查找 Dart 文件以运行测试中的应用的约定。在`setUpAll()`功能中，`FlutterDriver.connect()`用于连接 app。在测试用例中，`find`是`CommonFinders`对象的顶层常量，它有方便的方法来创建`SerializableFinder`对象。`byValueKey()`方法通过指定的键找到清单 14-11 中的`TextField`小部件。`FlutterDriver`的`tap()`方法点击`TextField`小部件使其获得焦点。然后使用`enterText()`方法向聚焦的`TextField`小部件输入搜索关键字。然后点击搜索按钮来触发数据加载。如果数据加载成功，带有`jobsList`键的`ListView`小部件可用。`waitFor()`方法等待`ListView`小部件出现。

```dart
void main() {
  group('GitHub Jobs', () {
    FlutterDriver driver;

    setUpAll(() async {
      driver = await FlutterDriver.connect();
    });

    test('searches by keyword', () async {
      await driver.tap(find.byValueKey('keyword'));
      await driver.enterText('android');
      await driver.tap(find.byValueKey('search'));
      await driver.waitFor(find.byValueKey('jobsList'),
          timeout: Duration(seconds: 5));
    });

    tearDownAll(() {
      if (driver != null) {
        driver.close();
      }
    });
  });
}
```

现在我们可以使用下面的命令来运行集成测试。Flutter Driver 将应用部署到仿真器或真实设备上，并运行测试代码来验证结果。

```dart
$ flutter driver --target=test_driver/github_jobs.dart
```

表 14-3 显示了`FlutterDriver`类的方法，这些方法可用于在测试期间与应用交互。如果你想执行自定义动作，你可以在调用`enableFlutterDriverExtension()`函数时提供一个`DataHandler`函数。使用`requestData()`方法发送的消息将由`DataHandler`处理。

表 14-3 FlutterDriver 的方法

| 名字 | 描述 |
| --- | --- |
| `enterText()` | 在当前聚焦的文本输入中输入文本。 |
| `getText()` | 获取`Text`小部件中的文本。 |
| `tap()` | 轻敲小工具。 |
| `waitFor()` | 等待 finder 找到一个 widget。 |
| `waitForAbsent()` | 等到 finder 无法再找到 widget。 |
| `scroll()` | 按照给定的偏移量在小工具中滚动。 |
| `scrollIntoView()` | 滚动小部件的`Scrollable`祖先，直到它可见。 |
| `scrollUntilVisible(SerializableFinder scrollable, SerializableFinder item)` | 反复调用`scrollable`控件中的`scroll()`，直到`item`可见，然后调用`item`上的`scrollIntoView()`。 |
| `traceAction()` | 运行操作并返回其性能跟踪。 |
| `startTracing()` | 开始记录性能轨迹。 |
| `stopTracingAndDownloadTimeline()` | 停止记录性能跟踪并下载结果。 |
| `forceGC()` | 来运行垃圾收集。 |
| `getRenderTree()` | 返回当前渲染树的转储。 |
| `requestData()` | 向应用发送消息并接收响应。 |

对象与匹配器一起使用来验证状态。有四个匹配器来处理`Finder`对象:

*   `findsOneWidget`期望只找到一个小部件。
*   `findsNothing`期望找不到任何小部件。
*   `findsNWidgets`期望找到指定数量的小部件。
*   `findsWidgets`期望至少找到一个小部件。

| `text()` | 找到带有给定文本的`Text`和`EditableText`小部件。 |
| --- | --- |
| `widgetWithIcon()` | 查找包含带有图标的后代小部件的小部件。 |
| `widgetWithText()` | 查找包含带有给定文本的`Text`子体的小部件。 |

```dart
Widget _wrapInMaterial(Widget widget) {
  return MaterialApp(
    home: Scaffold(
      body: widget,
    ),
  );
}

void main() {
  testWidgets('ToUppercase', (WidgetTester tester) async {
    await tester.pumpWidget(_wrapInMaterial(ToUppercase()));
    await tester.enterText(find.byType(TextField), 'abc');
    await tester.tap(find.byType(RaisedButton));
    await tester.pump();
    expect(find.text('ABC'), findsOneWidget);
  });
}
```

| `screenshot()` | 截图吧。 |

`FlutterDriver`类中的方法使用`SerializableFinder`对象来定位小部件。表 14-4 显示了`CommonFinders`类创建`SerializableFinder`对象的方法。这些方法仅支持使用`String`或`int`值作为参数。这是因为值在发送到应用时需要序列化。

表 14-4 flutter_driver 中的公共查找器方法

| 名字 | 描述 |
| --- | --- |
| `byType()` | 按类名查找小部件。 |
| `byValueKey()` | 按键查找小部件。 |
| `byTooltip()` | 查找带有给定消息的工具提示的小部件。 |
| `text()` | 找到带有给定文本的`Text`和`EditableText`小部件。 |
| `pageBack()` | 找到后退按钮。 |

## 14.5 调试应用

### 问题

您想要调试应用中发现的问题。

### 解决办法

使用由 Flutter SDK 提供的 IDE 和实用程序。

### 讨论

当代码在运行时没有像你预期的那样工作时，你需要调试代码来找出原因。在 IDE 的帮助下，调试 Flutter 应用非常简单。您可以在代码中添加断点，并在调试模式下启动应用。

调试代码的另一种常见方法是使用`print()`函数将输出写入系统控制台。可以使用`flutter logs`命令查看这些日志。Android Studio 也在控制台视图中显示这些日志。您还可以使用`debugPrint()`功能来节流输出，以避免日志被 Android 丢弃。

当创建您自己的小部件时，您应该覆盖`debugFillProperties()`方法来添加定制的诊断属性。这些属性可以在 Flutter 检查器中查看。在清单 14-14 中，`DebugWidget`具有`name`和`price`属性。在`debugFillProperties()`方法中，使用`DiagnosticPropertiesBuilder`对象添加了两个`DiagnosticsProperty`对象。

```dart
class DebugWidget extends StatelessWidget {
  DebugWidget({Key key, this.name, this.price}) : super(key: key);

  final String name;
  final double price;

  @override
  Widget build(BuildContext context) {
    return Text('$name - $price');
  }

  @override
  void debugFillProperties(DiagnosticPropertiesBuilder properties) {
    super.debugFillProperties(properties);

    properties.add(StringProperty('name', name));
    properties.add(DoubleProperty('price', price));
  }
}
```

基于属性类型，有不同类型的`DiagnosticsProperty`子类可供使用。表 14-5 显示了常见的`DiagnosticsProperty`子类。

表 14-5 共同点的方法

| 名字 | 描述 |
| --- | --- |
| `StringProperty` | 对于`String`属性。 |
| `DoubleProperty` | 对于`double`属性。 |
| `PercentProperty` | 将`double`属性格式化为百分比。 |
| `IntProperty` | 对于`int`属性。 |
| `FlagProperty` | 将`bool`属性格式化为标志。 |
| `EnumProperty` | 对于`enum`属性。 |
| `IterableProperty` | 对于`Iterable`属性。 |

## 14.6 摘要

本章涵盖了与测试和调试 Flutter 应用相关的主题。