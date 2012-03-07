## 初步认识Dpark
我们首先将通过两个很简单的例子来初步认识一下Dpark。

##### 例子一：估算π
一个估算PI很简单的办法是生成一系列在单位正方形((-1, -1) 到 (1, 1))的随机点，计算它们当中有多少是落在单位圆当中的。由于单位元的面积是PI，而单位正方形的面积是4，所以这个的概率应该是PI/4。如果我们取的点数越多，则计算出来的PI越精确。

这个算法的普通Python实现如下：  
 
    from random import random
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

代码和之前的版本的区别主要如下：

1. 我们新建了一个DparkContext，我们可以在此处规定希望与哪个Mesos主机进行沟通，具体请见[第二部分](http://url)。
1. 由于普通的变量并不能在并行计算过程当中被共享，所以我们新建了一个累加器来进行统计。
1. 为了区分累加器和普通的变量，使用add方法代替了操作符+，并且在print的时候，需要使用count.value。
1. dpark.parallelize(range(0, N), 10)将一个列表变为一个弹性分布式数据集(RDD)。它接受两个参数，第一个是列表类型，第二个表示是分割的块数。对于这句话来说，Dpark会将这个列表分为10块，并分布式的执行10个任务。
1. RDD的foreach函数接受一个函数作为参数，在进行计算的时候，这个函数及其所需要的闭包(closure)会和RDD的一块数据被序列化后传递到目标机器上进行计算。


#### 例子二：简单的word count
我们假设现在有一个文件，文件当中每一行都是一些句子，需要统计某一个单词在其中出现的次数。

普通的Python实现为：

    def word_count(file_path, word):
        count = 0
        for line in open(file_path).readlines():
            if word in line.strip():
                count += 1
        print word, 'count:', count

变为Dpark的并行实现就是：

    from dpark import DparkContext
    
    def word_count(file_path, word):   
        dpark = DparkContext()
        f = dpark.textFile(file_path, splitSize=16<<20)
        
        print word, 'count:', f.map(lambda line: line.strip()).filter(lambda line: word in line).count()

1. 这里使用textFile将一个文件变为一个RDD，其中splitSize定义了多大为一块，Dpark会自动将每一行作为一个元素以供之后的各种操作使用，当然这儿的读取文件是惰性的，也就是说只有当你进行一系列变换的时候才会真正的去读取文件。
1. map的作用是对RDD中的元素进行变换。
1. filter的作用是对RDD中的元素进行过滤。
1. count将统计出RDD中一共有多少个元素。