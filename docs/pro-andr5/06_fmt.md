# 六、使用菜单和操作栏

Android SDK 支持常规菜单、子菜单、上下文菜单、图标菜单和二级菜单。Android 3.0 引入了动作栏，与菜单很好的融合在一起。我们将在本章中讨论菜单和动作栏。

像本书中的许多其他章节一样，我们将展示一些基本的代码片段，您可以用它们来处理菜单和动作栏。这些代码片段的完整代码上下文可以在专门为本章开发的可下载应用中找到。这些可下载项目的链接位于本章末尾的“参考资料”部分。

## 通过 XML 文件使用菜单

在 Android 中，使用菜单最简单的方法是通过 XML 菜单资源文件。这种创建菜单的 XML 方法有几个优点，比如命名菜单、自动排序菜单和分配 id 的能力。由于 XML 菜单是资源，您还可以获得菜单文本和图标的本地化支持。

### 创建 XML 菜单资源文件

清单 6-1 给出了一个示例菜单 XML 文件。在这个清单中，您可以看到一系列的菜单项组合在一个组 XML 节点下。您可以使用 `@+id` 资源引用方法为组指定一个 ID。您可以在 java 代码中使用这个 ID 来访问菜单组，并在需要时管理它。分组是可选的，可以省略 `group` XML 节点。

每个菜单 XML 文件都有一系列菜单项，它们的菜单项 id 与符号名相关联。标题表示菜单标题，`orderInCategory` 表示菜单项在菜单中出现的顺序。您可以参考 Android SDK 文档，了解这些 XML 标签的所有可能属性。本章的“参考资料”部分提供了参考 URL。

***清单 6-1*** 。带有菜单定义的菜单 XML 资源文件

```xml
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <group android:id="@+id/menuGroup_Main">
        <item android:id="@+id/menu_item1"
            android:orderInCategory="1"
            android:title="item1 text" />
        <item android:id="@+id/menu_item2"
            android:orderInCategory="2"
            android:enabled="true"
            android:icon="@drawable/some-file"
            android:title="item2 text" />
        <item android:id="@+id/menu_item3"
            android:orderInCategory="3"
            android:title="item3 text" />
    </group>
</menu>
```

清单 6-1 中的所有子菜单项都根据它们在 XML 文件中的名称(例如: `menu_item1` )分配了菜单项 id。现在让我们看看如何获取这个菜单 XML 文件并将其与一个活动相关联。

### 从菜单 XML 文件填充活动菜单

假设菜单 XML 文件的名称是 `my_menu.xml` 。你需要把这个文件放在 `/res/menu` 子目录中。将文件放在 `/res/menu` 中会自动生成一个名为 `R.menu.my_menu` 的资源 ID。

Android 菜单支持中的关键类是 `android.view.Menu` 。Android 中的每个活动都与一个这种类型的菜单对象相关联。在活动的生命周期中，Android 调用一个名为 `onCreateOptionsMenu()` 的方法来填充这个菜单对象。在这个方法中，我们将 XML 菜单文件加载到菜单对象中。这显示在清单 6-2 中。

***清单 6-2*** 。使用菜单充气器

```java
//This callback method is available on every activity class
@Override
public boolean onCreateOptionsMenu(Menu menu) {
   super.onCreateOptionsMenu(menu);
   MenuInflater inflater = getMenuInflater(); //from activity
   inflater.inflate(R.menu.my_menu, menu);

   //It is important to return true to see the menu
   return true;

}
```

一旦菜单项被填充，代码应该返回 `true` 以使菜单可见。如果这个方法返回假，菜单是不可见的。

### 响应基于 XML 的菜单项

您在 `onOptionsItemSelected()` 回调方法中响应菜单项。Android 不仅为 XML 菜单文件生成一个资源 id(如在清单 6-2 中使用的)，而且还生成必要的菜单项 ID 来帮助你区分菜单项。清单 6-3 中的代码说明了如何响应菜单项。

***清单 6-3*** 。响应 XML 菜单资源文件中的菜单项

```java
@Override
public void onOptionsItemSelected (MenuItem item){
   if (item.getItemId() == R.id.menu_item1){
        //do something
        //for items handled
        return true;
   }
   else if (item.getItemId() == R.id.menu_item2){
        //do something
        return true;
   }
   //for the rest
   ...return super.onOptionsItemSelected(item);
}
```

注意 XML 菜单资源文件中的菜单项名称是如何在 `R.id` 空间中自动生成菜单项 id 的。

从 SDK 3.0 开始，您还可以使用菜单项的 `android:onClick` 属性来直接指示附加到该菜单的活动中的方法名称。然后使用菜单项对象作为唯一的输入来调用这个活动方法。该功能仅在 3.0 及以上版本中可用。清单 6-4 显示了一个例子。

***清单 6-4*** 。在 XML 菜单资源文件中指定菜单回调方法

