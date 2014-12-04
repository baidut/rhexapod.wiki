模块管理者实现了多任务（定时任务和频繁任务）的调度，在RHexLib中，每个任务相关的代码被封装成模块，相互独立起来，并交给ModuleManager进行调度。

// todo 头文件中的部分函数，set get 还有MMMainLoop

关键：两个以order顺序排列的链队，order小的模块的优先更新

**私有变量**

* 两个模块链表的头，Module * head,polling_head
* 已执行周期数MM_STEP current_step
* 时钟标记CLOCK clock_mark
* 单个执行周期CLOCK step_period 
* 硬件指针Hardware *hardware;
* 维护配置信息符号表SymbolTable st;

**公有函数**

* chooseHardware( Hardware *hw )选择硬件，执行硬件初始化，由于系统硬件固定，本函数只能在系统初始化的时候调用一次
* addModule ( Module *m, MM_STEP period, MM_STEP offset, int order ) 检查period，offset是否为自然数，offset是否比period小，（offset可以为负？）根据模块的模块名和模块号检查模块是否已经存在。根据模块是否轮询的特性分配到head，polling_head两个队列中，调用模块初始化函数，模块状态改变为未激活的
* activateModule ( Module *m ) 根据模块当前状态：已激活则直接返回，未初始化则出错，已初始化则执行模块的activate方法，设置状态为已激活
* deactivateModule ( Module *m ) 先确保模块未被使用，如果模块未初始化或者未激活，则直接返回，否则调用模块的deactivate方法，设置状态为未激活
* removeModule ( Module *m ) 先确保模块未被使用，然后模块管理者失能模块，把模块从他所在队列中移除，执行模块的unint方法，设置模块状态为UNINIT
* readConfigFile( const char *filename ) 从配置文件调用loadFile( filename )方法读入参数表
* grabModule ( Module *m, Module *asker ) 当一个模块需要使用其他模块时，调用此方法。先确保被抓起模块已经初始化且未被占用，模块管理者执行激活模块手续，模块被占用数加一，最后如果模块是不能复用的，则设置模块的拥有者。
* releaseModule ( Module *m, Module *asker ) asker释放对模块m的占有，模块grabCount减一，如果m被asker独占，则置owner为null，如果模块grabCount为0，则ModuleMangager执行deactivateModule（当一个模块的所有拥有者都释放了这个模块时，模块管理家会对模块执行deactivateModule）
* Module* findModule ( char *name, int index ) 依次调用两队列头模块的find_module_in_list，找到则返回模块指针，否则返回null
* updatePollingModules() 从头遍历轮询模块队列的模块，如果模块激活，则执行模块的更新方法
* updateModules() 遍历普通模块队列，如果到了模块的执行时间，( current_step - current->getOffset() )  % current->getPeriod() == 0 则执行模块的更新
* mainLoopSingleThread() 定期地执行updateModules更新普通模块，在间隙执行updatePollingModules
* mainLoop() 先执行getHardware看是否已经选择了硬件，再执行mainLoopSingleThread
* shutdown() 遍历两个列表，占用者释放当前模块，执行deactivateModule、removeModule；对硬件执行cleanup并清空对硬件的引用
* poweroff() shutdown( );exit( 0 );
* printModules() 打印各个模块。分别遍历两个队列，打印出  模块状态：模块顺序 模块名[模块号]， 模块peiod周期，模块的持有者
* fatalError ( char *fn, char *msg) 打印错误类别，信息内容，执行关机
* warning( char *fn, char *msg ) 打印错误类别，信息内容，执行关机
* message( char *msg ) 打印信息
*注：对QNX还有pollingThread方法，以及一些代码的条件编译变化