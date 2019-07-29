内存布局
xcrun  -sdk  iphoneos  clang  -arch  arm64  -rewrite-objc main.m -o main.cpp
还原成cpp代码

struct NSObject_IMPL {
    Class isa;
};

class 是指针所以是8个字节（64位）【32位 4个字节】
---------- 
NSObject *obj = [[NSObject alloc] init];
obj指向isa占用的内存