# 十八、并行工作：多线程

现代计算机和现代智能手机有几个能够并行工作的 CPU。你可能会想到几个应用同时运行，但是并发性并不简单；你可以让几个“演员”在一个应用中并行工作，显著加快程序的执行速度。我故意说“演员”，因为简单地说几个 CPU 并行工作只涵盖了故事的一部分。事实上，软件开发人员更喜欢把`线程`看作是潜在的可以彼此独立运行的程序序列。哪个 CPU 实际运行一个线程是留给操作系统管理的进程调度。我们采用线程概念，并从操作系统进程处理和硬件执行内部抽象出来。

在一个应用中，几个线程同时运行通常被称为`多线程`。多年来，多线程一直是 Java 的重要组成部分，您可以在包`java.lang`和`java.util.concurrent`以及子包中找到 Java 的相关接口和类。这些也包含在 Kotlin for Android 中。然而，Kotlin 对多线程有自己的想法，并引入了一种叫做`协程`的技术。你可以使用这两种特性，在这一章中我们将讨论这两种特性。

## Java 方式的基本多线程

无需任何进一步的准备，当你启动一个 Kotlin(或 Java)应用时，程序就会在`主`线程中运行。但是，您可以在主线程运行的同时定义并启动其他线程。

### 注意

在 Android 开发环境中，Kotlin 可以自动使用 Java 多线程类。

Java 中最重要的多线程相关类是`java.util.Thread`。您可以使用它的构造函数创建一个线程，但是 Kotlin 有一个简化线程创建的函数:`thread()`。它的概要是这样的:

```kt
fun thread(
    start: Boolean = true,
    isDaemon: Boolean = false,
    contextClassLoader: ClassLoader? = null,
    name: String? = null,
    priority: Int = -1,
    block: () -> Unit
)
```

例如，您可以按如下方式使用它:

```kt
val thr:Thread = thread(start = true) {
    ... do something ...
}
```

`thread()`函数使用以下特征创建一个`Thread`:

*   如果没有显式地指定`start`参数来读取`false`，那么`Thread.start()`函数会在线程创建后立即被调用。

*   如果将`isDaemon`设置为`true`，当主线程完成工作时，正在运行的线程不会阻止运行时引擎关闭。然而，在 Android 环境中，当系统决定关闭或暂停一个应用时，非守护化线程不会使应用继续活跃，所以这个标志对 Android 没有明显的影响。

*   如果您希望线程使用不同于系统类装入器的类装入器，那么指定一个单独的类装入器是一项高级功能。在本书中，我们不讨论类加载问题；通常，在 Android 环境中，您可以安全地忽略类加载问题。

*   如果出现问题，为线程指定单独的名称有助于故障排除。线程的名称可以显示在日志文件中。

*   指定优先级给了系统一个提示，告诉它一个线程相对于其他线程应该如何优先。数值范围从`Thread.MIN_PRIORITY`到`Thread.MAX_PRIORITY`。默认值为`Thread.NORM_PRIORITY`。对于您的第一次实验，您不必关心这个值。

*   `block`包含线程运行时执行的语句。无论`block`做什么，运行多长时间，`thread()`函数总是立即退出。

Android 应用最基本的线程示例可能是这样的(请记住，作为最后一个调用参数的函数可以放在括号外):

```kt
// inside an activity:
override fun onCreate(savedInstanceState: Bundle?) {
    ...
    thread {
        while(true) {
            Thread.sleep(1000L)
             Log.e("LOG", Date().toString())
        }
    }
}
```

对于您的实验，您可以使用我们在前面章节中开发的`NumberGuess`示例应用。这个线程开始一个无限循环(`while( true ){ }`)，每次迭代休眠 1000 毫秒，然后将当前日期和时间写入日志控制台。`thread()`函数返回`Thread`实例，所以如果我们以后需要用线程做更多的事情，我们也可以写

```kt
val thr:Thread = thread {
    while(true) {
        Thread.sleep(1000L)
        Log.e("LOG", Date().toString())
    }
}
```

由于缺省值`start = true`，线程立即在后台开始工作。然而，如果你想自己开始线程，你写

```kt
val thr = thread(start = false) {
    while(true) {
        Thread.sleep(1000L)
        Log.e("LOG", Date().toString())
    }
}
...
thr.start()
```

到目前为止，这听起来很容易，不是吗？不过，我们在本书后面的章节中讨论多线程是有原因的。考虑以下示例:

```kt
val l = mutableListOf(1,2,3)
var i = 0
thread {
    while(true) {
        Thread.sleep(10L)
        i++
        if(i % 2 == 0) { l.add(i) }
              else { l.remove(l.first()) }
    }
}
thread {
    while(true) {
        Thread.sleep(1000L)
        Log.e("LOG", l.joinToString())
    }
}
```

这里我们让一个线程每 10 毫秒改变一个列表，另一个线程将列表打印到日志控制台。

一旦你开始这样做，在你的应用崩溃之前应该不会超过几毫秒。发生了什么事？日志上写着(缩写):

```kt
2018-12-29 09:40:52.570 14961-14983/
      android.kotlin.book.numberguess
      E/AndroidRuntime: FATAL EXCEPTION: Thread-5
    Process: android.kotlin.book.numberguess, PID: 14961
    java.util.ConcurrentModificationException
        at java.util.ArrayList$Itr.next(...)
        at ...CollectionsKt.joinTo(...)
        at ...CollectionsKt.joinToString(...)
        at ...CollectionsKt.joinToString...
        at ...MainActivity$onCreate$2.invoke...
        at ...MainActivity$onCreate$2.invoke...
        at ...ThreadsKt....run()
```

重要的部分是在`java.util.ConcurrentModificationException`和`java.util.ArrayList$Itr.next(...)`的两条线。后者表示当我们遍历列表时发生了一些事情。这个迭代需要为`joinToString()`函数构造字符串。主要线索来自异常名:

```kt
ConcurrentModificationException
```

它基本上是说，当另一个线程修改一个列表时，我们正在遍历它，这就是问题所在:如果我们让几个线程同时修改一个列表的结构并遍历它，我们就会有一个列表数据不一致的问题。

当我们谈论多线程时，出现的另一个问题是我们需要找到一种聪明的方法来同步线程。例如，一个线程需要等待另一个线程完成一些工作，然后才能开始运行。

这两个问题——数据一致性和同步——使多线程成为一种艺术，直到现在还没有找到最终的通用解决方案。这就是为什么，关于多线程，新的想法不断诞生，几种方法同时存在，所有这些方法相对于其他方法都有各自的优点和缺点。

在讨论 Java 和 Kotlin 遵循的高级方法之前，我们先完成对 Java 的基本多线程解决方案的研究，这样我们就对问题领域有了一个了解。如果我们再次考虑并发修改异常的例子，如果我们能够避免多个线程同时在一个共享列表上工作，不是更好吗？这是可能的，我们可以这样做的方法是将相关的代码示例包装在`synchronized(){ }`块中，如下所示:

