
##1. Overview
  SpringSide 5.0 最先复活的模块，在Apache Commons Lang 与 Google Guava基础上，参考各门各派的精华。

   文章整理中，一团乱麻。

##2. 文本操作

###2.1 String
   Apache Commons Lang的StringUtils有各家里最全面的NullSafe的String工具函数。
   在某些场合，

###2.2 Encode
  Apache Commons Lang提供XML/HTML的编码，JDK提供URL的编码，


##3. 集合



##4. 反射
   三家的Reflections类都不够粗暴，不能完全无视private/protected修饰符强制访问。因此SpringSide Core自行编写了一个粗暴型的，聚合各家函数的Relections。

### 4.1 Reflections
  提供反射调用函数和getter/setter函数以及直接绕过getter/setter直接访问属性的能力。  
  无视private/protected/public修饰符的关键是Class.getDeclaredMethods()函数，它与Class.getMethods()比，能返回private的函数，但只能返回当前类的(不会继承于父类的函数一起返回)，然后可以method.setAccessible(true)来强制转换，当然，这并不总是成功，因为SecurityManager有时候会干预。

  提供反射获取Class声明中的泛型参数，例子是public UserDao extends HibernateDao<User>，获得User.class.注意这个User是定义在父类旁边的，这也是Java泛型中唯一能反射获得Class的地方。
  
##5. 通用
###5.1 Assert防御式 编程
   三家都有提供校验参数的防御式编程API，选用Apache Commons Lang的Validate。  
   一开始用的是Spring的Assert，但Assert很容易和junit的弄乱，而且校验函数没有返回输入参数的能力，而且出错信息也没有格式化字符串+自定义参数的能力， 而Guava的类名叫Preconditions太长太怪，所以最后选了Apache的。


###5.1 异常
   Springside-core自己感觉常用需求整理了Exceptions。

* unchecked(), 将CheckedException转化为RuntimeException的方法
* getStackTraceAsString(), 将整个Exception Stack所有消息转化为一个String
* isCausedBy(), 判断异常是否由某些底层异常引起

##6. 并发

* sleep函数，屏蔽了Checked的InterruptedException.
* 仿照JDK的shutdown/shutdownNow中的注释，提供了一个有超时控制，而且先尝试shutdown，超时了再尝试shutdownNow的gracefulShutdown()函数以及直接调用shutdownNow()并等待结束。
* 简化了Google ThreadFactoryBuilder的调用。
* 还有一个NoExceptionWrapper，保证不会有Exception抛出到线程池的Runnable，防止用户没有捕捉异常导致中断了线程池中的线程。
##7. IO
  



