1.两种提交模式的计算公式：
1）、yarn-client资源计算：
    total vores = executor-cores * num-executors + spark.yarn.am.cores
    total memory = (executor-memory + spark.yarn.executor.memoryOverhead) * num-executors + (spark.yarn.am.memory + spark.yarn.am.memoryOverhead)
2）、yarn-cluster资源计算：
    total vores = executor-cores * num-executors + spark.driver.cores
    total memory = (executor-memory + spark.yarn.executor.memoryOverhead) * num-executors + (spark.driver.memory + spark.driver.memoryOverhead)
 由上公式可知，spark的资源占用计算，关键是spark的memoryOverhead的计算。



Yarn-client模式：worker将task执行的情况和执行结果返回给driver而不是am
       总结以上两种方式提交任务，Driver与集群的通信包括：
                1. Driver负责应用程序资源的申请
                2. 任务的分发。
                3. 结果的回收。

                4. 监控task执行情况。