```markdown
# Kotlin 多线程基础

```kt
val l = mutableListOf(1,2,3)
var i = 0
thread {
    while(true) {
        Thread.sleep(10L)
        i++
        synchronized(l) {
          if(i % 2 == 0) { l.add(i) }
                else { l.remove(l.first()) }
        }
    }
}
thread {
    while(true) {
        Thread.sleep(1000L)
        synchronized(l) {
          Log.e("LOG", l.joinToString())
        }
    }
}
```

在这里，所有访问列表的线程中的`synchronized(l)`块确保当另一个线程在同一列表的任何其他`synchronized`块中时，没有访问列表的线程可以进入`synchronized`中的代码。相反，最先到达的线程让所有其他线程等待，直到它完成了它的`synchronized`块。

也可以向`synchronized`指令添加更多参数。只是用逗号分隔的列表，如

```kt
synchronized(l1, l2) {
    ...
}
```

其中同步确保让多个线程在`l1`和`l2`上工作是安全的。

我们仍然需要一种方法让一个线程等待另一个线程完成它的工作。为此目的，`join`指令存在。假设您想要实现以下目标:

```kt
val l = mutableListOf(1,2,3)
var i = 0
val thr1 = thread {
    for(i in 1..100) {
        l.add(i)
        Thread.sleep(10)
    }
}
thread {
    // Here we want to wait until thread thr1 is done.
    // How can this be achieved?
    ...
    Log.e("LOG", l.joinToString())
}
```

现在，告诉第二个线程显式地等待线程`thr1`通过`thr1.join()`完成它的工作:

```kt
val l = mutableListOf(1,2,3)
var i = 0
val thr1 = thread {
    ...
}
thread {
    thr1.join()
    Log.e("LOG", l.joinToString())
}
```

现在，`thr1.join()`之后的指令仅在线程`thr1`完成其工作后开始。

表 18-1 中列出了这些关键字和函数，以及 Java 方式的基本多线程的更有趣的函数和构造。

表 18-1

Java 方式的基本多线程

| 构造/功能 | 描述 |
| --- | --- |
| `thread(...)` | 创建并可能启动一个线程。参数包括:`start`:施工后立即开始螺纹。默认:`true`。`isDaemon`:如果`true`，当主线程完成其工作时，正在运行的线程不会阻止运行时引擎关闭。在 Android 中没有影响。默认:`false`。`contextClassLoader`:指定不同的类加载器。默认为`null`，表示系统类加载器。对于 Android，你通常使用默认设置。`name`:线程的名称。显示在日志文件中。默认:使用带有连续编号的默认字符串。`priority`:指定一个优先级给系统一个提示，告诉它一个线程相对于其他线程的优先级。可能值:在`Thread.MIN_PRIORITY`和`Thread.MAX_PRIORITY`之间，默认为`Thread.NORM_PRIORITY`。`block`:包含线程的代码。如果你不需要任何特殊的参数，你只需要写`thread { [thread_code] }`。 |
| `synchronized( object1, object2, ...) { }` | 只有当当前没有其他线程在参数列表中至少有一个相同对象的`synchronized`块中执行时，才会进入`{ }`块。否则，线程将处于等待状态，直到其他相关的`synchronized`模块完成它们的工作。 |
| `Thread.sleep(millis: Long)` | 让当前线程等待指定的毫秒数。可以被中断，在这种情况下，语句立即终止，并抛出一个`InterruptedException`。 |
| `Thread.sleep(millis: Long, nanos:Int)` | 与`Thread.sleep(Long)`相同，但使该功能额外休眠`nanos`纳秒。 |
| `thread.join()` | 让当前线程等待，直到线程`thread`完成其工作。 |
| `thread.interrupt()` | 当前线程中断线程`thread`。被中断的线程被终止并抛出一个`InterruptedException`。被中断的线程必须支持中断。它通过调用像`Thread.sleep()`这样的可中断方法或者通过定期检查自己的`Thread.interrupted`标志来查看它是否应该退出。 |
| `@Volatile var varName = ...` | 仅适用于类或对象属性。将支持字段(属性后面的数据)标记为`volatile`。运行时引擎(Java 虚拟机)确保 volatile 变量的更新立即传达给所有线程。否则在这种情况下线程间的状态可能会不一致。与`synchronized`块相比，性能开销更小。 |
| `Any.wait()` | 仅从`synchronized`块内部。挂起同步，以便其他线程可以继续工作。同时，它让这个线程等待一段不确定的时间，直到`notify()`或`notifyAll()`被调用。 |
| `Any.wait( timeout:Long )` | 与`wait()`相同，但最多等待指定的毫秒数。 |
| `Any.wait( timeout:Long, nanos:Int )` | 与`wait()`相同，但最多等待指定的毫秒和纳秒数。 |
| `Any.notify()` | 仅从`synchronized`块内部。唤醒一个正在等待的线程。一旦当前线程离开它的`synchronized`块，等待线程就开始工作。 |
| `Any.notifyAll()` | 仅从`synchronized`块内部。唤醒所有等待的线程。一旦当前线程离开它的`synchronized`块，等待线程就开始工作。 |

对于类`java.lang.Thread`的所有其他函数，请参考 API 文档。

## Java 方式的高级多线程

将`synchronized`块和`join`函数分散在你的代码中会带来几个问题:首先，它使你的代码难以理解；对于重要的程序来说，理解多线程状态处理绝非易事。第二，拥有几个线程和`synchronized`块可能会导致死锁:一些线程 A 等待线程 B，而线程 B 正在等待线程 A。第三，编写太多的`join`函数来收集线程的计算结果可能会导致太多的线程只是等待，从而削弱多线程的优势。第四，使用`synchronized`块进行任何集合处理也可能导致太多线程等待。

在 Java 发展历史的某个时刻，引入了高级的多线程结构，即`java.util.concurrent`包和子包中的接口和类。在本节中，我们并不要求完整，而是涵盖了其中的一些构造，因为它们也包含在 Kotlin 中，您可以根据自己的意愿任意使用它们。

### 特殊并发集合

仅仅为了适当的并发可访问性，或者为了*线程安全*，而将任何列表或集合访问封装到`synchronized`块中，会给人一种不满意的感觉。如果集合和地图对您的应用很重要，那么考虑多线程似乎不值得。幸运的是，`java.util.concurrency`包包含一些列表、集合和映射实现，有助于避免将所有东西都放入`synchronized`块中。

*   `CopyOnWriteArrayList`:一个列表实现，其中任何变异操作都发生在完整列表的一个新副本上。同时，任何迭代都精确地使用迭代器创建时的列表状态，所以不会发生`ConcurrentModificationException`。复制完整的列表代价很高，所以这种实现通常只在读操作远远多于写操作的情况下有用。然而，在这种情况下，线程安全不需要`synchronized`块。

*   `CopyOnWriteArraySet`:集合实现，其中任何变异操作都发生在完整集合的新副本上。我们之前针对`CopyOnWriteArrayList`所说的也适用于`CopyOnWriteArraySet`实例。
```

*   `ConcurrentLinkedDeque`：线程安全的`Deque`，其中迭代操作是*弱一致的*，这意味着读取元素反映了迭代器创建时或创建后某个时间点的队列状态。没有`ConcurrentModificationException`会被抛出。

*   `ConcurrentLinkedQueue`：线程安全的`Queue`实现。前面针对`ConcurrentLinkedDeque`所做的关于线程安全的讨论也适用于这个类。不会抛出`ConcurrentModificationException`。