```xml
<item android:id="... "
        android:onClick="a-method-name-in-your-activity"
       ...
</item>
```

在 Android 中使用菜单项就是这么简单。现在让我们探索一下菜单的 Java API。

## 在 Java 代码中使用菜单

如前所述，Android 菜单支持中的关键类是 `android.view.Menu` 。Android 中的每个活动都与一个这种类型的菜单对象相关联。然后，菜单对象包含许多菜单项和子菜单。菜单项由 `android.view.MenuItem` 表示。子菜单以 `android.view.SubMenu` 为代表。

在 SDK 3.0 之前， `onCreateOptionsMenu()` 在第一次访问活动的选项菜单时被调用。从 3.0 开始，该方法作为活动创建的一部分被调用。另请注意，此方法在活动的生命周期中只调用一次。如果你想动态添加菜单，你需要使用 `onPrepareOptionsMenu()` 方法，稍后会讲到。清单 6-5 中的代码显示了如何使用一个单独的组 ID 以及递增的菜单项 ID 和订单 ID 来添加三个菜单项。

***清单 6-5*** 。添加菜单项

```java
@Override
public boolean onCreateOptionsMenu(Menu menu){
   super.onCreateOptionsMenu(menu);
   menu.add(0           // Group
         ,1             // item id
         ,0             //order
         ,"item1");     // title

   menu.add(0,2,1,"item2");
   menu.add(0,3,2,"item3");
   //It is important to return true to see the menu
   return true;
}
```

还应该调用该方法的基类实现，让系统有机会用系统菜单项填充菜单(到目前为止还没有定义系统菜单项)。

清单6-5解释了创建菜单项的参数。最后一个参数是菜单项的名称或标题。代替自由文本，你可以通过`R.java`的常量文件使用一个字符串资源。组、菜单项和订单id都是可选的；你可以使用`Menu.NONE`如果你不想指定它们中的任何一个。如果`Menu.NONE`没有为组指定，则项目不属于任何组。如果`Menu.NONE`没有为项目指定，那么这可能是一个子菜单或分隔符。如果`Menu.NONE`没有为顺序指定，Android将选择一些机制来排序它们。

## 使用菜单组

现在，让我们看看如何使用菜单组。清单6-6展示了如何添加两组菜单:第一组和第二组。

清单6-6。使用组id创建菜单组

```java
@Override
public boolean onCreateOptionsMenu(Menu menu) {
   //Group 1
   int group1 = 1;
   menu.add(group1,1,1,"g1.item1");
   menu.add(group1,2,2,"g1.item2");

   //Group 2
   int group2 = 2;
   menu.add(group2,3,3,"g2.item1");
   menu.add(group2,4,4,"g2.item2");

   return true; // it is important to return true
}
```

Android在`android.view.Menu`类上提供了一组基于组id的方法。您可以使用清单6-7中所示的方法操作一个组的菜单项:

清单6-7。菜单组相关方法

```java
removeGroup(id)
setGroupCheckable(id, checkable, exclusive)
setGroupEnabled(id,enabled)
setGroupVisible(id,visible)
```

`removeGroup()`给定组ID，从该组中删除所有菜单项。您可以使用`setGroupEnabled()`方法来启用或禁用给定组中的菜单项。同样，您可以使用`setGroupVisible()`来控制一组菜单项的可见性。

`setGroupCheckable()`有意思。当菜单项被选中时，可以使用此方法在该菜单项上显示复选标记。当应用于一个组时，它为该组中的所有菜单项启用此功能。如果设置了该方法的独占标志，则该组中只有一个菜单项被允许进入选中状态。其他菜单项保持未选中状态。

现在您知道了如何用一组菜单项填充活动的主菜单，并根据它们的性质对它们进行分组。除了菜单项id由程序员显式控制之外，您对这些菜单项的响应方式与您对它们的XML对应项的响应方式是相同的。

## 通过监听器响应菜单项

你通常通过覆盖`onOptionsItemSelected()`来响应菜单；菜单项还允许您注册一个可以用作回调的侦听器。这种方法分两步走。第一步，实现`MenuItem.OnMenuItemClickListener`接口。然后，获取该实现的一个实例，并将其传递给菜单项。当菜单项被点击时，菜单项调用`MenuItem`的`onMenuItemClick()`方法。`OnMenuItemClickListener`接口(参见清单6-8)。

清单6-8。使用监听器作为菜单项点击的回调

```java
//Step 1
public class MyResponse implements MenuItem.OnMenuItemClickListener{
   public MyResponse(...someargs...){} //a constructor
   @override
   public boolean OnMenuItemClick(MenuItem item) {
      //do your thing
      return true;
   }
}

//Step 2
MyResponse myResponse = new MyResponse(..your args..);//supply your args
menuItem.setOnMenuItemClickListener(myResponse);
...
```

