//- (BOOL)isMemberOfClass:(Class)cls {  
//    return [self class] == cls;  
//}  
//直接比较class
//- (BOOL)isKindOfClass:(Class)cls {  
//    for (Class tcls = [self class]; tcls; tcls = tcls->superclass) {  
//        if (tcls == cls) return YES;  
//    }  
//    return NO;  
//}只要是子类也可以.   
