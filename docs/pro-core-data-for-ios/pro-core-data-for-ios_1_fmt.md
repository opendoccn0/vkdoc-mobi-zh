# iOS 平台 Core Data 高级编程：iPhone、iPad 和 iPod touch 的数据访问与持久化引擎 第二版

版权所有 © 2011，Michael Privat 与 Robert Warner

保留所有权利。未经版权所有者及出版人事先书面许可，本作品的任何部分均不得以任何形式或任何方式（包括电子或机械方式，例如影印、录制，或通过任何信息存储与检索系统）进行复制或传播。

国际标准书号（平装版）：978-1-4302-3656-6
国际标准书号（电子版）：978-1-4302-3567-3

本书中可能出现商标名称、标识和图片。对于出现的商标名称、标识或图片，我们不使用商标符号，而是仅以编辑方式使用这些名称、标识和图片，以利于商标所有者，且无意侵犯该商标。

本出版物中使用的商品名称、商标、服务标记及类似术语，即使未明确标识，也不应被视为对其是否受所有权保护的意见表达。

总裁与出版人：Paul Manning
首席编辑：Steve Anglin
开发编辑：Matthew Moodie 与 Douglas Pundick
技术审校：Robert Hamilton
编辑委员会：Steve Anglin, Mark Beckner, Ewan Buckingham, Gary Cornell, Morgan Ertel, Jonathan Gennick, Jonathan Hassell, Robert Hutchinson, Michelle Lowman, James Markham, Matthew Moodie, Jeff Olson, Jeffrey Pepper, Douglas Pundick, Ben Renow-Clarke, Dominic Shakeshaft, Gwenan Spearing, Matt Wade, Tom Welsh
协调编辑：Jennifer L. Blackwell
文字编辑：Mary Behr
排版：MacPS, LLC
索引编制：SPi Global
插图：SPi Global
封面设计：Anna Ishchenko

本书通过 Springer Science+Business Media, LLC 向全球图书市场发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问：[`www.springeronline.com`](http://www.springeronline.com)。

如需了解翻译相关信息，请发送电子邮件至 `rights@apress.com`，或访问：[`www.apress.com`](http://www.apress.com)。

Apress 及 friends of ED 的书籍可批量购买，用于学术、企业或促销用途。大多数图书也可提供电子版及许可证。如需更多信息，请参考我们的特殊批量销售与电子书许可网页：[`www.apress.com/bulk-sales`](http://www.apress.com/bulk-sales)。

本书中的信息按“现状”提供，不提供任何担保。尽管在编写本作品时已采取一切预防措施，但作者和 Apress 对于因使用本作品所含信息而直接或间接导致或声称导致的任何损失或损害，均不向任何人或实体承担任何责任。

作者在文中引用的任何源代码或其他补充材料，读者可在 [`www.apress.com`](http://www.apress.com) 获取。有关如何查找本书源代码的详细信息，请访问：[`http://www.apress.com/source-code/`](http://www.apress.com/source-code/)。

谨以此书献给我深爱的妻子 Kelly，以及我们的孩子 Matthieu 和 Chloé。
—Michael Privat

谨以此书献给我美丽的妻子 Sherry，以及我们优秀的孩子们：Tyson, Jacob, Mallory, Camie 和 Leila。
—Rob Warner

## 目录一览

目录

关于作者

关于技术审校

致谢

引言

第 1 章：入门

第 2 章：理解 Core Data

第 3 章：数据存储：SQLite 及其他选项

第 4 章：创建数据模型

第 5 章：处理数据对象

第 6 章：优化结果集

第 7 章：调优性能与内存使用

第 8 章：数据版本控制与迁移

第 9 章：使用获取结果控制器管理表视图

第 10 章：在高级应用中使用 Core Data

索引