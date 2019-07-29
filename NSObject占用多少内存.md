xcrun  -sdk  iphoneos  clang  -arch  arm64  -rewrite-objc main.m -o main.cpp
还原成cpp代码

`struct NSObject_IMPL {`
    `Class isa;`
`};`