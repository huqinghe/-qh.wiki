专门用来做代理转发的，  
当调用不错在的方法时直接执行 - (nullable NSMethodSignature *)methodSignatureForSelector:(SEL)sel  
在调用- (void)forwardInvocation:(NSInvocation *)invocation  
个人认为把代理用到极致
