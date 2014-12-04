**私有成员**

* 历史测速值数组 float spdbuf[SS_FILTER_WIDTH]
* 数组当前位置 int bptr 
* 滤波数组中各个值的权重系数 float coeffs[SS_FILTER_WIDTH]
* 当前的速度滤波值（最近一次计算得到的速度滤波值）float speed
* 指向编码器读取类的指针 EncoderReader *enc 

**公有函数**

* 构造函数 SpeedFilter ( int index )
* 模块函数
	* 初始 根据模块索引获取对应的编码器读取模块，失败则MMFatalError
	* 激活 按照当前测速值写满缓冲数组，数组位置指针bptr清零，抓起合作模块
	* 释放 释放合作模块
	* 更新 按位置写入当前测速值，按照历史数据权重求和得到当前滤波值，更新位置指针（循环队列）
* 获取当前速度滤波值 float getSpeed ( void )