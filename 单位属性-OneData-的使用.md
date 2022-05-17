 新建OneData结点设置为需要管理操控数据的宿主的子节点，在OneData中创建宿主的数据：
![image](https://user-images.githubusercontent.com/32808744/165815017-e4f53089-4e20-4082-bcc4-e49cbdd8cf61.png)
并指定data res，数据会加载与保存于res中.

``` gdscript
# 此为宿主脚本
extends KinematicBody2D

func _ready():
	add_hp()
	add_hp_zero_trigger()
	add_buff_poison()
	add_buff_hp_mutiply()
	
#How to use OneData
# 添加一个血量降为0的触发器，触发hp_zero_call()函数
func add_hp_zero_trigger():
	var one_data = get_node("OneData")
	one_data.add_property_trigger("Hp reduce to zero","hp",0,1,funcref(self,"hp_zero_call"))

func hp_zero_call():
	print("I am dead!")
	var one_data = get_node("OneData")
	one_data.remove_property_trigger("Hp reduce to zero")

#直接加血量
func add_hp():
	var one_data = get_node("OneData")
	one_data.caculate_property("hp",10)

#自身添加一个持续30s，每1秒触发减血量5点的buff，buff结束后调用poison_over()函数
func add_buff_poison():
	var one_data = get_node("OneData")
	one_data.add_buff("poison","hp",-5,1,30,funcref(self,"poison_over"))

func poison_over():
	print("Ok gays my poison over!")

#自身添加一个常驻，每1s血量变为原来的1.05倍的buff
func add_buff_hp_mutiply():
	var one_data = get_node("OneData")
	one_data.add_buff("god hp","hp",1.05,1,-1,null,2)
```