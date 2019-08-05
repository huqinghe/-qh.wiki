***   
OSSpinLock自旋锁   
处于忙等状态 相当于 while(1){}占用着cpu资源也就是说自己在旋转-->可以查看汇编语言    
@property (assign, nonatomic) OSSpinLock lock;    
  
self.lock = OS_SPINLOCK_INIT; 
 
OSSpinLockLock(&_lock);

int oldTicketsCount = self.ticketsCount;  
sleep(.2);  
oldTicketsCount--;  
self.ticketsCount = oldTicketsCount;  
NSLog(@"还剩%d张票 - %@", oldTicketsCount, [NSThread currentThread]);  
OSSpinLockUnlock(&_lock);  
错在的问题  假如优先级低的线程先枷锁 优先级高的线程进来要忙等 但是由于优先级低cpu可能分配资源给线程高的线程 ，这个时候两个线程处于忙等状态 行程死锁。已经不推荐使用了.   
***
os_unfair_lock  
等待解锁的线程会休眠 替换自旋锁  
self.moneyLock = OS_UNFAIR_LOCK_INIT;  
os_unfair_lock_lock(&_ticketLock);    
[super __saleTicket];  
 os_unfair_lock_unlock(&_ticketLock);  
***
#import <pthread.h>  
pthread_mutex_t互斥锁     
等待解锁的线程也会休眠  
//    // 初始化属性  
//    pthread_mutexattr_t attr;  
//    pthread_mutexattr_init(&attr);  
//    pthread_mutexattr_settype(&attr, PTHREAD_MUTEX_DEFAULT);  
//    // 初始化锁. 
//    pthread_mutex_init(mutex, &attr);  
//    // 销毁属性. 
//    pthread_mutexattr_destroy(&attr);  
    
// 初始化属性. 
//    pthread_mutexattr_t attr;  
//    pthread_mutexattr_init(&attr);  
//    pthread_mutexattr_settype(&attr, PTHREAD_MUTEX_DEFAULT);  
    // 初始化锁  
    pthread_mutex_init(mutex, NULL);  
    // 销毁属性.  
//    pthread_mutexattr_destroy(&attr);  
销毁锁   
    pthread_mutex_destroy(&_moneyMutex);  
注意：PTHREAD_MUTEX_DEFAULT普通锁  
   ：PTHREAD_MUTEX_RECURSIVE递归锁允许同一个线程多次加锁    
***

***