当菜单项被调用时，调用`onMenuItemClick()`方法。菜单项一被单击，甚至在调用`onOptionsItemSelected()`方法之前，这段代码就会执行。如果`onMenuItemClick()`返回`true`，则不执行其他回调，包括`onOptionsItemSelected()`回调方法。这意味着监听器代码优先于`onOptionsItemSelected()`方法。

## 使用意图来响应菜单项

您也可以通过使用`MenuItem`的方法`setIntent(intent)`将菜单项与意图相关联。当一个意图与一个菜单项相关联，并且没有其他东西处理该菜单项时，那么默认行为是使用`startActivity(intent)`调用该意图。为此，所有处理器——尤其是`onOptionsItemSelected()`方法——都应该为那些未被处理的菜单项调用父类的`onOptionsItemSelected()`方法。

## 了解扩展菜单

如果一个应用的菜单项比它在主屏幕上显示的要多，Android会多显示个菜单项，让用户可以看到剩下的部分。这个菜单被称为扩展菜单，当有限的空间内显示太多菜单项时，它会自动出现。

## 使用图标菜单

Android不仅支持文本，还支持图像或图标作为其菜单的一部分。创建图标菜单项很简单。像以前一样创建一个常规的基于文本的菜单项，然后使用`MenuItem`类上的`setIcon()`方法来设置图像。您需要使用图像的资源ID，所以您必须首先通过将图像或图标放在`/res/drawable`目录中来生成它。例如，如果图标的文件名是气球，那么资源ID就是`R.drawable.balloons`。清单6-9演示了如何给一个菜单项添加一个图标。

清单6-9。将图标附加到菜单项

```java
//add a menu item and remember it so that you can use it
//subsequently to set the icon on it.
MenuItem item = menu.add(...);//supply the menu item details
item.setIcon(R.drawable.balloons);
```

只要菜单项显示在主应用屏幕上，图标就会显示。如果它显示为扩展菜单的一部分，则不显示图标，只显示文本。在XML菜单资源文件中，还有一个图标标签可以用来指示图标。在某些情况下，Android可能会选择不显示图标，并建议始终提供文本。

## 使用子菜单

一个菜单对象可以有多个子菜单对象。通过调用`Menu.addSubMenu()`方法，将每个子菜单对象添加到菜单对象中(参见清单6-10)。向子菜单添加菜单项的方式与向菜单添加菜单项的方式相同。这是因为子菜单也是从菜单对象中派生出来的。但是，您不能向子菜单添加额外的子菜单。

清单6-10。添加子菜单

```java
private void addSubMenu(Menu menu){
   //Secondary items are shown just like everything else
   int base=Menu.FIRST + 100;
   SubMenu sm = menu.addSubMenu(base,base+1,Menu.NONE,"submenu");
   sm.add(base,base+2,base+2,"sub item1");
   sm.add(base,base+3,base+3,"sub item2");
   sm.add(base,base+4,base+4,"sub item3");

   //the following is ok
   sm.setIcon(R.drawable.icon48x48_1);

   //This will result in runtime exception
   //sm.addSubMenu("try this");
}
```

**注意** 子菜单，作为菜单对象的子类，继续携带`addSubMenu()`方法。如果你把一个子菜单添加到另一个子菜单，编译器不会报错，但是如果你试图这样做，你会得到一个运行时异常。

Android SDK文档也建议子菜单不支持图标菜单项。当您将图标添加到菜单项，然后将该菜单项添加到子菜单时，菜单项会忽略该图标，即使您没有看到编译时或运行时错误。但是，子菜单本身可以有图标。

## 使用上下文菜单

Android通过一个叫做长点击的动作来支持上下文菜单的想法。在任何Android视图中，长点击是指长时间按住鼠标，时间比平时稍长。活动拥有常规的选项菜单，而视图拥有上下文菜单。这是意料之中的，因为激活上下文菜单的长时间点击适用于被点击的视图。因此，一个活动只能有一个选项菜单，但可以有许多上下文菜单。

### 注册上下文菜单的视图

# 实现上下文菜单

实现上下文菜单的第一步是在活动的 `onCreate()` 方法中注册上下文菜单的视图。您可以使用清单 6-11 中的代码为上下文菜单注册一个文本视图。首先找到文本视图，然后使用文本视图作为参数，对活动调用 `registerForContextMenu()` 。这为上下文菜单设置了文本视图。

**清单 6-11** 。为上下文菜单注册一个文本视图

```java
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main);

    TextView tv = (TextView)this.findViewById(R.id.textViewId);
    registerForContextMenu(tv);
}
```

## 填充上下文菜单

一旦像本例中的 `TextView` 这样的视图被注册为上下文菜单，Android 就调用 `onCreateContextMenu()` 方法，将该视图作为参数。这是您可以填充该上下文菜单的上下文菜单项的地方。 `onCreateContextMenu()` 回调方法提供了三个参数。清单 6-12 演示了 `onCreateContextMenu()` 方法。

