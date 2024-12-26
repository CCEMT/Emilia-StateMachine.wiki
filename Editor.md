# Editor

## BuildPipeline

数据构建管线介绍：[DataBuildPipline](https://github.com/CCEMT/Emilia-Kit)

StateMachineBuildPipeline

**DataBuild**  

* BuildParameters 构建参数
* BuildState 构建状态以及子状态机的处理
* BuildTransition 构建转换以及任意状态的处理
* StateMachineBuild 数据组装

**DataPostproces**  

* LinkPostproces 为Condition生成Link的StateComponent
* DependencyPostproces 为StateComponent生成所依赖的StateComponent

**DataOutput**  

* OutputToEditor 输出到Editor作为缓存
* OutputToFile 输出作为Runtime的文件
* OutputToRunner 输出到Runner进行热重载
