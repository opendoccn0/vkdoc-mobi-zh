# 四、使用类

我们将介绍的内容:

*   接口
*   类
*   数据类别
*   访问修饰符
*   对象声明

Kotlin 和 Java 一样，是一种基于类的面向对象的语言。它使用接口和类来定义自定义类型。Kotlin 处理类型的方式与我们在 Java 中处理类型的方式非常相似，但是也有一些地方 Kotlin 会觉得我们不熟悉。在这一章中，我们将探讨这些相似之处和不同之处。

## 接口

与 Java 一样，Kotlin 中接口的基本形式类似于清单 4-1 中的代码。

```kt
interface Fax {
  fun call(number: String) = println("Calling $number")
  fun print(doc: String) = println("Fax:Printing $doc")
  fun answer()
}
```

清单 4-1 `interface Fax`

它仍然使用`interface`关键字，并且它还包含`abstract`函数。Kotlin 接口的显著之处在于，它们可以(1)包含属性,( 2)具有带实现的功能——换句话说，具体的功能。尽管 Java 8 确实允许 Java 中的`default`实现，所以最后一个不再是 Kotlin 独有的，但仍然非常有用，我们将在后面看到。不要太担心接口有属性——你会习惯的。虽然我们不会在这一节讨论属性，但是我们将在后面的一节(类)中讨论它们。为了实现一个接口，Kotlin 使用冒号操作符，如清单 4-2 所示。

<colgroup><col class="tcol1 align-left"> <col class="tcol2 align-left"></colgroup>

| -什么 | 使用冒号操作符，而不是 Java 的`implements`关键字。冒号也用于继承类。 |
| --- | --- |
| ➋ | 我们必须为`answer()`函数提供一个实现，因为它在接口定义中没有实现。另一方面，我们不必为`call()`和`print()`提供实现，因为它们在接口定义中有实现。您可能还注意到，我们在这个函数中使用了`override`关键字。为了向编译器澄清我们不打算隐藏或掩盖接口定义中的`answer()`函数，使用它是必要的。相反，我们打算替换它，这样它就可以是多态的。我们想在这个类中为`answer()`函数提供我们自己的行为。 |

```kt
class MultiFunction : Fax { ➊
  override fun answer () { ➋

  }
}
```

清单 4-2 `class MultiFunction` 实现 `Fax`

你可能想知道为什么 Kotlin 允许我们在`interface`中提供实现。难道`interface`不应该只包含`abstract`函数并将实现留给将实现`interface`的类吗？这样，您就可以在类型之间实施契约。嗯，在 Java 的早期，这正是接口的使用方式；它们纯粹是一种抽象的结构。然而，从 Java 8 开始，您已经可以在`interface`上提供`default`实现。

允许这样做有一些实际的原因。接口上的默认实现将允许我们随着时间的推移来发展接口。想象一下，如果我们今天用成员函数 `a()`，`b()`，`c()` 写`interface Foo`，并且这个发布给其他开发者。将来，如果我们给`interface Foo` 添加函数 `d()`，那么所有使用 `Foo` 的代码现在都将被中断。然而，如果我们为 `d()` 提供一个`default`实现，那么现有的代码就不必中断。这是接口上的函数实现可能有用的用例之一。

### 钻石问题

当一个类继承了两个超类型，并且这两个超类型实现了完全相同的函数或方法时，就会出现“菱形问题”。代码示例见清单 4-3 。

```kt
interface A {
  fun foo() {
    println("A:foo")
  }
}

interface B {
  fun foo() {
    println("B:foo")
  }
}

class Child : A, B {

}
```

清单 4-3 钻石问题

清单 4-3 中显示的代码不会编译，因为不清楚从`Child`类的实例调用函数 `foo()` 时会有什么行为； `foo()` 由`interface` `A` 和 `B` 定义，两个接口都为函数提供默认实现。这就是所谓的“钻石问题”一个类继承自两个超类型，一个行为被定义在一个以上的类型上，这些类型是`class`的来源。在清单 4-3 中，如果我们从`Child`的一个实例中调用 `foo()`，那么它将表现出哪种行为是不明确的——它将打印“A:foo”还是“B:foo”。在 Kotlin 中，解决这个问题的方法是让`Child`类提供冲突函数的实现——在本例中，函数 `foo()`。清单 4-4 给出了解决方案。

