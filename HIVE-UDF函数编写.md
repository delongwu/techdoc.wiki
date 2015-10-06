# Hive 自定义函数编写实例介绍
## 1.Hive自定义函数概述
Hive提供两种方式要扩展其函数功能，一种是Hive的UDF函数，使用 Java语言来实现；另外一种是transform方式，可以使用任务语言编写程序，包含Python，Perl等。
无可否认，在hive环境下，学会自定义函数的编写将大大的优化我们的作业，让我们的统计任务更加优美和酸爽！本编文章将花大篇幅来讲解。没讲对的地方也请各位指出。

本篇文章主要介绍使用Java编写UDF。
	Hive 自定义函数主要包含以下三种：
（1）	UDF（user-defined function）
单独处理一行，输出也是以行输出。许多Hive内置字符串，数学函数，时间函数都是这种类型。大多数情况下编写对应功能的处理函数就能满足需求。如：concat, split, length ,rand等。这种UDF主要有两种写法：继承实现UDF类和继承GenericUDF类（通用UDF）。
（2）	UDAF（user-defined aggregate function）
    用于处理多行数据并形成累加结果。一般配合group by使用。主要用于累加操作，常见的函数有max， min， count， sum，collect_set等。这种UDF主要有两种写法：继承实现 UDAF类和继承实现AbstractGenericUDAFResolver类。
（3）	UDTF（user-defined table function）
处理一行数据产生多行数据或者将一列打成多列。 如explode, 通常配合Lateral View使用，实现列转行的功能。parse_url_tuple将一列转为多列。

在决定编写自己的函数，请先看看Hive中已经有了自己函数：
show functions ; --查看已有函数：
describe function concat; -- 查看函数用法
describe function extended concat; -- 查看函数的用户和示例

如果文档不详细，可以查看官方文档：
https://cwiki.apache.org/confluence/display/Hive/LanguageManual+UDF
对于数据工厂新增的函数，可以参看：
http://d.wsd.com/hivefunctionhelp.html

如果你决定编写自己函数，下面是不错的示例：
https://cwiki.apache.org/confluence/display/Hive/HivePlugins
https://cwiki.apache.org/confluence/display/Hive/GenericUDAFCaseStudy
https://cwiki.apache.org/confluence/display/Hive/DeveloperGuide+UDTF
http://blog.matthewrathbone.com/2013/08/10/guide-to-writing-hive-udfs.html
http://www.baynote.com/2012/11/a-word-from-the-engineers/
当然有源码和javadoc参考会使你更加得心应手， 里面包含很多UDF函数，可以慢慢琢磨和提高，总可以找到你需要的应用场景。
Hive 源码：https://github.com/apache/hive/
Hive支持函数: https://github.com/apache/hive/blob/trunk/ql/src/java/org/apache/hadoop/hive/ql/exec/FunctionRegistry.java
Hive 0.12.0 Javadoc： http://hive.apache.org/javadocs/r0.12.0/api/

另外了解Hive的对象模型和序列化知识对编写GenericUDF, UDAF有所帮助：
关于Hive的对象模型： http://www.slideshare.net/zshao/hive-object-model
序列化： https://cwiki.apache.org/confluence/display/Hive/SerDe
http://www.slideshare.net/zshao/hive-serde-and-lazyserde
