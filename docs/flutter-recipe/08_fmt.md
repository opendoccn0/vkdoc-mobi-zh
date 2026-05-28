# 八、页面导航

Flutter 应用可能有多个屏幕或页面。页面是一组功能。用户在不同的页面之间导航以使用不同的功能。像页面这样的概念在 Flutter 中被称为路由。路由不仅包括全屏页面，还包括模态对话框和弹出窗口。路线由`Navigator`小工具管理。本章讨论与 Flutter 中页面导航相关的方法。

## 8.1 实现基本页面导航

### 问题

您需要基本的页面导航支持。

### 解决办法

使用`Navigator.push()`导航到新路线，使用`Navigator.pop()`导航到以前的路线。

### 讨论

路线由`Navigator`小工具管理。导航器管理一堆路线。可以使用`push()`方法将路由推入堆栈，使用`pop()`方法将路由弹出堆栈。堆栈中的顶部元素是当前活动的路由。`Navigator`是一个有状态小部件，其状态为`NavigatorState`。要与 navigator 交互，可以使用 Navigator 的静态方法或获取一个`NavigatorState`的实例。通过使用`Navigator.of()`方法，您可以获得给定构建上下文的最近的封闭`NavigatorState`实例。您可以显式创建`Navigator`小部件，但是大多数时候您将使用由`WidgetsApp`、`MaterialApp`或`CupertinoApp`小部件创建的`Navigator`小部件。

使用抽象`Route`类的实现来表示路线。例如，`PageRoute`代表全屏模式路线，`PopupRoute`代表在当前路线上叠加一个小工具的模式路线。`PageRoute`和`PopupRoute`类都是`ModalRoute`类的子类。对于材质设计应用，创建全屏页面最简单的方法是使用`MaterialPageRoute`类。`MaterialPageRoute`使用`WidgetBuilder`函数构建路线的内容。

在清单 8-1 中，`Navigator.of(context)`获取要使用的`NavigatorState`实例。推送给导航器的新路线是一个`MaterialPageRoute`实例。新路线有一个按钮，使用`NavigatorState.pop()`方法将当前路线弹出导航器。其实在使用`Scaffold` widget 的时候，应用栏里自动添加了一个后退按钮，所以不需要使用显式的后退按钮。

```dart
class SimpleNavigationPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Simple Navigation'),
      ),
      body: Center(
        child: RaisedButton(
          child: Text('Show page'),
          onPressed: () {
            Navigator.of(context).push(MaterialPageRoute(builder: (context) {
              return Scaffold(
                appBar: AppBar(
                  title: Text('New Page'),
                ),
                body: Center(
                  child: Column(
                    crossAxisAlignment: CrossAxisAlignment.center,
                    children: <Widget>[
                      Text('A new page'),
                      RaisedButton(
                        child: Text('Go back'),
                        onPressed: () {
                          Navigator.of(context).pop();
                        },
                      ),
                    ],
                  ),
                ),
              );
            }));
          },
        ),
      ),
    );
  }
}

// Listing 8-1 Page navigation using Navigator
```

`Navigator`类有像`push()`和`pop()`这样的静态方法，它们和`NavigatorState`类中的相同方法做同样的事情，但是这些静态方法需要一个额外的`BuildContext`参数。`Navigator.push(context)`其实和`Navigator.of(context).push()`一样。你可以选择使用任何一种方法。

## 8.2 使用命名路线

### 问题

您想要从不同的地方导航到相同的路线。

### 解决办法

使用带有`Navigator.pushNamed()`方法的命名路线。

### 讨论

当使用`Navigator.push()`方法将新路线推送到导航器时，使用构建器函数按需构建新路线。当路线可以从不同的地方导航时，这种方法不太适用，因为我们不想重复构建路线的代码。在这种情况下，使用命名路由是更好的选择。命名路由具有唯一的名称。`Navigator.pushNamed()`方法使用名称来指定要推送到导航器的路线。

命名的路由需要先注册，然后才能导航到。注册命名路径最简单的方法是使用`WidgetsApp`、`MaterialApp`或`CupertinoApp`构造函数的`routes`参数。`routes`参数是一个`Map<String, WidgetBuilder>`对象，以关键字作为路线名称。路由名称通常采用类似路径的格式，以“/”开头。这类似于 web 应用组织页面的方式。例如，您可以使用像`/log_in`、`/orders`和`/orders/1234`这样的路线名称。

在清单 8-2 中，按下“注册”按钮将指定的路线`/sign_up`推送到导航器。

