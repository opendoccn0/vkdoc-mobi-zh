# 四、适配器和列表控件

在第三章中，我们介绍了一系列基本的用户界面控件，你可以用它们来构建 Android 应用。如果您还记得 `TextView` 上的例子，我们探索的控件类型之一是 `AutoCompleteTextView`，当它与数据源(适配器)结合时，能够提示用户一系列预定的值。在这一章中，我们将进一步探索适配器，以及更广泛的列表控件的主题，这些控件支持构建更精细和复杂的屏幕设计。

## 了解适配器

在我们进入 Android 的列表控件的细节之前，我们需要谈论一下适配器。列表控件用于显示数据集合。但是，Android 没有使用单一类型的控件来管理显示和数据，而是将这两项职责分为列表控件和适配器。列表控件是扩展 `android.widget.AdapterView` 的类，包括 `ListView`、`GridView`、`Spinner` 和 `Gallery` (见图 4-1 )。

![9781430246800_Fig04-01.jpg](img/image00853.jpeg)

图 4-1 。`AdapterView` 类层次

`AdapterView` 本身扩展了 `android.widget.ViewGroup`，也就是说 `ListView`、`GridView` 等等都是容器控件。换句话说，列表控件包含子视图的集合。适配器的目的是管理适配器视图的数据，并为其提供子视图。让我们通过检查 `SimpleCursorAdapter` 来看看这是如何工作的。

## 了解 SimpleCursorAdapter

简单光标适配器如图图 4-2 所示。

![9781430246800_Fig04-02.jpg](img/image00854.jpeg)

图 4-2 。简单光标适配器

这是一张非常重要的理解图。左边是适配器视图；在这个例子中，它是一个由文本视图子视图组成的列表视图。右边是数据；在本例中，它被表示为来自针对内容提供者的查询的数据行的结果集。

为了将数据行映射到 `ListView`，`SimpleCursorAdapter` 需要一个子布局资源 ID。子布局必须描述应该显示在左侧的右侧的每个数据元素的布局。这种情况下的布局就像我们为活动所做的布局一样，但是它只需要指定我们的列表视图的单行布局。例如，如果您有一个来自 `Contacts` 内容提供者的信息结果集，并且您只想在您的 `ListView` 中显示每个联系人的名字，那么您需要提供一个布局来描述 `name` 字段应该是什么样子。如果您想在 `ListView` 的每一行显示结果集中的名称和图像，您的布局必须说明如何显示名称和图像。

这并不意味着您必须为结果集中的每个字段提供一个布局规范，也不意味着您必须在结果集中为您想要包含在 `ListView` 的每一行中的所有内容提供一段数据。例如，我们将向您展示如何在您的 `ListView` 中设置复选框来选择行，并且这些复选框不需要从结果集中的数据中设置。我们还将向您展示如何获取结果集中不属于列表视图的数据。尽管我们刚刚讨论了列表视图、文本视图和结果集，但是请记住，适配器的概念比这更普遍。左侧可以是一个画廊，右侧可以是一个简单的图像数组。但是现在让我们保持事情相当简单，更详细地看一下 `SimpleCursorAdapter` 。

`SimpleCursorAdapter` 最简单的构造函数如下:

```java
SimpleCursorAdapter(Context context, int childLayout, Cursor c, String[] from, int[] to)
```

