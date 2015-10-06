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
处理一行数据产生多行数据或者将一列打成多列。
 如explode, 通常配合Lateral View使用，实现列转行的功能。parse_url_tuple将一列转为多列。

在决定编写自己的函数，请先看看Hive中已经有了自己函数：
show functions ; --查看已有函数：
describe function concat; -- 查看函数用法
describe function extended concat; -- 查看函数的用户和示例

如果文档不详细，可以查看官方文档：
https://cwiki.apache.org/confluence/display/Hive/LanguageManual+UDF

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

## 2.	Hive自定义函数编写实例及解析
下面的例子假设大家都已经装好环境，你可以使用javac -cp 方式编译，加上hive目录下jars进行编译。当然建议你使用maven或者eclipse在本地进行开发。
## 2.1 普通UDF编写示例及解析

编写UDF函数是比较简单的，大多数情况下，我们只需要编写UDF函数就可以满足需求。可以直接参考： https://cwiki.apache.org/confluence/display/Hive/HivePlugins
本例子来自Hadoop:The Definititive Guid 3rd Edition的例子。 strip实现的功能剔除字符串首尾空格或者剔除指定字符。实现方法是继承UDF类，编写不同的evaluate方法即可。
`import org.apache.commons.lang.StringUtils;`
`import org.apache.hadoop.hive.ql.exec.UDF;`
`import org.apache.hadoop.io.Text;`

`public class Strip extends UDF {`
	`private Text result = new Text();`

	`public Text evaluate(Text str) {`
		`if (str == null) {`
			`return null;`
		`}`

		`result.set(StringUtils.strip(str.toString()));`
		`return result;`
	`}`

	`public Text evaluate(Text str, String stripChars) {`
		`if (str == null) {`
			`return null;`
		`}`
		`result.set(StringUtils.strip(str.toString(), stripChars));`
		`return result;`
	`}`
`}`

这种简单UDF实现如下：
（1）	继承类org.apache.hadoop.hive.ql.exec.UDF；
（2）	至少实现一个evaluate()方法, evaluate 方法可以使用不同的参数。可支持的类型如下：
* public int evaluate();
* public int evaluate(int a);
* public double evaluate(int a, double b);
* public String evaluate(String a, int b, Text c);
* public Text evaluate(String a);
* public String evaluate(List<Integer> a);
* public List<Integer> evaluate(List<Integer> a);
* public Map<Integer, String> evaluate(Map<Integer,String> a);

注意Hive的Array对应的是Java的java.util.List，Hive中Map对应Java的java.util.Map。对于Java的原始类型和hadoop writable类型都是支持的，不过为了效率考虑，建议直接使用hadoop的writable类型（Text, IntWritable, LongWritable, DoubleWritable）。Hadoop io可以参看api：https://hadoop.apache.org/docs/r1.2.0/api/org/apache/hadoop/io/package-summary.html
运行方法：
`hive (default)> add jar /path2jar/example.jar;`
`hive (default)> create temporary function strip as 'com.tencent.safe.common.Strip;`
`hive (default)> select strip(‘ space will be strip ’) from dual;`

这样方法的缺点是内部使用类反射机制，并且不能很好的适应多个参数的变化。优点是编写起来确实很简单，基本人人都可以上手。我平时编写UDF，为了快速完成任务，也是用这种方法实现。