```dart
class LogInPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Log In'),
      ),
      body: Center(
        child: RaisedButton(
          child: Text('Sign Up'),
          onPressed: () {
            Navigator.pushNamed(context, '/sign_up');
          },
        ),
      ),
    );
  }
}

// Listing 8-2 Use named route
```

在清单 8-3 中，在`routes`参数中注册了两条命名路径。

```dart
class PageNavigationApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Page Navigation',
      home: IndexPage(),
      routes: {
        '/sign_up': (context) => SignUpPage(),
        '/log_in': (context) => LogInPage(),
      },
    );
  }
}

// Listing 8-3 Register named routes
```

## 8.3 在路线之间传递数据

### 问题

您希望在不同的路由之间传递数据。

### 解决办法

使用构造函数参数或`RouteSettings`对象将数据传递给路由，使用`Navigator.pop()`方法的`result`参数从路由传递数据。

### 讨论

构建路径内容时，路径可能需要额外的数据。弹出时，路由也可能返回一些数据。例如，编辑用户详细信息的路由可能需要当前的详细信息作为输入，并返回更新的详细信息作为输出。根据导航路线的方式，有不同的方法在路线之间传递数据。

使用`Navigator.push()`方法推送新路线时，最简单的方法是将数据作为`WidgetBuilder`函数返回的 widget 的构造函数参数传递。使用`Navigator.pop()`方法时，可以使用可选的`result`参数将返回值传递给之前的路径。`Navigator.push()`方法的返回值是一个`Future<T>`对象。这个`Future`对象将在弹出新推送的路线时被解析。解析的值是调用`Navigator.pop()`方法时传递的返回值。如果使用后退按钮弹出路线，则解析值为`null`。

在清单 8-4 中，`UserDetails`类包含用户的名和姓。`UserDetailsPage`显示用户的详细信息。当按下编辑按钮时，一条新路线被推送到导航器。新路由的内容是一个`EditUserDetailsPage`小部件，将`UserDetails`对象作为构造函数参数。新路由的返回值也是一个`UserDetails`对象，用于更新`UserDetailsPage`的状态。

```dart
class UserDetails {
  UserDetails(this.firstName, this.lastName);

  final String firstName;
  final String lastName;
}

class UserDetailsPage extends StatefulWidget {
  @override
  _UserDetailsPageState createState() => _UserDetailsPageState();
}

class _UserDetailsPageState extends State<UserDetailsPage> {
  UserDetails _userDetails = UserDetails('John', 'Doe');

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('User Details'),
      ),

      body: Column(
        children: <Widget>[
          Text('First name: ${_userDetails.firstName}'),
          Text('Last name: ${_userDetails.lastName}'),
          RaisedButton.icon(
            label: Text('Edit (route builder)'),
            icon: Icon(Icons.edit),
            onPressed: () async {
              UserDetails result = await Navigator.push(
                context,
                MaterialPageRoute<UserDetails>(
                  builder: (BuildContext context) {
                    return EditUserDetailsPage(_userDetails);
                  },
                ),
              );
              if (result != null) {
                setState(() {
                  _userDetails = result;
                });
              }
            },
          ),
        ],
      ),
    );
  }
}

Listing 8-4
User details page
```

在清单 8-5 中，`EditUserDetailsPage`使用两个`TextFormField`小部件来编辑用户详细信息。当按下保存按钮时，使用`Navigator.pop()`方法返回更新后的`UserDetails`对象。

```dart
class EditUserDetailsPage extends StatefulWidget {
  EditUserDetailsPage(this.userDetails);
  final UserDetails userDetails;

  @override
  _EditUserDetailsPageState createState() =>
      _EditUserDetailsPageState(userDetails);
}

class _EditUserDetailsPageState extends State<EditUserDetailsPage> {
  _EditUserDetailsPageState(this._userDetails);

  UserDetails _userDetails;
  final GlobalKey<FormFieldState<String>> _firstNameKey = GlobalKey();
  final GlobalKey<FormFieldState<String>> _lastNameKey = GlobalKey();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Edit User Details'),
      ),
      body: Column(
        children: <Widget>[
          TextFormField(
            key: _firstNameKey,
            decoration: InputDecoration(
              labelText: 'First name',
            ),
            initialValue: _userDetails.firstName,
          ),
          TextFormField(
            key: _lastNameKey,
            decoration: InputDecoration(
              labelText: 'Last name',
            ),
            initialValue: _userDetails.lastName,
          ),
          RaisedButton(
            child: Text('Save'),
            onPressed: () {
              Navigator.pop(
                  context,
                  UserDetails(_firstNameKey.currentState?.value,
                      _lastNameKey.currentState?.value));
            },
          )
        ],
      ),
    );
  }
}

Listing 8-5Edit user details page
```

