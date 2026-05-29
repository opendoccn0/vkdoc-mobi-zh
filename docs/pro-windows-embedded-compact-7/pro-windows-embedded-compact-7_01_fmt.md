# Windows Embedded Compact 7 专业指南

## 设备驱动开发

Abraham Kcholi 著

[www.it-ebooks.info](http://www.it-ebooks.info/)

版权 © 2011 归 Abraham Kcholi 所有

保留所有权利。未经版权所有者及出版商的书面许可，不得以任何形式或任何方式（电子或机械，包括影印、录制或任何信息存储与检索系统）复制或传播本作品的任何部分。

ISBN-13（平装版）：978-1-4302-4179-9
ISBN-13（电子版）：978-1-4302-4180-5

本书中可能出现商标名称、徽标和图像。对于商标名称、徽标或图像的每一次出现，我们并非均使用商标符号，而是仅以编辑方式使用这些名称、徽标和图像，以维护商标所有者的权益，并无意侵犯商标权。

本出版物中使用的商业名称、商标、服务标记及类似术语，即使未予明确标识，也不应被视为对其是否受专有权利保护的表述。

总裁兼出版人：Paul Manning
首席编辑：Ewan Buckingham
技术审校：Valter Minute
编辑委员会：Steve Anglin, Mark Beckner, Ewan Buckingham, Gary Cornell, Morgan Ertel, Jonathan Gennick, Jonathan Hassell, Robert Hutchinson, Michelle Lowman, James Markham, Matthew Moodie, Jeff Olson, Jeffrey Pepper, Douglas Pundick, Ben Renow-Clarke, Dominic Shakeshaft, Gwenan Spearing, Matt Wade, Tom Welsh
协调编辑：Jessica Belanger
文字编辑：Lori Cavanaugh
制作支持：Patrick Cunningham
插图师：SPi Global
索引编制：BIM Indexing & Proofreading Services
封面设计：Anna Ishchenko

本书通过 Springer Science+Business Media, LLC. 在全球图书贸易中发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springeronline.com`。

如需翻译相关信息，请发送电子邮件至 `rights@apress.com`，或访问 `www.apress.com`。

Apress 及 friends of ED 书籍可批量购买用于学术、企业或促销用途。大多数图书也提供电子版及许可证。更多信息，请参考我们的特殊批量销售–电子书许可网页：`www.apress.com/bulk-sales`。

本书中的信息按“原样”分发，不提供任何担保。尽管在编写本作品时已采取一切预防措施，但作者和 Apress 均不对任何个人或实体因本作品所含信息直接或间接引起的任何损失或损害承担责任。

作者在本文中引用的任何源代码或其他补充材料，读者可访问 `www.apress.com` 获取。关于如何查找本书源代码的详细信息，请访问 `http://www.apress.com/source-code/`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 目录速览

## 关于作者 …………………………………………………………………………… xiii

## 关于技术审校 ……………………………………………………………………… xiv

## 致谢 ………………………………………………………………………………… xv

## 引言 ………………………………………………………………………………… xvi

## 第 1 章：Windows Embedded Compact 设备驱动开发基础 … 1

## 第 2 章：行业工具 ……………………………………………… 21

## 第 3 章：首先设计你的设备驱动程序！ … 45

## 第 4 章：掌握硬件环境 … 55

## 第 5 章：设备驱动程序注册表设置 … 69

## 第 6 章：理解设备驱动程序类型 … 81

## 第 7 章：流设备驱动程序的本质 … 91

## 第 8 章：设备驱动程序的 I/O 与中断 … 127

## 第 9 章：设备 I/O 控制处理 … 145

## 第 10 章：网络驱动程序接口规范与网络设备驱动程序 … 159

## 第 11 章：调试设备驱动程序 … 191

## 第 12 章：使用 CTK 开发测试代码 … 227

## 索引 … 255

iii

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 目录

## 关于作者 … xiii

## 关于技术审校 … xiv

## 致谢 … xv

## 引言 … xvi

## 第 1 章：Windows Embedded Compact 设备驱动程序开发基础 … 1

### 本章内容包括： … 1

### 嵌入式操作系统架构 … 1

### 微内核架构 … 2

# 宏内核架构

# Windows CE 系统架构与 I/O 处理

## 设备驱动程序相关的系统组件

## Windows Embedded Compact 7 内存架构

## 输入/输出处理

## Windows Embedded Compact 设备驱动程序模型

### 原生 Windows CE 设备驱动程序

### Windows Embedded Compact 中的流接口设备驱动程序

### 单层与分层设备驱动程序

### 内核模式或用户模式下的 Windows Embedded Compact 设备驱动程序

#### 内核模式设备驱动程序

#### 用户模式设备驱动程序

iv

[www.it-ebooks.info](http://www.it-ebooks.info/)

■ 目录

- 加载与卸载设备驱动程序
    - 加载流式接口设备驱动程序
- 章节总结
- **第 2 章：必备工具**
    - 本章内容：
    - `Visual Studio 2008`
        - `Visual Studio 2008` 与 `Platform Builder` IDE
        - 远程工具
    - `Platform Builder`
        - `Platform Builder` 目录树
        - `Platform Builder` IDE
    - 构建系统
        - 概述
        - 构建工具
        - 如何准备开发环境
    - 设备驱动程序开发工具包

# 第 3 章：请先设计你的设备驱动程序！

## 本章内容

## 设备驱动程序的位置

### BSP

### 特定操作系统设计

### `PUBLIC` 树

### 决定模式

#### 内核模式

#### 用户模式

### 注册表

### 设备驱动程序类型

### 设备驱动程序特性

#### 直接内存访问

#### 中断支持

#### 电源管理支持

#### `IO` 控制代码

### 设计物理设备驱动程序（`PDD`）

### 为测试而设计

### 章节总结

## 第 4 章：掌握硬件环境

---

**附录/其他章节内容**

### CEDDK 动态链接库

### 注册表辅助库

### TRACE32-ICD

#### 概述

#### 如何准备跟踪工具

### 设备驱动程序向导

#### 概述

#### 最佳实践

### 章节总结

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 本章内容包括

## 引言

## `I/O` 设备寄存器

### 状态寄存器

### 控制寄存器

### 数据寄存器

### 访问寄存器

## `I/O` 设备中断

### 中断优先级

### 中断向量

### 信号机制