此适配器将光标中的行转换为容器控件的子视图。子视图的定义是在 XML 资源中定义的( `childLayout` 参数)。注意，因为光标中的一行可能有许多列，所以通过指定一组列名(使用 `from` 参数的，告诉 `SimpleCursorAdapter` 您想要从该行中选择哪些列。

类似地，因为您选择的每个列必须映射到布局中的一个视图，所以您必须在 `to` 参数中指定 id。您选择的列和显示列中数据的视图之间存在一对一的映射，因此 `from` 和 `to` 的参数数组必须具有相同数量的元素。正如我们之前提到的，子视图可以包含其他类型的视图；它们不一定是文本视图，例如，你可以使用图像视图。

在 `ListView` 和我们的适配器之间有一个谨慎的合作。当 `ListView` 想要显示一行数据时，它调用适配器的 `getView()` 方法，传入位置来指定要显示的数据行。适配器通过使用在适配器的构造函数中设置的布局构建适当的子视图，并从结果集中的适当记录中提取数据来做出响应。因此，`ListView` 不需要处理数据如何存在于适配器端；它只需要根据需要调用子视图。这是一个关键点，因为这意味着我们的 `ListView` 不一定需要为每个数据行创建每个子视图。它实际上只需要有显示窗口中可见的所需数量的子视图。如果只显示 10 行，从技术上讲，`ListView` 只需要实例化 10 个子布局，即使我们的结果集中有数百条记录。实际上，有超过 10 个子布局被实例化，因为 Android 通常会保留额外的子布局，以便更快地将新行显示出来。您应该得出的结论是，由 `ListView` 管理的子视图可以被回收。我们稍后会详细讨论这一点。

图 4-2 揭示了使用适配器的一些灵活性。因为列表控件使用适配器，所以可以根据数据和子视图替换各种类型的适配器。例如，如果您不打算从内容供应器或数据库填充一个 `AdapterView`，您就不必使用 `SimpleCursorAdapter`。您可以选择更“简单”的适配器——`ArrayAdapter`。

## 了解 ArrayAdapter

`ArrayAdapter` 是 Android 中最简单的适配器。它专门针对列表控件，并假设 `TextView` 控件代表列表项(子视图)。创建一个新的数组适配器看起来就像这样简单:

```java
ArrayAdapter<String> adapter = new ArrayAdapter<String>(this,
                android.R.layout.simple_list_item_1,
                new String[]{"Dave","Satya","Dylan"});
```

我们仍然传递上下文( `this` )和一个 `childLayout` 资源 ID。但是我们不是从数据字段规范的数组中传递一个，而是传递一个字符串数组作为实际数据。我们不会将光标或传递给视图资源 id 的数组。这里的假设是，我们的子布局由一个单独的 `TextView` 组成，这就是 `ArrayAdapter` 将用作我们的数据数组中的字符串的目的地。

现在我们将为子布局资源 ID 引入一个很好的快捷方式。我们可以利用 Android 中预定义的布局，而不是为列表项创建自己的布局文件。注意，子布局资源 ID 的资源前缀是 `android`。Android 在自己的目录中查找，而不是在我们本地的 `/res` 目录中查找。您可以通过导航到 Android SDK 文件夹并在 `platform/<Android-版本>/数据/资源/布局` 下查找来浏览该文件夹。在那里你会找到 `simple_list_item_1.xml`，并且可以看到它定义了一个简单的 `TextView`。那个 `TextView` 是我们的 `ArrayAdapter` 将用来创建一个视图(在它的 `getView()` 方法中)以提供给 `ListView`。请随意浏览这些文件夹，找到各种用途的预定义布局。我们以后会用到更多这样的东西。

`ArrayAdapter` 有其他的构造函数。如果 `childLayout` 不是简单的 `TextView`，可以传入行布局资源 ID 加上 `TextView` 的资源 ID 来接收数据。当没有现成的字符串数组可以传入时，可以使用 `createFromResource()` 方法。清单 4-1 、 4-2 和 4-3 展示了一个例子，其中我们为一个旋转器创建了一个 `ArrayAdapter`。

清单 4-1 。清单片段，用于从字符串资源文件创建一个 `ArrayAdapter`

```xml
<Spinner android:id="@+id/spinner"
    android:layout_width="wrap_content"  android:layout_height="wrap_content" />
```

清单 4-2 。用于从字符串资源文件创建 `ArrayAdapter` 的代码片段

```java
Spinner spinner = (Spinner) findViewById(R.id.spinner);

ArrayAdapter<CharSequence> adapter = ArrayAdapter.createFromResource(this,
        R.array.planets, android.R.layout.simple_spinner_item);

adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);

spinner.setAdapter(adapter);
```

清单 4-3 。实际字符串-资源文件

```markdown
```java
<?xml version="1.0" encoding="utf-8"?>
<!-- This file is /res/values/planets.xml -->
<resources>
  <string-array name="planets">
    <item>Mercury</item>
    <item>Venus</item>
    <item>Earth</item>
    <item>Mars</item>
    <item>Jupiter</item>
    <item>Saturn</item>
    <item>Uranus</item>
    <item>Neptune</item>
  </string-array>
</resources>
```

第一个清单是 spinner 的 XML 布局。中的第二个 Java 清单展示了如何创建一个 `ArrayAdapter`，它的数据源是在一个字符串资源文件中定义的。使用这种方法，您不仅可以将列表内容具体化为 XML 文件，还可以使用本地化版本。稍后我们将讨论微调器，但是现在，我们知道微调器有一个视图来显示当前选择的值，还有一个列表视图来显示可以从中选择的值。基本上就是下拉菜单。清单 4-3 是名为 `/res/values/planets.xml` 的 XML 资源文件，读入该文件是为了初始化 `ArrayAdapter`。

值得一提的是，`ArrayAdapter` 允许对底层数据进行动态修改。例如，`add()` 方法会在数组末尾追加一个新值。方法将在数组中的指定位置添加一个新值。并且 `remove()` 从数组中取出一个对象。也可以调用 `sort()` 对数组重新排序。当然，一旦你这样做了，数据数组就与 `ListView` 不同步了，所以这时你调用适配器的 `notifyDataSetChanged()` 方法。该方法将使列表视图与适配器重新同步。

以下列表总结了 Android 提供的适配器:

*   `ArrayAdapter < T >` :这是一个位于任意对象的通用数组之上的适配器。这意味着与一个列表视图一起使用。
*   `CursorAdapter` :这个适配器也打算在 `ListView` 中使用，通过光标向列表提供数据。
*   `SimpleAdapter` :顾名思义，这个适配器是一个简单的适配器。它通常用于用静态数据填充列表(可能来自参考资料)。
*   `ResourceCursorAdapter` :这个适配器扩展了 `CursorAdapter`，并且知道如何从资源中创建视图。
*   `SimpleCursorAdapter` :这个适配器扩展了 `ResourceCursorAdapter` 并从光标中的列创建了 `TextView`/`ImageView` 视图。视图在参考资料中定义。

我们已经介绍了足够多的适配器，现在开始向您展示一些使用适配器和列表控件的真实例子(也称为 `AdapterView` s)。我们开始吧。

## 将适配器与 AdapterViews 一起使用

既然已经向您介绍了适配器，是时候让它们为我们工作了，为列表控件提供数据。在这一节中，我们将首先介绍基本的列表控件，即列表视图。然后，我们将描述如何创建您自己的定制适配器，最后，我们将描述其他类型的列表控件: `GridView` s，spinners 和 gallery。

### 基本列表控件:ListView

`ListView` 控件垂直显示项目列表。也就是说，如果我们有一个要查看的项目列表，并且项目的数量超出了我们当前在显示中可以看到的范围，我们可以滚动来查看其余的项目。你一般通过编写一个扩展 `android.app.ListActivity` 的新活动来使用 `ListView`，`ListActivity` 包含一个 `ListView`，你通过调用 `setListAdapter()` 方法来为 `ListView` 设置数据。

如前所述，适配器将列表控件链接到数据，并帮助准备列表控件的子视图。在列表视图中的项目可以被点击以立即采取行动，或者被选择以稍后对所选择的项目集采取行动。我们将从非常简单的开始，然后逐步增加功能。

#### 在列表视图中显示值

图 4-3 显示了一个最简单形式的列表视图控件。

![9781430246800_Fig04-03.jpg](img/image00855.jpeg)

图 4-3 。使用列表视图控件

在这个练习中，我们将把一个 `ListView` 放入一个默认的 Android 布局中，没有任何特殊的调整或更改，因此您可以看到它们如何适合一个典型的主布局 XML 文件。清单 4-4 显示了我们活动的 Java 代码。

### 清单 4-4 。添加项目到列表视图

```java
public class MainActivity extends Activity {
    private ListView listView1;
    private ArrayAdapter<String> listAdapter1;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        listView1 = (ListView) findViewById(R.id.listView1);

        String[] someColors = new String[] { "Red", "Orange", "Yellow",
                "Green", "Blue", "Indigo", "Violet", "Black", "White"};
        ArrayList<String> colorArrayList = new ArrayList<String>();
        colorArrayList.addAll( Arrays.asList(someColors) );

        listAdapter1 = new ArrayAdapter<String>(this, android.R.id.text1,
                colorArrayList);

        listView1.setAdapter( listAdapter1 );
    }
...
}
```

清单 4-2 创建了一个 `ListView` 控件，其中填充了我们在数组中指定的颜色列表，`someColors`。在我们的例子中，我们获取数组的内容并将字符串颜色名称映射到一个 `TextView` 控件(`android.R.id.text1`)。之后，我们创建一个数组适配器并设置列表的适配器。适配器类很聪明，可以从您提供的任何数据源中获取行来填充 UI。

我们可以利用非常基本的 `ListActivity` 来提供主布局，因为没有其他 UI 元素或复杂性需要考虑。然而，我们选择在一个典型的新项目中部署 `ListView`，并利用基本活动。我们还为我们的子视图使用了 Android 提供的布局(资源 ID `R.layout.simple_list_item_1`，其中包含一个 Android 提供的 `TextView` (资源 ID `android.R.id.text1`))。总而言之，设置非常简单。

我们可以通过展示如何用我们自己的设计替换 Android 为子视图提供的布局来扩展这个例子和您的理解。在项目的 `res/layout` 文件夹中创建一个新的空文件，并将其命名为 `simple_list_row.xml`。清单 4-5 显示了一个简单的文本视图的 XML 布局，用来表示我们的列表视图中要呈现的每一行(或者引用这个简单列表行布局的任何其他布局)。

### 清单 4-5 。为列表渲染创建自定义的 TextView 子视图

```java
<TextView xmlns:android="[`schemas.android.com/apk/res/android`](http://schemas.android.com/apk/res/android)"
 android:id="@+id/rowTextView"
 android:layout_width="fill_parent"
 android:layout_height="wrap_content"
 android:padding="12dp"
 android:textSize="24sp" >