```kt
interface A {
  fun foo() {
    println("A:foo")
  }
}

interface B {
  fun foo() {
    println("B:foo")
  }
}

class Child : A, B {
  override fun foo () {
    println("Child:foo")
  }
}

fun main(args: Array<String>) {
  var child: Child = Child()
  child.foo()
}
```

清单 4-4 钻石问题，已解决

### 调用超级行为

像 Java 一样，Kotlin 的函数可以调用其父类型的函数，如果它有实现的话。此外，像在 Java 中一样，Kotlin 使用 `super` 关键字来实现这一点。Kotlin 中的 `super` 关键字与 Java 中的含义相同——它是对`supertype`实例的引用。要调用超类型的函数，你需要三样东西:(super 关键字；(2)包含在一对尖括号中的超类型的名称；以及(3)您想要在超类型上调用的函数的名称。它看起来像下面的代码片段:

```kt
super<NameOfSuperType>.functionName()
```

让我们扩展一下本章前面的传真和多功能示例。

```kt
interface Printable {
  fun print(doc:String) = println("Printer:Printing $doc")
}

interface Fax {
  fun call(number: String) = println("Calling $number")
  fun print(doc: String) = println("Fax:Printing $doc")
  fun answer() = println("answering")
}

class MultiFunction : Printable, Fax {

  override fun print(doc:String)  {
    println(“Multifunction: printing”)
  }
}
```

清单 4-5 `Printable`，`Fax`，和 `MultiFunction`

清单 4-5 显示了之前的传真和多功能示例。我们添加了一个名为 `Printable` 的新接口，它还定义了一个`print()`函数。我们修改后的代码清单显示了从 `Fax` 和新的 `Printable` 接口继承而来的`MultiFunction`类。`MultiFunction`类覆盖`print()`功能；它必须这样做，因为`print()`函数继承自 `Printable` 和 `Fax` 接口，并且在这两个接口上都有默认的实现。

`MultiFunction`中被覆盖的`print()`功能有一个简单的 `println` 语句。为了演示如何调用超类型上的函数，我们将从`MultiFunction`中被覆盖的`print()`内调用两个超类型上的`print()`函数。清单 4-6 向我们展示了如何做到这一点。

```kt
class MultiFunction : Printable, Fax {

  override fun print(doc:String)  {
    super<Fax>.print(doc)
    super<Printable>.print(doc)
    println("Multifunction: printing")
  }
}
```

清单 4-6 `MultiFunction`，调用超类型上的函数

现在，当我们调用`print()`函数时，它将调用`Fax`中的`print()`，然后是`Printable`，最后是`MultiFunction`中被覆盖的`print()`中的任何语句。清单 4-7 显示了这个例子的完整代码。

# 类

使用(1)关键字`class`定义一个类；(2)标识符，这将是它的名称；(3)可选的报头；和(4)任选的主体。清单 4-8 显示了一个基本类。

```kt
class Person() {
}

// Listing 4-8 A basic class in Kotlin
```

类的头部是一对括号。头可能包含参数，但是在这个例子中，它没有任何参数。这对花括号组成了类的主体。头文件和类主体都是可选的，但是我们在书中使用的大多数代码都会包含它们。

要实例化`Person`类，我们可以编写如下代码:

```kt
var person = Person()
```

如果不是因为明显缺少`new`关键字，它看起来很像我们在 Java 中创建对象的方式。类型名(`Person`)后面的一对括号是对*无参数*构造函数(`ctor`)的调用。让我们稍微回顾一下清单 4-8 ，仔细看看类定义的头部。这是少数几个 Kotlin 看起来和感觉上与 Java 有点不同的地方之一。Java 类没有头文件，但是 Kotlin 有。这个头实际上是一个构造函数定义。

## 构造器

Kotlin 类的定义中可以有多个构造函数。这与 Java 没有太大的不同，因为它的类也可以包含多个`ctor`。然而，Kotlin 区分了初级和次级细胞。主`ctor`写在类的头部，就像你在清单 4-8 中看到的那样，而次`ctor`写在主体中。清单 4-9 显示了一个带有主构造函数的类。

<colgroup><col class="tcol1 align-left"> <col class="tcol2 align-left"></colgroup>

| -什么 | 当一个构造函数写在类头上时，就像这样，它是主`ctor`。这种编写`ctor`的方式与我们在清单 4-8 中的例子基本相同，除了清单 4-8 不包含`构造函数`关键字，并且在这里(清单 4-9 ，我们的`ctor`接受一个参数。 |
| --- | --- |
| ➋ | 这是一个成员变量，将保存`_name`的值。 |
| ➌ | 这是一个*初始化器*块，类似于 Java 的*初始化器*。每当创建一个类的实例时，就会执行这个操作。在你的类中可以有不止一个初始化器块，当这种情况发生时，*初始化器*将按照它们在类中被定义的顺序被执行。一个*初始化器*块是一对以关键字`init`为前缀的花括号，当你拥有的唯一构造函数是主构造函数时，你通常会使用它们，因为主构造函数不能包含任何代码(无论是语句还是表达式)。 |
| -你好 | 我们可以访问从初始化器块传递给主`ctor`的参数。 |

```kt
class Person constructor(_name: String) { ➊
  var name:String  ➋
  init {           ➌
    name = _name   ➍
  }
}

// Listing 4-9 Person Class with Primary Constructor
```

当主`ctor`没有(或不需要)注释或可见性修饰符时，我们可以省略`构造函数`关键字，如下所示:

```kt
class Person (_name: String) {
  var name:String
  init {
    name = _name
  }
}
```

我们可以通过在语句中加入`init`块和`name`变量的声明来进一步简化和缩短代码。Kotlin 很聪明。

```kt
class Person (_name: String) {
  var name:String = _name
}
```

构造函数也可以在类体内定义，就像在 Java 中那样。当它们被写成这样时，它们被称为二级构造函数。清单 4-10 显示了一个带有辅助`ctor`的示例代码。

```kt
class Employee {
  var name:String
  constructor(_name: String) {
    name = _name
  }
}

// Listing 4-10 Employee Class, with Secondary Constructor
```

注意，在清单 4-11 中，我们不必使用`init`块，因为`name`成员变量的初始化是在构造函数体中完成的。与主`ctor`不同，辅助`ctor`可以包含代码。

<colgroup><col class="tcol1 align-left"> <col class="tcol2 align-left"></colgroup>

| -什么 | 我们必须初始化我们的成员变量，因为 Kotlin 不能告诉我们正在做什么初始化。 |
| --- | --- |
| ➋ | 二级构造函数需要有`构造函数`关键字。这个`ctor`没有身体；这样写没问题。此外，这个`ctor`调用另一个`ctor`—一个接受两个参数的`ctor`。 |
| ➌ | 为`Employee`类定义了另一个辅助构造函数。这个函数有两个参数:一个名字和一个雇员 id。 |

```kt
class Employee  {
  var name:String = ""    ➊
  var empid:String = ""

  constructor(_name: String) : this(_name, "1001") ➋
  constructor(_name:String, _id: String) {         ➌
    name = _name
    empid = _id
  }
}

// Listing 4-11 class Employee, with Two Secondary Constructors
```

你可以在 Kotlin 中重载你的构造函数，就像我们在 Java 中做的那样，正如你在清单 4-11 中看到的。而且，和在 Java 中一样，我们可以使用`this`关键字调用其他构造函数。Kotlin 中的`this`关键字与 Java 中的相同，它指的是你自己的一个实例——这并不奇怪。不过，请注意，我们是如何使用`this`构造将调用委托给另一个二级构造函数的。您需要使用冒号将`this`调用链接到构造函数定义(参见清单 4-11 的第 2 项)。

虽然 Kotlin 允许我们通过重载在构造函数上进行参数多态性，但这并不是真正惯用的 Kotlin，因为使用 Kotlin 为函数参数提供默认值的能力可以获得相同的结果。参见清单 4-12 中`Employee`类示例的简化版本。

```kt
class Employee (_name:String, _empid:String = "1001")  {
  val name = _name
  val empid = _empid
}

// Listing 4-12 Simplified Employee class
```

清单 4-12 中的代码更短更简洁。此外，通过将构造函数参数移动到主构造函数，它允许我们使用`val`而不是`var`来声明成员变量。在 Kotlin 中，使用不可变变量是一种首选技术，因为它可以减少整体编码错误。如果一个属性的值一开始就是不可变的，那么你不可能意外地改变它。

## 遗产

默认情况下，Kotlin 类是`final`，而 Java 类是“开放的”或非 final。如清单 4-13 所示的代码不会编译，因为`Person`类是`final`。

```kt
class Person {
}

class Employee : Person() {
}

// Listing 4-13 Person and Employee class
```

# Kotlin 中的继承与属性

为了编译我们的代码样本，我们必须显式地告诉 Kotlin 类 `Person` 是 `open` 的，这意味着我们打算让它被扩展或继承（参见清单 4-14）。Kotlin 类的这种默认行为被认为是正确的行为和良好的实践。套用 Joshua Bloch 的《Effective Java》（Addison-Wesley，2008）中的一句话：“为继承设计和文档，否则禁止它。”这实际上意味着所有您不打算扩展或覆盖的类和方法都应该被声明为 `final`。在 Kotlin，这是自动行为。清单 4-14 再次显示了 `Person` 类，但是这一次，它具有 `open` 修饰符，这意味着类 `Person` 可以被扩展。

```kt
open class Person {
}

class Employee : Person() {
}

// Listing 4-14 Person and Employee class
```

将 `final` 作为默认行为的行为不只是针对类；Kotlin 中的成员函数也是如此。当一个函数没有使用 `open` 修饰符时，它就是最终的。

| 标记 | 说明 |
| :--- | :--- |
| ➊ | 函数需要特别标记为 `open`，这样它们就可以被子类型覆盖。 |
| ➋ | 子类型需要用 `override` 关键字来标记函数，以使其具有多态性。IntelliJ 足够聪明，当它感觉到您正在子类型上定义一个函数，而该子类型在父类型上有一个精确的签名，并且没有使用 `override` 关键字时，它会阻止编译发生。 |
| ➌ | 我们可以从这里调用超类行为；这有效地调用了类 `Person` 中的 `talk()` 函数。 |
| ➍ | 我们正在覆盖 `toString()` 函数。这个行为是从 `Person` 类继承来的，而后者又是从 `Any` 类继承来的。您可以将类 `Any` 视为 `java.lang.Object` 的模拟。 |

```kt
open class Person(_name:String) {
  val name = _name

  open fun talk() {  ➊
    println("${this.javaClass.simpleName} talking")
  }
}

class Employee(_name:String, _empid:String = "1001") : Person(_name) {
  val empid = _empid

  override fun talk() { ➋
    super.talk() ➌
    println("Hello")
  }

  override fun toString():String{  ➍
    return "name: $name | id: $empid"
  }
}

// Listing 4-15 Method Overriding
```

你需要记住，当一个函数已经被标记为 `open` 时，它将保持开放，以便被它的直接子类型甚至间接子类型覆盖，除非该函数再次被标记为 `final`。为了说明这一点，让我们考虑清单 4-16。

| 标记 | 说明 |
| :--- | :--- |
| ➊ | `talk()` 函数第一次被标记为 `open`。 |
| ➋ | 我们可以从这里覆盖 `talk()`。 |
| ➌ | 即使类 `Employee` 没有将函数标记为 `open`，我们仍然可以在这里覆盖 `talk()`。函数 `talk()` 在继承层次结构中保持隐式打开，除非它在继承链中的某处被标记为 `final`。 |

```kt
open class Person(_name:String) {
  val name = _name

  open fun talk() { ➊
    println("${this.javaClass.simpleName} talking")
  }
}

open class Employee(_name:String, _empid:String = "1001") : Person(_name) {
  val empid = _empid

   override fun talk() { ➋
    super.talk()
    println("Employee overriding talk()")
  }

  override fun toString():String{
    return "name: $name | id: $empid"
  }
}

class Programmer(_name:String) : Employee(_name) {
  override fun talk() { ➌
    super.talk()
    println("Programmer overriding talk()")
  }
}

// Listing 4-16 class Person, Employee, and Programmer
```

清单 4-17 演示了如何在继承链中再次“关闭”一个函数。

| 标记 | 说明 |
| :--- | :--- |
| ➊ | 在同一行上看到 `final` 和 `override` 关键字确实有点奇怪，但这是完全合法的。这意味着我们正在覆盖函数，同时为了进一步的继承而“关闭”它。该函数中的 `final` 关键字只影响 `Employee` 类的子类型，而不影响 `Employee` 类本身。 |
| ➋ | 这个不会再编译了。 |

```kt
open class Person(_name:String) {
  val name = _name

  open fun talk() {
    println("${this.javaClass.simpleName} talking")
  }
}

open class Employee(_name:String, _empid:String = "1001") : Person(_name) {
  val empid = _empid

   override fun talk() {
    super.talk()
    println("Employee overriding talk()")
  }

  final override fun toString():String{ ➊
    return "name: $name | id: $empid"
  }
}

class Programmer(_name:String) : Employee(_name) {
  override fun talk() { ➋
    super.talk()
    println("Programmer overriding talk()")
  }
}

// Listing 4-17 How to Make a Function Final, Again
```

## 性能

传统上，类或对象中的属性是通过定义成员变量并为其提供访问器方法来创建的。这些方法通常会遵循一些命名约定，其中成员变量的名称会以 `get` 和 `set` 为前缀。

```kt
class Person {
  private String name;

  public String getName() {
    return this.name;
  }
  public void setName(String arg) {
    this.name = arg;
  }

  public static void main(String []args) {
    Person person = new Person();
    person.setName("John Doe");
    System.out.println(person.getName());
  }
}

// Listing 4-18 Person Class in Java with a Single Property
```

清单 4-18 显示了一个简单的 Java 类，它定义了一个名为 `name` 的属性。这是通过定义一个私有的成员变量来实现的，这样对这个状态的访问就只能通过访问器——`getName()` 和 `setName()` 来控制。这种编码在 Java 中是惯用的，因为它没有对属性的本地语言支持。我们仍然可以在 Kotlin 中遵循这种编码风格，但我们不必这样做，因为 Kotlin 有对属性的语言支持。

如果我们用 Kotlin 重写清单 4-18，它看起来会像清单 4-19 中的代码。

# 类定义与属性

| 标记 | 说明 |
| :--- | :--- |
| ➊ | 构造函数接受一个参数。这允许我们在创建时设置对象的名称。 |
| ➋ | 我们可以从这里通过构造函数访问参数。 |
| ➌ | 这看起来像是我们在直接访问 `name` 成员变量，但实际上不是。这实际上调用了 `get` 访问器方法。 |

```kt
class Person(_name:String) { ➊
  val name:String = _name ➋
}

fun main(args: Array<String>) {
  var person = Person("John Smith")
  println(person.name) ➌
}

Listing 4-19 Person class With a Single Property
```

清单 4-19 中的 `Person` 类定义可以进一步简化为清单 4-20 中的定义。

## 简化类定义

```kt
class Person(val name:String)

fun main(args: Array<String>) {
  var person = Person("John Smith")
  println(person.name)
}

Listing 4-20 Simplified Person class
```

这里的代码是用 Kotlin 定义属性的最简洁的方式。也被认为是惯用的。请注意我们在代码中所做的更改：

1.  主构造函数中的参数现在有了一个 `val` 声明。这实际上使构造函数参数成为一个属性。我们本可以使用 `var`，它也会同样有效。
2.  我们不再需要区分构造函数参数中的标识符和成员变量；因此，我们删除了 `_name` 变量中的前导下划线。
3.  我们可以放弃整个类体，因为我们不再需要它了。类体只包含将构造函数参数的值传递给成员变量的代码。由于 Kotlin 将自动为构造函数参数定义一个支持字段，我们不必在类体中做任何事情。

清单 4-20 中的代码展示了在 Kotlin 中定义数据对象的最基本的方法（Java 程序员称之为 POJOs 或普通 Java 对象）。通过简单地在主构造函数参数中使用 `val` 或 `var`，我们可以用适当的赋值函数方法自动定义属性。然而，在某些情况下，您仍然需要对这些属性的“获取”和“设置”过程进行更多的控制。Kotlin 也允许我们这样做。

我们可以通过执行以下操作来接管“获取”和“设置”的自动过程：

1.  在类体中声明属性，而不是在主构造函数中。
2.  在类体中提供 `getter` 和 `setter` 方法。

声明属性的完整语法如下：

```kt
var <property name>:[<property type>][=<initializer>]
  [<getter>]
  [<setter>]
```

## 自定义访问器方法

清单 4-21 展示了定制访问器方法的一些基本用法。

| 标记 | 说明 |
| :--- | :--- |
| ➊ | 我们在类体内声明并定义了*属性*，而不是在主构造函数中将其作为参数捕获。我们首先将其初始化为一个空字符串。 |
| ➋ | `get()` 的语法看起来很像定义*函数*的语法，除了我们没有在它前面写 `fun` 关键字。 |
| ➌ | 这是您编写自定义代码的地方。每当有人试图访问 `name` 属性时，就会执行该语句。 |
| ➍ | `field` 关键字是一个特殊的关键字。它指的是*支持字段*，当我们定义一个名为 `name` 的属性时，Kotlin 会自动提供这个字段。`name` 成员变量不是简单变量；Kotlin 为它创建了一个自动的*支持字段*，但是我们不能直接访问那个变量。然而，我们可以通过 `field` 关键字来访问它，就像我们在这里所做的那样。 |
| ➎ | `value` 参数对应于创建 `Employee` 对象后将分配给该属性的值（参见项目符号 ➐）。 |
| ➏ | 在我们执行了自定义逻辑之后，我们现在可以设置字段的值。 |
| ➐ | 这将触发我们的 `set` 访问器逻辑，参见 ➎。 |
| ➑ | 这将触发我们的 `get` 访问器逻辑，参见 ➋。 |

```kt
class Employee {
  var name: String = ""   ➊
    get() {  ➋
      Log("Getting lastname") ➌
      return field  ➍
    }
    set(value) {  ➎
      Log("Setting value of lastname")
      field = value ➏
    }
}

fun Log(msg:String) {
  println(msg)
}

fun main(args: Array<String>) {
  var emp = Employee()
  emp.name = "John Doe"  ➐
  println(emp.name) ➑
}

Listing 4-21 Custom Accessor Methods
```

您可能想知道为什么我们在 `getter` 和 `setter` 方法中使用 `field` 关键字。为什么我们不能像在 Java 中那样编写访问器方法呢（参见清单 4-22）？这是为属性编写 `getter` 和 `setter` 代码的错误方式。

| 标记 | 说明 |
| :--- | :--- |
| ➊ | 这会导致递归调用，最终会抛出 `StackOverflowError`。 |
| ➋ | 这个也会。 |

```kt
class Employee {
  var name: String = ""
    get() {
      Log("Getting lastname")
      return this.name        ➊
    }
    set(value) {
      Log("Setting value of lastname")
      this.name = value  ➋
    }
}
```

在清单 4-22 中，表达式 `this.name` 并不真正访问成员变量 `name`。相反，当您为类定义属性时，它调用 Kotlin 自动提供的默认访问器方法。因此，从访问函数内部调用 `this.name` 将导致递归调用的混乱，最终运行时将抛出一个 `StackOverflowError`。为了防止这种情况发生，当从访问器函数中引用属性名的*后台字段*时，应该使用 `field` 关键字。

## 数据类别

当 POJOs 被创建时，有时它们会被存储在集合中（例如，`ArrayList`，`HashMap`，`HashSet` 等）。为了正确利用这些 POJOs，在 Java 中，我们需要覆盖 `equals()`、`hashCode()` 和 `toString()` 方法。请记住，在 Java 中，当它们存储在集合中时，我们可以正确地使用它们——特别是对 `hashCode` 敏感的集合。

在上一节中，我们已经看到了在 Kotlin 中创建 POJOs 的模拟是多么容易。我们可以简单地在类中定义属性，这样就可以了。对于简单的用例，我们在上一节中创建的数据对象应该足够好了。但是当您需要做一些事情，比如在集合中存储值对象，或者比较对象之间的内容是否相等时，您会发现有属性的类是不够的。为了在集合对象中正确地利用值对象，我们需要能够可靠地比较对象。在 Java 中，我们通过覆盖 `java.lang.Object` 的一些方法来解决这类问题，即 `equals()` 和 `hashCode()` 方法。当我们进行对象比较时，这些方法是关键。

```kt
class Employee(val name:String)

fun main(args: Array<String>) {

  val e1 = Employee("John Doe")
  val e2 = Employee("John Doe")

  println(e1 == e2) // output is false
}

Listing 4-22 Comparing Two Employee Objects
```

记住，在 Kotlin 中，`==` 操作符实际上调用被比较的操作数的 `equals()` 函数——由于 Kotlin 中的所有东西都是对象，它们都有 `equals()` 函数，因为它是从父类型 `Any` 继承的。如果我们让 `Employee` 类像清单 4-22 中那样，它将使用来自类 `Any` 的 `equals()` 函数的实现，并且它不知道如何比较 `Employee` 对象。为了解决这个问题，我们可以重写 `equals()` 方法，并提供一个关于如何比较 `Employee` 对象的实现。

### 注意

像 Java 一样，Kotlin 遵循单根类继承。如果我们不在类定义中指定一个超类，这个类将隐式地扩展 `Any`。这个类是 Kotlin 中所有不可空类型的超类型。

要修复清单 4-22 中的代码，我们通常必须覆盖清单 4-23 中所示的 `equals()` 和 `hashCode()` 函数。

<colgroup><col class="tcol1 align-left"> <col class="tcol2 align-left"></colgroup>

| -什么 | 类中的 `equals()` 函数任意被打开，我们可以覆盖它。 |
| --- | --- |
| ➋ | 我们首先检查是否将一个雇员对象与另一个雇员对象进行比较。`is` 关键字执行两个功能：(1)它检查 `obj` 是否确实是 `Employee` 的实例，以及(2)它自动将 `obj` 转换为 `Employee` 对象。 |
| ➌ | `Obj` 被自动转换成一个雇员对象。`is` 关键词已经做到了。现在，我们可以安全地比较两个对象的 `name` 成员变量了。 |
| -你好 | 如果您打算将该对象存储在哈希代码比较很重要的集合中（例如，`HashSet`、`HashMap` 等），通常需要覆盖 `hashCode()` 函数。对于我们的小例子，这是不必要的。但是，无论何时重写 `equals()` 函数，重写 `hashCode()` 函数都是一个好习惯。 |
| ➎ | 调用雇员对象的 `toString()` 函数。在父类型 `Any` 上可以找到 `toString()` 函数。`toString()` 的默认实现给了我们一个类似“Employee@ae805cc4”的输出。 |
| ➏ | 现在，这个打印“真”。 |

```kt
import java.util.*

class Employee(val name:String){
  override fun equals(obj:Any?):Boolean { ➊
    var retval = false
    if(obj is Employee) { ➋
      retval  = name == obj.name ➌
    }
    return retval
  }
  override fun hashCode(): Int { ➍
    return Objects.hash(name)
  }
}

fun main(args: Array<String>) {

  val e1 = Employee("John Doe")
  val e2 = Employee("John Doe")

  println(e1)          ➎
  println(e1 == e2)    ➏
}

Listing 4-23Overriding the hashCode() and equals() Functions
```

这种编码实践在 Java 中非常常见，因此，相当多的 IDE 都具有生成 `toString()`、`equals()` 和 `hashCode()` 样板代码的能力。虽然我们仍然可以在 Kotlin 做这些事情，但我们没有必要这样做。在 Kotlin 中，我们需要做的唯一一件事就是让 `Employee` 成为一个数据类。清单 4-24 向我们展示了如何操作。

<colgroup><col class="tcol1 align-left"> <col class="tcol2 align-left"></colgroup>

| -什么 | 要使 Kotlin 中的任何类成为数据类，只需在类声明中使用关键字 `data`。 |
| --- | --- |
| ➋ | 我们得到了一个额外的好处，数据类的输出更好。这个现在打印“雇员(姓名=John Doe)”。 |
| ➌ | 另外，`equals()` 比较返回 true。 |

```kt
data class Employee(val name:String) ➊

fun main(args: Array<String>) {
  val e1 = Employee("John Doe")
  val e2 = Employee("John Doe")

  println(e1)       ➋
  println(e1 == e2) ➌
}

Listing 4-24Employee Data Class
```

## 可见性修改器

Kotlin 使用与 Java 几乎相同的关键字来控制可见性。关键字 `public`、`private` 和 `protected` 在 Kotlin 中的意思和在 Java 中完全一样。但是，缺省可见性是区别所在。在 Kotlin 中，无论何时省略可见性修饰符，默认可见性都是 `public`。

```kt
class Foo {
  var bar:String = ""
  fun doSomething() {

  }
}

Listing 4-25Class Foo
```

在清单 4-25 中，`Foo` 类及其成员是公开可见的。如果你想改变可见性，你必须显式声明。相比之下，Java 的默认可见性是包私有，这意味着它只对同一个包中的类可用。Kotlin 没有包-私有等价，因为 Kotlin 不使用包来管理可见性。Kotlin 中的包只是一种组织文件和防止名称冲突的方法。

代替 Java 的 package-private，Kotlin 引入了 `internal` 关键字，这意味着它在模块中是可见的。模块只是文件的集合，它可以是(1)一个 IntelliJ 模块或项目；(2)一个 Eclipse 项目；(3)一个 Maven 项目；或者(4)一个 Gradle 项目。为了演示一些可见性修改器的运行，请参见清单 4-26。

<colgroup><col class="tcol1 align-left"> <col class="tcol2 align-left"></colgroup>

| -什么 | 类 `Foo` 被标记为 `internal`，这使得它只在同一个模块中的类和顶级函数中可见，并且它们的可见性也被标记为 `internal`。 |
| --- | --- |
| ➋ | 这是一个错误。扩展函数被标记为 `public`，但是函数(`Foo`)的接收者被标记为 `internal`。类 `Foo` 比扩展函数更不可见；因此 Kotlin 不允许我们。 |
| ➌ | 对该类是私有的，因此我们无法从这里访问它。 |
| -你好 | 受到保护，我们无法从这里到达。 |

```kt
internal open class Foo {  ➊
  private fun boo() = println("boo")
  protected fun doo() = println("doo")
}

fun Foo.bar() { ➋
  boo() ➌
  doo() ➍
}

fun main(args: Array<String>) {
  var fu = Foo()
  fu.bar()
}

Listing 4-26Demonstrating Visibility Modifiers
```

为了让清单 4-26 顺利运行，我们需要修复可见性错误。清单 4-27 显示了解决方案。

```kt
internal open class Foo {
  internal fun boo() = println("boo")
  internal fun doo() = println("doo")
}

internal fun Foo.bar() {
  boo()
  doo()
}

fun main(args: Array<String>) {
  var fu = Foo()
  fu.bar()
}

Listing 4-27class Foo, Corrected Visibility Errors
```

## 访问修饰符

Kotlin 的访问修饰符是 `final`、`open`、`abstract` 和 `override`。它们影响遗传。我们已经在本章前面使用了 `final`、`open` 和 `override`，所以我们唯一没有使用的关键字是 `abstract`。`abstract` 关键字在 Kotlin 中的含义与在 Java 中的含义相同。它适用于类和函数。

当你将一个类标记为抽象时，它也变成了隐式开放，所以你不需要使用 `open` 修饰符，这就变得多余了。接口不需要声明为抽象和开放，因为它们已经是隐式的了，抽象和开放。

## 对象声明

Java 的 `static` 关键字没有在 Kotlin 的关键字列表中出现。在 Kotlin 没有静态对等；取而代之的是，Kotlin 引入了 `object` 和 `companion` 关键字。

`object` 关键字允许我们同时定义一个类和它的实例。更具体地说，它只定义了该类的一个实例，这使得这个关键字成为在 Kotlin 中定义单例的好方法。清单 4-28 显示了 `object` 关键字的基本用法。

```kt
object Util {
  fun foo() = println("foo")
}

fun main(args: Array<String>) {
  Util.foo() // prints "foo"
}

Listing 4-28Using the Object Keyword to Define a Singleton
```

我们用`对象`关键字代替`类`关键字。这实际上是定义类并创建它的一个实例。为了调用这个对象中定义的函数，我们给点加上前缀`.`加上对象的名称——非常类似于我们在 Java 中调用静态方法的方式。

对象声明可以包含您可以在类中编写的大部分内容，比如初始化器、属性、函数和成员变量。唯一不能写在对象声明中的是构造函数。这样做的原因是因为你不需要构造函数。对象声明已经在定义时创建了一个实例，因此不需要构造函数。清单 4-29 显示了对象声明的一些基本用法和定义。

```kt
object Util {
  var name = ""
    set(value) {
      field = value
    }

  init {
    println("Initializing Util")
  }

  fun foo() = println(name)
}

fun main(args: Array<String>) {
  Util.name = "Bar"
  Util.foo() // prints "Bar"
}

Listing 4-29Initializers, Properties, Functions, and Member Variables in Object Declarations
```

## 章节总结

*   Kotlin 接口与 Java 的接口几乎相似，只是你可以在接口中声明属性，尽管它们仍然不允许有后台字段。像 Java 8 一样，Kotlin 接口可以有默认的实现。

*   Kotlin 类的定义与 Java 类略有不同。默认情况下，类是 final 和 public。

*   Kotlin 有两种构造函数:可以定义主构造函数和次构造函数。主构造函数是创建简单值对象的好方法。然而，要创建真正有用的值对象，Kotlin 的数据类是一个很好的方法。

*   Kotlin 拥有与 Java 几乎相同的控制可见性的机制，除了 Kotlin 用`内部`关键字替换了 Java 的`包私有`。

在下一章，我们将涉足函数式编程的世界。