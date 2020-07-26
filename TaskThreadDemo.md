异步Async在.net中是一个常用的知识点，关于异步方法的调用，Demo中给了三种情况：
1.Task.Run 依次调用
2.直接new Task，同时调用，相同入参
3.Task.Factory.StarNew同时调用，不同入参，分别返回结果

项目代码：[TaskThreadDemo](https://github.com/axzxs2001/Asp.NetCoreExperiment/tree/master/Asp.NetCoreExperiment/CSharp/TaskThreadDemo)