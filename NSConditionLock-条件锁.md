self.conditionLock = [[NSConditionLock alloc] initWithCondition:1];  
  (void)__one  
{  
    [self.conditionLock lock];   
    
    NSLog(@"__one");   
    sleep(1);   
    
    [self.conditionLock unlockWithCondition:2];   
}   

  (void)__two   
{  
    [self.conditionLock lockWhenCondition:2];   
    
    NSLog(@"__two");   
    sleep(1);   
    
    [self.conditionLock unlockWithCondition:3];   
}   

  (void)__three   
{  
    [self.conditionLock lockWhenCondition:3];   
    
    NSLog(@"__three");   
    
    [self.conditionLock unlock];   
}   

