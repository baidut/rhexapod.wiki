状态机 继承自模块[[Module]]

**属性**

*初始状态和当前状态的指针[[State]] * initial, * current;

**方法**

* 构造 ( char *n[,uint index][,[[State]] *i]) : Module ( n, 0, true, false ) 说明模块名称，[索引]，[初始状态指针],构建出单用户，不轮询的一个模块
* (set)initialize( State * i )设置初始状态指针
* (get)getCurState获取current指针 
* bool addArc ( [[Arc]] * a )
* bool addArc( [[Arc]] * a) 将一个出弧加入出弧列表，添加失败返回false
* [[Arc]] * getActiveArc ()  遍历弧，返回第一个触发事件的弧，若无则返回null
* 模块方法
	* init current = initial
	* activate()  当前状态置为初始状态，执行状态entry
	* update() 检查当前状态转换事件，进行转换（则执行当前状态的exit，将当前状态置为转换目标状态，执行目标状态的entry），然后执行当前状态的during


**状态机构造相关带参宏定义**

* EventObject( _name_ ) 构建一个特定事件类`EventObject ( MyEvent ) * myEvent;`
* StateObject( _name_ ) 构建一个特定状态类`StateObject ( MyState ) * myState;`
* Transition( _from_, _event_, _to_ ) 添加事件和状态的关联
* 状态的接口方法EDX(entry,during,exit)如果为空则小写,如果不为空则为大写
	* StateObjectEDX( _name_ ) 和~StateObject( _name_ )相同
	* tateObjectEDx( _name_ )
	* StateObjectEdX( _name_ ) 
	* StateObjectEdx( _name_ )
	* StateObjecteDX( _name_ )
	* StateObjecteDx( _name_ )
	* StateObjectedX( _name_ )
	* StateObjectedx( _name_ )
