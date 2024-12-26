# Runtime

运行时遵循通过Asset创建运行器  
StateMachineAsset创建StateMachine  
StateAsset创建State  
...  

## StateMachine

数据结构

StateMachine  
——State  
————StateComponent  
————Transition  
——————Condition  

userVariablesManage：asset中克隆出来的参数

内置参数

* stateVariablesManage：状态参数（当状态切换时会清空）
* stateMachineVariablesManage：状态机参数（当状态机被清理时才会被清空）

内置参数设计的意义是为了让使用者尽量的少去定义参数

~~~csharp
public class AwaitComponentAsset
{
    [LabelText("等待时间")]
    public float time;
}

public class AwaitComponent
{
    public const string AwaitKey = "AwaitKey";

    protected override async XTask OnRun()
    {
        stateMachine.stateVariablesManage.SetValue(AwaitKey, false);
        await Delay(componentAsset.time);
        stateMachine.stateVariablesManage.SetValue(AwaitKey, true);
    }
}

public class AwaitEndCondition
{
    public override bool IsSuccess(IStateMachine stateMachine)
    {
        return stateMachine.stateVariablesManage.GetValue<bool>(AwaitComponent.AwaitKey);
    }
}
~~~

这样写相当于把Await作为了一个内置的Key，使用者省去了创建参数与选择参数的过程  

**原过程**->创建Await组件->创建参数awaitKey并选择类型为bool->将await组件的参数设置为awaitKey->创建条件AwaitEnd->将AwaitEnd条件的参数设置为awaitKey  

**现过程**->创建Await组件->创建条件AwaitEnd  
