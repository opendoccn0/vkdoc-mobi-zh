# 第 1 章：表视图快速入门

- 什么是表视图？
- 表视图的解剖结构
- 创建简单的表视图应用
  - 创建应用骨架
  - 生成一些数据
  - 创建表视图
    - 遵守表视图协议
    - 连接数据源和委托
    - 显示数据
      - `numberOfSectionsInTableView( :)`
      - `tableView:numberOfRowsInSection( :)`
    - 创建单元格
      - 创建原型单元格
      - 配置单元格
  - 运行应用
  - 添加交互性
    - `tableView:didSelectRowAtIndexPath:`
  - 理解应用对象如何协同工作
- 总结

## 第 2 章：表视图的整体架构

- 理解表视图
- 使用`UITableView`家族
  - `UITableView`类层次结构
  - 选择表视图类型
    - 纯文本表
    - 索引表
    - 分段表
    - 分组表
  - 设置表视图尺寸
  - 控制`UITableView`的背景
  - `UITableView`从`UIScrollView`继承的内容
- 创建`UITableView`
  - 在 Interface Builder 中创建`UITableView`
  - 以编程方式创建`UITableView`
  - 使用`UITableViewController`创建`UITableView`
- 总结