一个object占用多少内存?  
用命令 xcrun  -sdk  iphoneos  clang  -arch  arm64  -rewrite-objc main.m -o main.cpp    
把oc代码还原成cpp代码  
注意:这里要指定iphoneos 
还原成cpp内部结构是这样的   
struct NSObject_IMPL {  
    Class isa;  
};  

理论上说 class 是指针所以是8个字节（64位）【32位 4个字节】   但是iOS内存对齐占用16个字节  
为什么是16个字节对齐？  
以为apple 重写了 callloc内存分配函数  



NSObject *obj = [[NSObject alloc] init];  
obj指向哪里？
obj指向isa的地址 因为isa在内存中第一个布局的成员变量  

size_t size =  class_getInstanceSize([NSObject class]);//isa占用的内存. 
NSLog(@"%zu",size);  
size_t mc =  malloc_size((__bridge const void *)(obj));//整个obj占用的内存. 
NSLog(@"%zu",mc);  

如何证明这是对的？  
桥接城 NSObject_IMPL结构体 p命令 打印出来就可以  
-------------内存对齐----------------------  
内存是最大成员的倍数