</TextView>
```

在我们的代码中，我们只需要更改绑定 `ListView` 中使用的所选布局的引用，以使用新的 `simple_list_row` 布局，如下所示:

```java
listAdapter1 = new ArrayAdapter<String>(this, R.layout.simple_list_row,
        colorArrayList);
```

请注意，当我们以这种方式引用我们自己的自定义布局时，我们去掉了前面的“android”引用。我们现在可以运行这个例子来看看完整的效果，如图 4-4 所示。
```

![9781430246800_Fig04-04.jpg](img/image00856.jpeg)

图 4-4 。ListView 示例的运行

## 列表视图中可点击的项目

当然，当您运行这个示例时，您会看到您可以上下滚动列表来查看所有的颜色名称，但仅此而已。如果我们想在这个例子中做一些更有趣的事情，比如让应用在用户点击我们的列表视图中的一个项目时，该怎么办？清单 4-6 显示了我们的例子接受用户输入的修改。

### 清单 4-6 。在列表视图上接受用户输入

```java
public class MainActivity extends Activity {

    private ListView listView1;
    private ArrayAdapter<String> listAdapter1;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        listView1 = (ListView) findViewById(R.id.listView1);

        String[] someColors = new String[] { "Red", "Orange", "Yellow",
                "Green", "Blue", "Indigo", "Violet", "Black", "White"};
        ArrayList<String> colorArrayList = new ArrayList<String>();
        colorArrayList.addAll( Arrays.asList(someColors) );

        listAdapter1 = new ArrayAdapter<String>(this, android.R.layout.simple_list_item_1,
                colorArrayList);

        listView1.setAdapter( listAdapter1 );

        listView1.setOnItemClickListener(new OnItemClickListener() {

          @Override
          public void onItemClick(AdapterView<?> parent, View view, int position
              , long id) {
            String itemValue = (String) listView1.getItemAtPosition(position);
            Toast.makeText(getApplicationContext(), itemValue,
                Toast.LENGTH_LONG).show();
          }
        });
    }
...
}
```