如果使用命名路由，可以使用`Navigator.pushNamed()`方法的`arguments`参数将数据传递给路由。在清单 8-6 中，使用`pushNamed()`方法导航到当前`UserDetails`对象的`/edit_user`路线。

```dart
UserDetails result = await Navigator.pushNamed(
  context,
  '/edit_user',
  arguments: _userDetails,
);

Listing 8-6Pass data to named route
```

被命名的路线`/edit_user`被登记在`MaterialApp`中。不能使用`route`参数，因为您不能访问在构建器函数中传递给路线的数据。应使用`WidgetsApp`、`MaterialApp`或`CupertinoApp`的`onGenerateRoute`参数。`onGenerateRoute`参数的类型为`RouteFactory`，是函数类型`Route (RouteSettings settings)`的 typedef。`RouteSettings`类包含创建`Route`对象时可能需要的数据。表 8-1 显示了`RouteSettings`类的属性。

表 8-1 路由设置的属性

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `name` | `String` | 路线的名称。 |
| `arguments` | `Object` | 传递给路由的数据。 |
| `isInitialRoute` | `bool` | 此路线是否是推送到导航器的第一条路线。 |

当实现`onGenerateRoute`函数时，需要根据提供的`RouteSettings`对象返回路线。在清单 8-7 中，首先检查`name`属性，然后返回一个内容为`EditUserDetailsPage`的`MeterialPageRoute`。`RouteSettings`的`arguments`属性在`EditUserDetailsPage`构造函数中使用。`arguments`属性的值是清单 8-6 中传递的`UserDetails`对象。

```dart
MaterialApp(
  onGenerateRoute: (RouteSettings settings) {
    if (settings.name == '/edit_user') {
      return MaterialPageRoute<UserDetails>(
        settings: settings,
        builder: (context) {
          return EditUserDetailsPage(settings.arguments);
        },
      );
    }
  },
);
```

Listing 8-7 Use onGenerateRoute

## 8.4 实现动态路径匹配

### 问题

您希望使用复杂的逻辑来匹配路由名称。

### 解决办法

使用`onGenerateRoute`参数。

### 讨论

当使用`WidgetsApp`的`routes`参数注册命名路线时，只有整个路线名称可用于匹配`Route`对象。如果想用复杂的逻辑将`Route`对象与路线名称匹配，可以使用`onGenerateRoute`参数和`RouteSettings`对象。例如，您可以将所有以`/order`开头的路线名称匹配到一个`Route`对象。

在清单 8-8 中，所有以`/order`开头的路线名称将使用`OrderPage`导航到一条路线。

```dart
MaterialApp(
  onGenerateRoute: (RouteSettings settings) {
    if (settings.name.startsWith('/order')) {
      return MaterialPageRoute(
        settings: settings,
        builder: (context) {
          return OrderPage();
        },
      );
    }
  },
);
```

Listing 8-8 Route matching

## 8.5 处理未知路线

### 问题

您希望处理导航到未知路线的情况。

### 解决办法

使用`Navigator`、`WidgetsApp`、`MaterialApp`、`CupertinoApp`的`onUnknownRoute`参数。

### 讨论

可能会要求导航员导航到未知的路线。这可能是由于应用中的编程错误或外部路线导航请求造成的。如果`onGenerateRoute`函数为给定的`RouteSettings`对象返回`null`，则`onUnknownRoute`函数被调用以提供一条回退路线。这个`onUnknownRoute`函数通常用于错误处理，就像 web 应用中的 404 页面一样。`onUnknownRoute`的类型也是`RouteFactory`。

在清单 8-9 中，`onUnknownRoute`函数返回显示`NotFoundPage`小部件的路线。

```dart
MaterialApp(
  onUnknownRoute: (RouteSettings settings) {
    return MaterialPageRoute(
      settings: settings,
      builder: (BuildContext context) {
        return NotFoundPage(settings.name);
      },
    );
  },
);
```

Listing 8-9 Use onUnknownRoute

## 8.6 显示材质设计对话框

### 问题

您希望显示材质设计对话框。

### 解决办法

使用`showDialog()`功能和`Dialog`、`SimpleDialog`和`AlertDialog`控件。

### 讨论

要使用材质设计对话框，你需要创建对话框部件并显示它们。`Dialog`类及其子类`SimpleDialog`和`AlertDialog`可以用来创建对话框。

