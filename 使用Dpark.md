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


