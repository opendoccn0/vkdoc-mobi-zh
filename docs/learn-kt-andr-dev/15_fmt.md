# 十五、使用 Java 和 Kotlin APIs

Kotlin 有一个语言内核，可以处理类、对象、属性、函数、结构构造等等。到目前为止，我们已经讨论了很多。我们偶尔会提到并使用术语 `Kotlin 标准库`，但没有明确说明它实际上是什么。在现实生活中，图书馆是一个可以获得大量信息的地方。无论什么时候你需要知道一些事情，你都可以去那里，试着找一本书，告诉你事情是什么或者它们是如何工作的，或者你必须做些什么来实现一些事情。对于一门计算机语言来说，一个`库`是类似的东西:一个有很多类和函数的存储库，你可以用它们来完成特定的任务。我们已经讨论过集合，集合由库类和函数管理。

API 与库携手并进。API 更关注库的外部*面*;也就是说，如何从外部使用一个库，而不必了解其内部功能。

你能想到的库的例子有很多；例如，数学、化学、物理、生物学、社会学、加密标准、web 服务、用户界面、声音处理和图形，仅举几个例子，而写一本关于所有这些的书是不可能的。不过，区分 Kotlin 附带的基本库和可以按需添加的外部库是有意义的。仅仅查看内置库是一个更可行的任务，在这一章中，我们将查看 Kotlin 附带的库。

注意，在这样一本书里列出一个库必须提供的所有类和函数是不可能的，也是不可取的。除了非常简单的库之外，任何库中都有太多的。然而，我们可以尝试描述这些库，展示如何使用它们，并列出最重要的类和函数。这发生在随后的章节。

## Kotlin 和 Java 库

在我们开始研究不同的 API 之前，我们需要讨论一下 Kotlin 库的来源。Kotlin 位于 JVM 之上，Kotlin 开发人员做了很好的工作，允许 Kotlin 和 Java 之间轻松的互操作。这包括使用 Java APIs 和库的能力。Java 已经存在了 20 多年，不难想象已经有了一些非常好的 Java 库，Kotlin 没有必要重做一切。Kotlin 所做的是包含一些已经包含在 Java 发行版中的库，然后使用它的类扩展机制在几个地方扩展或重新定义它们。

## 使用在线资源

对于 Kotlin 中包含的任何 API，拥有官方 API 文档总是一个好主意。去的地方是 [`https://kotlinlang.org/`](https://kotlinlang.org/) 。在那里你会找到一个学习链接，让你到语言和标准库参考手册。如果这个链接过时了，在你喜欢的搜索引擎里搜索“kotlin 编程语言”就能找到。

正如已经指出的，Kotlin 与 Java 有很强的关系；将 Java 标准模块合并到 Kotlin 中特别容易。Android 平台包括各种 Java APIs，如果使用 Android Studio 进行开发，您不必做任何事情就可以使用它们。我们在本书中一直使用的 API level 28 具有以下来自 Java 8 的 Java APIs:

*   `java.beans`

*   `java.io`

*   `java.lang`

*   `java.math`

*   `java.net`

*   `java.nio`

*   `java.security`

*   `java.sql`

*   `java.text`

*   `java.time`

*   `java.util`

*   `javax.crypto`

*   `javax.microedition.khronos`

*   `javax.net`

*   `javax.security`

*   `javax.sql`

*   `javax.xml`

在 Oracle 网站上，您可以找到 Java 库的 API 文档。这个链接更准确地说是 [`https://docs.oracle.com/javase/8/docs/api/`](https://docs.oracle.com/javase/8/docs/api/) ，但是如果这个链接过时了，在网上搜索“java 8 api”会很容易把你带到这些页面。

对于我们在以下章节中描述的 API，我们不再考虑它们是来自 Kotlin 还是 Java。如果您感兴趣，通过查看`import`语句，通常很容易看出这些类和接口来自哪里。如果它们以`java.`或`javax.`开头，那么类和接口来自 Java，否则它们来自 Kotlin。

## 制作文档的本地副本

在 Android Studio 中，一旦你在任何类或接口名称上按下 Ctrl+B，你将被带到 Java 或 Kotlin 源代码。如果您第一次这样做，Android Studio 可能需要从互联网上下载源代码，但之后您会将源代码本地存储在您的 Android Studio 安装中。

如果您想在您的 PC 上拥有 API 文档的本地副本，那么对于 Java 来说，在 Oracle 下载网站上很容易找到相应的链接。对于 Kotlin，进入 [`https://github.com/JetBrains/kotlin/releases`](https://github.com/JetBrains/kotlin/releases) ，选择一个版本，然后下载源代码作为压缩存档。

你也可以从你的 Android 工作室获取源代码。确保通过在任何 Kotlin 标准库类上按 Ctrl+B 来下载源代码，然后转到`STUDIO-INST/plugins/Kotlin/kotlinc/lib`。在那里你会找到一个文件`kotlin-stdlib-sources.jar`。这是一个 ZIP 存档。您可以从存档中提取所有文件，并将其保存在 PC 上的任何位置。