我们的活动现在正在实现 `OnItemClickListener` 接口，这意味着当用户点击我们的 `ListView` 中的某些内容时，我们将收到一个回调。正如您可以通过我们的 `onItemClick()` 方法看到的，我们获得了许多关于被点击内容的信息，包括接收点击的视图、被点击项目在 `ListView` 中的位置，以及根据我们的适配器的项目 ID。在调用 `makeText()` 方法来处理颜色名称之前，我们进行了相应的转换。位置值表示该项在列表视图中相对于整个项目列表的位置，并且是从零开始的。因此，列表中的第一项位于位置 0。

ID 值完全取决于适配器和数据源。在我们的例子中，我们碰巧在一个数组中查询带有颜色名称的字符串，所以根据这个适配器的 ID 是来自内容提供者的条目在数组中的位置。但是在其他情况下，您的数据源可能不像这样简单，所以您不应该认为您可以像我们在这个示例中所做的那样，总是能够提前知道诸如订购之类的事情。如果我们使用一个从系统的联系人数据库中读取其值的 `SimpleCursorAdapter`，那么提供给我们的 ID 将是记录的底层 `_ID`，它可以是任何值，这取决于系统中联系人的年龄。

当我们之前讨论过 `ArrayAdapter` 时，我们提到了 `notifyDataSetChanged()` 方法让适配器在数据改变时更新 `ListView`。有些适配器，如 `SimpleCursorAdapter`，能够感知底层数据源（如 `Contacts` content provider）发生的更新，并将根据变化动态地为您更新 `ListView` 内容。然而，使用 `ArrayAdapter`，您将需要自己调用 `notifyDataSetChanged()` 方法。

