# Architecture


采用MVC架构

![](https://ke.xeonforce.com/index.php?share/file&user=526&sid=ZatxiXSq)

* Model（模型）是应用程序中用于处理应用程序数据逻辑的部分。


　　通常模型对象负责在数据库中存取数据。


* View（视图）是应用程序中处理数据显示的部分。


　　通常视图是依据模型数据创建的。


* Controller（控制器）是应用程序中处理用户交互的部分。


　　通常控制器负责从视图读取数据，控制用户输入，并向模型发送数据。

# 代码结构

|一级目录|二级目录|描述|
|------|:------:|:-------|
|根目录|	       |共享类|
|manifests|	|	安卓主界面|
|java	|activity|	控件按钮活动|
|java	|adapter|	控件适配器|
|java	|asynctask|	异步任务机制|
|java	|bean|	多重继承功能|
|java	|config|	配置文件|
|java	|dbadapter|	数据库适配器|
|java	|fragment|	声明周期处理事件|
|res	|color|	界面颜色|
|res	|drawable|	界面图片|
|res	|layout|	界面框架|
|res	|minmap|	app启动图标|
|res	|values|	界面设置|
|assets	|	|界面资源|