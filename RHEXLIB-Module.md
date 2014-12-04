在RHexLib中，**模块**被定义为需要周期性调度的任务单元，通过模块管理者管理各个模块的活动，实现任务调度。模块通过模块名和模块号标识，具有两个属性和三个状态。如果模块是可以被多个其他模块使用的，则为多用户性的，否则默认为单用户性的。另一个属性轮询性表明模块是否需要频繁被调用。

一个创建的模块可能处于未初始化、未激活和活动状态。它们之间的转换通过模块管理者的添加模块、激活模块，挂起模块和释放模块四种操作实现。

下图为一个模块的生命周期示意图：

![模块的三个状态及其转换](/baidut/rhexapod/wiki/images/RHexLib-ModuleState.png)

RHexLib对模块的管理类似操作系统的进程管理，模块的三个状态可以对应地看做进程的阻塞、就绪、执行状态。同时也存在着以下区别：

1. 模块创建后进入未初始化状态，而进程创建后进入就绪状态；
1. 一个时刻只有一个进程处于执行状态，而可以有多个模块处于活动状态，由模块管理者决定唯一的模块占用CPU。

在系统主循环里，模块管理者不断地顺序执行活动的轮询性任务，同时周期性地执行非轮询性任务。模块管理者的机制，一方面便于充分利用CPU，通过减少CPU空闲等待时间提高CPU的利用率；另一方面也使得工程代码也具有了模块性，具有便于管理的优点。

typedef enum { UNINIT, INACTIVE, ACTIVE } ModuleState;

**公有函数**

* 构造函数 Module( char *name, int index, bool singleUser, bool polling )
* 查询接口
	* get Name,Index,Period,Offset,Order,Owner(usedby)
	* is Polling,SingleUser
* Module* find_module_in_list( char *name, int index ) 从该模块开始依次向后找，找到则返回位置，否则返回null
* 接口虚函数：
	* init()
	* uninit()
	* activate()
	* deactivate() 
	* update() 

**受保护的**

void setName ( char * )

**私有成员**

* friend class ModuleManager
* 模块名char * name
* 模块号int index
* 模块当前状态ModuleState state
* 能否复用bool single_user
* 是否需要轮询bool polling
* 被哪个模块使用Module * usedby不可复用的模块存储其当前持有者// for module_actuator and module_controller only
* 抓取数目int grabCount// Count to keep track of how many times this module has been grabbed and released.
* 模块顺序int order// the order of the module in the module (or polling) list: determines execution order
* 模块更新周期MM_STEP period, offset// determine update frequency and offset. and MM_STEP is one step  through the module manager's main loop wherein each ready module is updated

* 前一个和后一个模块Module * next, * prev;// used to keep a linked list of modules
* 链表操作// Some linked list utility functions 
	* 添加到链表void addToList ( Module ** head );
	* 从链表移除void removeFromList ( Module ** head );
	* 查找指定位置模块Module *find_module_in_list( char *name, int index );
	* 获取下一个模块Module *getNext( void ) { return next; };
	* 获取前一个模块Module *getPrev( void ) { return prev; };
* 设置模块的参数
	* set -State,Period,Offset,Order,Owner