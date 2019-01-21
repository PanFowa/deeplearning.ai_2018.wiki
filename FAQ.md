##### 1.softmax() got an unexpected keyword argument 'axis'
 tensorflow和kares版本不匹配。 tensorflow 1.2.1,keras 2.2.4
以及使用yad2k生成yolo.h5时报leaky_relu错误时使用如下方法

>(1).降级keras 

> ``` pip install --upgrade keras==2.1.1 ```

> (2). 重启jupyter notebook

##### 2. AttributeError: 'Session' object has no attribute 'list_devices'
keras版本较高，需降级（当前为2.1.1）
> ```pip install keras==2.0.7```

##### 3. TypeError: super(type, obj): obj must be an instance or subtype of type
安装opencv后，莫名奇妙报这个错误，查看错误是从keras底层开始报出的，猜测是opencv与keras(2.1.1)版本或者python(3.6)版本不兼容

排错：

 1）、尝试将opencv版本从4.0.0.21降至3.5.1.15或者keras版本降至2.0.7,2.0.8都不行

 2）、重新生成anaconda 虚拟环境，指定python版本为3.5

 3)、重新安装tensorflow,keras(2.1.1),ipython,jupyter,pandas,matlabplot,pillow等依赖包

 4）、重启jupyter notebook，并将kernel切换到新建的envs

 5)、开始报新的错误:threshold=np.nan must be numberic ，not be np.nan，

 6）、threshold=np.nan修改为threshold=0

> 至此问题解决