**清单 6-12** 。`onCreateContextMenu()`方法

```java
@Override
public void onCreateContextMenu(ContextMenu menu, View v, ContextMenuInfo menuInfo){
        menu.setHeaderTitle("Sample Context Menu");
        menu.add(200, 200, 200, "item1");
}
```

第一个参数是预构造的 `ContextMenu` 对象，第二个是生成回调的视图(如 `TextView` )，第三个是 `ContextMenuInfo` 类。对于许多简单的情况，您可以忽略 `ContextMenuInfo` 对象。但是，某些视图可能会通过该对象传递额外的信息。在这些情况下，您需要将 `ContextMenuInfo` 类转换为一个子类，然后使用附加方法来检索附加信息。

从 `ContextMenuInfo` 派生的类的一些例子包括 `AdapterContextMenuInfo` 和 `ExpandableListContextMenuInfo`。作为 `AdapterViews` 的视图，比如 Android 中的 `ListView` 使用 `AdapterContextMenuInfo` 类来传递显示上下文菜单的视图中的行 id。从某种意义上说，您可以使用这个类来进一步澄清触摸或点击下面的对象，甚至是在给定的复合视图中。

## 响应上下文菜单项

Android 提供了一个类似于 `onOptionsItemSelected()` 的回调方法叫做 `onContextItemSelected()`。清单 6-13 演示了 `onContextItemSelected()`。

**清单 6-13** 。响应上下文菜单

```java
//This method is available for all activities @Override
 public boolean onContextItemSelected(MenuItem item) {
     if (item.getItemId() == some-menu-item-id)     {
        //handle this menu item
        return true;
     }
... other exception processing
}
```

## 整合动态菜单

到目前为止，我们已经讨论了静态菜单——你设置了一次，它们不会根据屏幕上的内容动态变化。如果你想创建动态菜单，使用 Android 在活动类上提供的 `onPrepareOptionsMenu()` 方法。这个方法类似于 `onCreateOptionsMenu()` ，除了它在每次显示菜单之前被调用。如果你的菜单有动态菜单选项，你应该使用 `onPrepareOptionsMenu()` 和 `onCreateOptionsMenu()` 来有效地管理你的菜单。 `onPrepareOptionMenu()` 是根据您正在显示的内容启用或禁用某些菜单项或菜单组的地方。对于 3.0 及更高版本，当您想要更改菜单时，因为像操作栏这样的菜单相关组件总是显示，所以您必须显式调用一个名为 `activity.invalidateOptionsMenu()` 的新预配方法，该方法又调用 `onCreateOptionsMenu()` 并重新绘制菜单，从而也导致在显示之前调用 `onPrepareOptionsMenu()` 。只要应用状态发生变化，需要更改菜单，就可以调用此方法。

## 使用弹出式菜单

Android 3.0 引入了另一种类型的菜单，称为弹出菜单。SDK 4.0 通过在 `PopupMenu` 类中添加几个实用方法(例如， `PopupMenu.inflate` )稍微增强了这一点。(参见弹出菜单 API 文档以了解这些方法。清单 6-14 也引起了对这种差异的注意。)

可以针对任何视图调用弹出菜单来响应任何 UI 事件。UI 事件的一个例子是按钮点击或图像视图上的点击。图 6-1 显示了一个针对视图调用的弹出菜单。

![9781430246800_Fig06-01.jpg](img/image00869.jpeg)

图 6-1 。附加到文本视图的弹出菜单

要创建一个类似于图 6-1 中的弹出菜单，从一个常规的 XML 菜单文件开始，使用清单 6-14 中的 Java 代码加载这个菜单 XML 作为弹出菜单。如果您想查看完整的实现，请参阅本章的可下载项目。

**清单 6-14** 。使用弹出式菜单

```java
//Other activity code goes here...
//Invoke the following method to show a popup menu
private void showPopupMenu() {
    //Get hold of a view to anchor the popup
    TextView tv = findViewById(R.id.SOME_TEXT_VIEW_ID);

    //instantiate a popup menu. var "this" stands for activity
    PopupMenu popup = new PopupMenu(this, tv);

    //the following code for 3.0 sdk
    //popup.getMenuInflater().inflate(R.menu.popup_menu, popup.getMenu());
    //Or in sdk 4.0 and above
    popup.inflate(R.menu.popup_menu);
    popup.setOnMenuItemClickListener(new PopupMenu.OnMenuItemClickListener() {
       public boolean onMenuItemClick(MenuItem item) {
             //do something here
             return true; } } );
    popup.show();
}
```

如您所见，弹出菜单的行为很像选项菜单。主要区别如下:

*   弹出菜单按需使用，而选项菜单总是可用的。
*   弹出菜单锚定到一个视图，而选项菜单属于整个活动。
*   弹出菜单使用自己的菜单项回调，而选项菜单使用活动上的 `onOptionsItemSelected()` 回调。

## 探索动作栏

在 Android 3.0 中引入并在 Android 4.0 中扩展的 `ActionBar` 将菜单的范围扩展到了活动的标题栏。这允许用户容易地获得频繁使用的动作，而无需搜索选项菜单或上下文菜单。除了图标和菜单项，动作栏可以容纳其他视图，如标签、列表或搜索框，以帮助导航。图 6-2 显示了选项卡导航模式下的动作栏。

![9781430246800_Fig06-02.jpg](img/image00870.jpeg)

图 6-2 。带有选项卡式操作栏的活动

您可以在这里看到动作栏的各个部分。操作栏左上角的图标称为主页图标。点击这个 Home 图标会向菜单 ID 为 `android.R.id.home` 的选项菜单发送一个回调。主页图标后面是此活动的标题区域。然后您会看到一组选项卡(或者一个下拉列表，如果这是一个基于列表的动作栏的话)。在中间，你可以看到搜索视图。快结束时，你会看到一组动作图标。该操作栏的最后一部分是一条垂直虚线，代表该活动的菜单。当你点击该图标时，会出现一个标准的下拉菜单(参见图 6-3 )。

# Android 动作栏的实现与模式

你在图 6-1 中看到的动作条是一个选项卡式动作条。动作栏的另外两种模式是标准模式和列表模式。在列表操作栏中，选项卡由下拉列表代替。在标准操作栏中，没有为列表或选项卡留出区域。现在，让我们向您展示如何实现一个简单的标准动作栏。

## 实现标准动作栏

清单 6-15 展示了为一个活动实现一个标准导航动作栏的示例源代码。

### 清单 6-15：标准导航操作栏活动

```java
public class StandardNavigationActionBarActivity extends Activity {
     //    ..... other code
    @Override
    public void onCreate(Bundle savedInstanceState)     {
        super.onCreate(savedInstanceState);

        ActionBar bar = this.getActionBar();
        bar.setTitle("Some title of your choosing");
        bar.setNavigationMode(ActionBar.NAVIGATION_MODE_STANDARD);
    }
    public boolean onCreateOptionsMenu(Menu mainMenu) {
       //load the menu xml file into the mainMenu object as usual here
       return true;
    }
}
```

从清单 6-15 中可以看出，使用动作栏很容易。注意在清单中我们如何使用 `getActionBar()` 来访问动作栏对象，然后设置它的标题和导航模式。您在 `onCreateOptionsMenu()` 中设置的任何菜单都可以直接从操作栏中调用，如图图 6-3 所示。(然而，当菜单以这种方式从动作栏呈现时，由于空间限制，系统可能不显示图标和菜单文本。)

![9781430246800_Fig06-03.jpg](img/image00871.jpeg)

图 6-3：带有操作栏和扩展菜单的活动

随着动作栏的引入，菜单 XML 文件通过新的属性得到了增强，以指示一些菜单项在动作栏中直接显示为图标。(您可以在图 6-3 中展开菜单上方的操作栏中看到这些图标)。清单 6-16 中的 XML 菜单文件示例演示了如何将一个菜单项直接指定为动作栏上的一个图标。

### 清单 6-16：此项目的菜单 XML 文件

```xml
<!-- /res/menu/menu.xml -->
<menu
xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- This group uses the default category. -->
    <group android:id="@+id/menuGroup_Main">
        <!-- a regular menu item -->
        <item android:id="@+id/menu_da_clear"
            android:title="clear" />
        <!--item to be shown directly on the action bar-->
        <item android:id="@+id/menu_action_icon1"
            android:title="Action Icon1"
            android:icon="@drawable/creep001"
            android:showAsAction="ifRoom"/>
        <!-- ..other menu items-->
    </group>
</menu>
```

要在动作栏上显示的菜单项用标签 `showAsAction` 表示。在前面的代码中，该属性被设置为“`ifRoom`”。这个 XML 标签的其他可能值如下:总是，从不，带文本，`collapseActionView`。您也可以使用在 `MenuItem` 类上可用的 Java API 来实现相同的效果。选项始终表示“在动作栏中将此项显示为按钮”选项从不表示“从不显示该项目”选项 `withText` 表示“显示此项目及其文本标签和图标”选项 `collapseActionView` 的意思是“当没有被选中时，折叠这个动作菜单项的动作视图所占用的空间。”因为这些动作仅仅是菜单项，所以它们的行为也是如此，并调用 `Activity` 类的 `onOptionsItemSelected()` 回调方法。

## 实现选项卡式操作栏

清单 6-17 展示了如何设置一个选项卡式动作栏。