`SimpleDialog`小工具为用户提供了几个选项。选项使用`SimpleDialogOption`类表示。一个`SimpleDialogOption`小部件可以有一个子小部件和一个`onPressed`回调。当创建`SimpleDialog`时，你可以提供一个孩子列表和一个可选的标题。`AlertDialog` widget 向用户呈现内容和动作列表。`AlertDialog`用于确认用户或要求确认。

要显示对话框，应该使用`showDialog()`功能。调用此函数会将对话路由推送到导航器。使用`Navigator.pop()`方法关闭对话框。`showDialog()`函数使用`WidgetBuilder`函数构建对话内容。`showDialog()`函数的返回值是一个`Future<T>`对象，它实际上是`Navigator.push()`方法的返回值。

在清单 8-10 中，按下按钮会显示一个带有两个选项的简单对话框。

```dart
RaisedButton(
  child: Text('Show SimpleDialog'),
  onPressed: () async {
    String result = await showDialog<String>(
        context: context,
        builder: (BuildContext context) {
          return SimpleDialog(
            title: Text('Choose Color'),
            children: <Widget>[
              SimpleDialogOption(
                child: Text('Red'),
                onPressed: () {
                  Navigator.pop(context, 'Red');
                },
              ),
              SimpleDialogOption(
                child: Text('Green'),
                onPressed: () {
                  Navigator.pop(context, 'Green');
                },
              ),
            ],
          );
        });
    print(result);
  },
);
```

Listing 8-10 Show simple dialogs

图 8-1 显示了清单 8-10 中的代码截图。

![img/479501_1_En_8_Fig1_HTML.jpg](img/479501_1_En_8_Fig1_HTML.jpg)

图 8-1 材质设计简单对话框

在清单 8-11 中，按下按钮会显示一个带有两个动作的警告对话框。

```dart
RaisedButton(
  child: Text('Show AlertDialog'),
  onPressed: () async {
    bool result = await showDialog<bool>(
      context: context,
      builder: (BuildContext context) {
        return AlertDialog(
          title: Text('Delete'),
          content: Text('Delete this item?'),
          actions: <Widget>[
            FlatButton(
              child: Text('Yes'),
              onPressed: () {
                Navigator.pop(context, true);
              },
            ),
            FlatButton(
              child: Text('No'),
              onPressed: () {
                Navigator.pop(context, false);
              },
            ),
          ],
        );
      },
    );
    print(result);
  },
);
```

Listing 8-11 Show alert dialog

图 8-2 显示了清单 8-11 中的代码截图。

![img/479501_1_En_8_Fig2_HTML.jpg](img/479501_1_En_8_Fig2_HTML.jpg)

图 8-2 材质设计警告对话框

## 8.7 显示 iOS 对话框

### 问题

您想要显示 iOS 对话框。

### 解决办法

使用`showCupertinoDialog()`功能和`CupertinoAlertDialog`和`CupertinoPopupSurface`控件。

### 讨论

对于 iOS 应用，你可以使用`showCupertinoDialog()`功能和`CupertinoAlertDialog`和`CupertinoPopupSurface`等小工具来显示对话框。`showCupertinoDialog()`功能与材质设计的`showDialog()`功能类似。该函数也使用`Navigator.push()`方法将对话路径推送到导航器。`CupertinoAlertDialog`是一个内置的对话框实现，用于确认用户或要求确认。一个`CupertinoAlertDialog`可能有标题、内容和动作列表。使用`CupertinoDialogAction`小部件表示动作。表 8-2 显示了`CupertinoDialogAction`构造器的参数。

表 8-2 CupertinoDialogAction 参数

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `child` | `Widget` | 行动的内容。 |
| `onPressed` | `VoidCallback` | 操作按了回拨。 |
| `isDefaultAction` | `bool` | 此操作是否为默认操作。 |
| `isDestructiveAction` | `bool` | 这个动作是否具有破坏性。破坏性的行为有不同的风格。 |
| `textStyle` | `TextStyle` | 应用于操作的文本样式。 |

在清单 8-12 中，按下按钮会显示一个 iOS 风格的警告对话框。

```dart
CupertinoButton(
  child: Text('Show Alert Dialog'),
  onPressed: () async {
    bool result = await showCupertinoDialog<bool>(
      context: context,
      builder: (BuildContext context) {
        return CupertinoAlertDialog(
          title: Text('Delete'),
          content: Text('Delete this item?'),
          actions: <Widget>[
            CupertinoDialogAction(
              child: Text('Delete'),
              onPressed: () {
                Navigator.pop(context, true);
              },
              isDestructiveAction: true,
            ),
            CupertinoDialogAction(
              child: Text('Cancel'),
              onPressed: () {
                Navigator.pop(context, false);
              },
            ),
          ],
        );
      },
    );
    print(result);
  },
);
```

