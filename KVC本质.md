1 首先会调用setXxx：方法 如果没有调用_setXxx: 方法  
2 如果没有这两个方法 在查找 +（Bool）accessInstanceVariablesDirctly  
--返回yes允许访问成员变量(按照_key,_isKey ,key isKey顺序访问成员变量) 返回NO不允许访问成员变量  
--如果发生异常 调用setValue：forUnderfinedKey: 处理异常  