### 清单 6-17：选项卡-启用导航的操作栏活动

```java
//Activity Source code
public class TabNavigationActionBarActivity extends Activity {
    @Override
    public void onCreate(Bundle savedInstanceState)   {
        super.onCreate(savedInstanceState);
        workwithTabbedActionBar();
    }
    public void workwithTabbedActionBar()    {
        ActionBar bar = this.getActionBar();
        bar.setTitle(tag);
        bar.setNavigationMode(ActionBar.NAVIGATION_MODE_TABS);
        TestTabListener tl = new TestTabListener();
        Tab tab1 = bar.newTab();
        tab1.setText("Tab1");  tab1.setTabListener(tl);   bar.addTab(tab1);
        Tab tab2 = bar.newTab();
        tab2.setText("Tab2");   tab2.setTabListener(tl);   bar.addTab(tab2);
    }
}//eof-class
```

选项卡式操作栏，顾名思义，有多个选项卡。在清单 6-17 中，你可以看到有一些额外的方法和类被用来处理标签动作栏。与标准动作栏不同，选项卡式动作栏需要每个选项卡都有一个选项卡监听器。这个监听器需要实现 `TabListener` 接口。在清单 6-18 中，类 `TestTabListener` 实现了 `TabListener` 接口。如果您忘记在添加到操作栏的选项卡上调用 `setTabListener()` 方法，您会得到一个运行时错误，指示需要一个侦听器。清单 6-18 显示了测试列表器类的代码。

### 清单 6-18：响应选项卡操作的选项卡监听器

```java
public class TestTabListener implements ActionBar.TabListener {
   // constructor code
    public TestTabListener(){}
   // callbacks
    public void onTabReselected(Tab tab, FragmentTransaction ft)  {
       //apply necessary logic here
    }
    public void onTabSelected(Tab tab, FragmentTransaction ft)   {
       //apply necessary logic here
    }
    public void onTabUnselected(Tab tab, FragmentTransaction ft)   {
       //apply necessary logic here
    }
}
```

当标签被选中和取消选中时，清单 6-18 中的回调方法将被调用。动作栏是活动的属性，不跨越活动边界。换句话说，我们不能使用一个动作栏来控制或影响多个活动。每个活动必须提供自己的动作栏。动作栏之间动作的任何共性都留给程序员来编排。

在清单 6-17 中，一旦我们获得了活动的动作栏，我们就将其导航模式设置为 `ActionBar.NAVIGATION_MODE_TABS`。另外两种可能的动作栏导航模式是 `NAVIGATION_MODE_LIST` 和 `NAVIGATION_MODE_STANDARD`。现在让我们看看如何实现一个基于列表的动作栏。

## 实现基于列表的动作栏

为了能够用列表导航模式初始化操作栏，您需要以下两样东西:

# 浏览操作栏和搜索视图

本节展示了如何在操作栏中使用搜索小部件。要在操作栏中使用搜索，您需要具备以下条件:

1.  在指向 SDK 提供的搜索视图类的菜单 XML 文件中定义菜单项。您还需要一个活动来加载这个菜单。这通常称为搜索调用者活动。
2.  创建另一个活动，该活动可以从步骤 1 中的搜索视图中获取查询并提供结果。这通常称为搜索结果活动。
3.  创建一个 XML 文件，允许您在操作栏中自定义搜索视图。这个文件通常被称为 `searchable.xml`，位于 `res/xml` 子目录中。
4.  在清单文件中声明搜索结果活动。这个定义需要指向步骤 3 中定义的 XML 文件。
5.  在搜索调用者活动的菜单设置中，指出搜索视图需要以步骤 2 中的搜索结果活动为目标。

让我们从搜索视图小部件开始。

## 将搜索视图小部件定义为菜单项

要定义一个出现在活动操作栏中的搜索视图，您需要在一个菜单 XML 文件中定义一个菜单项，如清单 6-22 中的所示。

### 清单 6-22。搜索视图菜单项定义

```xml
<item android:id="@+id/menu_search"
    android:title="Search"
    android:showAsAction="ifRoom"
    android:actionViewClass="android.widget.SearchView"
    />
```

清单 6-22 中的关键元素是指向 `android.widget.SearchView` 的 `actionViewClass` 属性。在本章前面，当您声明您的普通菜单项在动作栏中显示为动作图标时，您已经看到了其他属性。

## 创建搜索结果活动

要在应用中启用搜索，您需要一个能够响应搜索查询的活动。这可以像任何其他活动。清单 6-23 中显示了一个例子。

### 清单 6-23。搜索结果活动

