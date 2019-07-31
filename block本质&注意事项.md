转化成cpp代码的block  
一）block 捕获变量  
struct __main_block_desc_0 {  
    size_t reserved;  
    size_t Block_size;//结构体有多大    
};  

struct __block_impl {  
    void *isa;  
    int Flags;  
    int Reserved;  
    void *FuncPtr;  
};  

struct __main_block_impl_0 {  
    struct __block_impl impl;  
    struct __main_block_desc_0* Desc;  
    int age;  
};    

struct __test_block_impl_0 {  
  struct __block_impl impl;  
  struct __test_block_desc_0* Desc;  
  int age;  
  int *height;  
  __test_block_impl_0(void *fp, struct __test_block_desc_0 *desc, int _age, int *_height, int flags=0) ://这里捕获变量 age(_age), height(_height) {   
    impl.isa = &_NSConcreteStackBlock;  
    impl.Flags = flags;  
    impl.FuncPtr = fp;  
    Desc = desc;  
  }  
};  
---------|局部变量：自动类型值传递  
 局部变量{  
---------|局部变量：静态指针传递  
全局变量：直接捕获  
封装了 1)函数指针 2)block的大小 3)参数    
二）block类型  
-->1) gloaBlock 没有访问auto变量  
-->2）stackBlock 访问了auto变量  
-->3）mallocBlock stackBlock copy 之后  

