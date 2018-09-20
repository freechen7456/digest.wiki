# Spark技巧

* [设置Spark属性](#设置spark属性)

* [查看Spark属性](#查看spark属性)

* [Spark属性一览](Spark属性一览)

***

## 设置Spark属性

Spark属性控制大部分的应用程序设置，并且为每个应用程序分别配置它。这些属性可以

1. 直接在 __`SparkConf`__ 上配置，然后传递给 __`SparkContext`__ 。
   
    val conf = new SparkConf()  
    conf.setXXX("value")  
    conf.set("key", "value")  
    val sc = new SparkContext(conf)

2. 在 __`命令行`__ 上指定。

    --conf "key=value"

3. 在 __`conf/spark-defaults.conf`__ 中指定。

    key=value

***

## 查看Spark属性

__`Spark Web UI`__ 在 __`Environment`__ 标签中列出了所有的Spark属性。这对你确保设置的属性的正确性是很有用的。  
*注意：*  
只有通过 __`spark-defaults.conf`__ , __`SparkConf`__ 以及 __`命令行`__ 直接指定的值才会显示。  
对于其它的配置属性，你可以认为程序使用的默认值。