```java
public class SearchResultsActivity extends Activity {
    public static String tag = "SearchResultsActivity ";
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        final Intent queryIntent = getIntent();
        doSearchQuery(queryIntent);
    }
    @Override
    public void onNewIntent(final Intent newIntent) {
        super.onNewIntent(newIntent);
        final Intent queryIntent = getIntent();
        doSearchQuery(queryIntent);
    }
    private void doSearchQuery(final Intent queryIntent) {
        final String queryAction = queryIntent.getAction();
        if (!(Intent.ACTION_SEARCH.equals(queryAction)))    {
            Log.d(tag,"intent NOT for search");
            return;
        }
        final String queryString = queryIntent.getStringExtra(SearchManager.QUERY);
        Log.d(tag, queryString);
    }
}//eof-class
```

## 列表导航

可用于填充导航选项下拉列表的微调器适配器。

一个列表导航监听器，当一个列表项被选中时，你可以得到一个回调。

### 清单 6-19。为列表导航创建微调器适配器

```java
public class SimpleSpinnerArrayAdapter extends ArrayAdapter<String>
implements SpinnerAdapter {
    public SimpleSpinnerArrayAdapter(Context ctx)    {
        super(ctx,
          android.R.layout.simple_spinner_item,
          new String[]{"one","two"});

        this.setDropDownViewResource(
          android.R.layout.simple_spinner_dropdown_item);
    }
    public View getDropDownView(int position, View convertView, ViewGroup parent) {
        return super.getDropDownView(
          position, convertView, parent);
    }
}
```

没有直接实现列表导航所需的 `SpinnerAdapter` 接口的 SDK 类。因此，您从一个 `ArrayAdapter` 中派生出这个类，并为 `SpinnerAdapter` 提供一个简单的实现。在本章的最后是一个关于 spinner 适配器的参考 URL，供进一步阅读。现在让我们转到列表导航监听器。这是一个实现 `ActionBar.OnNavigationListener` 的简单类。清单 6-20 显示了这个类的代码。

### 清单 6-20。为列表导航创建列表侦听器

```java
public class ListListener implements ActionBar.OnNavigationListener {
    //simple constructor...
    public ListListener(){}
    //needed callback to respond to actions
    public boolean onNavigationItemSelected(int itemPosition, long itemId)  {
        //respond and return true
        return true;
    }
}
```

现在，您已经具备了设置列表导航操作栏所需的条件。使用基于列表的动作栏所需的源代码如清单 6-21 所示。

### 清单 6-21。列出导航操作栏活动

```java
//Activity Source code
public class TabNavigationActionBarActivity extends Activity {
    @Override
    public void onCreate(Bundle savedInstanceState)   {
        super.onCreate(savedInstanceState);
        workwithTabbedActionBar();
    }
   public void workwithListActionBar()  {
       ActionBar bar = this.getActionBar();
       bar.setTitle("title");
       bar.setNavigationMode(ActionBar.NAVIGATION_MODE_LIST);
       bar.setListNavigationCallbacks(
          new SimpleSpinnerArrayAdapter(this),
          new ListListener());
   }
}//eof-class
```

图 6-4 显示了一个列表条动作条展开后的样子。

![9781430246800_Fig06-04.jpg](img/image00872.jpeg)

图 6-4。打开导航列表的活动

这就是我们如何将动作栏用于常规菜单、选项卡式导航和基于列表的导航的结论。现在让我们看看如何嵌入一个搜索视图，如图 6-2 所示。

在清单 6-23 中，活动检查调用它的动作是否是由搜索发起的。或者，这个活动可能是新创建的，或者只是放在顶部，在这种情况下，它需要做一些与它的 `onNewIntent()` 方法中的 `onCreate()` 方法相同的事情。另一方面，如果这个活动由 `search` 调用，它将使用一个名为 `SearchManager` 的额外参数来检索查询字符串。查询 。然后，活动记录该字符串是什么。在真实的场景中，您将使用该字符串来绘制匹配的结果。

## 指定可搜索的 XML 文件

正如前面的步骤所指出的，让我们看看定制搜索小部件所需的 XML 文件；参见清单 6-24 。

### 清单 6-24 。可搜索的 XML 文件

```java
<!-- /res/xml/searchable.xml -->
<searchable xmlns:android="http://schemas.android.com/apk/res/android"
    android:label="@string/search_label"
    android:hint="@string/search_hint"
/>
```

`hint` 属性将作为提示出现在搜索视图小部件上，当您开始键入时，该提示将消失。`label` 在动作栏中并不起重要作用。但是，当您在搜索对话框中使用相同的搜索结果活动时，该对话框会在此处定义标签。您可以通过以下 URL 了解有关可搜索 XML 属性的更多信息:

[developer.android.com/guide/topics/search/searchable-config.html](http://developer.android.com/guide/topics/search/searchable-config.html)

## 在清单文件中定义搜索结果活动

现在让我们看看如何将这个 XML 文件与搜索结果活动联系起来。这是在清单文件中完成的，作为定义搜索结果活动的一部分:参见清单 6-25 。注意指向可搜索的 XML 文件资源的元数据定义。

### 清单 6-25 。将活动绑定到它的 Searchable.xml

```java
<activity android:name=".SearchResultsActivity"
   android:label="Search Results">
     <intent-filter>
        <action android:name="android.intent.action.SEARCH"/>
     </intent-filter>
     <meta-data android:name="android.app.searchable"
                android:resource="@xml/searchable"/>
</activity>
```

## 标识搜索视图小部件的搜索目标

到目前为止，您的操作栏中有 `search` 视图，并且您有可以响应 `search` 的活动。您需要使用 Java 代码将这两部分结合在一起。作为设置菜单的一部分，您可以在搜索调用活动的 `onCreateOptions()` 回调中这样做。清单 6-26 中的函数可以从 `onCreateOptions()` 中调用，以链接搜索视图小部件和搜索结果活动。

### 清单 6-26 。将搜索视图小部件绑定到搜索结果活动

```java
private void setupSearchView(Menu menu) {
  //Step1: Locate the search view widget
  SearchView searchView = (SearchView) menu.findItem(R.id.menu_search).getActionView();
  //report error and return if searchView is null

  //Step2: get SearchManager and searchableInfo
  SearchManager
  searchManager = (SearchManager)getSystemService(Context.SEARCH_SERVICE);
  ComponentName cn = new ComponentName(this,SearchResultsActivity.class);
  SearchableInfo info = searchManager.getSearchableInfo(cn);
  //report error and return if searchable info is null

  //Step3: set searchableInfo on the searchview widget
  searchView.setSearchableInfo(info);
  // Do not iconify the widget; expand it by default
   searchView.setIconifiedByDefault(false);
}
```

让我们看看清单 6-26 中发生了什么。这段代码的目标是告诉搜索视图在哪里可以找到定义搜索行为的 `searchable.xml` 。为此，第一步是获取对 `SearchView` 的引用。这是通过菜单对象完成的。第二步是询问系统范围的搜索管理器什么可搜索的 XML 文件与活动 `SearchResultsActivity` 相关联。这是通过调用 `SearchManager` 系统服务上的方法 `getSearchableInfo` 来完成的。一旦我们有了代表 XML 文件的 `SearchableInfo` 对象，我们就将该信息传递给 `SearchView` 对象。有了所有这些，现在如果您在搜索框中键入一些内容，这些信息将被传递给搜索结果活动，它将显示结果。

Android Search API 是一个很大的 API，有很多细微差别，由于篇幅原因，我们没有包括在本书中。有三点建议。我们在“参考资料”部分提供了一个 URL，指向一系列关于 Google search API 的文章和注释。我们也有一个关于搜索的大章节，可以在网上找到。这个链接也在“参考资料”一节中。我们还更新了上一版本的搜索资料，并将这些内容添加到了来自 Apress 的专家 Android 版本中。

# 资源

当您了解并使用 Android 菜单和操作栏时，您可能希望将以下 URL 放在手边:

*   :谷歌描述如何使用菜单的主要文档。

*   [developer.android.com/guide/topics/resources/menu-resource.html](http://developer.android.com/guide/topics/resources/menu-resource.html):关于菜单资源中可以使用的各种 XML 标签的信息。

*   [developer.android.com/reference/android/app/ActionBar.html](http://developer.android.com/reference/android/app/ActionBar.html):用于 `ActionBar` 类的 API URL。

*   :我们对动作栏的研究，包括进一步的参考资料列表、样本代码、例子的链接，以及代表各种动作栏模式的 UI 图。

*   :要设置列表导航模式，你需要了解下拉列表和微调器是如何工作的。这篇简短的文章展示了一些关于如何在 Android 中使用 spinners 的示例和参考链接。

*   :解释搜索如何工作，帮助你最大限度地利用动作栏。

*   [http://www.androidicons.com](http://www.androidicons.com):本章中用到的几个图标都是从这个网站借来的。这些图标受知识共享许可 3.0 的保护。

*   [www.androidbook.com/item/3302](http://www.androidbook.com/item/3302):“讨好安卓布局。”简单布局的一些注释和示例代码。

*   :你可以在这里找到上一版搜索章节的免费拷贝。这为 Android 搜索提供了广泛的覆盖面。

*   [http://androidbook.com/proandroid5/projects](http://androidbook.com/proandroid5/projects):本书项目下载网址。本章可下载的项目 ZIP 文件是 `pro Android 5 _ ch06 _ test menus . ZIP` 和 `pro Android 5 _ ch06 _ testactionbar . ZIP`。

# 摘要

菜单和动作栏是编写移动应用不可或缺的一部分。本章包括常规菜单、上下文菜单、弹出菜单、标准动作栏、选项卡式动作栏和基于列表的动作栏。本章还介绍了如何在操作栏中嵌入搜索视图小部件的基础知识。