Listing 8-12 Show iOS alert dialog

图 8-3 显示了清单 8-12 中的代码截图。

![img/479501_1_En_8_Fig3_HTML.jpg](img/479501_1_En_8_Fig3_HTML.jpg)

图 8-3 iOS 警报对话框

如果你想创建一个自定义对话框，你可以使用`CupertinoPopupSurface`小部件来创建圆角矩形表面。

## 8.8 显示 iOS 行动表

### 问题

您想要在 iOS 应用中呈现一组操作供用户选择。

### 解决办法

使用`showCupertinoModalPopup()`功能和`CupertinoActionSheet`控件。

### 讨论

如果想在 iOS 应用中呈现一组动作供用户选择，可以使用`showCupertinoModalPopup()`函数显示`CupertinoActionSheet` widgets。一个`CupertinoActionSheet`可以有标题、消息、取消按钮和动作列表。动作被表示为`CupertinoActionSheetAction`小部件。`CupertinoActionSheetAction`构造器有参数`child`、`onPressed`、`isDefaultAction`、`isDestructiveAction`，与表 8-2 中的`CupertinoDialogAction`构造器含义相同。

在清单 8-13 中，按下按钮会显示一个带有三个动作和一个取消按钮的动作表。

```dart
CupertinoButton(
  child: Text('Show Action Sheet'),
  onPressed: () async {
    String result = await showCupertinoModalPopup<String>(
      context: context,
      builder: (BuildContext context) {
        return CupertinoActionSheet(
          title: Text('What to do'),
          message: Text('Please select an action'),
          actions: <Widget>[
            CupertinoActionSheetAction(
              child: Text('Duplicate'),
              isDefaultAction: true,
              onPressed: () {
                Navigator.pop(context, 'duplicate');
              },
            ),
            CupertinoActionSheetAction(
              child: Text('Move'),
              onPressed: () {
                Navigator.pop(context, 'move');
              },
            ),
            CupertinoActionSheetAction(
              isDestructiveAction: true,
              child: Text('Delete'),
              onPressed: () {
                Navigator.pop(context, 'delete');
              },
            ),
          ],
          cancelButton: CupertinoActionSheetAction(
            child: Text('Cancel'),
            onPressed: () {
              Navigator.pop(context);
            },
          ),
        );
      },
    );
    print(result);
  },
);
```

Listing 8-13 Show iOS action sheet

图 8-4 显示了清单 8-13 中的代码截图。

![img/479501_1_En_8_Fig4_HTML.jpg](img/479501_1_En_8_Fig4_HTML.jpg)

图 8-4 iOS 行动表

## 8.9 显示材质设计菜单

### 问题

你想在材质设计应用中显示菜单。

### 解决办法

使用`showMenu()`函数和`PopupMenuEntry`类的实现。

### 讨论

要使用`showMenu()`函数，你需要有一个`PopupMenuEntry`对象的列表。有不同类型的`PopupMenuEntry`实现:

*   `PopupMenuItem`–单值菜单项
*   `CheckedPopupMenuItem`–带勾号的菜单项
*   `PopupMenuDivider`–菜单项之间的水平分隔线

`PopupMenuItem`是具有其值的类型的类属。表 8-3 显示了`PopupMenuItem`构造器的参数。`CheckedPopupMenuItem`是`PopupMenuItem`的子类。`CheckedPopupMenuItem`有`checked`属性来指定是否显示复选标记。

表 8-3 `PopupMenuItem` 构造函数的参数

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `child` | `Widget` | 菜单项的内容。 |
| `value` | `T` | 菜单项的值。 |
| `enabled` | `bool` | 是否可以选择此菜单项。 |
| `height` | `double` | 菜单项的高度。默认为`48`。 |

`showMenu()`函数返回一个`Future<T>`对象，该对象解析为所选菜单项的值。该功能也使用`Navigator.push()`方法来显示菜单。表 8-4 显示了`showMenu()`功能的主要参数。当指定`initialValue`时，具有匹配值的第一个项目被高亮显示。

表 8-4 `showMenu()` 的参数

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `items` | `List<PopupMenuEntry<T>>` | 菜单项列表。 |
| `initialValue` | `T` | 突出显示菜单项的初始值。 |
| `position` | `RelativeRect` | 显示菜单的位置。 |

清单 8-14 中的菜单包含一个`PopupMenuItem`，一个`PopupMenuDivider`，和一个`CheckedPopupMenuItem`。