*   `ConcurrentSkipListSet`：线程安全的`Set`实现。迭代操作是*弱一致的*，意味着读元素反映了集合在迭代器创建时或创建后的状态。没有`ConcurrentModificationException`会被抛出。除了 API 文档建议的类型规范，元素必须实现`Comparable`接口。

*   `ConcurrentSkipListMap`：线程安全的`Map`实现。迭代操作是*弱一致的*，这意味着读取元素反映了迭代器创建时或创建后某个时刻的映射状态。没有`ConcurrentModificationException`会被抛出。除了 API 文档建议的类型规范，这些键必须实现`Comparable`接口。

### 锁

在本章前面的“Java 方式的基本多线程”一节中，我们了解到`synchronized`块确保不同的线程不能同时处理不同的程序部分：

```kt
val obj = ...
thread {
    synchronized(obj) {
      ... synchronized code
    }
}
```

这样的`synchronized`块是一个语言构造；然而，我们可以通过使用如下的`lock`对象以更加面向对象的方式实现同样的事情：

```kt
import java.util.concurrent.lock.*
...
val lock:Lock = ...
...
lock.lock()
try {
      ... synchronized code
} finally {
    lock.unlock()
}
```

更准确地说，`synchronized`在所谓的*重入锁*中有它的对等物，相应的锁类相应地读为`ReentrantLock`。因此，在前面的代码中，我们将使用

```kt
val lock:Lock = ReentrantLock()
```

作为一个`Lock`实现。

名称*重入锁*来自锁被同一个线程多次获取的能力，因此当线程已经通过`lock.lock()`获取锁并试图在`unlock()`发生之前再次获取同一个锁时，它不会陷入等待状态。

与`synchronized`相比，`Lock`有更多的选择。例如，使用`Lock`可以避免在当前线程最近进入*中断*状态时试图锁定，或者在等待锁定时试图锁定。这可以通过写作来实现

```kt
val lock:Lock = ReentrantLock()
...
try {
    lock.lockInterruptibly()
} catch(e: InterruptedException) {
    ... do things if we were interrupted
    return
}

try {
      ... synchronized code
} finally {
    lock.unlock()
}
```

您还可以首先检查锁，看它是现在被获取还是在实际被获取之前的一段时间内被获取。相应的代码如下所示

```kt
val lock:Lock = ReentrantLock()
...
if(lock.tryLock()) {
    try {
        ... synchronized code
    } finally {
        lock.unlock()
    }
} else {
    ... no lock acquired
    ... do other things
}
```

或者在等待特定时间量的变体中：

```kt
...
if(lock.tryLock(time:Long, unit:TimeUnit)) {
    // lock was acquired within that time span
    ...
} else {
    ...
}
```

一个不同的锁接口叫做`ReadWriteLock`。与普通的`Lock`相比，它能够区分读写操作。在几个线程能够以只读方式使用变量而没有任何问题的情况下，这可能是有帮助的，而写操作必须阻止读操作，此外还必须被限制到单个线程。相应的实现读作`ReentrantReadWriteLock`。它的使用细节可以在 API 文档中找到。

### 原子变量类型

考虑以下示例：

```kt
class Counter {
    var c = 0
    fun increment() { c++ }
    fun decrement() { c-- }
}
```

因为运行时引擎（Java 虚拟机 JVM）在内部将`c++`分解为（1）获取`c`的值，（2）增加我们刚刚检索到的值，以及（3）将更改后的值写回到`c`，所以可能会发生以下情况：

```kt
Thread-A calls increment
Thread-B calls decrement
Thread-A retrieves c
Thread-B retrieves c
Thread-A increments its version of c
Thread-A updates c, c is now +1
Thread-B decrements its version of c
Thread-B updates c, c is now -1
```

线程 A 的工作因此完全丢失了。这种效应通常被称为*线程干涉*。

我们在上一节中看到，通过`synchronized`进行同步有助于：

```kt
class Counter {
    var c = 0
    fun increment() { synchronized(c){ c++ } }
    fun decrement() { synchronized(c){ c-- } }
}
```

凭借`synchronized`对`c`的更新现在不再受其他线程的影响。然而，我们可能有不同的解决方案。如果我们有一个以原子方式处理修改和检索的变量类型，并且没有其他线程干扰和破坏一致性的机会，我们可以减少 ?? 带来的开销。这样的原子数据类型确实存在，它们被称为`AtomicInteger`、`AtomicLong`和`AtomicBoolean`。都是来自`java.util.concurrent.atomic`包。

使用一个`AtomicInteger`我们可以去掉`synchronized`块。对于`Counter`类的解决方案将如下所示：

```kt
import java.util.concurrent.atomic.*
...
class Counter {
    var c:AtomicInteger = AtomicInteger(0)
    fun increment() { c.incrementAndGet() }
    fun decrement() { c.decrementAndGet() }
}
```

### 注意

包`java.util.concurrent.atomic`有一些特殊用例的原子类型。如果你有兴趣的话，可以看看文档。

### 执行器、Future和Callable

在`java.util.concurrent`包中，你会发现一些在更高层次上处理多线程的接口和类。下面的列表显示了对高级多线程很重要的主要接口和类。

*   `Callable`

    这是可以被另一个线程调用并返回结果的东西。

*   `Runnable`

    这个不在`java.util.concurrent`包里，在`java.lang`包里。它是可以被调用的东西，可能被另一个线程调用。不返回任何结果。

*   `Executors`

    这是一个重要的实用程序类，用于获取`ExecutorService`和`ScheduledExecutorService`实现。

*   `ExecutorService`

    这是一个对象接口，允许调用`Runnable`或`Callable`并收集它们的结果。

*   `ScheduledExecutorService`

    这是一个对象接口，允许调用`Runnable`或`Callable`并收集它们的结果。调用在一段延迟之后发生，或者以重复的方式发生。

*   `Future`

    这是一个可以用来从`Callable`获取结果的对象。

*   `ScheduledFuture`

    这是一个可以用来从提交给`ScheduledExecutorService`的`Callable`中获取结果的对象。

这些接口和类的主要使用模式如下：

1.  从单例对象`Executors`中使用一个以`new`开始的函数来获得一个`ExecutorService`或`ScheduledExecutorService`。将其保存在属性中；出于我们的目的，我们称之为`srvc`或`schedSrvc`。

2.  对于需要同时完成的注册任务，对于`srvc`使用以`invoke`或`submit`开头的任何功能，对于`schedSrvc`使用以`schedule`开头的任何功能。

3.  等待终止，由来自`ExecutorService`或`ScheduledExecutorService`的合适函数发出信号，或者由您在上一步骤中可能收到的`Future`或`ScheduledFuture`发出信号。

如您所见，这些接口、类和函数主要编排线程及其计算结果。他们不控制共享数据的使用；为此，您需要遵循前面几节中介绍的技术。

