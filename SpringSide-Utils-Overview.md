
# 1. Overview
  SpringSide 5.0 最先复活的模块，在直接依赖Apache Commons Lang 与 Google Guava基础上，参考其他各门各派的精华进行移植。

* **框架/容器随身自带**：Spring，Netty，Tomcat，Jetty，ElasticSearch，Cassandra等
* **专门的类库**：Jodd,  Apache Common IO，Common Collections，JCTool等
* **大厂的开源类库**：Facebook JCommon，twitter commons，linkedin-utils等

已发布到 Maven 中央库
```
<dependency>
    <groupId>io.springside</groupId>
    <artifactId>springside-utils</artifactId>
    <version>5.0.0-RC1</version>
</dependency>
```


内里乾坤：

1. [High-Performance-Utils](High-Performance-Utils): 高性能的Util库
1. [Base-Utils](Base-Utils): 基本操作
1. [Text](Text): 文本操作
1. [Date](Date): 日期操作
1. [Collection](Collection): 集合操作
1. [Concurrency](Concurrency): 线程与并发操作
1. [Reflection](Reflection): 反射操作
1. [IO](IO): IO与文件操作
1. [Other-Utils](Other-Utils): 其他操作