```dart
RaisedButton(
  child: Text('Show Menu'),
  onPressed: () async {
    String result = await showMenu<String>(
      context: context,
      position: RelativeRect.fromLTRB(0, 0, 0, 0),
      items: [
        PopupMenuItem(
          value: 'red',
          child: Text('Red'),
        ),
        PopupMenuDivider(),
        CheckedPopupMenuItem(
          value: 'green',
          checked: true,
          child: Text('Green'),
        )
      ],
      initialValue: 'green',
    );
    print(result);
  },
);
```

Listing 8-14 Show menu

使用`showMenu()`函数的主要困难是为`position`参数提供合适的值。如果菜单是按下按钮触发的，使用`PopupMenuButton`是更好的选择，因为菜单位置是根据按钮的位置自动计算的。表 8-5 显示了`PopupMenuButton`构造器的主要参数。`PopupMenuItemBuilder`函数将一个`BuildContext`对象作为参数，并返回一个`List<PopupMenuEntry<T>>`对象。

表 8-5 弹出菜单按钮的参数

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `itemBuilder` | `PopupMenuItemBuilder<T>` | 用于创建菜单项的生成器函数。 |
| `initialValue` | `T` | 初始值。 |
| `onSelected` | `PopupMenuItemSelected<T>` | 选择菜单项时回调。 |
| `onCanceled` | `PopupMenuCanceled` | 当菜单没有选择就被关闭时回调。 |
| `tooltip` | `String` | 按钮的工具提示。 |
| `child` | `Widget` | 按钮的内容。 |
| `icon` | `Icon` | 按钮的图标。 |

清单 8-15 展示了如何使用`PopupMenuButton`来实现与清单 8-14 中相同的菜单。

```dart
PopupMenuButton(
  itemBuilder: (BuildContext context) {
    return <PopupMenuEntry<String>>[
      PopupMenuItem(
        value: 'red',
        child: Text('Red'),
      ),
      PopupMenuDivider(),
      CheckedPopupMenuItem(
        value: 'green',
        checked: true,
        child: Text('Green'),
      )
    ];
  },
  initialValue: 'green',
  child: Text('Select color'),
  onSelected: (String value) {
    print(value);
  },
  onCanceled: () {
    print('no selections');
  },
);
```

Listing 8-15 Use `PopupMenuButton`

图 8-5 显示了在清单 8-14 和 8-15 中创建的菜单截图。

![img/479501_1_En_8_Fig5_HTML.jpg](img/479501_1_En_8_Fig5_HTML.jpg)

图 8-5 材质设计菜单

## 8.10 使用嵌套导航器管理复杂的页面流

### 问题

你想要复杂的页面流。

### 解决办法

使用嵌套的`Navigator`实例。

### 讨论

一个`Navigator`实例管理它自己的路由栈。对于简单的 app，一个`Navigator`实例一般就够了，可以简单使用`WidgetsApp`、`MaterialApp`或者`CupertinoApp`创建的`Navigator`实例。如果你的应用有复杂的页面流，你可能需要使用嵌套导航器。由于`Navigator`本身也是一个小部件，`Navigator`实例可以像普通小部件一样创建。由`WidgetsApp`、`MaterialApp`或`CupertinoApp`创建的`Navigator`实例成为根导航器。所有导航器都是按层次结构组织的。要获得根导航器，可以在调用`Navigator.of()`方法时将`rootNavigator`参数设置为`true`。表 8-6 显示了`Navigator`构造器的参数。

表 8-6 导航器参数

| 名字 | 类型 | 描述 |
| --- | --- | --- |
| `onGenerateRoute` | `RouteFactory` | 为给定的`RouteSettings`对象生成路线。 |
| `onUnknownRoute` | `RouteFactory` | 处理未知路线。 |
| `initialRoute` | `String` | 第一条路线的名称。 |
| `observers` | `List<NavigatorObserver>` | 导航器中状态变化的观察者。 |

让我们用一个具体的例子来解释如何使用嵌套导航器。假设您正在构建一个社交新闻阅读应用，在新用户注册后，您希望向用户显示一个可选的登录页面。这个入门页面有几个步骤需要用户完成。用户可以来回移动，只完成感兴趣的步骤。用户也可以跳过这个页面，返回到应用的主页。入门页面有自己的导航器来处理步骤导航。

在清单 8-16 中，导航器有两条命名的路线。初始路线设置为`on_boarding/topic`，所以先显示`UserOnBoardingTopicPage`。