作为一个例子，我们开发了一个计算π的多线程程序。想法很简单:从`[0; 1]×[0; 1]`平面获得一对随机数。计算到原点的距离，并计算距离小于`1.0`和距离大于等于`1.0`的点的数量。称所有点的个数`n`和四分之一单位圆内的点数`p`。因为一个`[0; 1] × [0; 1]`平面的面积是`1.0`，但四分之一单位圆内区域的面积是π `/4`，所以我们有![$$ \frac{p}{n} $$](img/476388_1_En_18_Chapter_TeX_IEq1.png) `=` π `/4`或π `= 4 ·` ![$$ \frac{p}{n} $$](img/476388_1_En_18_Chapter_TeX_IEq2.png)(见图 18-1 )。

![img/476388_1_En_18_Fig1_HTML.jpg](img/476388_1_En_18_Fig1_HTML.jpg)

图 18-1

圆周率计算

### 注意

这肯定不是计算π的最聪明的方法，但它很容易理解，并且您可以轻松地在多个线程之间分配工作负载。

在 Android Studio 中，启动一个新的应用，并按照第一章中为您的第一个 Kotlin 应用所述进行操作，相应地重命名应用和包。对于活动，使用以下元素创建布局:

![img/476388_1_En_18_Fig2_HTML.jpg](img/476388_1_En_18_Fig2_HTML.jpg)

图 18-2

Pi 用户界面

*   任何标签，如图 18-2 所示。

*   在`Processors`标签旁边有一个 ID 为`@+id/procs`的`TextView`。

*   在`Iterations`标签旁边有一个 ID 为`@+id/iters`的`EditText`。添加属性`android:text="1000000"`。

*   在`Threads`标签旁边有一个 ID 为`@+id/threads`的`EditText`。添加属性`android:text="4"`。

*   在`Cumul Iters`标签旁边有一个 ID 为`@+id/cumulIters`的`TextView`。

*   在`Current Pi`标签旁边有一个 ID 为`@+id/pi`的`TextView`。

*   在`Calc Time`标签旁边有一个 ID 为`@+id/calcTime`的`TextView`。

*   一个带有文本`CALC`和属性`android:onClick="calc"`的`Button`。

*   一个带有文本`RESET`和属性`android:onClick="reset"`的`Button`。

我们把设计的细节留给你。对于实际的计算，列表中显示的视图 id 和 onClick 处理程序很重要。计算并不太复杂，所以我们在活动类中做所有的事情。对于更复杂的项目，您应该将计算外包给一个或多个专门的计算类。在我们的例子中，让活动类阅读

```kt
class MainActivity : AppCompatActivity() {
    var points = 0L
    var insideCircle = 0L
    var totalIters = 0L

override
fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)

    savedInstanceState?.run {
        points = getLong("points")
        insideCircle = getLong("insideCircle")
        totalIters = getLong("totalIter")
    }

    val cores = Runtime.getRuntime().
       availableProcessors()
    procs.setText(cores.toString())
}

override
fun onSaveInstanceState(outState: Bundle?) {
    super.onSaveInstanceState(outState)
    outState?.run {
        putLong("points",points)
        putLong("insideCircle",insideCircle)
        putLong("totalIter", totalIters)
        report()
    }
}

fun calc(v:View) {
    val t1 = System.currentTimeMillis()
    val nThreads = threads.text.toString().
          takeIf { it != "" }?.toInt()?:1
    val itersNum = iters.text.toString().
          takeIf { it != "" }?.toInt()?:10000
    val itersPerThread = itersNum / nThreads
    val srvc = Executors.newFixedThreadPool(nThreads)
    val callables = (1..nThreads).map {
        object : Callable<Pair<Int,Int>> {
            override fun call(): Pair<Int, Int> {
                var i = 0
                var p = 0
                    (1..itersPerThread).forEach {
                        val x = Math.random()
                        val y = Math.random()
                        val r = x*x + y*y
                        i++
                        if(r < 1.0) p++
                    }
                    return Pair(i, p)
                }
            }
        }
        val futures = srvc.invokeAll(callables)
        futures.forEach{ f ->
            val p = f.get()
            points += p.first
            insideCircle += p.second
        }

        val t2 = System.currentTimeMillis()
        calcTime.setText((t2-t1).toString())

        report()
    }

    fun reset(v:View) {
        points = 0
        insideCircle = 0
        report()
    }

    private fun report() {
        cumulIters.setText(points.toString())
        if(points > 0) {
            val pipi = 1.0 * insideCircle / points * 4
            pi.setText(pipi.toString())
        } else {
            pi.setText("")
        }
    }
}
```

其特点如下:

该类将`points`中的总点数、`insideCircle`中的四分之一单位圆内的点数和`totalIters`中的总迭代次数作为状态。

在`onSaveInstanceState()`和`onCreate()`中，我们确保当 Android 决定暂停应用时，状态得到保存和恢复。

同样在`onCreate()`中，我们确定设备拥有的 CPU 数量，并将其写入用户界面。

在`reset()`中，算法被重新初始化。

在`report()`里面，我们根据前面的公式计算π，并写入用户界面。

多线程发生在`calc()`内部。我们从用户界面读取要使用的线程数和迭代数，在线程间平均分配迭代数，从`Executors`获取线程池，定义并注册计算算法，最终从所有线程收集结果。

在`calc()`结束时，我们确定计算所需的时间，并将其写入用户界面。

您可以试验一下线程和迭代次数，看看多线程的影响。在大多数设备上，您应该可以看到在一个线程和两个或更多线程上运行的明显区别。顺便说一下，随着数字的累积，多次按下 CALC 按钮可以提高计算π的精度。

### 练习 1

实施多线程π计算应用，如本节所述。

## Kotlin·科特雷普

Kotlin 对如何处理多线程有自己的想法。它使用了在旧的计算机语言中已经存在了一段时间的概念，*协程*。这里实现的思想是编写函数，这些函数可以在内部程序流中的某些位置挂起，稍后再恢复。这是以一种*非抢先*的方式发生的，这意味着在以多线程方式运行程序的过程中，程序流上下文不会被操作系统切换，而是被语言构造、库调用或两者切换。

缺省情况下，Kotlin 中不包含协程。要安装它们，打开“app”模块的`build.gradle`文件并添加到“dependencies”部分:

```kt
implementation
  'org.jetbrains.kotlinx:kotlinx-coroutines-core:1.1.0'
```

(一行)。

在我们继续讨论 Kotlin 的协程之前，我们首先提供一个扩展的词汇表，帮助您习惯协程编程。您可以快速浏览它，或者现在完全跳过它，稍后再回来，因为在这个列表之后，我们会给出对协程更全面的介绍。

*   *协程作用域:*任何协程功能都在*协程作用域*内运行。作用域就像多线程集合周围的括号，作用域可以有一个定义作用域层次结构的父作用域。作用域层次的根既可以是`GlobalScope`也可以通过函数`runBlocking { }`获得，其中在`{ }`块中输入了一个新的阻塞作用域。这里的阻塞意味着`runBlocking()`调用只有在所有包含的作用域完成它们的工作后才结束。因为`CoroutineScope`是一个接口，所以您也可以定义任何类来产生协程作用域。一个非常突出的例子是让一个活动也代表一个协程作用域:

```kt
class MyActivity : AppCompatActivity(),
      CoroutineScope by MainScope() {
  ...
  override fun onDestroy() {
    super.onDestroy()
    cancel() // CoroutineScope.cancel
  }
  ...
}
```

