# Architecture


采用MVC架构

![](http://images.cnitblog.com/news/24634/201409/031757381724964.gif)

* Model（模型）是应用程序中用于处理应用程序数据逻辑的部分。


　　通常模型对象负责在数据库中存取数据。


* View（视图）是应用程序中处理数据显示的部分。


　　通常视图是依据模型数据创建的。


* Controller（控制器）是应用程序中处理用户交互的部分。


　　通常控制器负责从视图读取数据，控制用户输入，并向模型发送数据。

# GoDai app的基本结构

* [GoDai结构图](https://ke.xeonforce.com/index.php?share/file&user=526&sid=UNiMHOmj)

* 界面层：app的基础界面，显示相关功能按钮及数据视图。

* 控制层：定义app的行为和动作映射，通过对界面层的监听，实现界面的跳转和数据的输入输出

* DAO层：通过控制层反馈的动作，实现对相关数据的处理和应用，之后再通过控制层返回给界面层。

# 代码结构

|一级目录|二级目录|描述|
|------|:------:|:-------|
|根目录|	       |共享类|
|manifests|	|	安卓主界面|
|java	|activities|	控件按钮活动|
|java	|domain|	获取设置数据|
|java	|adapter|	控件适配器|
|java	|database|	数据库建立|
|java	|Service|	数据库操作|
|java	|fragment|	声明周期处理事件|
|res	|drawable|	界面图片|
|res	|layout|	界面框架|
|res	|menu|	        界面菜单|
|res	|minmap|	app启动图标|
|res	|values|	界面设置|
|assets	|	|界面资源|