```dart
class UserOnBoardingPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Get Started'),
      ),
      body: Navigator(
        initialRoute: 'on_boarding/topic',
        onGenerateRoute: (RouteSettings settings) {
          WidgetBuilder builder;
          switch (settings.name) {
            case 'on_boarding/topic':
              builder = (BuildContext context) {
                return UserOnBoardingTopicPage();
              };
              break;
            case 'on_boarding/follower':
              builder = (BuildContext context) {
                return UserOnBoardingFollowPage();
              };
              break;
          }
          return MaterialPageRoute(
            builder: builder,
            settings: settings,
          );
        },
      ),
    );
  }
}
```

Listing 8-16 User on-boarding page

在清单 8-17 中，按下“下一步”按钮导航到路线名称为`on_boarding/follower`的下一步。按下“完成”按钮，使用根导航器弹出登机页面。

```dart
class UserOnBoardingTopicPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Column(
      children: <Widget>[
        Text('Select interested topics'),
        RaisedButton.icon(
          icon: Icon(Icons.arrow_forward),
          label: Text('Next'),
          onPressed: () {
            Navigator.pushNamed(context, 'on_boarding/follower');
          },
        ),
        RaisedButton.icon(
          icon: Icon(Icons.check),
          label: Text('Done'),
          onPressed: () {
            Navigator.of(context, rootNavigator: true).pop();
          },
        )
      ],
    );
  }
}
```

Listing 8-17 Step to select topics

图 8-6 显示了清单 8-17 中的代码截图。

![img/479501_1_En_8_Fig6_HTML.jpg](img/479501_1_En_8_Fig6_HTML.jpg)

图 8-6 选择主题的步骤

`CupertinoTabView`有自己的导航器实例。创建`CupertinoTabView`时，可以提供`routes`、`onGenerateRoute`、`onUnknownRoute`、`navigatorObservers`参数。这些参数用于配置`Navigator`实例。当使用`CupertinoTabScaffold`创建选项卡布局时，每个选项卡视图都有自己的导航状态和历史。

使用嵌套导航器时，确保使用正确的导航器实例很重要。如果要显示和关闭全屏页面或模态对话框，应该使用`Navigator.of(context, rootNavigator: true)`获得的根导航器。调用`Navigator.of(context)`只能获得最近的封闭`Navigator`实例。没有办法获得层次结构中的中间`Navigator`实例。您需要在窗口小部件树的正确位置使用`BuildContext`对象。像`showDialog()`和`showMenu()`这样的函数总是在内部使用`Navigator.of(context)`。您只能使用传入的`BuildContext`对象来控制这些函数使用哪个`Navigator`实例。

## 8.11 观察导航器状态变化

### 问题

您希望在导航状态改变时得到通知。

### 解决办法

使用`NavigatorObserver`。

### 讨论

有时，您可能希望在导航器状态改变时得到通知。例如，您希望分析使用应用的用户的页面流量，以改善用户体验。当创建`Navigator`实例时，您可以提供一个`NavigatorObserver`对象的列表，作为导航器状态变化的观察者。`表 8-7`显示了`NavigatorObserver`接口的方法。

`表 8-7` 导航观测方法

| 名字 | 描述 |
| --- | --- |
| `didPop(Route route, Route previousRoute)` | 弹出`route`并且`previousRoute`是新激活的路由。 |
| `didPush(Route route, Route previousRoute)` | 按下`route`，而`previousRoute`是先前激活的路线。 |
| `didRemove(Route route, Route previousRoute)` | `route`被删除，`previousRoute`是被删除路线的下一条路线。 |
| `didReplace(Route newRoute, Route oldRoute)` | 将`oldRoute`替换为`newRoute`。 |
| `didStartUserGesture(Route route, Route previousRoute)` | 用户开始使用手势移动`route`。路线正下方的路线是`previousRoute`。 |
| `didStopUserGesture()` | 用户使用手势停止移动路线。 |

在`清单 8-18`中，`LoggingNavigatorObserver`类记录路由推送和弹出时的消息。

```dart
class LoggingNavigatorObserver extends NavigatorObserver {
  @override
  void didPush(Route<dynamic> route, Route<dynamic> previousRoute) {
    print('push: ${_routeName(previousRoute)} -> ${_routeName(route)}');
  }

  @override
  void didPop(Route<dynamic> route, Route<dynamic> previousRoute) {
    print(' pop: ${_routeName(route)} -> ${_routeName(previousRoute)}');
  }

  String _routeName(Route<dynamic> route) {
    return route != null
        ? (route.settings?.name ?? route.runtimeType.toString())
        : 'null';
  }

}
```

`清单 8-18` Logging navigator observer

当你想用一个全局处理程序来处理导航器中的所有状态变化时，接口是很有用的。如果您只对与特定路由相关的状态变化感兴趣，那么使用`RouteObserver`类是更好的选择。`RouteObserver`类也是`NavigatorObserver`接口的一个实现。

