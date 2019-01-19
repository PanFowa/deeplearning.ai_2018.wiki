##### 1.softmax() got an unexpected keyword argument 'axis'
 tensorflow和kares版本不匹配。 tensorflow 1.2.1,keras 2.2.4
以及使用yad2k生成yolo.h5时报leaky_relu错误时使用如下方法

>(1).降级keras 

> ``` pip install --upgrade keras==2.1.1 ```

> (2). 重启jupyter notebook

##### 2. AttributeError: 'Session' object has no attribute 'list_devices'
keras版本较高，需降级（当前为2.1.1）
> ```pip install keras==2.0.7```
