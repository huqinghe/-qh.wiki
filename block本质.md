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
封装了函数指针 block的大小（用sizeof（）计算出来的）  

