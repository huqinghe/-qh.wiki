1 生成了中间类NSKVONotifying_XXX  动态创建一个新类继承原先类 重写了get set方法    
证明：在命令行p 出来.   
2 p kvo 之后的imp看出是foudation ‘_setXXXNotify’方法  
3 用object-getClass 返回 NSKVONotifying_XXX 如果直接调用class 返回 xxxClas 说明apple重写了 class方法内部实现  
3 反编译出来更清楚
