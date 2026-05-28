# Foundation iPhone App Development

5 天构建一款 iPhone 应用：基于 iOS 6 SDK

版权所有 © 2012 Nick Kuh

本书受版权保护。出版商保留所有权利，无论涉及材料的全部或部分，特别是翻译、重印、重用插图、朗诵、广播、微缩胶片复制或任何其他物理形式的复制权，以及信息存储与检索的传输权、电子改编权、计算机软件权，或目前已知或未来开发的类似或不同方法的权利。根据本法律保留条款，与评论或学术分析相关的简短摘录，或专门为在计算机系统上输入和执行而提供的材料（仅供购买者独家使用）可免于上述法律限制。只有在出版商所在地现行版权法的规定下，才允许复制本出版物或其部分内容，并且必须始终获得斯普林格出版社的许可。使用许可可通过版权清算中心的 RightsLink 获取。违反行为将根据相应的版权法被起诉。

ISBN-13（平装）：978-1-4302-4374-8

ISBN-13（电子版）：978-1-4302-4375-5

本书中可能出现的商标名称、标识和图片。我们不会在每次出现商标名称、标识或图片时都使用商标符号，而是仅以编辑方式使用这些名称、标识或图片，以维护商标所有者的利益，无意侵犯商标权。

本出版物中使用的商品名称、服务标记及类似术语，即使未明确标识，也不应被视为对它们是否受专有权利保护的看法。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑或出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的保证。

本书通过斯普林格科学与商业媒体纽约公司（地址：233 Spring Street, 6th Floor, New York, NY 10013）向全球图书业发行。电话：1-800-SPRINGER，传真：（201）348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springeronline.com`。

如需翻译信息，请发送邮件至 `rights@apress.com` 或访问 `www.apress.com`。

Apress 和 friendsofED 版本的书籍可批量购买用于学术、企业或推广用途。大多数书籍也提供电子书版本和许可。如需更多信息，请参考我们的特殊批量销售 – 电子书许可网页：`www.apress.com/bulk-sales`。

作者在本文中引用的任何源代码或其他补充材料，读者可在 `www.apress.com` 获取。有关如何查找本书源代码的详细信息，请访问 `www.apress.com/source-code`。

| **鸣谢** | |
| :--- | :--- |
| **总裁与出版人：** Paul Manning | **文字编辑：** Kim Burton-Weisman |
| **首席编辑：** Douglas Pundick | **排版：** Bytheway Publishing Services |
| **技术审校：** Felipe Laso Marsetti | **索引制作：** SPi Global |
| **编辑委员会：** Steve Anglin, Ewan Buckingham, Gary Cornell, Louise Corrigan, Morgan Ertel, Jonathan Gennick, Jonathan Hassell, Robert Hutchinson, Michelle Lowman, James Markham, Matthew Moodie, Jeff Olson, Jeffrey Pepper, Douglas Pundick, Ben Renow-Clarke, Dominic Shakeshaft, Gwenan Spearing, Matt Wade, Tom Welsh | **美术设计：** SPi Global |
| | **封面图片艺术家：** Corné van Dooren |
| | **封面设计师：** Anna Ishchenko |
| **协调编辑：** Jill Balzano | |

*献给我的妻子和儿子，妮可和芬恩，是他们让我感到幸福和被爱。*

## 内容速览

- 关于作者
- 关于封面图片艺术家
- 关于技术审校
- 致谢
- 引言
- 第一天：Objective-C、Xcode 与 iOS SDK 基础工作
  - 第 1 章：设计与规划我们的 App
  - 第 2 章：配置我们的 App 以进行开发
  - 第 3 章：设置我们的 Xcode 项目
  - 第 4 章：Objective-C 和 Xcode：开发一个 21 点游戏
- 第二天：使用故事板构建用户界面
  - 第 5 章：iPhone App 导航、视图和视图控制器
  - 第 6 章：视图、控件、相机，行动起来！
- 第三天：处理数据
  - 第 7 章：表视图、数组和字典——我的天！
  - 第 8 章：使用 Core Data 进行数据持久化
  - 第 9 章：iOS 皮肤定制：让你的应用更“舔”
- 第四天：从通讯录和 Facebook 导入生日
  - 第 10 章：从通讯录导入生日
  - 第 11 章：使用 Facebook 和 iOS 6 社交框架
  - 第 12 章：设置和本地通知
- 第五天：最后的润色
  - 第 13 章：发布之前：提高 App Store 成功概率
  - 第 14 章：提交我们的 App
- 索引