`CoroutineScope by MainScope()`指的是*委托*:任何`CoroutineScope`函数都被转发给`MainScope`的一个实例，这是一个专门为用户界面活动定制的作用域。在这里，由于作用域层次结构根上的`cancel()`，层次结构中任何当前活动的作用域都会在活动的`onDestroy()`中关闭。

*   *协程上下文:*`CoroutineContext`对象是与协程范围相关联的数据容器。它包含协程作用域正常工作所必需的对象。在范围层次结构中没有任何进一步干预的情况下，范围子级从它们的父级继承上下文。

*   *全局范围:*`GlobalScope`是一个单例对象，其生存期由应用整体决定。虽然使用全局作用域作为最重要的协程的基础很有诱惑力，但为了正确构建应用的多线程方面，通常不建议您使用它。请使用专用的协程生成器。

*   *作业:*作业是一个可能在自己的线程中运行的任务。

*   *协程构建器:*这些是以阻塞或非阻塞方式启动协程的函数。建筑商的例子有:
    *   `runBlocking()`:定义并运行一个阻塞协程。如果在协程作用域中使用了`runBlocking()`，那么由`runBlocking{ }`定义的块就会产生一个新的子作用域。
    *   `launch()`:定义并运行一个非阻塞的协程。它不能在协程范围之外使用。它立即返回一个`Job`对象，并在后台运行它的块。
    *   `async()`:定义并运行一个返回值的非阻塞协程。它不能在协程范围之外使用。它立即返回一个`Deferred`对象，并在后台运行它的块。
    *   `coroutineScope()`:除了一个新的`Job`对象之外，这将创建一个新的范围，其上下文继承自外部范围。它调用新范围中的指定块。
    *   `supervisorScope()`:这创建了一个带有`SupervisorJob`的新作用域。它调用新范围中的指定块。主管作业是一些特殊的作业，它们可以彼此独立地失败。

它们都期望 lambda 函数作为最后一个参数，作为要运行的指令块。因为这样的参数可以在括号外注明，所以您最常使用它们，就像在`launch { ..instructions.. }`中一样。

*   *加入:*如果得到调用属性:`val job = launch{ ... }`中`launch()`的结果，可以稍后调用`job.join()`来阻止程序执行，直到作业完成。

*   *暂停功能:*关键字`suspend`是 Kotlin 语言中唯一一个与协程相关的关键字。所有其他协程材质都可以通过协程库获得。您需要将`suspend`添加到您希望从作用域内部调用并且希望能够与协程一起使用的函数中。例如，`suspend fun theFun() { }`。将`suspend`视为协程范围转发器。

*   *取消:*一旦你有了一个`Job`对象，你可以在它上面调用`cancel()`来发出取消作业的信号。注意，作业通常不会立即退出工作，所以您必须通过`join()`调用等待实际终止，或者使用`cancelAndJoin()`。您必须确保您想要取消的协同程序是*可取消的*。为了达到这个目的，你可以让代码调用一个类似于`yield()`的挂起函数，或者你可以定期检查你在协程作用域中自动拥有的`isActive`属性。

*   *超时:*为您使用的语句块显式指定超时

```kt
withTimeout(3000L) { // milliseconds
  ... code here
}
```

一旦达到超时限制，就会抛出一个`TimeoutCancellationException`，它是`CancellationException`的子类，如果不使用定制的异常处理程序，就会被忽略。`withTimeout()`的一个变体读作`withTimeoutOrNull()`；如果没有发生超时，它不抛出`TimeoutCancellationException`，而是返回其块中最后一个表达式的值，否则返回`null`:

*   *协程异常处理程序:*协程对于如何处理异常有自己的想法。例如，如果您没有在协程上下文中提供单独的`CoroutineException` `Handler`，当取消一个作业时，会抛出一个`CancellationException`，但是这个被忽略了。如果您需要在作业被取消后执行清理操作，您仍然可以将代码包装在一个`try { } finally { }`块中:

```kt
runBlocking {
  val job = launch {
    try {
      ... do work
    } finally {
      ... cleanup if canceled
    }
  }
  ...
  job.cancelAndJoin()
}
```

*   *延迟:*使用`delay(timeMillis)`指定临时暂停。这里的 API 文档提到了非阻塞挂起，因为运行在协程后面的线程实际上被允许做其他工作。延迟后，程序流程可以继续执行`delay`函数后面的指令。

*   *屏蔽* *:* 你用

```kt
runBlocking {
    ...
}
```

启动`{ }`块内语句的阻塞执行。您通常在程序的 main 函数中应用它，以获得可用于协程的第一个协程作用域。

*   *协程调度程序:*`CoroutineDispatcher`的实例是协程上下文的一部分，您可以在每个作用域的属性`coroutineContext`中找到。

调度程序控制协程在哪个线程中运行。这可能是一个特定的线程、一个线程池，或者调用者的线程(直到第一个暂停点)，如果使用了一个不受限制的调度程序(不是用于一般用途)。

*   **结构化并发:** 这描述了反映在由`{ ... }`构造的层次结构所描述的结构中的作业并发特征的依赖性。Kotlin 的协同程序强烈支持建立并发的结构化并发风格。

*   **通道:** 通道提供了一种在协程之间传递数据流的方法。从 Kotlin 版本 1.3 开始，这个 API 被认为是实验性的。查看官方文档以了解该 API 的当前状态。

*   **Actor:** Actor 既是协程启动器，也是通道端点。从 Kotlin 版本 1.3 开始，这个 API 被认为是实验性的。查看官方文档以了解该 API 的当前状态。

以下段落概述了基本和高级协程使用模式。

### 基本协程

关于协程，需要知道的最重要的事情是，在使用多线程的协程方式之前，我们需要一个*协程作用域*。为了简单起见，如果我们有这样一个结构就好了:

```kt
openScope {
    // Scope now automatically available
    ...
}
```

Kotlin 知道如何通过接收器的功能来做到这一点。例如，看看与协程相关的函数`runBlocking()`。在源代码中，您会发现:

```kt
fun <T> runBlocking(context: CoroutineContext =
               EmptyCoroutineContext,
        block: suspend CoroutineScope.() -> T): T
{
    // code to run block in a blocking thread
    ...
}
```

在`block: suspend CoroutineScope.() -> T`中，你可以看到块在扩展`CoroutineScope`的对象内部运行。这样的`CoroutineScope`是一个带有类型`CoroutineContext`的`val`名为`coroutineContext`的接口。有关上下文的详细信息，请参见下文。

#### 警告

接口可以有`val`。我们在面向对象的介绍性章节中没有提到这个特性，在运行时引擎的发展过程中，它主要是因为技术原因而引入的。在这里，它被用来简化协程处理。但是不鼓励在应用的接口中使用`val`和`var`，因为变量通常属于实现方面，而不属于声明方面，这正是接口的用途。小心使用接口中的变量！

如果我们已经在协程中运行，您可以选择使用现有的作用域，或者生成新的作用域，如下所示:

