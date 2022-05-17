### 动作-Action 使用

``` gdscript
extends Node2D

var action1
var action2

func _ready():
	test1()
        test2()

func _process(delta):
	action1.execute(delta)

# 创建测试动作1，只有执行函数
func test1():
	action1 = load("res://addons/miros/module/Action/ActionBase.gd").new("Print")
	action1.set_action(funcref(self,"Print"))
	action1.set_action_args({"name":"Joker"})

# 创建测试动作2，有执行函数，还有开始条件和结束条件
func test2():
	action2 =load("res://addons/miros/module/Action/ActionBase.gd").new("PrintTime")
	action2.set_action(funcref(self,"PrintTime"))
	action2.set_start_condition(funcref(self,"startCdt"))
	action2.set_over_condition(funcref(self,"overCdt"))
	action2.set_action_args({"name":"Lay"})

# 测试动作1的执行函数
func Print():
	print(action1.actionArgs["name"])

# 测试动作1的执行函数	
func PrintTime():
	print("Action2:Now Time:"+str(OS.get_unix_time()))

# 测试动作2的开始条件
func startCdt()->bool:
	if action2.actionLiveTime <2:
		print("Start:livetime:"+str(action2.actionLiveTime))
		return true
	return false

# 测试动作2的结束添加
func overCdt()->bool:
	if action2.actionLiveTime <1:
		print("Over:livetime:"+str(action2.actionLiveTime))
		return true
	return false
```

### 时间轴-Timeline使用
``` gdscript
### 时间轴系统测试 - OK
extends Node2D

func _ready():
	test()

func test():
	var timelineMgr = Miros.GetTimelineManager()
	var actionMgr = Miros.GetActionManager()
        # 创建时间轴实例
	var timeline = load("res://addons/miros/module/Timeline/TImeline.gd").new()
        # 创建5个动作，绑定测试函数
	var action1 = load("res://addons/miros/module/Action/ActionBase.gd").new("test2")
	var action2 = load("res://addons/miros/module/Action/ActionBase.gd").new("test3")
	var action3 = load("res://addons/miros/module/Action/ActionBase.gd").new("test4")
	var action4 = load("res://addons/miros/module/Action/ActionBase.gd").new("test1")
	var action5 = load("res://addons/miros/module/Action/ActionLibrary/ActionPrint.gd").new("test5")
	action1.set_action(funcref(self,"Print1"))
	action2.set_action(funcref(self,"Print2"))
	action3.set_action(funcref(self,"Print3"))
	action4.set_action(funcref(self,"Print4"))
        # 时间轴设置时间戳，将动作Action与设定时间传入
	timeline.AddStampAuto(1,action1)
	timeline.AddStampAuto(3,action2)
	timeline.AddStampAuto(3.5,action3)
	timeline.AddStampAuto(5,action4)
	timeline.AddStampAuto(6,action5)
        # 时间轴管理器添加时间轴实例
	timelineMgr.AddTimeline("test",timeline)
        # 时间轴管理器执行指定时间轴
	timelineMgr.RunTimeline("test")

func Print1():
	print("测试1")

func Print2():
	print("测试2")

func Print3():
	print("测试3")

func Print4():
	print("测试4")
```

### 行为树-BehaviorTree使用
``` gdscript
#---------------------
# 行为树的控制宿主
extends KinematicBody2D

export(Resource) var test_res  # 行为树数据，记录值行为树结点信息
export(Resource) var args_res  # 行为树中行为的参数，类似board

func _ready():
        # 除了设定args_res之外，还可以手动创建参数资源，其中"actor"为必须参数，设定为行为树宿主本身
	# var action_args = ActionArgs.new()
	# action_args.data["actor"] = self
	var engine = load("res://addons/miros/module/BehaviorTree/Util/BTEngine.gd").new(self,test_res.data,action_args)
	engine.set_active(true)

#---------------------
```