为了获得与一个`Route`对象相关的状态变化的通知，您的类需要实现`RouteAware`接口。`表 8-8`显示了`RouteAware`接口的方法。

`表 8-8` 路由软件的方法

| 名字 | 描述 |
| --- | --- |
| `didPop()` | 弹出当前路径时回调。 |
| `didPopNext()` | 当顶层路由弹出后当前路由变为活动时调用。 |
| `didPush()` | 当当前路线被推送时调用。 |
| `didPushNext()` | 推送新路由后，当前路由不再活动时调用。 |

要真正得到一个`Route`对象的通知，您需要使用`RouteObserver`的`subscribe()`方法将一个`RouteAware`对象订阅给一个`Route`对象。当不再需要订阅时，您应该使用`unsubscribe()`取消订阅`RouteAware`对象。

在`清单 8-19`中，`_ObservedPageState`类实现了`RouteAware`接口并覆盖了`didPush()`和`didPop()`方法来打印出一些消息。`ModalRoute.of(context)`从构建上下文中获取最近的封闭`ModalRoute`对象，这是`ObservedPage`所在的路径。通过使用`ModalRoute.of(context)`，不需要显式传递`Route`对象。当前`_ObservedPageState`对象使用传入的`RouteObserver`对象的`subscribe()`方法订阅当前路由中的状态变化。当`_ObservedPageState`对象被释放时，订阅被删除。

```dart
class ObservedPage extends StatefulWidget {
  ObservedPage(this.routeObserver);
  final RouteObserver<PageRoute<dynamic>> routeObserver;

  @override
  _ObservedPageState createState() => _ObservedPageState(routeObserver);
}

class _ObservedPageState extends State<ObservedPage> with RouteAware {
  _ObservedPageState(this._routeObserver);
  final RouteObserver<PageRoute<dynamic>> _routeObserver;

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    _routeObserver.subscribe(this, ModalRoute.of(context));
  }

  @override
  void dispose() {
    _routeObserver.unsubscribe(this);
    super.dispose();
  }

  @override
  void didPush() {
    print('pushed');
  }

  @override
  void didPop() {
    print('popped');
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Observed (Stateful)'),
      ),
    );
  }
}
```

`清单 8-19` Use RouteObserver

## 8.12 阻止路线弹出

### 问题

您希望阻止路线弹出导航器。

### 解决办法

将`WillPopCallback`与`ModalRoute`对象一起使用。

### 讨论

# 第8章 路由导航

当一条路线被推送到导航器时，可以使用`Scaffold`中的后退按钮或 Android 中的系统后退按钮弹出该路线。有时，您可能想要阻止路线被弹出。例如，如果页面中有未保存的更改，您可能希望首先显示一个警告对话框来要求确认。当使用`Navigator.maybePop()`方法而不是`Navigator.pop()`方法时，您有机会决定弹出路线的请求是否应该继续。

`ModalRoute`类有`addScopedWillPopCallback()`方法来添加`WillPopCallback`来决定是否弹出路线。`WillPopCallback`是函数类型`Future<bool> ()`的 typedef。如果返回的`Future<bool>`对象解析为`true`，则可以弹出路线。否则，无法弹出路线。您可以向一个`ModalRoute`对象添加多个`WillPopCallback`函数。如果`WillPopCallback`函数中的任何一个否决了该请求，则不会弹出该路线。

在清单 8-20 中，一个`WillPopCallback`功能被添加到当前路线中。`WillPopCallback`函数的返回值是`showDialog()`返回的`Future<bool>`对象。

```dart
class VetoPopPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    ModalRoute.of(context).addScopedWillPopCallback(() {
      return showDialog<bool>(
        context: context,
        builder: (BuildContext context) {
          return AlertDialog(
            title: Text('Exit?'),
            actions: <Widget>[
              FlatButton(
                child: Text('Yes'),
                onPressed: () {
                  Navigator.pop(context, true);
                },
              ),
              FlatButton(
                child: Text('No'),
                onPressed: () {
                  Navigator.pop(context, false);
                },
              ),

            ],
          );
        },
      );
    });
    return Scaffold(
      appBar: AppBar(
        title: Text('Veto Pop'),
      ),
      body: Container(),
    );
  }
}
```

Listing 8-20 Veto route popping request

## 8.13 摘要

在 Flutter 应用中有多个页面是很常见的。本章讨论在 Flutter 中实现页面导航的基本概念。本章还包括对话框、菜单和动作表。在下一章，我们将讨论 Flutter 中的后端服务交互。