好久没用过__unsafe_unretain  
__weak :不会产生强引用，指针自动置空  
__unsage_unretain:不会产生强引用，不会产生置空从而产生野指针 所以是不安全的 ，所以一般用__weak代替 __usnsafe_unratain.

