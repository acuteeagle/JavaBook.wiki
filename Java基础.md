
# JVM虚拟机

# 高并发编程
* volatile  
MESI缓存一致性，单核CPU缓存修改刷回主存，并通知其他CPU缓存更新。JVM底层OderAccess::fence通过汇编lock add1实现。  
* CAS原理
* sychronized原理

# 应用框架
## spring框架 
* spring事务传播模式  
REQUIRED 、SUPPORTS、MANDATORY、NEVER  
* spring扩展修改  
https://juejin.cn/post/7145084738775023646  
* spring观察者模式 
https://juejin.cn/post/7214699255507959869  

## Netty框架  
汇编层epoll_create、epoll_ctl、epoll_wait三个指令  

# 数据结构和算法  


3.算法题目<br>
4.高并发编程<br>
5.基础框架原理及设计思想(spring、)<br>
6.JAVA数据结构原理<br>
7.volatile:MESI缓存一致性，单核CPU缓存修改刷回主存，并通知其他CPU缓存更新。JVM底层OderAccess::fence通过汇编lock add1实现。<br>
8.CAS:汇编cmpxchg指令实现。<br>
9.sychronized底层实现。
9.netty中nio,epoll_create、epoll_ctl、epoll_wait三个指令。<br>

10.spring观察者模式<br>一个事件执行后调用一系列操作。
https://juejin.cn/post/7214699255507959869<br>
11.spring回调模式<br>一个可重用的、大范围的方法中调用若干个不确定的方法或一系列不确定的操作。

12.spring事务传播模式(REQUIRED 、SUPPORTS、MANDATORY、NEVER)<br>
https://www.baeldung.com/spring-transactional-propagation-isolation<br>

13.代理模式<br>

14.spring扩展修改<br>


# 附录  
x86指令:
https://www.cs.virginia.edu/~evans/cs216/guides/x86.html<br>
java api:
https://docs.oracle.com/en/java/javase/17/docs/api/index.html<br>
java virtual machine special:
https://docs.oracle.com/javase/specs/index.html<br>
JVM指令:
https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-6.html

DPDK技术介绍. 
https://zhuanlan.zhihu.com/p/547625974

读书：
https://mp.weixin.qq.com/s?__biz=MzA4OTkyNjE2OA==&mid=2247496090&idx=2&sn=1c3cee10e3ada3f571950b5150dfecf6&chksm=9011ceeda76647fb04b1d721f17d5f99f0af8bcbbdd8841d5349034b05a08bfdd8ed6350fb4d&scene=27
