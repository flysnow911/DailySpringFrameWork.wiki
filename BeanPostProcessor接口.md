在Spring Framework过程中，beanPostProcessor主要作用是，在各种bean实例化之后，bean初始化前后加下对bean的定制操作。实现beanPostProcessor接口后，复写两个方法：postProcessorBeforeInitialization()和postProcessorAfterInitialzation()，可以在
bean初始化前后定制化bean的操作。
![](https://raw.githubusercontent.com/wiki/flysnow911/DailySpringFrameWork/bean-post-processor.png)