这很容易做到。我们生成了自己的颜色名称列表视图，通过点击一种颜色，我们向用户显示了一条消息。但是如果我们想先选择一堆名字，然后对这些人的子集做些什么呢？对于下一个示例应用，我们将修改列表项的布局以包含复选框，并且我们将向 UI 添加一个按钮，然后对选定项的子集进行操作。

## 用 ListView 添加其他控件

如果您想在主布局中添加更多的控件，您可以提供自己的布局 XML 文件，放入一个 `ListView`，并添加其他想要的控件。例如，你可以在 UI 中的 `ListView` 下面添加一个按钮，提交对所选项目的操作，如图图 4-5 所示。

![9781430246800_Fig04-05.jpg](img/image00857.jpeg)

图 4-5 。一个额外的按钮，让用户提交选择的项目

这个例子的主布局在清单 4-7 中，它包含了活动的 UI 定义—列表视图和按钮。

### 清单 4-7 。覆盖 ListView 被引用我们的 活动

```java
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="com.artifexdigital.android.listviewdemo3.MainActivity" >

    <ListView
        android:id="@+id/listView1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_weight="1" />

    <Button
        android:id="@+id/button1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:onClick="doClick"
        android:text="Submit selection" />

</LinearLayout>
```

注意我们必须在 `LinearLayout` 中指定 `ListView` 的高度和重量。我们希望我们的按钮一直出现在屏幕上，不管我们的列表视图中有多少项目，我们不希望一直滚动到页面底部才找到按钮。为了实现这一点，我们将 `layout_height` 设置为 `wrap_content`，然后使用 `layout_weight` 来说明该控件应该占用父容器的所有可用空间。这个技巧为按钮留出了空间，并保留了我们滚动列表视图的能力。我们将在本章的后面更多地讨论布局和权重。

活动的实现看起来就像清单 4-8 中的。

### 清单 4-8 。从 ListActivity 读取用户输入

```java
public class MainActivity extends Activity {

    private ListView listView1;
    private ArrayAdapter<String> listAdapter1;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        listView1 = (ListView) findViewById(R.id.listView1);

        String[] someColors = new String[] { "Red", "Orange", "Yellow",
                "Green", "Blue", "Indigo", "Violet", "Black", "White"};
        ArrayList<String> colorArrayList = new ArrayList<String>();
        colorArrayList.addAll( Arrays.asList(someColors) );

        listAdapter1 = new ArrayAdapter<String>(this, android.R.layout.simple_list_item_checked,
                colorArrayList);

        listView1.setAdapter( listAdapter1 );

        listView1.setChoiceMode(listView1.CHOICE_MODE_MULTIPLE);

        listView1.setOnItemClickListener(new OnItemClickListener() {

          @Override
          public void onItemClick(AdapterView<?> parent, View view, int position
              , long id) {
            String itemValue = (String) listView1.getItemAtPosition(position);
            Toast.makeText(getApplicationContext(), itemValue,
                Toast.LENGTH_LONG).show();
          }
        });
    }

    public void doClick(View view) {
      int count=listView1.getCount();
      SparseBooleanArray viewItems = listView1.getCheckedItemPositions();
      for(int i=0; i<count; i++) {
        if(viewItems.get(i)) {
          String selectedColor = (String) listView1.getItemAtPosition(i);
          Log.v("ListViewDemo", selectedColor + " is checked at position " + i);
        }
      }
    }
}
```

