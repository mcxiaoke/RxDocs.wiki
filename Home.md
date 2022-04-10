[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

RxJava是 [ReactiveX (Reactive Extensions)](http://reactivex.io/) 在JVM上的一个实现，ReactiveX使用Observable序列组合异步和基于事件的程序。

更多关于ReactiveX的资料，可以查看 [ReactiveX 介绍](https://github.com/mcxiaoke/RxDocs/blob/master/docs/Intro.md) 页面。

### RxJava 是轻量级的

RxJava尽力做到非常轻巧。它仅关注Observable的抽象和与之相关的高层函数，实现为一个单独的JAR文件。You could implement a composable Future that is similarly unbiased, but <a href="http://doc.akka.io/docs/akka/2.2.0/java.html">Akka Futures</a> for example come tied in with an Actor library and a lot of other stuff.)

### RxJava 是一个多语言实现

RxJava 支持Java 6或者更新的版本，以及其它的JVM语言如 [Groovy](https://github.com/ReactiveX/RxGroovy), [Clojure](https://github.com/ReactiveX/RxClojure), [JRuby](https://github.com/ReactiveX/RxJRuby), [Kotlin](https://github.com/ReactiveX/RxKotlin) 和 [Scala](https://github.com/ReactiveX/RxScala)。

RxJava 可用于更多的语言环境，而不仅仅是Java和Scala，而且它致力于尊重每一种JVM语言的习惯。(<a href="https://github.com/Netflix/RxJava/pull/304">我们仍在努力</a>)

### RxJava 第三方库

下面是可与RxJava协作的第三方库：

* [Hystrix](https://github.com/Netflix/Hystrix/wiki/How-To-Use#wiki-Reactive-Execution) - 用于分布式系统的一个延时和容错处理框架
* [Camel RX](http://camel.apache.org/rx.html)  - 一个用于[Apache Camel](http://camel.apache.org/components.html) 的 RxJava 兼容层
* [rxjava-http-tail](https://github.com/myfreeweb/rxjava-http-tail) - 让你可以跟踪HTTP日志，就像使用 `tail -f` 一样
* [mod-rxvertx - Extension for VertX](https://github.com/vert-x/mod-rxvertx) - 使用 RxJava 封装的VertX库
* [rxjava-jdbc](https://github.com/davidmoten/rxjava-jdbc) - 使用RxJava流式处理JDBC连接，还支持语句的函数式组合
* [rtree](https://github.com/davidmoten/rtree) - 使用RxJava实现的一个纯内存的可变的R-tree和R*-tree
