### 初步认识Dpark
我们首先将通过两个很简单的例子来初步认识一下Dpark。

###### 例子一：估算π
一个估算PI很简单的办法是生成一系列在单位正方形((-1, -1) 到 (1, 1))的随机点，计算它们当中有多少是落在单位圆当中的。由于单位元的面积是PI，而单位正方形的面积是4，所以这个的概率应该是PI/4。如果我们取的点数越多，则计算出来的PI越精确。

这个算法的普通Python实现如下：  
 
    N = 100000
    count = 0
    for i in range(0, N):
        x = random() * 2 - 1
        y = random() * 2 - 1
        if x * x + y * y < 1:
            count += 1

    print 'PI is roughly', 4.0 * count / N

将其做一点点修改即可使用Dpark来实现这个算法：

    from dpark import DparkContext
    dpark = DparkContext()
    count = dpark.accumulator(0)

    def random_once(*args, **kwrgs):
        x = random() * 2 - 1
        y = random() * 2 - 1
        if x * x + y * y < 1:
            count.add(1)

    dpark.parallelize(range(0, N), 10).foreach(random_once)
    print 'PI is roughly', 4.0 * count.value / N

代码和之前的线性版本的区别主要如下：

1. 我们新建了一个DparkContext，我们可以在此处规定希望与哪个Mesos主机进行沟通，具体请见[第二部分](http://url)。
1. 由于普通的变量并不能在并行计算过程当中被共享，所以我们新建了一个累加器来进行统计。
1. 之前的for循环由foreach代替。
1. 为了区分累加器和普通的变量，使用add方法代替了操作符+，并且在print的时候，需要使用count.value。
1. 最关键的是dpark.parallelize(range(0, N), 10)这句话，它接受两个参数，第一个是列表类型，第二个表示是分割的块数。对于这句话来说，Dpark会将这个列表分为10块，并分布式的执行10个任务。