*   `runBlocking { ... }`

    这进入了一个新的阻塞范围。这里的阻塞意味着`runBlocking()`调用只有在`{ ... }` lambda 中的所有活动完成工作后才会返回。`runBlocking()`可以从协程作用域内部和外部启动，尽管不鼓励在协程作用域内部使用它。在这两种情况下，都会创建一个新的上下文，其中包括使用当前正在运行的线程来执行作业。

*   `runBlocking(context:CoroutineContext) { ... }`

    这与`runBlocking()`相同，但具有由参数给出的基本上下文。

*   `GlobalScope`

    不鼓励使用这种方法。如果您希望使用与应用本身及其生命周期相关的范围，请使用这个 singleton 对象。例如，您可以使用`GlobalScope.launch{ ... }`或`GlobalScope.async{ ... }`。通常你应该从`runBlocking{ ... }`开始。不显式地使用`GlobalScope`可以改善你的应用的结构。

*   `coroutineScope { ... }`

    这创建了一个新的协程作用域，它从外部协程作用域继承上下文；也就是说，`coroutineScope()`被调用的范围。但是，它会覆盖作业，并使用从其 lambda 函数参数的内容(`{ ... }`的内容)派生的自己的作业。此函数只能从作用域内部调用。使用`coroutineScope()`是*结构化并发*的一个突出例子:一旦`{ ... }`中的任何一个孩子失败，所有其他的孩子也会失败，最终整个`coroutineScope()`都会失败。

*   `supervisorScope { ... }`

    这与`coroutineScope()`相同，但是让其子作用域彼此独立运行。特别是，如果任何一个子项被取消，其他子项和主管范围不会被取消。

*   `launch { ... }`

    这定义了后台作业。当由`{ ... }` lambda 定义的后台作业开始在后台工作时，`launch()`调用立即返回。`launch()`返回类`Job`的一个实例。您可以使用`Job`中的`join()`功能等待作业完成。

*   `async { ... }`

    这与`launch()`相同，但允许后台作业产生结果。为此，`launch()`返回类`Deferred`的一个实例。您可以使用它的`await()`函数来检索结果；当然，这意味着等待作业完成。

*   **实现 CoroutineScope**

    在您的任何类中，您都可以实现类`CoroutineScope` : `class MyClass : CoroutineScope { ... }`。这种方法的问题是，因为`CoroutineScope`只是一个接口，我们需要通过用可感知的对象填充协程上下文来实现协程功能。一个简单的方法是使用委托:`class MyClass : CoroutineScope by MainScope() { ... }`，它将所有协程构建器委托给一个`MainScope`对象。这一点对于用户界面特别有用。一旦这样做了，我们就可以在`MyClass`内部的任何地方自由地使用`launch()`和`async()`这样的构建器，以及`cancel()`这样的控制函数。

`launch()`函数有几个默认参数。其完整的概要如下:

```kt
public fun CoroutineScope.launch(
  context: CoroutineContext = EmptyCoroutineContext,
  start: CoroutineStart = CoroutineStart.DEFAULT,
  block: suspend CoroutineScope.() -> Unit
): Job
```

您可以使用`context`参数来设置上下文名称，例如，如

```kt
launch(context = coroutineContext +
                 CoroutineName("CoRou1")) {
    ...
)
```

`start`参数可以用来调整协程启动的方式。详见 API 文档(在 Android Studio 中输入“CoroutineStart”，然后按 Ctrl+B)。

`async()`函数的默认参数与`launch()`相同，因此您也可以调整`async()`的启动特性。

考虑下面的示例代码。对于 Android，你可以在活动的`onCreate()`函数中直接测试它。

```kt
runBlocking {
    val ctx:CoroutineContext =
          coroutineContext
    ...
}
```

```kt
val res = withTimeoutOrNull(3000L) {
  ... code here
  "Done."
}
// -> res is null if timeout happened
```

# Kotlin 协程示例与概念

```kt
runBlocking {
    // This starts in the current thread.
    // We are now inside a coroutine scope. This means
    // we have a
    //     val coroutineContext:CoroutineContext
    // for the context. The runBlocking() ends
    // after all work is done.
    Log.d("LOG", "1\. Started inside runBlocking()")

    coroutineScope {
        Log.d("LOG", "2\. coroutineScope()")
        delay(500L)
        Log.d("LOG", "3\. coroutineScope()")

        coroutineScope {
            Log.d("LOG", "4\. coroutineScope() II")
            // If you add this, both coroutineScope()
            // fail and runBlocking() prematurely ends:
            // throw CancellationException("4.")

            // Also, because runBlocking transports the
            // exception to the outside world, (15.)
            // below will not be reached.
        }
        Log.d("LOG", "5\. inner done")
    }

    val job1 = launch {
        // This runs in the background, so
        // (8.) happens before (7.)
        Log.d("LOG", "6\. inside launch()")
        delay(500)
        Log.d("LOG", "7\. done with launch()")
    }
    Log.d("LOG", "8\. returned from launch()")

    val deferr1 = async {
        // This runs in the background as well, but it
        // returns something
        Log.d("LOG", "9\. inside async()")
        delay(500)
        Log.d("LOG", "10\. done with async()")
        "Result"
    }
    Log.d("LOG", "11\. returned from async()")

    job1.join()
    Log.d("LOG", "12\. launch finish")

    val res1 = deferr1.await()
    Log.d("LOG", "13\. async finish")

    Log.d("LOG", "14\. End of runBlocking()")
}

Log.d("LOG", "15\. Returned from runBlocking()")
```

它具有以下特点。

*   运行代码时，日志将显示如下内容:

```kt
1\.  Started inside runBlocking()
2\.  coroutineScope()
3\.  coroutineScope() - 0.5secs later
4\.  coroutineScope() II
5\.  inner done
8\.  returned from launch()
11\. returned from async()
6\.  inside launch()
9\.  inside async()
7\.  done with launch()
10\. done with async()
12\. launch finish
13\. async finish
14\. End of runBlocking()
15\. Returned from runBlocking()
```

项目 6、9、7 和 10 可能以不同的顺序显示，因为它们属于后台处理。

*   外部的`runBlocking()`在协程作用域层次结构中引入了一个根。

*   只有当它的所有子进程都完成了它们的工作或者它们的工作被取消时，这个`runBlocking()`才会返回。

*   如果抛出了一个`CancellationException`(取消对`throw`的注释以查看其发生的情况)，它将在作用域层次结构中向上传输，因此不会到达 15。

*   `async()`和`launch()`都引入了异步性(并发性)；他们立即返回，而他们的`{ ... }`lambda 在后台工作。

*   `job1.join()`和`deferr1.await()`同步后台作业；两者都等待相应的作业完成。

## 协程上下文

一个`CoroutineContext`将协程作用域的状态保存为一组上下文元素。虽然`CoroutineContext`没有实现您通常在这种情况下使用的普通的`Set`、`List`或`Map`接口，但是您仍然可以通过这些方法之一获得它的元素。

*   `coroutineContext[Job]`

    这将检索包含组成协程的指令的`Job`实例。

*   `coroutineContext[CoroutineName]`

    可选地，这检索协程的名称。您可以通过`coroutineContext + CoroutineName("MyFancyCoroutine")`将名称指定为协程构建器(如`launch()`或`async()`)调用的第一个参数。

