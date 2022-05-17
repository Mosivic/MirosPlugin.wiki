>插件提供三种状态机
1. StateMachine,推荐使用的状态机.利用Godot引擎的节点树模型,构建状态树模型,是状态机的完整版.
2. OneState,能够快速创建状态机, 将该节点添加为子节点, 然后在单脚本中绑定状态函数, 特点是可以多个状态共存, 快速使用.
3. OneStateLite, 为OneState的轻量版, 去除了多状态, 同时只能处于一种状态中.

从性能上看 StateMachine > OneStateLite >= OneState

## StateMachine
### 定义状态
* 添加状态机与状态节点,状态节点继承StateTask类:
* ![image](https://user-images.githubusercontent.com/32808744/168814046-6a2a913c-4d7b-46ac-8cf9-63cc3de0c3d8.png)
* 编辑状态节点脚本
``` gdscript
# 可以重写以下函数
# 进入状态
_enter_task():
# 结束状态
_exit_task():
# 固定帧率执行状态任务
_physics_process_task(delta):
# 变化帧率执行状态认为
_process_task(_elta):
```
### 切换状态
``` gdscript
onready var machine = $StateMachine
# 切换指定状态
machine.select("Idle")
# 回退到上层状态
mahine.back() 
```
## OneState
### 定义状态
``` gdscript
onready var one_state = $OneState

func _ready():
	setup_state()

func setup_state():
        # 绑定状态idle,绑定process函数idle
	one_state.set_state_func(funcref(self,"idle"),["idle"],one_state.FUNC_TYPE.PROCESS)

        # 绑定状态run,绑定physics_process函数run
	one_state.set_state_func(funcref(self,"run"),["run"],one_state.FUNC_TYPE.PHYSICS_PROCESS)

        # 绑定状态attack,绑定进入状态(进入时执行一次)函数attack
	one_state.set_state_func(funcref(self,"attack"),["attack"],one_state.FUNC_TYPE.SHOT)

         # 绑定状态attack,绑定结束状态(结束时执行一次)函数attack_over
        one_state.set_state_func(funcref(self,"attack_over"),["attack"],one_state.FUNC_TYPE.SHOT_OVER)

	# 绑定多状态 idle attack run,执行进入函数test
        one_state.set_state_func(funcref(self,"test"),["idle","run","attack"],one_state.FUNC_TYPE.SHOT)

func idle():
	print("Idle")

func run():
	print("Run")

func attack():
	print("Attack")

func attack_over():
	print("Attack Over")

func test():
	print("Idle/Run/Attack?")
```
### 切换状态
``` gdscript
# 切换到指定状态
one_state.change_state(["idle"])
# 移除当前状态中的单个状态
remove_single_state("Idle")
# 添加单个状态进入当前状态
add_single_state("Run")
```

## OneStateLite
使用如OneState,但只能绑定单状态
``` gdscript
onready var one_state = $OneState

func _ready():
	setup_state()

func setup_state():
	one_state.set_state_func(funcref(self,"idle"),"idle",one_state.FUNC_TYPE.SHOT)
	one_state.set_state_func(funcref(self,"run"),"run",one_state.FUNC_TYPE.SHOT)
	one_state.set_state_func(funcref(self,"attack"),"attack",one_state.FUNC_TYPE.SHOT)
	
func idle():
	animation_player.play("idle")

func run():
	animation_player.play("run")

func attack():
	animation_player.play("attack")
```
### 切换状态
``` gdscript
# 切换到指定状态
one_state.change_state(["idle"])
```