在适配器的设置中，我们为一个 `ListView` 行项目传递另一个 Android 提供的视图 `android.R.layout.simple_list_item_checked`，这导致每一行都有一个文本视图和一个复选框。如果你查看这个布局文件，你会看到 `TextView` 的另一个子类，这个叫做 `CheckedTextView`。这种特殊类型的文本视图旨在与列表视图一起使用。看，我们告诉过你在 Android 布局文件夹中有一些有趣的东西！您将看到 `CheckedTextView` 的 ID 是 `text1`，这是我们需要在视图数组中传递给 `SimpleCursorAdapter` 的构造函数的内容。

因为我们希望用户能够选择我们的行，所以我们将选择模式设置为 `CHOICE_MODE_MULTIPLE`。默认情况下，选择模式为 `CHOICE_MODE_NONE`。另一个可能的值是 `CHOICE_MODE_SINGLE`。如果你想在这个例子中使用选择模式，你会想使用不同的布局，最有可能是 `android.R.layout.simple_list_item_single_choice`。

在这个例子中，我们实现了一个基本按钮，它调用活动的 `doClick()` 方法。为了简单起见，我们只想写出用户检查过的条目的名称。好消息是解决方案非常简单；坏消息是 Android 已经进化了，所以最好的解决方案取决于你的目标 Android 版本。我们在这里展示的 `ListView` 解决方案从 Android 1 就开始工作了（尽管我们在按钮回调上采用了 Android 1.6 的快捷方式）。也就是说，`getCheckedItemPositions()` 方法是旧的，但是仍然有效。返回值是一个数组，它可以告诉你一个项是否被检查过。所以，我们遍历数组。如果我们的 `ListView` 中的相应行被选中，`viewItems.get(i)` 将返回 `true`。使用列表视图的 `getItemAtPosition()` 方法，可以直接从列表视图中访问我们的数据。在我们的例子中，从 `getItemAtPosition()` 返回的对象是一个字符串对象。正如我们之前所说的，在其他情况下，当与一些特定的内容提供者（如本书后面讨论的联系人提供者）一起工作时，我们可能会得到一些其他类型的对象，如光标和包装器。您必须了解您的数据源和适配器，才能知道会发生什么。

如果我们点击图 4-5 中的提交选择按钮，我们可以在 Eclipse 或 Android Studio 中看到 log cat 窗口，它从我们的选择中发出数据，如在 `doClick()` 方法中实现的。如图 4-6 中的所示。

![9781430246800_Fig04-06.jpg](img/image00858.jpeg)

图 4-6 。使用列表视图中的用户输入进行进一步处理

## 从列表视图中读取选择的另一种方法

Android 1.6 引入了另一种从列表视图中检索选中行列表的方法：`getCheckItemIds()`。然后在 Android 2.2 中，这个方法被弃用，取而代之的是 `getCheckedItemIds()`。这是一个微妙的名称变化，但你使用方法的方式基本上是一样的。清单 4-9 显示了我们对 Java 代码所做的修改，以反映处理列表中选中条目的这种演变。对于 `list.xml` 的 XML 布局，我们可以继续使用清单 4-7 中的文件。

***清单 4-9 。*** 从 `ListActivity` 中读取用户输入的另一种方式

# GridView 控件

大多数小部件工具包都提供一个或多个基于网格的控件。Android 有一个 `GridView` 控件，可以以网格的形式显示数据。注意，虽然我们在这里使用术语*数据*，但是网格的内容可以是文本、图像等等。

`GridView` 控件在网格中显示信息。`GridView` 的使用模式是在 XML 布局中定义网格（参见清单 4-10 和 4-11），然后使用 `android.widget.ListAdapter` 将数据绑定到网格。

## 清单 4-10。XML 布局中 GridView 的定义

```xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="com.artifexdigital.android.gridviewdemo.MainActivity" >

    <GridView
        android:id="@+id/gridView1"
        android:layout_width="fill_parent"
        android:layout_height="fill_parent"
        android:padding="10dp"
        android:verticalSpacing="10dp"
        android:horizontalSpacing="10dp"
        android:numColumns="auto_fit"
        android:columnWidth="100dp"
        android:stretchMode="columnWidth"
        android:gravity="center" />

</RelativeLayout>
```

## 清单 4-11。Java 实现为 GridView

```java
public class MainActivity extends Activity {
    private GridView gridView1;
    private ArrayAdapter<String> listAdapter1;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        gridView1 = (GridView) findViewById(R.id.gridView1);

        String[] someColors = new String[] { "Red", "Orange", "Yellow",
                "Green", "Blue", "Indigo", "Violet", "Black", "White"};

        ArrayList<String> colorArrayList = new ArrayList<String>();
        colorArrayList.addAll( Arrays.asList(someColors) );

        listAdapter1 = new ArrayAdapter<String>(this,
                android.R.layout.simple_list_item_1, colorArrayList);

        gridView1.setAdapter( listAdapter1 );

    }

}
```

清单 4-10 在 XML 布局中定义了一个简单的 `GridView`。然后，网格被加载到活动的内容视图中。生成的界面如图图 4-7 所示。

---

在之前的示例应用中，当我们单击按钮时，我们的回调调用方法 `getCheckedItemIds()`。在我们的上一个例子中，我们在 `ListView` 中获得了被检查条目的位置数组，而这次我们从适配器中获得了在 `ListView` 中被检查的记录的 id 数组。我们现在可以绕过 `ListView` 和光标，因为 id 可以用来驱动我们想要的任何动作。

我们已经向您展示了如何在各种场景中使用 `ListView`。我们已经展示了适配器做了很多工作来支持一个列表视图。接下来，我们将讨论其他类型的列表控件，从 `GridView` 开始。

```java
public class MainActivity extends Activity {
    private ListView listView1;
    private ArrayAdapter<String> listAdapter1;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        listView1 = (ListView) findViewById(R.id.listView1);

        String[] someColors = new String[] { "Red", "Orange", "Yellow",
                "Green", "Blue", "Indigo", "Violet", "Black", "White"};
        ArrayList<String> colorArrayList = new ArrayList<String>();
        colorArrayList.addAll( Arrays.asList(someColors) );

        listAdapter1 = new ArrayAdapter<String>(this, android.R.layout.simple_list_item_checked,
                colorArrayList);

        listView1.setAdapter( listAdapter1 );

        listView1.setChoiceMode(listView1.CHOICE_MODE_MULTIPLE);

        listView1.setOnItemClickListener(new OnItemClickListener() {

          @Override
          public void onItemClick(AdapterView<?> parent, View view, int position
              , long id) {
            String itemValue = (String) listView1.getItemAtPosition(position);
            Toast.makeText(getApplicationContext(), itemValue,
                Toast.LENGTH_LONG).show();
          }
        });
    }

...

    public void doClick(View view) {
        if(!listAdapter1.hasStableIds()) {
            Log.v(TAG, "Data is not stable");
            return;
        }
        long[] viewItems = listView1.getCheckedItemIds();
        for(int i=0; i<viewItems.length; i++) {
          String selectedColor = (String) listView1.getItemAtPosition(i);
          Log.v("ListViewDemo", selectedColor + " is checked at position " + i);
        }
      }
    }
}
```

![9781430246800_Fig04-07.jpg](img/image00859.jpeg)

图 4-7 。一个用颜色填充的 GridView

图 4-7 中的网格显示了我们数组中颜色的名称。我们已经决定显示一个带有颜色名称的文本视图，但是你可以很容易地生成一个充满图像或其他控件的网格。我们再次利用了 Android 中预定义的布局。事实上，这个例子看起来非常像的清单 4-7 ，除了一些重要的区别。我们必须调用 `setContentView()` 来为我们的 `GridView` 设置布局；没有默认视图可以依赖。为了设置适配器，我们在 `GridView` 对象上调用 `setAdapter()` ，而不是在活动上调用 `setListAdapter()` 。

毫无疑问，您已经注意到网格使用的适配器是一个 `ListAdapter` 。列表通常是一维的，而网格是二维的。我们可以得出结论，网格实际上显示的是面向列表的数据。结果是列表是按行显示的。也就是说，列表遍历第一行，然后遍历第二行，依此类推。