*   `coroutineContext[CoroutineExceptionHandler]`

    这是一个可选的专用异常处理程序。我们稍后将讨论异常。

*   `coroutineContext[ContinuationInterceptor]`

    这个内部项保存了一个对象，该对象负责在一个协程被挂起并恢复工作后，正确地继续它的工作。

尽管像`runBlocking()`、`launch()`或`async()`这样的作用域构建器会产生一个新的协程上下文，该上下文被转发给从内部调用的其他协程函数，但是您可以通过使用

```kt
withContext(context: CoroutineContext) {
    ...
}
```

作为一个参数，你可以自由构建自己的上下文，或者使用`+`来改变当前上下文的专用元素。例如，临时设置您编写的协程名称

```kt
... we are inside a coroutine scope

withContext(context = coroutineContext +
          CoroutineName("TmpName")) {
    ... here we have a scope with a tweaked context
}
```

同样，您可以改变或重新定义其他上下文元素。

## 一个`delay()`做什么

乍一看，`delay(timeMillis:Long)`函数与 Java 中使用并发的基本`Thread.sleep(millis:Long)`函数有相同的用法:让程序流等待一段时间，然后才能继续执行`delay()`或`sleep()`语句之后的指令。然而，这两者之间有一个主要的区别:函数`Thread.sleep()`实际上阻塞了当前线程，让其他线程去做它们的工作，而`delay()`调用一个挂起函数，它不阻塞当前线程，而是在指定的时间过去后调度程序流的恢复。

从一个用例的角度来看，您使用这两者的目的是一样的:仅在指定的时间过去之后继续程序流。然而，知道对于协程来说，线程不会被阻塞，有助于调整并发性以获得最大的稳定性和性能。

### 什么是暂停功能？

挂起函数是这样一种函数，它可能会也可能不会立即执行，或者一旦调用开始就被挂起，然后最终结束。它不会阻塞一个线程，即使它或它的一部分被挂起。

从编码的角度来看，如果从协程中提取函数，您必须使自己的函数可挂起:

```kt
runBlocking {
    ...
    launch {
        ...
    }
}
```

转换为

```markdown
## 等待工作

将工作分派给几个并发执行的协程是故事的一部分。首先，如果协程计算了一些东西，在协程完成它们的工作之后，我们需要确保在继续程序流程之前，我们能够收集到结果。其次，我们必须确保程序作为一个大的状态机处于一致的状态，然后我们才能在协程完成后继续做更多的工作。这里我们说的是*结果采集*和*协同*或*同步*。

对于同步，为了确保一个`Job`或一个`Deferred`已经完成了它的工作，使用`join()`，如：

```kt
val job = launch { ... }
val deferr = async { ... }

job.join() // suspend until job finished
deferr.join() // suspend until deferr finished
```

我们也可以对`Deferred`这样做，因为它是`Job`的子类。在这两种情况下，它确保作业的所有协程子作业也完成了它们的工作。然而，对于`Deferred`，我们实际上想要得到计算的结果，这将我们引向协程结果收集。你通过写作做到这一点：

```kt
val deferr1 = async { ... }
val deferr2 = async { ... }

val deferr1Res = deferr1.await()
val deferr2Res = deferr2.await()
```

再次，`await()`函数调用暂停程序流，直到`Deferred`完成它们的工作。再一次，`async`乔布斯的子女也将完成他们的工作。

对于`Deferred`，还有一个函数`getCompleted()`，您可以使用它来获得一个已经计算好的结果：

```kt
val deferr1Res = deferr1.getCompleted()
```

不过，在这里您必须确保`Deferred`确实完成了它的计算，否则您将得到一个`IllegalStateException`。你可以读取`isCompleted`属性来检查一个`Deferred`或者一个`Job`是否已经完成。

在具有父子关系的协同程序的分层设置中，协同程序库确保子进程将在父进程退出之前完成工作，因此我们不必编写：

```kt
runBlocking {
    val job1 = launch {
    }
    job1.join() // unnecessary!
}
```

加入将自动发生。

## 取消协程

要取消任何作业，调用`Job`或`Deferred`对象上的`cancel()`功能。

```kt
val job = launch { ... }
val deferr = async { ... }
...
job.cancel() // or deferr.cancel()
```

取消并不意味着作业立即停止工作。相反，它被标记并在可行的时间停止工作。

*   在取消的作业中，任何挂起函数的调用都将导致作业结束执行。一个例子是`delay()`函数中的`delay();`，将进行取消检查，如果作业被取消，作业将立即退出。
*   如果没有挂起函数调用或调用次数不够，您可以使用`yield()`函数启动这样的取消检查。
*   在您的代码中，您可以定期检查`isActive`属性是否给出了`false`。如果是这种情况，您知道作业已被取消，您可以完成作业执行。

因为取消通常不会导致任务立即终止，所以您必须附加一个`join()`：

```kt
val job = launch { ... }
...
job.cancel()
job.join()
```

另一种选择是使用：

```kt
val job = launch { ... }
...
job.cancelAndJoin()
```

结合了这两者。

在本章后面的“异常处理”一节中，我们将讨论取消对协程作用域层次结构的影响。

## 超时设定

您可以通过以下方式为协程内部的指令指定超时：

```kt
withTimeout(1000L) { // milliseconds
    ...
}
```

如果达到超时限制，就会抛出一个`TimeoutCancellationException`（`CancellationException`的子类），或者：

```kt
val res = withTimeoutOrNull(1000L) { // milliseconds
    ...
    [result expression]
}
```

它不会抛出异常，而是在经过的时间超过给定时间时将`null`赋给结果。由于 Kotlin 惯用的`?:`操作符用于`null`值处理，我们也可以抛出自己的异常，如：

```kt
withTimeoutOrNull(1000L) { // milliseconds
    ...
    "OK"
} ?: throw Exception("Timeout Exception")
```

## 分配器

协程调度程序实际上告诉作业在哪里以及如何运行。更准确地说，它描述了协程在哪个线程中运行，以及如何创建或查找线程（例如，从线程池中）。您可以通过以下方式获得当前的调度程序：

```kt
coroutineContext[ContinuationInterceptor]
```

如果您不想使用像`launch()`或`async()`这样的构建器所使用的缺省值，您可以显式地指定一个调度器。记住，我们可以给`launch()`或`async()`上下文作为第一个参数。如果我们有一个调度员，那么，我们可以写：

```kt
val myDispatcher = ...
runBlocking {
    val job = launch(coroutineContext + myDispatcher) {
        ...
    }
    job.join()
}
```

您不必自己开发这样的调度程序，因为有些调度程序是由协程库提供的：

*   `Dispatchers.Default`
    如果上下文不包含调度程序，这是默认的调度程序。它使用至少有两个线程的线程池，最大线程数是当前设备拥有的 CPU 数减去`1`。但是，您可以通过在应用的早期（在构建任何协程之前）编写`System.setProperty( "kotlinx.coroutines.default.parallelism", 12 )`来覆盖这个数字。

*   `Dispatchers.Main`
    This is a dispatcher tied to user interface processing. For Android, if you want to use the main dispatcher, you must add library `kotlinx-coroutinesandroid` to the dependencies section inside `build.gradle`. If you route your coroutines structure like:
    ```kt
    class MyClass :
        CoroutineScope by MainScope()
    {
        ...
    }
    ```
    `Dispatchers.Main`会自动使用。

*   `Dispatchers.IO`
    这是一个专门为阻塞 IO 功能定制的调度程序。它类似于`Dispatchers.Default`调度程序，但是如果需要的话，会创建多达`64`个线程。

*   `newSingleThreadContext("MyThreadName")`
    这将启动一个专用的新线程。您应该通过在最后应用`close()`来结束使用它，或者将由`newSingleThreadContext()`函数调用返回的实例存储在某个全局位置以便重用。

*   `Dispatchers.Unconfined`
    这不是一般用途。非受限调度程序是一种使用周围上下文线程的调度程序，直到调用第一个挂起函数。它从线程中第一个被使用的挂起函数*开始恢复*。

## 异常处理

在协程执行期间，我们基本上有三种异常，除非采取进一步的预防措施，否则将会发生以下情况：

*   *对于* `CancellationException` *异常和* `launch()`：记住取消异常发生在对`Job`元素显式调用`cancel()`时。如果一个`CancellationException`被抛出，它将导致当前协程的退出，但不会导致任何一个父协程的退出；他们只会忽略它。层次的根协程同样会忽略异常，因此在协程机制之外，这样的异常不会被检测到。
```

