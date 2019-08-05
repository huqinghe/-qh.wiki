***   
OSSpinLock自旋锁   
处于忙等状态 相当于 while(1){}占用着cpu资源也就是说自己在旋转    
@property (assign, nonatomic) OSSpinLock lock;    
  
self.lock = OS_SPINLOCK_INIT; 
 
OSSpinLockLock(&_lock);

int oldTicketsCount = self.ticketsCount;  
sleep(.2);  
oldTicketsCount--;  
self.ticketsCount = oldTicketsCount;  
NSLog(@"还剩%d张票 - %@", oldTicketsCount, [NSThread currentThread]);  
OSSpinLockUnlock(&_lock);  
***

