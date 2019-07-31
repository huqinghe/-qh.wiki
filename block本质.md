转化成cpp代码的block  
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
};也就是所用构造函数捕获变量 ，注意如果是静态变量指针传递,全局变量不捕获。       
封装了 1)函数指针 2)block的大小 3)参数    

