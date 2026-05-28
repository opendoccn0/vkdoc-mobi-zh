# 九、服务交互

许多重要的移动应用需要与后端服务进行交互。本章涵盖了与 Flutter 中的服务交互相关的基本概念。

## 9.1 使用期货

### 问题

你想处理`Future`物体。

### 解决办法

使用`then()`和`catchError()`方法处理`Future`对象的结果。

### 讨论

当使用来自 Flutter 和 Dart 库的代码时，您可能会遇到返回`Future`对象的函数。来自`dart:async`库的`Future<T>`类是延迟计算的代表。一个`Future`对象代表一个将来可能出现的潜在值或错误。当给定一个`Future`对象时，可以注册回调来处理可用的值或错误。`Future`类是 Dart 中异步编程的基本构建块之一。

给定一个`Future`对象，关于其结果有三种不同的情况:
*   计算永远不会完成。不会调用任何回调。
*   计算以一个值结束。使用值调用值回调。
*   计算完成时出现错误。错误回调与错误一起被调用。

要注册对`Future`对象的回调，可以使用`then()`方法注册一个值回调和一个可选的错误回调，或者使用`catchError()`方法只注册一个错误回调。建议使用`then()`方法只注册一个值回调。这是因为如果一个错误回调是使用`then()`方法的`onError`参数注册的，这个错误回调不能处理在值回调中抛出的错误。大多数情况下，您希望错误回调处理所有可能的错误。如果一个`Future`对象的错误没有被它的错误回调函数处理，这个错误将被全局处理程序处理。

在清单 9-1 中，`Future`对象可能以值`1`或一个`Error`对象结束。值和错误回调都被注册来处理结果。

```dart
Future.delayed(
  Duration(seconds: 1),
  () {
    if (Random().nextBool()) {
      return 1;
    } else {
      throw Error();
    }
  },
).then((value) {
  print(value);
}).catchError((error) {
  print('error: $error');
});
```

`then()`和`catchError()`方法的返回值也是`Future`对象。给定一个`Future`对象 A，调用`A.then(func)`的结果是另一个`Future`对象 B，如果`func`回调运行成功，`Future` B 将以调用`func`函数的返回值完成。否则，`Future` B 将会以调用`func`函数时抛出的错误完成。调用`B.catchError(errorHandler)`返回一个新的`Future`对象 c。错误处理程序可以处理在`Future` B 中抛出的错误，这些错误可能会在未来的 A 本身或其值处理程序中抛出。通过使用`then()`和`catchError()`方法，`Future`对象形成了一个处理异步计算的链。

在清单 9-2 中，多个`then()`方法被链接在一起按顺序处理结果。

```dart
Future.value(1)
  .then((value) => value + 1)
  .then((value) => value * 10)
  .then((value) => value + 2)
  .then((value) => print(value));
```

如果你想在未来完成时调用函数，你可以使用`whenComplete()`方法。当这个 future 完成时，使用`whenComplete()`添加的函数被调用，不管它完成时是有值还是有错误。`whenComplete()`方法相当于其他编程语言中的`finally`块。`then().catchError().whenComplete()`的链条相当于“尝试-捕捉-最终”。

清单 9-3 展示了一个使用`whenComplete()`方法的例子。

```dart
Future.value(1).then((value) {
  print(value);
}).whenComplete(() {
  print('complete');
});
```

`Future`对象的计算可能需要很长时间才能完成。您可以使用`timeout()`方法来设置计算的时间限制。当调用`timeout()`方法时，需要提供一个`Duration`对象作为时间限制，并提供一个可选的`onTimeout`函数在超时发生时提供值。`timeout()`方法的返回值是一个新的`Future`对象。如果当前的`Future`对象没有在时限前完成，调用`onTimeout`函数的结果就是新的`Future`对象的结果。如果没有提供`onTimeout`函数，当当前未来超时时，新的`Future`对象将以`TimeoutException`结束。

在清单 9-4 中，`Future`对象将用值`1`在 5 秒内完成，但是时间限制被设置为 2 秒。将使用由`onTimeout`函数返回的值`10`。

```dart
Future.delayed(Duration(seconds: 5), () => 1)
  .timeout(
    Duration(seconds: 2),
    onTimeout: () => 10,
  )
  .then((value) => print(value));
```

## 9.2 使用异步和等待来处理期货

### 问题

你想要处理`Future`对象，就像它们是同步的一样。

### 解决办法

使用`async`和`await`。

### 讨论

对象代表异步计算。使用`Future`对象的通常方式是注册回调来处理结果。这种基于回调的风格可能会给习惯同步操作的开发人员造成障碍。使用`async`和`await`是 Dart 中的一个语法糖，可以像普通同步操作一样处理`Future`对象。

给定一个`Future`对象，`await`可以等待其完成并返回其值。`await`之后的代码可以直接使用返回值，就像它是同步调用的结果一样。使用`await`时，其封闭功能必须标记为`async`。这意味着该函数返回一个`Future`对象。

在清单 9-5 中，`getValue()`函数的返回值是一个`Future`对象。在`calculate()`函数中，`await`用于获取`getValue()`函数的返回值并赋给`value`变量。由于使用了`await`，所以`calculate()`功能被标记为`async`。

```dart
Future<int> getValue() {
  return Future.value(1);
}

Future<int> calculate() async {
  int value = await getValue();
  return value * 10;
}
```

当使用`await`处理`Future`对象时，可以使用 try-catch-finally 处理`Future`对象中抛出的错误。这允许像普通同步操作一样使用`Future`对象。清单 9-6 展示了一起使用 try-catch-finally 和`await` / `async`的例子。

```dart
Future<int> getErrorValue() {
  return Future.error('invalid value');
}

Future<int> calculateWithError() async {
  try {
    return await getErrorValue();
  } catch (e) {
    print(e);
    return 1;
  } finally {
    print('done');
  }
}
```

## 9.3 创造未来

### 问题

你想要创建`Future`对象。

### 解决办法

使用`Future`构造函数`Future()`、`Future.delayed()`、`Future.sync()`、`Future.value()`和`Future.error()`创建`Future`对象。

### 讨论

如果需要创建`Future`对象，可以使用它的构造函数`Future()`、`Future.delayed()`、`Future.sync()`、`Future.value()`和`Future.error()`:
*   `Future()`构造函数创建一个`Future`对象，异步运行计算。

*   `Future.delayed()`构造函数创建一个`Future`对象，该对象在使用`Duration`对象指定的延迟之后运行计算。
*   `Future.sync()`构造函数创建一个`Future`对象，它立即运行计算。
*   `Future.value()`构造函数创建一个`Future`对象，用给定的值完成。
*   `Future.error()`构造函数创建一个`Future`对象，该对象以给定的错误和可选的堆栈跟踪完成。

