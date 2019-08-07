1 专门用来做代理转发的，  
当调用不错在的方法时直接执行 - (nullable NSMethodSignature *)methodSignatureForSelector:(SEL)sel  
在调用- (void)forwardInvocation:(NSInvocation *)invocation  
2 没有init方法 只要直接调用alloc方法即可  
3 -isKindOfClass isMemberOfClass 直接转发是自己专门实现的  