和以前一样，我们有一个列表控件，它和一个适配器一起处理数据管理和子视图的生成。我们之前使用的相同技术应该可以很好地处理 `GridView` s。一个例外与选择有关:没有办法在 `GridView` 中指定多个选择，正如我们在清单 4-7 中所做的那样。

## 微调控制按钮

微调器控件就像一个下拉菜单。它通常用于从相对较短的选项列表中进行选择。如果选择列表太长而无法显示，则会自动为您添加滚动条。您可以通过 XML 布局实例化一个微调器，就像下面这样简单:

```xml
<Spinner
    android:id="@+id/spinner"  android:prompt="@string/spinnerprompt"
    android:layout_width="wrap_content"  android:layout_height="wrap_content" />
```

尽管 `Spinner` 在技术上是一个列表控件，但它看起来更像一个简单的 `TextView` 控件。换句话说，当微调器静止时，只显示一个值。微调器的目的是允许用户从一组预先确定的值中进行选择:当用户单击小箭头时，会显示一个列表，用户需要选择一个新值。填充该列表的方式与填充其他列表控件的方式相同:使用适配器。

因为微调按钮经常像下拉菜单一样使用，所以经常可以看到适配器从资源文件中获取列表选项。清单 4-12 中显示了一个使用资源文件设置旋转器的例子。请注意名为 `android:prompt` 的新属性，用于在列表顶部设置一个提示以供选择。微调器提示的实际文本在我们的 `/res/values/strings.xml` 文件中。正如您所料， `Spinner` 类也有一个在代码中设置提示的方法。

### 清单 4-12 。代码从资源文件中创建一个微调器

```java
public class SpinnerActivity extends Activity {
    /** Called when the activity is first created. */
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.spinner);

        Spinner spinner = (Spinner)findViewById(R.id.spinner);

        ArrayAdapter<CharSequence> adapter = ArrayAdapter.createFromResource(this,
                R.array.planets, android.R.layout.simple_spinner_item);

        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);

        spinner.setAdapter(adapter);
    }
}
```

您可能还记得在清单 4-1 中看到的 `planets.xml` 文件。我们在这个例子中展示了如何创建一个微调控件；设置适配器，然后将其关联到微调器。参见图 4-8 中的了解这在实际操作中的效果。

![9781430246800_Fig04-08.jpg](img/image00860.jpeg)

图 4-8 。选择行星的旋转器

与我们以前的列表控件的一个不同之处是，当使用微调器时，我们有一个额外的布局要处理。图 4-8 的左侧显示了微调器的正常模式，其中显示了当前的选择。在这种情况下，当前选择是土星。单词旁边有一个向下的箭头，表示该控件是一个微调器，可用于弹出一个列表来选择不同的值。第一个布局作为参数提供给 `ArrayAdapter.createFromResource()` 方法，定义了微调器在正常模式下的外观。在图 4-8 的右侧，我们以弹出列表的方式显示微调器，等待用户选择新的值。使用 `setDropDownViewResource()` 方法设置该列表的布局。同样在这个例子中，我们使用 Android 提供的布局来满足这两个需求，所以如果你想检查这些布局的定义，你可以访问 Android `res/layout` 文件夹。当然，您可以为其中任何一个指定您自己的布局定义，以获得您想要的效果。

## 图库控制

`Gallery` 控件是一个可水平滚动的列表控件，总是聚焦在列表的中心。该控件通常在触摸模式下用作照片库。您可以通过 XML 布局或代码实例化一个图库:

```xml
<Gallery
    android:id="@+id/gallery"
    android:layout_width="fill_parent"
    android:layout_height="wrap_content"
/>
```

`Gallery` 控件通常用于显示图像，所以您的适配器很可能是图像专用的。我们将在下一节自定义适配器中向您展示自定义图像适配器。视觉上，一个画廊看起来像图 4-9 。

![9781430246800_Fig04-09.jpg](img/image00861.jpeg)

图 4-9 。展示海牛图像的画廊

### 摘要

在本章中，我们通过以下方式扩展了您对 UI 组件的理解和熟练程度:

*   Android 中可用的主要列表控件

*   如何使用适配器填充列表控件中的数据