清单 9-7 展示了使用不同`Future`构造函数的例子。

```dart
Future(() => 1).then(print);
Future.delayed(Duration(seconds: 3), () => 1).then(print);
Future.sync(() => 1).then(print);
Future.value(1).then(print);
Future.error(Error()).catchError(print);

Listing 9-7Create Future objects
```

## 9.4 使用流

### 问题

你想处理一连串的事件。

### 解决办法

使用`Stream<T>`类及其子类。

### 讨论

使用`Future`类，我们可以表示将来可能可用的单个值。然而，我们可能还需要处理一系列事件。`dart:async`库中的`Stream<T>`类表示异步事件的来源。为了帮助解决这个问题，`Future`类有`asStream()`方法来创建一个包含当前`Future`对象结果的`Stream`。

如果您有使用反应流( [`www.reactive-streams.org/`](http://www.reactive-streams.org/) )的经验，您可能会发现 Dart 中的`Stream`是一个类似的概念。流中可以有三种类型的事件:

*   数据事件表示流中的实际数据。这些事件也称为流中的元素。
*   Error 事件表示发生了错误。
*   Done 事件表示已到达流的末尾。不会发出更多事件。

要从流中接收事件，可以使用`listen()`方法来设置监听器。`listen()`方法的返回值是一个代表活动订阅的`StreamSubscription`对象。根据流上允许的订阅数量，有两种类型的流:

*   单订阅流在流的整个生命周期中只允许一个侦听器。它仅在侦听器建立时开始发出事件，在侦听器取消订阅时停止发出事件。
*   广播流允许任意数量的听众。即使没有订阅的侦听器，事件也会在准备就绪时发出。

给定一个`Stream`对象，属性`isBroadcast`可以用来检查它是否是一个广播流。您可以使用`asBroadcastStream()`方法从单一订阅流创建广播流。

#### 流订阅

表 9-1 显示了`listen()`方法的参数。您可以为不同的事件提供任意数量的处理程序，并忽略那些不感兴趣的事件。

**表 9-1 `listen()`方法的参数**

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `onData` | `void (T event)` | 数据事件的处理程序。 |
| `onError` | `Function` | 错误事件的处理程序。 |
| `onDone` | `void ()` | done 事件的处理程序。 |
| `cancelOnError` | `bool` | 发出第一个错误事件时是否取消订阅。 |

在清单 9-8 中，提供了三种类型事件的处理程序。

```dart
Stream.fromIterable([1, 2, 3]).listen(
  (value) => print(value),
  onError: (error) => print('error: $error'),
  onDone: () => print('done'),
  cancelOnError: true,
);

Listing 9-8Use listen() method
```

使用由`listen()`方法返回的`StreamSubscription`对象，您可以管理订阅。表 9-2 展示了`StreamSubscription`类的方法。

**表 9-2 流订阅的方法**

| 名字 | 描述 |
| --- | --- |
| `cancel()` | 取消此订阅。 |
| `pause([Future resumeSignal])` | 请求流暂停事件发出。如果提供了 `resumeSignal`，流将在未来完成时恢复。 |
| `resume()` | 暂停后继续流。 |
| `onData()` | 替换数据事件处理程序。 |
| `onError()` | 替换错误事件处理程序。 |
| `onDone()` | 替换 done 事件处理程序。 |
| `asFuture([E futureValue])` | 返回处理流完成的未来值。 |

当您想要处理流的完成时，`asFuture()`方法很有用。因为一个流可以正常完成，也可以出错，所以使用这个方法会覆盖现有的`onDone`和`onError`回调。在发生错误事件的情况下，订阅被取消，返回的`Future`对象完成时出现错误。在完成事件的情况下，`Future`对象以给定的`futureValue`结束。

#### 流转换

stream 的强大之处在于对流应用各种转换来获得另一个流或值。表 9-3 显示了返回另一个`Stream`对象的`Stream`类中的方法。

**表 9-3 流转换**

| 名字 | 描述 |
| --- | --- |
| `asyncExpand<E>(Stream<E> convert(T event))` | 将每个元素转换成一个流，并将这些流中的元素连接成新的流。 |
| `asyncMap<E>(FutureOr<E> convert(T event))` | 将每个元素转换成一个新事件。 |
| `distinct([bool equals(T previous, T next) ])` | 跳过重复的元素。 |
| `expand<S>(Iterable<S> convert(T element))` | 将每个元素转换为一系列元素。 |
| `handleError(Function onError, { bool test(dynamic error) })` | 处理流中的错误。 |
| `map<S>(S convert(T event))` | 将每个元素转换成一个新事件。 |
| `skip(int count)` | 跳过流中的元素。 |
| `skipWhile(bool test(T element))` | 跳过与谓词匹配的元素。 |
| `take(int count)` | 仅从流中获取前 count 个元素。 |
| `takeWhile(bool test(T element))` | 获取与谓词匹配的元素。 |
| `timeout(Duration timeLimit, { void onTimeout(EventSink<T> sink) })` | 当两个事件之间的时间超过时间限制时处理错误。 |
| `transform<S>(StreamTransformer<T, S> streamTransformer)` | 转换流。 |
| `where(bool test(T event))` | 过滤流中的元素。 |

清单 9-9 展示了使用流转换的例子。每个语句下面的代码显示了执行的结果。

# Stream 转换与创建

## Stream 转换

以下代码展示了 `Stream` 的各种转换操作：

```dart
Stream.fromIterable([1, 2, 3]).asyncExpand((int value) {
  return Stream.fromIterable([value * 5, value * 10]);
}).listen(print);
// -> 5, 10, 10, 20, 15, 30

Stream.fromIterable([1, 2, 3]).expand((int value) {
  return [value * 5, value * 10];
}).listen(print);
// -> 5, 10, 10, 20, 15, 30

Stream.fromIterable([1, 2, 3]).asyncMap((int value) {
  return Future.delayed(Duration(seconds: 1), () => value * 10);
}).listen(print);
// -> 10, 20, 30

Stream.fromIterable([1, 2, 3]).map((value) => value * 10).listen(print);
// -> 10, 20, 30

Stream.fromIterable([1, 1, 2]).distinct().listen(print);
// -> 1, 2

Stream.fromIterable([1, 2, 3]).skip(1).listen(print);
// -> 2, 3

Stream.fromIterable([1, 2, 3])
    .skipWhile((value) => value % 2 == 1)
    .listen(print);
// -> 2, 3

Stream.fromIterable([1, 2, 3]).take(1).listen(print);
// -> 1

Stream.fromIterable([1, 2, 3])
    .takeWhile((value) => value % 2 == 1)
    .listen(print);
// -> 1

Stream.fromIterable([1, 2, 3]).where((value) => value % 2 == 1).listen(print);
// -> 1, 3
```

在 `Stream` 类中有其他方法返回一个 `Future` 对象；见表 9-4。这些操作返回单个值，而不是流。

### 表 9-4：单一值的方法

| 名字 | 描述 |
| :--- | :--- |
| `any(bool test(T element))` | 检查流中是否有任何元素与谓词匹配。 |
| `every(bool test(T element))` | 检查流中的所有元素是否都与谓词匹配。 |
| `contains(Object needle)` | 检查流中是否包含给定的元素。 |
| `drain<E>([E futureValue ])` | 丢弃流中的所有元素。 |
| `elementAt(int index)` | 获取给定索引处的元素。 |
| `firstWhere(bool test(T element), { T orElse() })` | 查找与谓词匹配的第一个元素。 |
| `lastWhere(bool test(T element), { T orElse() })` | 查找与谓词匹配的最后一个元素。 |
| `singleWhere(bool test(T element), { T orElse() })` | 查找与谓词匹配的单个元素。 |
| `fold<S>(S initialValue, S combine(S previous, T element))` | 将流中的元素组合成一个值。 |
| `forEach(void action(T element))` | 对流中的每个元素运行操作。 |
| `join([String separator = "" ])` | 将元素组合成一个字符串。 |
| `pipe(StreamConsumer<T> streamConsumer)` | 将事件通过管道传输到 `StreamConsumer`。 |
| `reduce(T combine(T previous, T element))` | 将流中的元素组合成一个值。 |
| `toList()` | 将元素收集到一个列表中。 |
| `toSet()` | 将元素收集到一个集合中。 |

清单 9-10 显示了使用表 9-4 中方法的例子。每个语句下面的代码显示了执行的结果。

```dart
Stream.fromIterable([1, 2, 3]).forEach(print);
// -> 1, 2, 3

Stream.fromIterable([1, 2, 3]).contains(1).then(print);
// -> true

Stream.fromIterable([1, 2, 3]).any((value) => value % 2 == 0).then(print);
// -> true

Stream.fromIterable([1, 2, 3]).every((value) => value % 2 == 0).then(print);
// -> false

Stream.fromIterable([1, 2, 3]).fold(0, (v1, v2) => v1 + v2).then(print);
// -> 6

Stream.fromIterable([1, 2, 3]).reduce((v1, v2) => v1 * v2).then(print);
// -> 6

Stream.fromIterable([1, 2, 3])
    .firstWhere((value) => value % 2 == 1)
    .then(print);
// -> 1

Stream.fromIterable([1, 2, 3])
    .lastWhere((value) => value % 2 == 1)
    .then(print);
// -> 3

Stream.fromIterable([1, 2, 3])
    .singleWhere((value) => value % 2 == 1)
    .then(print);
// -> Unhandled exception: Bad state: Too many elements
```

## 9.5 创建流

### 问题

你想要创建 `Stream` 对象。

### 解决办法

使用不同的 `Stream` 构造函数。

### 讨论

有不同的 `Stream` 构造函数来创建 `Stream` 对象：

*   `Stream.empty()` 构造器创建一个空的广播流。
*   `Stream.fromFuture()` 构造函数从一个 `Future` 对象创建一个单一订阅流。
*   `Stream.fromFutures()` 构造器从一列 `Future` 对象中创建一个流。
*   `Stream.fromInterable()` 构造函数从一个 `Iterable` 对象的元素中创建一个单一订阅流。
*   `Stream.periodic()` 构造器创建一个流，它以给定的时间间隔周期性地发出数据事件。

清单 9-11 展示了不同 `Stream` 构造函数的例子。

```dart
Stream.fromIterable([1, 2, 3]).listen(print);
Stream.fromFuture(Future.value(1)).listen(print);
Stream.fromFutures([Future.value(1), Future.error('error'), Future.value(2)])
    .listen(print);
Stream.periodic(Duration(seconds: 1), (int count) => count * 2)
    .take(5)
    .listen(print);
```

另一种创建流的方法是使用 `StreamController` 类。一个 `StreamController` 对象可以向它控制的流发送不同的事件。默认的 `StreamController()` 构造器创建一个单一订阅流，而 `StreamController.broadcast()` 构造器创建一个广播流。使用 `StreamController`，您可以以编程方式在流中生成元素。

在清单 9-12 中，不同的事件被发送到由 `StreamController` 对象控制的流中。

```dart
StreamController<int> controller = StreamController();
controller.add(1);
controller.add(2);
controller.stream.listen(print, onError: print, onDone: () => print('done'));
controller.addError('error');
controller.add(3);
controller.close();
```

**Listing 9-12** Use `StreamController`

## 9.6 基于流和未来构建小部件

### 问题

您希望构建一个基于流或未来数据更新其内容的小部件。

### 解决办法

使用 `StreamBuilder<T>` 或 `FutureBuilder<T>` 小工具。

### 讨论

给定一个 `Stream` 或 `Future` 对象，您可能想要构建一个基于其中的数据更新其内容的小部件。您可以使用 `StreamBuilder<T>` 小部件处理 `Stream` 对象，使用 `FutureBuilder<T>` 小部件处理 `Future` 对象。表 9-5 显示了 `StreamBuilder<T>` 构造器的参数。

**表 9-5** `StreamBuilder` 的参数

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `stream` | `Stream<T>` | 建造者的河流。 |
| `builder` | `AsyncWidgetBuilder<T>` | 小部件的构建器函数。 |
| `initialData` | `T` | 构建小部件的初始数据。 |

`AsyncWidgetBuilder` 是函数类型 `Widget (BuildContext context, AsyncSnapshot<T> snapshot)` 的 typedef。`AsyncSnapshot` 类表示与异步计算交互的快照。表 9-6 显示了 `AsyncSnapshot<T>` 类的属性。

**表 9-6** 异步快照的属性

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `connectionState` | `ConnectionState` | 异步计算的连接状态。 |
| `data` | `T` | 异步计算接收的最新数据。 |
| `error` | `Object` | 异步计算收到的最新错误对象。 |
| `hasData` | `bool` | 数据属性是否不是 `null`。 |
| `hasError` | `bool` | 错误属性是否不是 `null`。 |

您可以使用 `connectionState` 的值来确定连接状态。表 9-7 显示了 `ConnectionState` 枚举的值。

**表 9-7** `ConnectionState` 的值

| 名字 | 描述 |
| --- | --- |
| `none` | 未连接到异步计算。 |
| `waiting` | 连接到异步计算并等待交互。 |
| `active` | 连接到活动的异步计算。 |
| `done` | 连接到终止的异步计算。 |

使用 `StreamBuilder` widget 构建 UI 时，典型的方式是根据连接状态返回不同的 widget。例如，如果连接状态正在等待，则可以返回进程指示符。

在清单 9-13 中，流有五个每秒生成的元素。如果连接状态为 `none` 或 `waiting`，则返回一个 `CircularProgressIndicator` 小工具。如果状态为 `active` 或 `done`，则根据 `data` 和 `error` 属性的值返回一个 `Text` 小工具。

```dart
class StreamBuilderPage extends StatelessWidget {
  final Stream<int> _stream =
      Stream.periodic(Duration(seconds: 1), (int value) => value * 10).take(5);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Stream Builder'),
      ),
      body: Center(
        child: StreamBuilder(
          stream: _stream,
          initialData: 0,
          builder: (BuildContext context, AsyncSnapshot<int> snapshot) {
            switch (snapshot.connectionState) {
              case ConnectionState.none:
              case ConnectionState.waiting:
                return CircularProgressIndicator();
              case ConnectionState.active:
              case ConnectionState.done:
                if (snapshot.hasData) {
                  return Text('${snapshot.data ?? ""}');
                } else if (snapshot.hasError) {
                  return Text(
                    '${snapshot.error}',
                    style: TextStyle(color: Colors.red),
                  );
                }
            }
            return null;
          },
        ),
      ),
    );
  }
}
```

**Listing 9-13** Use `StreamBuilder`

`FutureBuilder` 控件的用法与 `StreamBuilder` 控件类似。当使用带有 `Future` 对象的 `FutureBuilder` 时，可以先使用 `asStream()` 方法将 `Future` 对象转换为 `Stream` 对象，然后对转换后的 `Stream` 对象使用 `StreamBuilder`。

在清单 9-14 中，我们使用了一种不同的方式来构建 UI。使用 `hasData` 和 `hasError` 属性来检查状态，而不是检查连接状态。

```dart
class FutureBuilderPage extends StatelessWidget {
  final Future<int> _future = Future.delayed(Duration(seconds: 1), () {
    if (Random().nextBool()) {
      return 1;
    } else {
      throw 'invalid value';
    }
  });

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Future Builder'),
      ),
      body: Center(
        child: FutureBuilder(
          future: _future,
          builder: (BuildContext context, AsyncSnapshot<int> snapshot) {
            if (snapshot.hasData) {
              return Text('${snapshot.data}');
            } else if (snapshot.hasError) {
              return Text(
                '${snapshot.error}',
                style: TextStyle(color: Colors.red),
              );
            } else {
              return CircularProgressIndicator();
            }
          },
        ),
      ),
    );
  }
}
```

Listing 9-14 Use FutureBuilder

## 9.7 处理简单的 JSON 数据

### 问题

您希望有一种简单的方法来处理 JSON 数据。

### 解决办法

使用`dart:convert`库中的`jsonEncode()`和`jsonDecode()`函数。

### 讨论

JSON 是一种流行的 web 服务数据格式。为了与后端服务交互，您可能需要在两种情况下处理 JSON 数据:

*   JSON 数据序列化将 Dart 中的对象转换为 JSON 字符串。
*   JSON 数据反序列化将 JSON 字符串转换为 Dart 中的对象。

对于这两种场景，如果您只是偶尔需要处理简单的 JSON 数据，那么使用`dart:convert`库中的`jsonEncode()`和`jsonDecode()`函数是一个不错的选择。`jsonEncode()`函数将 Dart 对象转换成字符串，而`jsonDecode()`函数将字符串转换成 Dart 对象。在清单 9-15 中，数据对象首先被序列化为 JSON 字符串，然后 JSON 字符串再次被反序列化为 Dart 对象。

```dart
var data = {
  'name': 'Test',
  'count': 100,
  'valid': true,
  'list': [
    1,
    2,
    {
      'nested': 'a',
      'value': 123,
    },
  ],
};
String str = jsonEncode(data);
print(str);
Object obj = jsonDecode(str);
print(obj);
```

Listing 9-15 Handle JSON data

`dart:convert`库中的 JSON 编码器只支持有限数量的数据类型，包括数字、字符串、布尔、`null`、列表和带字符串键的映射。要对其他类型的对象进行编码，您需要使用`toEncodable`参数来提供一个函数，该函数首先将对象转换为可编码的值。默认的`toEncodable`函数调用对象上的`toJson()`方法。向需要序列化为 JSON 字符串的自定义类添加`toJson()`方法是一种常见的做法。

在清单 9-16 中，`ToEncode`类的`toJson()`方法返回一个列表，该列表将作为 JSON 序列化的输入。

```dart
class ToEncode {
  ToEncode(this.v1, this.v2);

  final String v1;
  final String v2;

  Object toJson() {
    return [v1, v2];
  }
}

print(jsonEncode(ToEncode('v1', 'v2')));
```

Listing 9-16 Use toJson() function

如果想在序列化的 JSON 字符串中有缩进，需要直接使用`JsonEncoder`类。在清单 9-17 中，两个空格被用作缩进。

```dart
String indentString = JsonEncoder.withIndent('  ').convert(data);
print(indentString);
```

Listing 9-17 Add indent

## 9.8 处理复杂 JSON 数据

### 问题

您希望有一种类型安全的方法来处理 JSON 数据。

### 解决办法

使用`json_annotation`和`json_serializable`库。

### 讨论

使用`dart:convert`库中的`jsonEncode()`和`jsonDecode()`函数可以轻松处理简单的 JSON 数据。当 JSON 数据具有复杂的结构时，使用这两个函数不是很方便。当反序列化 JSON 字符串时，结果通常是列表或映射。如果 JSON 数据有嵌套结构，那么从列表或映射中提取值就不容易了。当序列化对象时，您需要向这些类添加`toJson()`方法来构建列表或映射。这些任务可以通过使用`json_annotation`和`json_serializable`库的代码生成来简化。

`json_annotation`库提供注释来定制 JSON 序列化和反序列化行为。`json_serializable`库提供了生成处理 JSON 数据的代码的构建过程。要使用这两个库，您需要将它们添加到`pubspec.yaml`文件中。在清单 9-18 中，`json_annotation`库被添加到`dependencies`，而`json_serializable`库被添加到`dev_dependencies`。

```yaml
dependencies:
  json_annotation: ².0.0

dev_dependencies:
  build_runner: ¹.0.0
  json_serializable: ².0.0
```

Listing 9-18 Add json_annotation and json_serializable

在清单 9-19 中，`Person`类在`json_serialize.dart`文件中。注释`@JsonSerializable()`意味着为`Person`类生成代码。生成的代码在`json_serialize.g.dart`文件中。清单 9-19 中使用的函数`_$PersonFromJson()`和`_$PersonToJson()`来自生成的文件。`_$PersonFromJson()`函数用于`Person.fromJson()`构造函数，而`_$PersonToJson()`函数用于`toJson()`方法。

```dart
import 'package:json_annotation/json_annotation.dart';

part 'json_serialize.g.dart';

@JsonSerializable()
class Person {
  Person({this.firstName, this.lastName, this.email});

  final String firstName;
  final String lastName;
  final String email;

  factory Person.fromJson(Map<String, dynamic> json) => _$PersonFromJson(json);

  Map<String, dynamic> toJson() => _$PersonToJson(this);
}
```

Listing 9-19 Use json_serializable

要生成代码，需要运行`flutter packages pub run build_runner build`命令。清单 9-20 显示了生成的文件。

# JSON 序列化与 XML 数据处理

## JSON 序列化

```dart
part of 'json_serialize.dart';

Person _$PersonFromJson(Map<String, dynamic> json) {
  return Person(
      firstName: json['firstName'] as String,
      lastName: json['lastName'] as String,
      email: json['email'] as String);
}

Map<String, dynamic> _$PersonToJson(Person instance) => <String, dynamic>{
      'firstName': instance.firstName,
      'lastName': instance.lastName,
      'email': instance.email
    };
```

清单 9-20 生成的用于处理 JSON 数据的代码。

`JsonSerializable` 标注有不同的属性来定制行为；见表 9-8。

表 9-8 `JsonSerializable` 的属性

| 名字 | 缺省值 | 描述 |
| --- | --- | --- |
| `anyMap` | `false` | 如果为 `true`，则使用 `Map` 作为地图类型；否则，使用 `Map<String, dynamic>`。 |
| `checked` | `false` | 是否添加额外的检查来验证数据类型。 |
| `createFactory` | `true` | 是否生成将地图转换为对象的函数。 |
| `createToJson` | `true` | 是否生成可用作 `toJson()` 函数的函数。 |
| `disallowUnrecognizedKeys` | `false` | 为 `true` 时，无法识别的键被视为错误；否则，它们将被忽略。 |
| `explicitToJson` | `false` | 为 `true` 时，生成的 `toJson()` 函数对嵌套对象使用 `toJson`。 |
| `fieldRename` | `FieldRename.none` | 将类字段的名称转换成 JSON 映射键的策略。 |
| `generateToJsonFunction` | `true` | 为真时，生成顶层函数；否则，用 `toJson()` 函数生成一个 mixin 类。 |
| `includeIfNull` | `true` | 是否包含具有空值的字段。 |
| `nullable` | `true` | 是否优雅地处理空值。 |
| `useWrappers` | `false` | 是否使用包装类在序列化过程中最大限度地减少 `Map` 和 `List` 实例的使用。 |

`generateToJsonFunction` 属性决定了如何生成 `toJson()` 函数。当值为 `true` 时，会生成类似清单 9-20 中 `_$PersonToJson()` 的顶级函数。在清单 9-21 中，`User` 类的 `generateToJsonFunction` 属性被设置为 `false`。

```dart
@JsonSerializable(
  generateToJsonFunction: false,
)
class User extends Object with _$UserSerializerMixin {
  User(this.name);

  final String name;
}
```

清单 9-21 `User` 类。

在清单 9-22 中，用 `toJson()` 方法生成了 `_$UserSerializerMixin` 类，而不是函数。清单 9-21 中的 `User` 类只需要使用这个 mixin 类。

```dart
User _$UserFromJson(Map<String, dynamic> json) {
  return User(json['name'] as String);
}

abstract class _$UserSerializerMixin {
  String get name;
  Map<String, dynamic> toJson() => <String, dynamic>{'name': name};
}
```

清单 9-22 为 `User` 类生成的代码。

`JsonKey` 注解指定了一个字段如何被序列化。表 9-9 显示了 `JsonKey` 的属性。

表 9-9 `JsonKey` 的属性

| 名字 | 描述 |
| --- | --- |
| `name` | JSON 映射键。如果为 `null`，则使用字段名称。 |
| `nullable` | 是否优雅地处理空值。 |
| `includeIfNull` | 如果值为空，是否包括此字段。 |
| `ignore` | 是否忽略该字段。 |
| `fromJson` | 反序列化该字段的函数。 |
| `toJson` | 序列化该字段的函数。 |
| `defaultValue` | 用作默认值的值。 |
| `required` | JSON 映射中是否需要该字段。 |
| `disallowNullValue` | 是否不允许空值。 |

清单 9-23 展示了一个使用 `JsonKey` 的例子。

```dart
@JsonKey(
  name: 'first_name',
  required: true,
  includeIfNull: true,
)
final String firstName;
```

清单 9-23 使用 `JsonKey`。

`JsonValue` 注释指定用于序列化的枚举值。在清单 9-24 中，`JsonValue` 注释被添加到 `Color` 的所有枚举值中。

```dart
enum Color {
  @JsonValue('R')
  Red,
  @JsonValue('G')
  Green,
  @JsonValue('B')
  Blue
}
```

清单 9-24 使用 `JsonValue`。

`JsonLiteral` 注解从文件中读取 JSON 数据，并将内容转换成对象。它允许轻松访问静态 JSON 数据文件的内容。在清单 9-25 中，`JsonLiteral` 注释被添加到 `data` getter 中。`_$dataJsonLiteral` 是 JSON 文件中数据的生成变量。

```dart
@JsonLiteral('data.json', asConst: true)
Map get data => _$dataJsonLiteral;
```

清单 9-25 使用 `JsonLiteral`。

## 处理 XML 数据

### 问题

您希望在 Flutter 应用中处理 XML 数据。

### 解决办法

使用 `xml` 库。

### 讨论

XML 是一种流行的数据交换格式。你可以使用 `xml` 库来处理 Flutter 应用中的 XML 数据。您需要先将 `xml: ^3.3.1` 添加到 `pubspec.yaml` 文件的 `dependencies` 中。与 JSON 数据类似，XML 数据有两种使用场景:

*   解析 XML 文档和查询数据。
*   构建 XML 文档。

#### 解析 XML 文档

要解析 XML 文档，您需要使用 `parse()` 函数，该函数将一个 XML 字符串作为输入，并返回解析后的 `XmlDocument` 对象。使用 `XmlDocument` 对象，可以查询和遍历 XML 文档树，从中提取数据。

要查询文档树，可以使用 `findElements()` 和 `findAllElements()` 方法。这两个方法接受一个标记名和一个可选的名称空间作为参数，并返回一个 `Iterable<XmlElement>` 对象。不同的是，`findElements()` 方法只搜索直系子代，而 `findAllElements()` 方法搜索所有后代子代。要遍历文档树，您可以使用表 9-10 中所示的属性。

表 9-10 `XmlParent` 的属性

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `children` | `List<XmlNode>` | 直接子节点列表。 |
| `childElements` | `List<XmlElement>` | 直接子元素列表。 |
| `descendants` | `List<XmlNode>` | 所有后代节点列表。 |
| `descendantElements` | `List<XmlElement>` | 所有后代元素列表。 |
| `parent` | `XmlNode?` | 父节点。 |
| `root` | `XmlDocument` | 文档根节点。 |

# XML 与 HTML 数据处理

## XmlNode 属性

| 属性名 | 类型 | 描述 |
| --- | --- | --- |
| `children` | `XmlNodeList<XmlNode>` | 此节点的直接子节点。 |
| `ancestors` | `Iterable<XmlNode>` | 文档顺序相反的此节点的祖先。 |
| `descendants` | `Iterable<XmlNode>` | 按文档顺序排列的此节点的后代。 |
| `attributes` | `List<XmlAttribute>` | 按文档顺序排列的该节点的属性节点。 |
| `preceding` | `Iterable<XmlNode>` | 按文档顺序位于此节点开始标记之前的节点。 |
| `following` | `Iterable<XmlNode>` | 按照文档顺序，此节点的结束标记后面的节点。 |
| `parent` | `XmlNode` | 此节点的父节点可以为空。 |
| `firstChild` | `XmlNode` | 此节点的第一个子节点可以为空。 |
| `lastChild` | `XmlNode` | 此节点的最后一个子节点可以为空。 |
| `nextSibling` | `XmlNode` | 此节点的下一个同级可以为空。 |
| `previousSibling` | `XmlNode` | 此节点的上一个同级可以为空。 |
| `root` | `XmlNode` | 树根。 |

在清单 9-26 中，输入的 XML 字符串（摘自 [`https://msdn.microsoft.com/en-us/windows/desktop/ms762271`](https://msdn.microsoft.com/en-us/windows/desktop/ms762271)）被解析并查询第一个 `book` 元素。然后提取 `title` 元素的文本和 `id` 属性的值。

```dart
String xmlStr = "'
  <?xml version="1.0"?>
  <catalog>
    <book id="bk101">
      <Author>Gambardella, Matthew</author>
      <title>XML Developer's Guide</title>
      <genre>Computer</genre>
      <price>44.95</price>
      <publish_date>2000-10-01</publish_date>
      <description>An in-depth look at creating applications
        with XML.</description>
    </book>
    <book id="bk102">
      <Author>Ralls, Kim</author>
      <title>Midnight Rain</title>
      <genre>Fantasy</genre>
      <price>5.95</price>
      <publish_date>2000-12-16</publish_date>
      <description>A former architect battles corporate zombies, an evil sorceress, and her own childhood to become queen of the world.</description>
    </book>
  </catalog>
"';
XmlDocument document = parse(xmlStr);
XmlElement firstBook = document.rootElement.findElements('book').first;
String title = firstBook.findElements('title').single.text;
String id = firstBook.attributes
    .firstWhere((XmlAttribute attr) => attr.name.local == 'id')
    .value;
print('$id => $title');

// Listing 9-26 XML document parsing and querying
```

### 构建 XML 文档

要构建 XML 文档，可以使用 `XmlBuilder` 类。`XmlBuilder` 类提供了构建 XML 文档不同组件的方法；见表 9-11。使用这些方法，我们可以以自顶向下的方式构建 XML 文档，从根元素开始，一层一层地构建嵌套内容。

**表 9-11 XmlBuilder 的方法**

| 名字 | 描述 |
| --- | --- |
| `element()` | 用指定的标记名、名称空间、属性和嵌套内容创建一个 `XmlElement` 节点。 |
| `attribute()` | 用指定的名称、值、命名空间和类型创建一个 `XmlAttribute` 节点。 |
| `text()` | 用指定的文本创建一个 `XmlText` 节点。 |
| `namespace()` | 将名称空间 `prefix` 绑定到 `uri`。 |
| `cdata()` | 用指定的文本创建一个 `XmlCDATA` 节点。 |
| `comment()` | 用指定的文本创建一个 `XmlComment` 节点。 |
| `processing()` | 用指定的 `target` 和 `text` 创建一个 `XmlProcessing` 节点。 |

构建完成后，可以使用 `XmlBuilder` 的 `build()` 方法来构建 `XmlNode` 作为结果。在清单 9-27 中，根元素是一个具有 `id` 属性的 `note` 元素。`nest` 参数的值是一个使用构建器方法构建节点元素内容的函数。

```dart
XmlBuilder builder = XmlBuilder();
builder.processing('xml', 'version="1.0"');
builder.element(
  'note',
  attributes: {
    'id': '001',
  },
  nest: () {
    builder.element('from', nest: () {
      builder.text('John');
    });
    builder.element('to', nest: () {
      builder.text('Jane');
    });
    builder.element('message', nest: () {
      builder
        ..text('Hello!')
        ..comment('message to send');
    });
  },
);
XmlNode xmlNode = builder.build();
print(xmlNode.toXmlString(pretty: true));

// Listing 9-27 Use XmlBuilder
```

清单 9-28 显示了清单 9-27 中代码构建的 XML 文档。

```dart
<?xml version="1.0"?>
<note id="001">
  <from>John</from>
  <to>Jane</to>
  <message>Hello!
    <!--message to send-->
  </message>
</note>

// Listing 9-28 Built XML document
```

## 9.10 处理 HTML 数据

### 问题

你想在 Flutter 应用中解析 HTML 文档。

### 解决办法

使用 `html` 库。

### 讨论

尽管 JSON 和 XML 数据格式在 Flutter 应用中很流行，但您可能仍然需要解析 HTML 文档来提取数据。这个过程称为屏幕抓取。你可以使用 `html` 库来解析 HTML 文档。要使用这个库，需要将 `html: ^0.13.4+1` 添加到 `pubspec.yaml` 文件的 `dependencies` 中。

`parse()` 函数将 HTML 字符串解析成 `Document` 对象。这些 `Document` 对象可以使用 W3C DOM API 进行查询和操作。在清单 9-29 中，首先解析 HTML 字符串，然后使用 `getElementsByTagName()` 方法获取 `li` 元素，最后从 `li` 元素中提取 `id` 属性和文本。

```dart
import 'package:html/dom.dart';
import 'package:html/parser.dart' show parse;

void main() {
  String htmlStr = "'
  <ul>
    <li id="001">John</li>
    <li id="002">Jane</li>
    <li id="003">Mary</li>
  </ul>
  "';
  Document document = parse(htmlStr);
  var users = document.getElementsByTagName('li').map((Element element) {
    return {
      'id': element.attributes['id'],
      'name': element.text,
    };
  });
  print(users);
}
```

Listing 9-29 Parse HTML document

## 9.11 发送 HTTP 请求

### 问题

您希望向后端服务发送 HTTP 请求。

### 解决办法

使用`dart:io`库中的`HttpClient`。

### 讨论

HTTP 协议是公开 web 服务的流行选择。表示可以是 JSON 或 XML。通过使用来自`dart:io`库的`HttpClient`类，您可以轻松地通过 HTTP 与后端服务进行交互。

要使用`HttpClient`类，首先需要选择一个 HTTP 方法，然后为请求准备`HttpClientRequest`对象，为响应处理`HttpClientResponse`对象。`HttpClient`类有不同的方法对，对应不同的 HTTP 方法。例如，`get()`和`getUrl()`方法都用于发送 HTTP GET 请求。不同的是，`get()`方法接受`host`、`port`和`path`参数，而`getUrl()`方法接受`Uri`类型的`url`参数。你可以看到其他对，如`post()`和`postUrl()`、`put()`和`putUrl()`、`patch()`和`patchUrl()`、`delete()`和`deleteUrl()`、`head()`和`headUrl()`。

这些方法返回`Future<HttpClientRequest>`对象。你需要用`then()`方法链接返回的`Future`对象来准备`HttpClientRequest`对象。例如，您可以修改 HTTP 请求头或编写请求体。`then()`方法需要返回`HttpClientRequest.close()`方法的值，这是一个`Future<HttpClientResponse>`对象。在`Future<HttpClientResponse>`对象的`then()`方法中，您可以使用该对象获取响应正文、标题、cookies 和其他信息。

在清单 9-30 ，`request.close()`方法在第一个`then()`方法中被直接调用，因为我们不需要对`HttpClientRequest`对象做任何事情。`_handleResponse()`函数将 HTTP 响应解码为 UTF-8 字符串并打印出来。`HttpClientResponse`类实现了`Stream<List<int>>`，所以响应体可以理解为流。

```dart
void _handleResponse(HttpClientResponse response) {
  response.transform(utf8.decoder).listen(print);
}

HttpClient httpClient = HttpClient();
httpClient
    .getUrl(Uri.parse('https://httpbin.org/get'))
    .then((HttpClientRequest request) => request.close())
    .then(_handleResponse);
```

Listing 9-30 Send HTTP GET request

如果需要用 body 发送 HTTP POST、PUT、PATCH 请求，可以用`HttpClientRequest.write()`方法写 body；参见清单 9-31 。

```dart
httpClient
    .postUrl(Uri.parse('https://httpbin.org/post'))
    .then((HttpClientRequest request) {
  request.write('hello');
  return request.close();
}).then(_handleResponse);
```

Listing 9-31 Write HTTP request body

如果需要修改 HTTP 请求头，可以使用`HttpClientRequest.headers`属性修改`HttpHeaders`对象；见清单 9-32 。

```dart
httpClient
    .getUrl(Uri.parse('https://httpbin.org/headers'))
    .then((HttpClientRequest request) {
  request.headers.set(HttpHeaders.userAgentHeader, 'my-agent');
  return request.close();
}).then(_handleResponse);
```

Listing 9-32 Modify HTTP request headers

如果需要支持 HTTP 基本认证，可以使用`HttpClient.addCredentials()`方法添加`HttpClientBasicCredentials`对象；见清单 9-33 。

```dart
String username = 'username', password = 'password';
Uri uri = Uri.parse('https://httpbin.org/basic-auth/$username/$password');
httpClient.addCredentials(
    uri, null, HttpClientBasicCredentials(username, password));
httpClient
    .getUrl(uri)
    .then((HttpClientRequest request) => request.close())
    .then(_handleResponse);
```

Listing 9-33 Basic authentication

## 9.12 连接到 WebSocket

### 问题

你想在 Flutter 应用中连接到 WebSocket 服务器。

### 解决办法

使用`dart:io`库中的`WebSocket`类。

### 讨论

WebSockets 广泛用于 web 应用中，以提供浏览器和服务器之间的双向通信。他们还可以提供后台数据的实时更新。如果您已经有了一个 WebSocket 服务器，它可以与浏览器中运行的 web 应用进行交互，您可能还希望在 Flutter 应用中提供相同的功能。`dart:io`库中的`WebSocket`类可以用来实现 WebSocket 连接。

静态`WebSocket.connect()`方法连接到 WebSocket 服务器。您需要提供带有方案`ws`或`wss`的服务器 URL。您可以选择提供子协议列表和标题映射。`connect()`方法的返回值是一个`Future<WebSocket>`对象。`WebSocket`类实现了`Stream`类，所以你可以读取从服务器发送的数据流。要向服务器发送数据，可以使用`add()`和`addStream()`方法。

在清单 9-34 中，WebSocket 连接到演示 echo 服务器。通过使用`listen()`方法订阅`WebSocket`对象，我们可以处理从服务器发送的数据。两个`add()`方法调用向服务器发送两条消息。

```dart
WebSocket.connect('ws://demos.kaazing.com/echo').then((WebSocket webSocket) {
  webSocket.listen(print, onError: print);
  webSocket.add('hello');
  webSocket.add('world');
  webSocket.close();
}).catchError(print);
```

Listing 9-34 Connect to WebSocket

## 9.13 连接插座

### 问题

您想要连接到套接字服务器。

### 解决办法

使用`dart:io`库中的`Socket`类。

### 讨论

如果你想在 Flutter 应用中连接 socket 服务器，可以使用`dart:io`库中的`Socket`类。静态的`Socket.connect()`方法在指定的`host`和`port`连接到一个套接字服务器，并返回一个`Future<Socket>`对象。`Socket`类实现了`Stream<List<int>>`，所以你可以通过订阅流从服务器读取数据。要向服务器发送数据，可以使用`add()`和`addStream()`方法。

在清单 9-35 中，一个套接字服务器在端口`10080`上启动。该服务器将接收到的字符串转换成大写字母，并发回结果。

```dart
import 'dart:io';
import 'dart:convert';

void main() {
  ServerSocket.bind('127.0.0.1', 10080).then((serverSocket) {
    serverSocket.listen((socket) {
      socket.addStream(socket
          .transform(utf8.decoder)
          .map((str) => str.toUpperCase())
          .transform(utf8.encoder));
    });
  });
}

Listing 9-35Simple socket server
```

在清单 9-36 中，`Socket.connect()`方法用于连接清单 9-35 中所示的 socket 服务器。从服务器接收的数据被打印出来。两个字符串被发送到服务器。

```dart
void main() {
  Socket.connect('127.0.0.1', 10080).then((socket) {
    socket.transform(utf8.decoder).listen(print);
    socket.write('hello');
    socket.write('world');
    socket.close();
  });
}

Listing 9-36Connect to socket server
```

## 9.14 基于 JSON 的交互式 REST 服务

### 问题

您希望使用基于 JSON 的 REST 服务。

### 解决办法

使用`HttpClient`、`json_serialize`库和`FutureBuilder`控件。

### 讨论

移动应用后端通过以 JSON 为代表的 HTTP 协议来公开服务是一种流行的选择。通过使用`HttpClient`、`json_serialize`库和`FutureBuilder`小部件，您可以构建 UI 来使用这些 REST 服务。这个菜谱提供了一个具体的例子，它结合了清单 9-6 、 9-8 和 9-11 中的内容。

这个例子使用 GitHub Jobs API ([`https://jobs.github.com/api`](https://jobs.github.com/api)) 获取 GitHub 网站上的工作列表。在清单 9-37 中，`Job`类代表一个工作清单。在`JsonSerializable`注释中，`createToJson`属性被设置为`false`，因为我们只需要解析来自 API 的 JSON 响应。`_parseDate`函数解析 JSON 对象的`created_at`字段中的字符串。你需要添加`intl`库来使用`DateFormat`类。

```dart
part 'github_jobs.g.dart';

DateFormat _dateFormat = DateFormat('EEE MMM dd HH:mm:ss yyyy');
DateTime _parseDate(String str) =>
    _dateFormat.parse(str.replaceFirst(' UTC', "), true);

@JsonSerializable(
  createToJson: false,
)
class Job {
  Job();

  String id;

  String type;
  String url;
  @JsonKey(name: 'created_at', fromJson: _parseDate)
  DateTime createdAt;
  String company;
  @JsonKey(name: 'company_url')
  String companyUrl;
  @JsonKey(name: 'company_logo')
  String companyLogo;
  String location;
  String title;
  String description;
  @JsonKey(name: 'how-to-apply')
  String howToApply;

  factory Job.fromJson(Map<String, dynamic> json) => _$JobFromJson(json);

}

Listing 9-37
Job class
```

在清单 9-38 中，`HttpClient`对象用于向 GitHub Jobs API 发送 HTTP GET 请求，并使用`jsonDecode()`函数解析 JSON 响应。类型为`Future<List<Job>>`的`Future`对象被`FutureBuilder`小部件用来构建 UI。`JobsList`小部件接受一个`List<Job>`对象，并使用`ListView`小部件显示列表。

```dart
class GitHubJobsPage extends StatelessWidget {
  final Future<List<Job>> _jobs = HttpClient()
      .getUrl(Uri.parse('https://jobs.github.com/positions.json'
          '?description=java&location=new+york'))
      .then((HttpClientRequest request) => request.close())
      .then((HttpClientResponse response) {
    return response.transform(utf8.decoder).join(").then((String content) {
      return (jsonDecode(content) as List<dynamic>)
          .map((json) => Job.fromJson(json))
          .toList();

    });
  });

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('GitHub Jobs'),
      ),
      body: FutureBuilder<List<Job>>(
        future: _jobs,
        builder: (BuildContext context, AsyncSnapshot<List<Job>> snapshot) {
          if (snapshot.hasData) {
            return JobsList(snapshot.data);
          } else if (snapshot.hasError) {
            return Center(
              child: Text(
                '${snapshot.error}',
                style: TextStyle(color: Colors.red),
              ),
            );
          } else {
            return Center(
              child: CircularProgressIndicator(),
            );
          }
        },
      ),
    );
  }
}

class JobsList extends StatelessWidget {
  JobsList(this.jobs);
  final List<Job> jobs;

  @override
  Widget build(BuildContext context) {
    return ListView.separated(
      itemBuilder: (BuildContext context, int index) {
        Job job = jobs[index];
        return ListTile(
          title: Text(job.title),
          subtitle: Text(job.company),
        );
      },
      separatorBuilder: (BuildContext context, int index) {
        return Divider();
      },
      itemCount: jobs.length,

    );
  }
}
```

Listing 9-38 Widget to show jobs

## 9.15 与 gRPC 服务互动

### 问题

您希望与 gRPC 服务进行交互。

### 解决办法

使用`grpc`库。

### 讨论

gRPC ( [`https://grpc.io/`](https://grpc.io/) )是一个高性能、开源的通用 RPC 框架。这个菜谱展示了如何与 gRPC 服务交互。要交互的 gRPC 服务是来自 gRPC 官方示例的 greeter 服务( [`https://github.com/grpc/grpc/tree/master/examples/node`](https://github.com/grpc/grpc/tree/master/examples/node) )。您需要首先启动 gRPC 服务器。

要在 Flutter 应用中使用这个 gRPC 服务，需要先安装协议缓冲编译器( [`https://github.com/protocolbuffers/protobuf`](https://github.com/protocolbuffers/protobuf) )。在为您的平台下载发布文件并提取其内容后，您需要将提取的`bin`目录添加到`PATH`环境变量中。您可以运行`protoc --version`命令来验证安装。这个配方使用的版本是`3.7.1`。

还需要安装 Dart protoc 插件( [`https://github.com/dart-lang/protobuf/tree/master/protoc_plugin`](https://github.com/dart-lang/protobuf/tree/master/protoc_plugin) )。最简单的安装方法是运行以下命令。

```dart
$ flutter packages pub global activate protoc_plugin
```

因为我们使用`flutter packages`来运行安装，所以二进制文件放在 Flutter SDK 的`.pub-cache/bin`目录下。你需要把这个路径添加到`PATH`环境变量中。插件要求`dart`命令可用，所以你还需要将 Flutter SDK 的`bin/cache/dart-sdk/bin`目录添加到 PATH 环境变量中。现在我们可以使用`protoc`来生成 Dart 文件，以便与欢迎服务进行交互。在下面的命令中，`lib/grpc/generated`是生成文件的输出路径。`proto_file_path`是 proto 文件的路径。`helloworld.proto`文件包含迎宾服务的定义。库`protobuf`和`grpc`也需要添加到`pubspec.yaml`文件的`dependencies`中。

```dart
$ protoc --dart_out=grpc:lib/grpc/generated --proto_path=<proto_file_path> <proto_file_path>/helloworld.proto
```

生成的`helloworld.pbgrpc.dart`文件提供了`GreeterClient`类来与服务交互。在清单 9-39 中，创建了一个`ClientChannel`来连接 gRPC 服务器。创建`GreeterClient`对象时需要通道。`sayHello()`方法向服务器发送请求并接收响应。

```dart
import 'package:grpc/grpc.dart';

import 'generated/helloworld.pbgrpc.dart';

void main() async {
  final channel = new ClientChannel('localhost',
      port: 50051,
      options: const ChannelOptions(
          credentials: const ChannelCredentials.insecure()));
  final stub = new GreeterClient(channel);

  try {
    var response = await stub.sayHello(new HelloRequest()..name = 'John');
    print('Received: ${response.message}');
  } catch (e) {
    print('Caught error: $e');
  }
  await channel.shutdown();
}
```

Listing 9-39 Interact with gRPC service

## 9.16 摘要

本章主要关注与后端服务交互的不同方式，包括 HTTP、WebSocket、Socket 和 gRPC。期货和流在异步计算中起着重要的作用。本章还讨论了如何处理 JSON、XML 和 HTML 数据。在下一章，我们将讨论 Flutter 应用中的状态管理。