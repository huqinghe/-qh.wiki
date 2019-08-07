第一层：因为time是添加到RunLoop里面的，如果RunLoop处理任务过多当然就不准时了。  
比如：->第一次循环 0.3秒  
------>第二次循环 0.9秒  
------>第三次循环  0.5秒  
定时器是1秒 所以就不准时了  
第二层：追问如何解决？  
用GCD

***
    dispatch_queue_t queue = dispatch_queue_create("timer", DISPATCH_QUEUE_SERIAL);  
    
    // 创建定时器. 
    dispatch_source_t timer = dispatch_source_create(DISPATCH_SOURCE_TYPE_TIMER, 0, 0, queue);  
      
    // 设置时间. 
    uint64_t start = 2.0; // 2秒后开始执行.  
    uint64_t interval = 1.0; // 每隔1秒执行.  
    dispatch_source_set_timer(timer,    
                              dispatch_time(DISPATCH_TIME_NOW, start * NSEC_PER_SEC),  
                              interval * NSEC_PER_SEC, 0);  
    
    // 设置回调. 
    //    dispatch_source_set_event_handler(timer, ^{.   
    //        NSLog(@"1111");  
    //    });  
    dispatch_source_set_event_handler_f(timer, timerFire);  
    
    // 启动定时器. 
    dispatch_resume(timer);  
    
    self.timer = timer;  

void timerFire(void *param).   
{.   
    NSLog(@"2222 - %@", [NSThread currentThread]);    
}.   
第三层 如何销毁一定时器？   
答案是dispatch_source_t销毁后定时器自动销毁,或者调用dispatch_source_cancel().
***