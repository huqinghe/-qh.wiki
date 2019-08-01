一）  内存管理  
1）栈上的block不会持有变量  
2）堆上的才持有  
3) gcd 的blcok是在堆上所以会持有变量  
二)修改外部变量  
int age = 99;
block block = ^{  
age = 100;//这样做是不可以的 以为这个时候age是被持有成另外一个变量在ipmpl0里面所以和原先的age都不是在一个函数里面的所以不修改  
}  
block();  
如果想修改外部变量  
1)用static 修饰 //一般不用这种方式 会一直在内存中  
2) 如果是全局变量直接修改不捕获  
3)__block 修饰(不能修饰全局变量和static变量)  
---->1)__block 会把变量包装成一个含有isa(内容000)的结构体（NSObject对象）当然也有原先的变量了，  所以可以修改__block 的变量  
---->2)NSMutableArray* array = [[NSMutableArray alloc] init];  
-------block  block = ^{  
--------------[array add:objec];//这种操作是可以的：使用指针没有改变指针  
-------}    
三）强引用相当于copy  Blcok block =^{} ; 相当于copy  