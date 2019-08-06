self.semaphore = dispatch_semaphore_create(5);  
dispatch_semaphore_wait(self.ticketSemaphore, DISPATCH_TIME_FOREVER);  
[super __saleTicket];    
dispatch_semaphore_signal(self.ticketSemaphore);  
