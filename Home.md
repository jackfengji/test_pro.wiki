在这里放一些关于Dpark简单和必要的介绍

## User Guide
##### (下载源代码和安装指导)[https://github.com/jackfengji/test_pro/wiki/%E4%B8%8B%E8%BD%BD%E5%92%8C%E5%AE%89%E8%A3%85]   
1. 如何下载源代码 
2. 如何安装在mesos上并进行必要的配置

##### 使用Dpark   
1. 一些简单的例子，例如：计算PI、word count等，希望能使用到基本的parallelize, textFile, filter, map, reduce   
2. 如何在本机、多线程、mesos上运行dpark程序   
3. Dpark一些基本原理的说明：关于RDD的变换和操作，惰性特点，缓存
4. 对RDD支持的api的说明   
5. 其他：例如logging，profile，序列化对象，Accumulator，broadcast, Aggeregator   
6. 针对api的例子：flatMap, union, cache, groupByKey, combineByKey, reduceByKey, collect, collectAsMap, count, foreach, saveAsTextFile, 可使用的例子有高级版word count、session活动统计   


## developer guide
##### Dpark的原理    
##### RDD背后的一些原理以及如何拓展RDD支持的操作
##### 如何拓展Dpark使其支持mesos之外的框架