对于 `CancellationException` 异常和 `async()`：除了 `launch()`，通过调用 `Deferred` 元素上的 `cancel()` 来取消 `Deferred` 作业不会导致异常被忽略。相反，我们必须对异常做出反应，这将出现在 `await()` 函数中。

对于 `TimeoutCancellationException` 异常：如果 `withTimeout( timeMillis:Long ) { ... }` 超时，抛出 `TimeoutCancellationException`。这是 `CancellationException` 的一个子类，没有特殊处理，所以正常的取消异常也适用于超时。

任何其他异常：正常异常会导致协程层次结构中任何正在运行的作业立即退出，并且也会被根协程抛出。例如，如果您希望出现这样的异常，您必须将一个根 `runBlocking()` 包装到一个 try-catch 子句中。当然，您可以在作业中添加 try-catch 子句，以便尽早捕获这种异常。

要了解取消异常会发生什么，以及它是如何在协程层次结构中传播的，请尝试下面的代码：

```kt
var l1:Job? = null
var l11:Job? = null
var l111:Job? = null
runBlocking {
    Log.d("LOG", "A")
    l1 = launch {
        Log.d("LOG", "B")
        l11 = launch {
             Log.d("LOG", "C")
            delay(1000L)
             Log.d("LOG", "D")
            l111 = launch {
                 Log.d("LOG", "E")
                delay(1000L)
                 Log.d("LOG", "F")
                delay(1000L)
                 Log.d("LOG", "G")
            }
            delay(2500L)
             Log.d("LOG", "H")
        }
        delay(1000L)
        Log.d("LOG", "I")
    }

    Log.d("LOG", "X1")
    delay(1500L)
    Log.d("LOG", "X2")
    l111?.cancel()
    Log.d("LOG", "X3")
}
```

如果运行此命令，日志记录将如下所示：

```kt
10:05:31.295: A
10:05:31.295: X1
10:05:31.299: B
10:05:31.301: C
10:05:32.300: I
10:05:32.302: D
10:05:32.302: E
10:05:32.796: X2
10:05:32.796: X3
10:05:34.802: H
```

我们观察到以下特征：

*   `runBlocking()` 不向外界转发取消异常。因此，这个异常是一个有点“预期”的异常。
*   标签 `X1` 在 `A` 之后立即到达。这并不奇怪，因为所有的 `launch()` 调用都会导致后台处理。
*   标签 `B` 和 `C` 在 `A` 之后不久到达，因为除了后台处理启动之外，没有指定延迟。
*   标签 `I` 在 `1` 秒后到达，因为 `delay(1000L)` 就在它前面。这时候标签 `C` 后的延迟已经差不多过去了。几毫秒后到达 `D` 和 `E`。
*   当标签 `E` 到达时，在 `X1` 之后的延迟还没有完全过去，但是半秒钟后 `X2` 到达，我们在作业 `l111` 上触发取消。那时我们正处于 `E` 后的 `delay(1000L)` 中间。
*   由于取消，`E` 后的延迟立即退出，作业 `l111` 提前退出。标签 `F` 和 `G` 因此永远不会被触及。
*   `l111` 的父协同程序继续它们的工作，它们只是忽略了作业 `l111` 的取消。这就是为什么稍后标签 `H` 到达。
*   标签 `X3` 出现在 `H` 之前。我们知道 `runBlocking()` 继续它的工作，而任何非取消的孩子仍然在运行。作业 `l111` 被取消，但是作业 `l11` 和 `l1` 都没有被取消，所以 `H` 和 `I` 都到达。

如果在后一个示例中用 `l11.cancel()` 替换 `l111.cancel()`，将产生以下输出：

```kt
11:40:35.893: A
11:40:35.894: X1
11:40:35.894: B
11:40:35.896: C
11:40:36.896: I
11:40:36.898: D
11:40:36.899: E
11:40:37.394: X2
11:40:37.395: X3
```

这里我们可以看到父作业 `l11` 和其子作业(作业 `l111`)都被取消了；标签 `F`、`G` 和 `H` 永远也到不了。

### 练习 2

在前面的例子中，删除了 `cancel()` 语句，并在标签 `E` 之后的 `delay()` 中添加了一个 `0.5` 秒的超时。你还能指望什么 `Will` 测井与 `cancel()` 语句的测井不同？

如果您希望确保一段代码不能被取消，尽管它包含挂起的函数调用，您可以将它包装到一个特殊的新上下文中：

```kt
...
withContext(NonCancellable) {
    // uncancellable code here
    ...
}
...
```

如果您需要定制异常处理，可以使用构建器调用显式注册一个 `ExceptionHandler`：

```kt
val handler = CoroutineExceptionHandler {
    _, exception ->
    Log.e("LOG", "Caught $exception")
}

runBlocking(handler) {
    ...
}
```

或者

```kt
val handler = ...
runBlocking {
    ...
    launch(coroutineContext + handler) {
         ...
    }
}
```

注意，尽管以大写字母开头，但 `CoroutineExceptionHandler()` 实际上是一个函数调用。如果你想写一个处理异常的类，也有一个使用相同名字 `CoroutineExceptionHandler` 的接口。

这种异常处理程序只处理协程不会捕获的异常。我们知道对于 `launch()` 作业来说，`CancellationException` 不会在协程层次结构中向上传送；在这种情况下，对于这种特殊的异常类型，也不会调用异常处理程序。

如果您不想要所有那些异常传播的东西，您可以使用一个主管作业，如

```kt
// we are inside a coroutine scope

val supervisor = SupervisorJob()
withContext(coroutineContext + supervisor) {
    // the coroutines hierarchy here
    ...
}
```

或者你使用一个 `supervisor` 范围：

```kt
// we are inside a coroutine scope

supervisorScope {
    // the coroutines hierarchy here
    ...
}
```

一个管理程序导致所有协程相互独立地处理它们的异常。然而，没有孩子会比父母活得长。